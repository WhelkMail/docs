---
title: Data model
description: The D1/SQLite tables WhelkMail uses, what they store and how synchronization, labels and archives work.
---

# Data model

WhelkMail stores accounts, settings, mirrored IMAP metadata, relay messages, labels, filters and notification state in Cloudflare D1 (Workers/Pages) or SQLite (Docker). The schema is identical: `db/schema.sql` and `db/migrations` are shared, and the Docker entrypoint applies them to `node:sqlite` on startup.

## `accounts`

One row per connected identity.

Important fields:

- `kind`: `imap` or `relay`
- `imap_host`, `imap_port`, `imap_security`, `smtp_host`, `smtp_port`, `smtp_security`
- `username`
- `auth_type`: `password` or `oauth2`
- `secret_enc`: encrypted password or OAuth refresh token
- `access_token_enc`, `access_token_expires_at`
- `oauth_provider`: currently `microsoft`
- `sent_folder`, `drafts_folder`, `spam_folder`, `auto_saves_sent`
- `sent_copy_account_id`: IMAP account that stores sent copies and drafts when `storage_driver` is `imap` (relay accounts only)
- `reply_account_id`: account that sends the replies to messages received here. Used when a domain only forwards to this mailbox and sends through a relay account; cleared when that account is deleted
- `relay_any_address`: relay accounts only. When set, replies may leave from any address on the account's exact domain. Off by default
- `signature` / `signature_html`: optional per-account signature (plain text and rich HTML), used only when `signature_mode` is `per_account`
- `auto_reply_enabled`, `auto_reply_subject`, `auto_reply_body`, `auto_reply_body_html`: per-account vacation responder, used when `auto_reply_mode` is `per_account`
- `incoming_label_id`: optional shared label applied automatically to every message of this account. The labelling itself is a match-all filter scoped to the account (`filters.auto_label = 1`), so it stays editable in Settings -> Filters. For a send-only relay account the label follows the alias into the IMAP mailbox that receives the forwarded mail
- `delete_after_archive`: opt-in provider cleanup; archived incoming messages are moved to the provider Trash
- `auto_sync`: opt-in automatic background sync for Inbox, Sent, Drafts and Spam via the cron worker
- `storage_driver`: `provider`, `drive`, `r2` or `imap` (relay accounts only)
- `relay_provider`, `relay_api_key_enc`, `relay_api_secret_enc`, `relay_domain`, `relay_region`
- `drive_*` fields for the optional Drive archive

## `messages`

Used for relay accounts: sent copies and drafts. IMAP messages are read from the provider and mirrored in `imap_messages`; the optional sync keeps metadata current, while recent bodies are held in the short-lived D1/SQLite cache. Full bodies are copied to R2/S3/Drive only when long-term archiving is enabled.

When a relay account stores copies in an IMAP mailbox, `storage_key` holds a pointer (`imap:<accountId>:<encodedFolder>:<uid>`) instead of an object key: the body and attachments are read from that mailbox, and the copy is removed there when the message or draft is deleted. Account deletion never touches those messages.

Each row keeps the driver that actually wrote its copy: `storageForDriver(env, account, row.storage_driver)` is used for reading and for deleting objects, while `getStorage(env, account)` is only used to write new ones. Changing the destination of an account (Drive → R2 → mailbox) therefore leaves the historical copies readable and deletable.

Fields include folder, addresses JSON, subject, snippet, body text/HTML, size, storage key, attachment metadata, conversation key and status.

## `labels` and `message_labels`

`labels` stores the custom label definitions (name, color). Labels are shared across every account, which keeps one unified taxonomy. `message_labels` stores assignments keyed by the app message id (`i_<account>.<folder>.<uid>` for IMAP, `r_<uuid>` for relay messages).

IMAP assignments survive page reloads but refer to IMAP UIDs. When a message moves between folders, the target sync copies the assignments through `stable_key` (the RFC `Message-ID`, or a deterministic fallback) and removes the old row, so labels follow the move. A `UIDVALIDITY` reset cannot transfer them and loses the assignments. Deleting a label removes the related assignments and filter references.

## `filters`

