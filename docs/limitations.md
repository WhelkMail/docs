---
title: Known limitations
description: What WhelkMail deliberately does not do, and the trade-offs behind it.
---

# Known limitations

WhelkMail is a client, not a mail server. These are the deliberate boundaries and trade-offs.

## Synchronization and search

- No IMAP IDLE. Folder lists are served from the D1/SQLite mirror and a background sync refreshes new mail and flags. While a sync is in progress, the client polls the lightweight sync status with backoff and refreshes the list when new UIDs, backfill progress or the folder state change. Sync can also be started manually from Settings. The scheduler wakes up every minute and syncs each account with automatic sync enabled at its own interval (1, 2, 5, 10, 15 or 30 minutes; new IMAP accounts enable it by default).
- The first open of an account bootstraps the newest messages from the provider; afterwards the folder list comes from D1. Sync uses UIDNEXT and bounded backfill windows instead of scanning every UID on each run.
- Search runs against the D1/SQLite mirror across Inbox, Sent, Drafts and Spam, plus custom folders once they have been synced, with an optional per-folder scope, and also matches contacts. Matching is a case-insensitive substring test (`LIKE`), not a full-text index: no stemming and no fuzzy matching.
- IMAP bodies are indexed progressively (a few per sync chunk, plus every message you open), so a search matches body text only for messages that have been indexed so far; the rest still match sender, recipients and subject.
- Lists and search results are paginated with a keyset cursor (`Load more messages` at the bottom of the list) instead of one fixed 100-message cap.

## Mailbox features

- Inbox, Sent, Drafts and Spam are always available. Custom IMAP folders are optional and off by default: when **Show IMAP folders** is enabled, the sidebar lists provider mailboxes, a folder can be created, opened, searched and used as a move destination, and it syncs on first open. `\Noselect` parents are hidden; naming and special-use flags vary by provider.
- Messages can be selected in bulk and marked read or unread; the toolbar shows only the applicable action when the selection is uniform. **Mark all as read** works per folder. Delete, spam and move are available as before; moves can target Inbox/Spam/Trash or a custom folder when the folder view is enabled.
- Recent message bodies (up to 512 KB) are cached in D1/SQLite for up to 3 days; larger messages and attachments are re-read from the provider unless a long-term archive is configured. Inline `cid:` images are embedded in the detail response.
- A label view uses the D1/SQLite mirror when available and falls back to fetching the labeled UIDs from the provider.
- Mirrored IMAP metadata is kept indefinitely by default. Settings → General can limit it to a retention window: older messages are removed from the D1/SQLite mirror (never from the provider, and never drafts), together with their label assignments. Pruned messages disappear from lists, search and label views; only a direct message link still opens one. **Download metadata again** clears the sync cursors so the mirror is rebuilt from the provider, but their labels are not restored. The archive copy in R2/S3/Drive is left untouched.
- Filters run whenever a folder is loaded and when a sync ingests new messages, in every folder. Matching uses From/To/Subject/snippet, not the full message body. Word criteria are skipped until the snippet is known and re-evaluated after the body is indexed; `To` matching also reads forwarding headers (`Delivered-To`, `X-Original-To`, `X-Forwarded-For`, `Received ... for`). Forwarding matches are taken from the inbox only.
- Forwarding, the vacation responder and provider deletion run from the scheduler, so they require the same setup as Web Push. The responder also runs when a client syncs new inbox mail, but nobody answers while the app is closed. They only act on new incoming messages detected after the initial sync (the first sync seeds the automation cursor at the current top on its own).

## Contacts, compose and auto-reply

- The contact address is stored as one formatted string. vCard `ADR` components are joined on import and exported in the street component, so a round-trip preserves the text but not the individual city/region/postal fields. Photos, categories and custom vCard properties are not stored.
- vCard import accepts 3.0 and 4.0 (and tolerates 2.1 basics); quoted-printable and uncommon encodings are not decoded. Only cards with a valid email are imported.
- The rich-text composer is a `contentEditable` editor with a small allow-list (bold, italic, underline, strike, lists, blockquote, links). It does not support images, tables, font colours or sizes; pasted HTML is sanitized. Drafts keep both HTML and plain text.
- The rich/plain default is a per-device preference (`localStorage`), not a server setting. Enter in a recipient commits the address or picks the highlighted suggestion; only a real click on **Send** sends.
- Auto-reply is heuristic: no-reply senders and automated subjects are detected by patterns, not by a full `Auto-Submitted`/`Precedence` header analysis. A responder that ignores the anti-loop headers can still cause one exchange until the 24-hour sender cooldown. Mail older than seven days and the initial sync are ignored.

## Sending and addresses