Gmail-style automatic filters. `account_id` is empty for a filter that applies to every account, and holds an account id for a filter scoped to that account. The automatic account label is an account-scoped, match-all row marked `auto_label = 1`, and a unique index keeps one per account. Each row stores criteria (`from_pattern`, `to_pattern`, `subject_pattern`, `has_words`, `doesnt_have`, `has_attachment`) and actions: label ids in `label_ids_json` and forwarding recipients in `forward_to_json`.

Enabled filters are evaluated whenever a folder is listed and whenever sync ingests new messages, in every folder. Matching messages receive the labels in `message_labels`; forwarding is only triggered for matching inbox messages. Applying the enabled filters to mail already received walks `imap_messages` and then the local `messages` table, so relay sent copies and drafts are included too.

Word criteria (`has_words` / `doesnt_have`) need the snippet, which is empty for header-only rows. They are skipped at ingest and re-evaluated after the body is indexed; `has_words` would otherwise never match new mail, and `doesnt_have` would match every new message. The list endpoint also re-applies the enabled filters to the visible messages, so a failed sync chunk or an older mirror catches up when the page is loaded. Label inserts are chunked to stay inside D1 batch limits.

A relay account stores no incoming mail. Its scoped filter matches messages whose recipients or aliases contain the relay address, which is how an automatic label on a send-only account reaches the IMAP mailbox that received the forward.

## `contacts`

Shared address book stored in the database, not R2/S3/Drive: `id`, `name` (display name), `email`, `note`, `source`, `first_name`, `last_name`, `company`, `job_title`, `phone`, `address`, `website`, `birthday`, `emails_json`, `phones_json`, `created_at`. `source` is `manual` or `auto` (Gmail-style Other contacts). `emails_json` and `phones_json` hold additional addresses/numbers. A unique index on `lower(email)` prevents duplicates; creating a contact with an existing email updates it instead. Contacts are not account-scoped.

The UI supports search, create/edit/delete, CSV import/export, vCard import (3.0/4.0 auto-detected) and vCard export (3.0 by default, 4.0 optional). `POST /api/contacts/import` upserts up to 1.000 cards per request and the client chunks larger files.

## `auto_reply_log`

One row per replied message: `id`, `account_id`, `message_id`, `sender_email`, `status` (`pending`/`sent`/`error`), `error`, `created_at`. The unique index on `(account_id, message_id)` makes a retried sync chunk harmless; the sender index powers the 24-hour cooldown. The vacation responder is described in [Auto-reply](auto-reply).

## `imap_sync` and `imap_messages`

`imap_messages` mirrors IMAP message metadata (headers, flags, size, attachment flag, conversation key) in D1. `imap_sync` stores the per-account/per-folder cursor: `uid_validity`, `max_uid`, `notified_uid`, `automation_ready`, `min_uid`, `backfill_done`, status, error, counts and last sync time. `max_uid` records what the mirror has fetched; `notified_uid` is the automation cursor — the highest UID whose filters, forwarding, auto-reply, provider cleanup and push notification have run — kept separate so a sync started from the UI cannot hide new mail from the cron. `automation_ready` is a separate initialisation flag (0 is a valid cursor, so it cannot double as "not seeded"); it is set when a folder is first established and reset on a UIDVALIDITY change. The `folder` value is a standard alias (`inbox`, `sent`, `draft`, `spam`) or a custom key `c:<URL-encoded IMAP name>`. Custom rows exist only when the optional IMAP folder view is enabled and the folder has been opened or synced.

The sync is resumable and chunked (40 metadata messages per request, 8 when body archiving is enabled). It reads `UIDNEXT` from `SELECT`, fetches new UIDs above `max_uid`, and backfills older messages through bounded UID windows instead of running `UID SEARCH ALL` on every pass. A sparse mailbox widens the window downwards until it finds an older neighbour; it never falls back to sequence order, which would skip the middle of the mailbox. New-mail detection counts only UIDs above `max_uid`, because a `maxUid+1:*` search includes the highest existing UID even when it is below the range (RFC 3501 §6.4.8). If a folder is marked done but holds fewer rows than the provider (`synced < exists`), the next resume rewinds `min_uid` to `max_uid` and refills the gap; this can re-fetch existing rows once. Each run also refreshes flags for the most recent window, so read/unread changes made by other clients land in D1.

The automations do not use `max_uid`: the cron drains every message between `notified_uid` and the top of the mirror in batches, so a UI-triggered sync that advances `max_uid` first does not skip forwarding, auto-reply, cleanup or notifications, and a burst larger than one sync chunk is not left behind.

A folder synced in `partial` state keeps receiving backfill chunks after a short retry interval, independently of the 60-second refresh of new mail. A row in `imap_sync_locks` (with a 5-minute expiry and an owner token) prevents two Workers isolates from running the same folder at the same time; the owner renews the expiry during long phases and only the owner can release it. Expired locks are removed by the cron worker. If the lock table or owner column is missing the sync still runs unlocked.

A changed `UIDVALIDITY` resets the folder mirror. `stable_key` is the RFC `Message-ID` (or a deterministic hash fallback) and is used to transfer labels when a message moves between folders. Deleted/expunged messages are pruned after backfill when the provider message count differs from D1; archived objects are removed unless provider cleanup is enabled, in which case the archive is preserved.

The folder list reads from `imap_messages` first. Opening a folder does not block on IMAP: if the mirror is stale, the request returns the cached list immediately and schedules a background sync; the frontend polls the lightweight sync state with backoff and refreshes the list only when new UIDs or folder state change. On the first open of an account (empty mirror) the request runs one bounded sync chunk and re-reads the mirror. Sent, Drafts and Spam folder names are resolved once and stored in `accounts.sent_folder` / `accounts.drafts_folder` / `accounts.spam_folder`.

### Body cache

`imap_body_cache` is a bounded, best-effort cache: message bodies up to 512 KB are kept for 3 days, with a hard 64 MB cap. The cron worker deletes expired rows and evicts the oldest bodies until the cache is back under the cap; opportunistic cleanup also runs every 50 writes. It never replaces the provider or the long-term archive; it only avoids repeated IMAP fetches for recently listed/opened messages.

### Automatic sync

`accounts.auto_sync` enables the cron worker to advance Inbox, Sent, Drafts and Spam. The worker wakes up every minute and each account is synced when its own `sync_interval_minutes` has elapsed (1, 2, 5, 10, 15 or 30; default 5). Each run processes one bounded chunk per folder and resumes on the next run. New IMAP accounts enable it by default; existing accounts can still rely on the sync scheduled when a folder is opened.

### Metadata retention

`app_settings.metadata_retention_days` is `0` by default (keep everything) and is edited from Settings → General. When set, the cron worker deletes `imap_messages` rows older than the window (never drafts, never anything on the provider) together with their `message_labels` rows, in batches of 500 up to 5.000 per run.

Pruned messages no longer appear in folder lists, search results or label views, and the incremental sync does not pull them back because it tracks `max_uid`/`min_uid` instead of re-scanning UIDs. Only a direct message id still opens one, because reading a message falls back to IMAP when the mirror has no row. The R2/Drive archive copy is untouched, and lowering then raising the window does not restore the removed rows.

Each pruning run is recorded in `app_settings.retention_stats` (`lastRunAt`, `lastDeleted`, `deletedTotal`, `cutoff`), read by `GET /api/retention` and shown in Settings → General. `POST /api/retention` with an optional `{ accountId }` clears the `imap_sync` cursors of the IMAP accounts and queues a sync, so the next runs walk the mailbox again and recreate the pruned rows. Label assignments are not recovered, and a full rescan costs one metadata chunk per folder per sync run.

### Body archive

`accounts.archive_imap_bodies` is optional; `accounts.imap_archive_driver` selects `r2` or `drive` for **new** archives. Each archived row records `imap_messages.archive_driver` next to `archive_key`, and reading or pruning an archived body asks that backend first and then the other configured one, so switching the archive between R2 and Drive keeps earlier bodies readable. Rows archived before the column existed keep `archive_driver = NULL` and fall back to both backends.