- The sender is the account address: there is no free-form "send as". Replies pick the account whose address received the message, and **Reply as** in Settings → Accounts overrides that choice per mailbox.
- A relay account with **Send from any address on this domain** replies from the address on its domain that the message was sent to, without an account per address.
- The alias is read from headers that aren't signed, so a forwarding header only counts when the receiving server's topmost `Authentication-Results` reports a passing DKIM signature for that domain. A server that adds none, or a signed message replayed straight to the inbox with a forwarding header added, can still mislead it. Mail that shows signs of Cloudflare Email Routing is checked further by a forwarder rule from the receiving server's hop: received by Gmail, Yahoo or Infomaniak it must pass Cloudflare's checks, including that the alias's domain matches the envelope sender the receiving server attests (Gmail and Yahoo from their own passing SPF result, Infomaniak from its `Return-Path`), and any other receiving provider fails closed. Signatures can be replayed into another message, so the envelope is what ties the alias to this delivery. Other forwarders and receiving providers are to follow, one at a time. The address is always limited to the relay's exact domain and is shown in the From field before sending, and two relays allowed to send as the same domain make the alias ambiguous, so none is offered.
- Switching the IMAP body archive between R2/S3 and Drive keeps the previously archived messages readable: each row records the backend that wrote it (legacy rows fall back to trying both).
- A relay account needs a **working sent-copy destination** (Google Drive, R2/S3 or an IMAP mailbox). If the copy cannot be saved the send is aborted before the relay is called and returns `storage_failed`, so the message is never handed to the provider.
- Send-only accounts that keep sent copies and drafts in an IMAP mailbox (`storage_driver = 'imap'`) depend on that account: while it is disconnected, new drafts fail until you reconnect it or switch the relay account back to Drive/R2-S3. When the deployment has Drive or R2/S3 available, a failed APPEND falls back to it so the message (attachments and `.eml` included) is not lost; without object storage only the body stays readable from D1. The draft is also a real message in that mailbox, but its mirrored copy is filtered out of the Drafts list and of draft searches, so it is listed once, under the relay account.
- A relay send is recorded as `failed` only when the provider answered with a refusal (a 4xx, or a 2xx carrying an error body). A 5xx, a timeout or a dropped connection leaves the message as `unknown`: the provider may have accepted it before failing.

## HTML rendering

- HTML bodies are rendered in a sandboxed frame. Remote images are blocked by default and can be enabled per message. Links open in a new tab; scripts and forms are disabled. The dark theme changes the frame's CSS only and offers **Show original colors** per message.
- Small inline `cid:` images are embedded in the detail response; larger ones fall back to the authenticated attachment endpoint, which uses the D1 body cache when the message fits.

## Deployment and operations

- Single shared `APP_PASSWORD` (with optional TOTP); this is a personal / small-team tool, not a multi-tenant service.
- Login rate limiting is per IP and best-effort, not a substitute for Cloudflare Access, a WAF or the reverse-proxy authentication you use with Docker.
- Account deletion removes D1/SQLite rows and makes a best-effort cleanup of R2/S3/Drive objects referenced in the database; it never deletes mail from the provider. Objects that cannot be removed (for example a revoked Drive token) are listed in Settings → System → "Objects left behind".
- Deleting a mailbox that stores the sent copies of a send-only account needs a second confirmation, because those copies stay on the provider but their attachments and `.eml` stop being reachable from the app.
- Provider error details are returned to the authenticated admin to help with IMAP/SMTP setup.
- Configuration export/import covers accounts, filters, labels, contacts and settings only. It does not include mail, cached bodies, the R2/S3/Drive archive, push subscriptions (re-subscribe on the target device) or two-factor settings. An import replaces the configuration and clears the local mail mirror, and the passphrase cannot be recovered. See [Configuration](configuration#configuration-export-and-import).
- New releases are announced inside the app by comparing the installed version with the latest GitHub release. The check is informational only: it cannot update a deployment. Set `UPDATE_CHECK=off` to disable it.
- Cloudflare Email Service is experimental: delivery, suppression handling, rate limits and per-recipient failures are unverified. Use SMTP2GO or another listed relay when you need a path tested in practice.
- Workers Paid is recommended on Cloudflare because IMAP/SMTP TLS handshakes could exceed the free plan CPU budget. Docker has no such CPU or subrequest limit, but it runs a single instance with SQLite: do not scale it horizontally without moving to a shared database.
- Google OAuth uses the restricted `https://mail.google.com/` scope. A public production app needs Google verification (CASA); personal/testing apps can use OAuth in Testing mode, where refresh tokens expire after 7 days. App passwords remain available as an alternative.
- Custom SMTP relays to `smtp.gmail.com` (465 and 587) and `smtp.mail.yahoo.com:465` fail with `Network connection lost.` from Workers, before authentication; other hosts (for example `smtp.fastmail.com:465`) connect normally. Use an HTTP relay, or an SMTP host that accepts the connection. The Docker target uses `node:net`/`node:tls` and is not affected by this Workers-specific failure.
- There is no per-user isolation or audit log.

## Related

- [Mail flows](mail-flows)
- [Security](security)
- [Troubleshooting](troubleshooting)