R2/S3 requires a bound `BUCKET` (R2 on Cloudflare, `S3_*` on Docker); Drive requires the account's Google Drive OAuth connection. The sync stores the raw EML under `imap/<account>/<folder>/<uidvalidity>/<folder>-<uid>.eml` and records `archived`/`archive_key`/`archive_driver` in `imap_messages`. With Drive, `archive_key` is the Drive file id. Reading and attachment/download endpoints use the D1 body cache first, then the archive, and fall back to IMAP otherwise. When disabled, bodies and attachments stay on the provider.

## `push_subscriptions` and `push_prefs`

`push_subscriptions` stores Web Push endpoints and their `p256dh`/`auth` keys. Subscriptions are installation-wide, not account-scoped. `push_prefs` stores per-account notification preferences: `enabled` and `folders_json` (default `["inbox"]`). The cron endpoint reads these tables, syncs the selected folders and sends notifications for messages above the automation cursor (`imap_sync.notified_uid`), not `max_uid`, so mail a client already synced before the cron ran still notifies.

## `forward_log` and `deletion_log`

`forward_log` records the last forwarding result per `(filter_id, message_id)` and prevents duplicate forwards. `deletion_log` records provider-cleanup results per message.

Forwarding is an action of a filter. The cron endpoint evaluates filters for new messages in every folder and applies their labels; only matching inbox messages are forwarded to the filter recipients. The original EML is attached, and the forwarded message carries `X-WhelkMail-Forwarded` to prevent loops.

Provider cleanup only runs when `archive_imap_bodies` and `delete_after_archive` are both enabled and the message is archived. The message is copied to the provider Trash and then removed from the source folder; the archived copy is preserved.

## `app_settings`

Key/value store for deployment-wide preferences: signatures (`default_signature`, `default_signature_html`, `signature_mode`), contacts autocomplete (`contact_auto_add`), the optional IMAP folder view (`show_imap_folders`, off by default), vacation responder (`auto_reply_mode`, `auto_reply_enabled`, `auto_reply_subject`, `auto_reply_body`, `auto_reply_body_html`), remote images (`allow_remote_images`), retention (`metadata_retention_days`, `retention_stats`), 2FA material, and the release check (`update_check` cache, `update_notice_dismissed`).

`signature_mode` is `shared` (default) or `per_account`:

- `shared`: `default_signature` / `default_signature_html` are used for every account and `accounts.signature` is ignored.
- `per_account`: every account uses its own `accounts.signature` / `accounts.signature_html`; an empty value means no signature.

`auto_reply_mode` is `shared` (default) or `per_account` and is documented in [Auto-reply](auto-reply).

## Archive and automation state

- `archived_messages` — independent index of archived bodies: the account, the original mirror id, the Message-ID and sender/subject/date, plus `storage_driver` and `storage_key`. It keeps the storage reference after the mirror row is deleted (retention, prune after a folder move, a UIDVALIDITY reset), so an archived copy stays traceable and an account purge can still remove its object. A configuration import does not clear it. Removing an object uses only its recorded backend; an unknown/legacy driver is attempted on both, and the reference is kept when a backend is unavailable or a removal fails, rather than dropped on a false success.
- `automation_tasks` — durable queue for the side effects that send externally (`forward`, `auto_reply`). A task is claimed atomically before it runs, retried with backoff on a definite failure, and recorded as `unknown` (never retried) when the send may have completed. `forward_log` and `auto_reply_log` keep the per-send status that prevents duplicates.

## Security tables

- `sessions` — SHA-256 hashes of server-side session IDs, with a 7-day absolute TTL and a 3-day inactivity expiry (`last_seen_at` slides on activity).
- `login_attempts` — rate limiting per IP.
- `oauth_states` — one-time OAuth state with a 10-minute TTL; also holds the single-use 2FA login challenge nonce. Consumption is an atomic conditional update.
- `imap_sync_locks` — cross-isolate sync lock.
- `schema_migrations` — applied migration registry.
- `storage_cleanup_log` — objects that could not be removed during account deletion.

## Related

- [Mail flows](mail-flows)
- [Security](security)
- [Development](development)
