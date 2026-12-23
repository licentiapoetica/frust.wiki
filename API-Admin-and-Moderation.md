# API: Admin and moderation

These endpoints are for staff accounts: moderators (`is_moderator`) and administrators (`admin`). They cover user management, bans, warnings, reports, the approval queue and trash, halls, emojis and sticker packs, meme templates, word filter and NSFP tags, site settings and branding. Most of them live under `/api/v2/admin/*` and `/api/v2/mod/*`, but some older actions are under `/admin/*` and `/mod/*`. Many of those return JSON only when the request carries `X-Requested-With: XMLHttpRequest`.

See [[API]] for authentication, CSRF and error format.

## Contents

- [Conventions](#conventions)
- [Users and accounts](#users-and-accounts)
- [Impersonation](#impersonation)
- [Sessions](#sessions)
- [Bans](#bans)
- [Warnings](#warnings)
- [Reports](#reports)
- [Invites](#invites)
- [Approval queue and trash](#approval-queue-and-trash)
- [Item moderation](#item-moderation)
- [Audit log](#audit-log)
- [Halls](#halls)
- [Chat bots](#chat-bots)
- [Emojis and sticker packs](#emojis-and-sticker-packs)
- [Meme templates](#meme-templates)
- [Koepfe](#koepfe)
- [Fonts](#fonts)
- [Word filter](#word-filter)
- [NSFP tags](#nsfp-tags)
- [Site settings and texts](#site-settings-and-texts)
- [Cleanup](#cleanup)
- [Branding and tag images](#branding-and-tag-images)
- [Admin pages](#admin-pages)

## Conventions

- **Auth labels**
  - **Moderator**: `lib.modAuth`. Moderators and admins can call it.
  - **Admin**: `lib.auth` or `lib.adminAuth`, or an inline `session.admin` check. Only admins can call it.
  - If the middleware check fails, the server returns `401` with the plain-text body `401 - Unauthorized`. Endpoints with inline checks return their own errors, which are noted per endpoint. If the account must change its password first, every endpoint returns `403` `{"success":false,"msg":"Password change required","force_password_change":true}`.
- **Impersonation:** while an admin is impersonating another user (see [Impersonation](#impersonation)), the session gets `admin=false` and `is_moderator=false`. Router-based staff endpoints therefore reject the admin until impersonation stops. The bypass handlers (uploads, halls CRUD, branding) look up the session cookie directly, so they still see the real admin.
- **Request bodies:** router endpoints read `req.post`. This is either `application/x-www-form-urlencoded` or JSON. JSON is parsed only when `Content-Type` is exactly `application/json`, with no `; charset=...`. Fields that must be arrays or real booleans need JSON.
- **CSRF:** the global rule from [[API]] applies unless an endpoint says otherwise. Bypass handlers (marked *bypass*) check CSRF themselves, and several of them accept the token only in the `X-CSRF-Token` header.
- **Error envelope:** usually `{"success":false,"msg":"..."}`. The emoji, sticker and meme endpoints use `message` instead of `msg`.
- **Content-Type quirk:** endpoints that answer through `res.reply({ headers: ... })` send a JSON body labelled `text/html`, because flummpress ignores `headers` there. These are the sticker-pack, emoji-delete/reconvert and meme-delete endpoints, the tag-image endpoints and `/admin/settings`. Parse the body as JSON anyway.
- **Audit log:** "Audited as `x`" means the action writes a row to `audit_log` with action `x`. You can read and export these rows on [`GET /mod/audit`](#get-modaudit).

## Users and accounts

### `GET /api/v2/admin/users/search`

Searches activated, unbanned users by login. The admin bar's "View as" box uses this for autocomplete.

- **Auth:** Admin
- **Params:** query `q` (string). Matches login with `ILIKE %q%`.
- **Response:** a bare array with at most 10 entries, sorted by login. If `q` is empty, it returns `[]`.
  ```json
  [{"id": 12, "user": "alice"}]
  ```

### `POST /api/v2/admin/users/create`

Creates an activated account.

- **Auth:** Admin
- **Params (body):**

  | Name | Type | Req. | Notes |
  |---|---|---|---|
  | `username` | string | yes | `[a-zA-Z0-9._-]`, 2-32 chars. Stored lowercased as `login`. The original case is kept as the display `user`. |
  | `password` | string | yes | at least 20 chars |
  | `email` | string | no | must be unique if given |
  | `role` | string | no | `admin`, `mod`, anything else means a normal user |

- **Response:** `{"success":true,"user_id":42,"username":"alice","msg":"User \"alice\" created successfully."}`
- **Notes:** default `user_options` come from config (`default_layout`, `enable_autoplay`, `enable_swiping`, `user_alternative_infobox`). Audited as `admin_create_user`. Validation errors still return HTTP 200 with `success:false`.

### `POST /api/v2/admin/users/activate`

Marks an account as verified and clears its activation token.

- **Auth:** Admin
- **Params:** `user_id` (int, required)
- **Response:** `{"success":true,"msg":"User alice manually verified."}`
- **Notes:** refuses the `deleted_user` system account. Audited as `manual_verify_user`.

### `POST /api/v2/admin/users/set-password`

Sets a new password and forces the user to change it at next login.

- **Auth:** Admin
- **Params:** `user_id` (int, required), `password` (string, required, at least 20 chars)
- **Response:** `{"success":true,"msg":"Password updated and user forced to change on next login."}`. Errors return HTTP 500 `{"success":false,"msg":"..."}`.
- **Notes:** deletes all of the user's sessions. Audited as `admin_reset_password`.

### `POST /api/v2/admin/users/set-role`

Sets the role to user, moderator or admin.

- **Auth:** Admin
- **Params:** `user_id` (int, required), `role` (`user` | `mod` | `admin`, required)
- **Response:** `{"success":true,"role":"mod","msg":"Role for \"alice\" set to mod."}`
- **Notes:** you cannot demote yourself. The `deleted_user` account is protected. Deletes the target's sessions so the new permissions apply. Audited as `admin_set_role`.

### `POST /api/v2/admin/users/set-groups`

Replaces the user's group list. For example, the `4chan` group gates the chan board.

- **Auth:** Admin
- **Params:** `user_id` (int, required), `groups` (JSON array of strings, or a comma-separated string). Values are trimmed and lowercased. Empty means no groups.
- **Response:** `{"success":true,"groups":["4chan"],"msg":"Groups for \"alice\" updated to: 4chan"}`
- **Notes:** deletes the target's sessions. Audited as `admin_set_groups`.

### `POST /api/v2/admin/users/set-display-name`

Sets or clears the stylized display name shown instead of the username.

- **Auth:** Admin
- **Params:** `user_id` (int, required), `display_name` (string. Empty or missing clears it.)
- **Response:** `{"success":true,"display_name":"Alice","msg":"Display name set to \"Alice\""}`. Errors return HTTP 500.
- **Notes:** sends a `profile_update` NOTIFY so the user's open pages update live. Audited as `admin_set_display_name`.

### `POST /api/v2/admin/users/rename`

Changes a user's login and username. It also rewrites `items.username` for all of their uploads.

- **Auth:** Admin
- **Params:** `user_id` (int, required), `new_username` (string, required. Same rules as registration: `[a-zA-Z0-9._-]`, 2-32 chars.)
- **Response:** `{"success":true,"new_login":"bob","new_user":"Bob","msg":"User renamed from ..."}`
- **Notes:** fails if the name is taken or is the current one. Clears login attempts for the old name and deletes the user's sessions. Audited as `admin_rename_user`.

### `POST /api/v2/admin/users/lock-layout`

Locks or unlocks a user's comment display mode.

- **Auth:** Admin
- **Params:** `user_id` (int, required), `lock` (`true`/`"true"`/`1` locks. Anything else unlocks.), `mode` (int, optional: `0` tree, `1` linear)
- **Response:** `{"success":true,"msg":"User layout locked.","force_comment_display_mode":1,"comment_display_mode":1}`
- **Notes:** fails with `User options not found` if the user has no `user_options` row. Audited as `lock_user_layout` or `unlock_user_layout`.

### `POST /api/v2/admin/users/reset-login-attempts`

Clears the failed-login counter (brute-force lockout) for a username.

- **Auth:** Admin
- **Params:** `username` (string, required)
- **Response:** `{"success":true,"msg":"Successfully reset login attempts for alice."}`
- **Notes:** audited as `admin_reset_login_attempts`.

### `POST /api/v2/admin/users/reassign-uploads`

Moves every upload from one uploader name to an existing account.

- **Auth:** Admin
- **Params:**

  | Name | Type | Req. | Notes |
  |---|---|---|---|
  | `source_user_id` | int | one of these two | registered source account |
  | `source_username` | string | one of these two | for legacy or ghost uploader names that have no account |
  | `target_username` | string | yes | matched case-insensitively against `login` |

- **Response:** `{"success":true,"count":17,"msg":"Successfully reassigned 17 uploads from a to b."}`
- **Notes:** items match on the source's login or display name (`ILIKE`). Audited as `admin_reassign_uploads`.

### `POST /api/v2/admin/users/bulk-delete-items`

Soft-deletes all uploads of a user by setting `is_deleted=true, active=false`. The uploads land in trash.

- **Auth:** Admin
- **Params:** `user_id` (int) or `username` (string). One of them is required.
- **Response:** `{"success":true,"count":5,"msg":"Successfully marked 5 items as deleted."}`
- **Notes:** files are not moved. Audited as `admin_bulk_delete_items`.

### `POST /api/v2/admin/users/bulk-delete-comments`

Permanently deletes all comments by a user.

- **Auth:** Admin
- **Params:** `user_id` (int, required)
- **Response:** `{"success":true,"count":12,"msg":"Successfully deleted 12 comments."}`
- **Notes:** this is a hard `DELETE`. Audited as `admin_bulk_delete_comments`.

### `POST /api/v2/admin/users/bulk-delete-halls`

Deletes all user halls owned by a user, together with their custom images.

- **Auth:** Admin
- **Params:** `user_id` (int, required)
- **Response:** `{"success":true,"count":3,"msg":"Successfully deleted 3 halls and all assignments."}`
- **Notes:** audited as `admin_bulk_delete_halls`.

### `POST /api/v2/admin/users/delete`

Deletes an account. Content is reassigned to the `deleted_user` ghost account, which is created on first use.

- **Auth:** Admin
- **Params:** `user_id` (int, required)
- **Response:** `{"success":true,"msg":"User alice deleted and content reassigned to deleted_user."}`. Errors return HTTP 500.
- **Notes:** runs in one transaction.
  - Moved to the ghost: items, comments, tag assignments, invite tokens, reports, private messages, warnings, user halls (renamed if a slug collides), hall assignments and audit rows.
  - Deleted: sessions, options, pubkeys, views, subscriptions, favorites, notifications and similar per-user rows.
  - Audited as `admin_delete_user`.

### `POST /api/v2/admin/subscribe-user-to-uploads`

Subscribes a user to comment notifications on every item they uploaded.

- **Auth:** Admin
- **Params:** `user_id` (int, required)
- **Response:** `{"success":true,"message":"User subscribed to all their uploads"}`
- **Notes:** items match on login or display name (`ILIKE`). Existing subscriptions are kept.

## Impersonation

### `POST /api/v2/admin/impersonate`

Starts viewing the site as another user. Sets a signed `impersonate` cookie.

- **Auth:** Admin
- **Params:** `username` (string, required. Login, case-insensitive.) The target must be activated and must not be yourself.
- **Response:** `{"success":true,"username":"alice"}` plus a `Set-Cookie: impersonate=...` header. Errors return HTTP 400 `{"success":false,"msg":"User not found"}`.
- **Notes:**
  - The cookie is an HMAC-signed payload bound to the current session cookie. It is signed with `main.secret`, or with a random key generated at startup when that is unset (impersonation then ends when the server restarts).
  - While it is set, the admin's requests run with the target's session data, and `admin`/`is_moderator` are forced to false.
  - The admin keeps their own CSRF token.

### `POST /api/v2/admin/stop-impersonate`

Clears the `impersonate` cookie.

- **Auth:** none. The route has no auth middleware. The global CSRF check still applies whenever a session cookie is present.
- **Response:** `{"success":true}`

## Sessions

### `POST /api/v2/admin/sessions/delete`

Revokes one login session from the session list at `/admin/sessions`.

- **Auth:** Admin
- **Params:** `id` (int, required. `user_sessions.id`.)
- **Response:** `{"success":true}`. Returns `{"success":false,"msg":"Cannot delete your current session"}` when `id` is the caller's own session.

## Bans

`duration` on all ban endpoints is a number of **hours** as a string, or `permanent`.

### `POST /api/v2/admin/ban`

Bans a user account and terminates all of its sessions.

- **Auth:** Moderator
- **Params:** `user_id` (int, required), `reason` (string), `duration` (hours or `permanent`. Effectively required: a missing value produces an invalid date and fails.)
- **Response:** `{"success":true}`. Errors return `{"success":false,"msg":"..."}`.
- **Notes:**
  - Moderators cannot ban admins (403), and their bans are capped at 48 hours (403 for longer or `permanent`).
  - `deleted_user` is protected.
  - For anonymous (passkey) identities, the ban cascades to the fingerprint, the hardware fingerprint and associated IPs.
  - For registered users, a `bans` NOTIFY goes to their open SSE connections.
  - Audited as `ban_user`.

### `POST /api/v2/admin/unban`

Lifts a user ban and removes the linked anonymous fingerprint ban.

- **Auth:** Moderator
- **Params:** `user_id` (int, required)
- **Response:** `{"success":true}`
- **Notes:** `deleted_user` cannot be unbanned. Audited as `unban_user`.

### `POST /api/v2/admin/bans/fingerprint/ban`

Bans an anonymous identity by its browser fingerprint.

- **Auth:** Moderator
- **Params:**

  | Name | Type | Req. | Notes |
  |---|---|---|---|
  | `fingerprint` | string | yes | anon identity fingerprint |
  | `user_id` | int | no | linked account. Resolved from the fingerprint if omitted. |
  | `reason` | string | no | default `Banned by moderator` |
  | `duration` | string | no | hours. Missing or `permanent` means no expiry. |
  | `ban_ips` | bool | no | default true. Only a JSON `false` disables it; the string `"false"` does not. |

- **Response:** `{"success":true,"result":{"success":true,"userId":7,"fingerprint":"...","hwFingerprint":"..."}}`
- **Notes:** also bans the linked account and associated hardware fingerprints, plus the IPs if `ban_ips` is on. The moderator 48-hour cap does **not** apply here. Audited as `ban_fingerprint`.

### `POST /api/v2/admin/bans/fingerprint/unban`

- **Auth:** Moderator
- **Params:** `fingerprint` (string, required)
- **Response:** `{"success":true}`
- **Notes:** also unbans the linked anonymous user account. Hardware and IP bans created by the cascade stay in place. Audited as `unban_fingerprint`.

### `POST /api/v2/admin/bans/hardware/ban`

Bans by hardware fingerprint.

- **Auth:** Moderator
- **Params:** `hw_fingerprint` (string, required), plus `user_id`, `reason`, `duration` and `ban_ips` as in the fingerprint ban.
- **Response:** `{"success":true,"result":{...}}` with the same shape as the fingerprint ban.
- **Notes:** audited as `ban_hardware`.

### `POST /api/v2/admin/bans/hardware/unban`

- **Auth:** Moderator
- **Params:** `hw_fingerprint` (string, required)
- **Response:** `{"success":true}`
- **Notes:** audited as `unban_hardware`.

### `POST /api/v2/admin/bans/ip/ban`

Bans an IP address.

- **Auth:** Moderator
- **Params:** `ip` (string, required. A raw address, or a 64-char hex SHA-256 hash taken from the ban list.), `reason` (string), `duration` (hours or `permanent`. Missing means no expiry.)
- **Response:** `{"success":true}`
- **Notes:** when `cfg.websrv.hash_user_ips` is on, only the hash is stored. Sends a `bans` NOTIFY so matching open connections are kicked. Audited as `ban_ip`.

### `POST /api/v2/admin/bans/ip/unban`

- **Auth:** Moderator
- **Params:** `ip` (string, required. Matches either the stored IP or its hash.)
- **Response:** `{"success":true}`
- **Notes:** audited as `unban_ip`.

## Warnings

### `POST /api/v2/mod/warnings/issue`

Issues a warning that the user must acknowledge. The user endpoints for acknowledging are documented elsewhere.

- **Auth:** Moderator
- **Params:** `user_id` (int, required), `reason` (string, required, non-empty)
- **Response:** `{"success":true,"msg":"Warning issued successfully."}`. A missing field returns 400.
- **Notes:** creates a `warning` notification and a `warnings` NOTIFY for live delivery. Audited as `issue_warning`.

## Reports

### `GET /api/v2/mod/reports`

Lists user reports, 20 per page.

- **Auth:** Moderator
- **Params:** query `status` (`pending` by default, or `resolved` / `rejected`), `page` (int, default 1)
- **Response:**
  ```json
  {"success":true,"page":1,"pages":3,"total":41,
   "reports":[{"id":5,"status":"pending","reason":"...","reporter_name":"bob",
               "reported_user_name":"alice","resolved_item_id":123,"item_tags":[{"tag":"sfw","badge":"badge-success"}],
               "comment_body":null}],
   "emojis":[{"name":"kek","url":"/s/emojis/..."}]}
  ```
- **Notes:** each report row contains every `reports` column plus resolved item and comment info. `emojis` holds all custom emojis so the client can render comment bodies.

### `POST /api/v2/mod/reports/:id/resolve`

Closes a report.

- **Auth:** Moderator
- **Params:** path `id` (int). Body `action` (`resolved` | `rejected`, required).
- **Response:** `{"success":true,"msg":"Report marked as resolved."}`. An invalid action returns 400 and an unknown id returns 404.
- **Notes:** marks the `report` notifications for this report as read for all staff. Audited as `resolve_report`.

### `POST /api/v2/mod/reports/:id/apply-rating`

Accepts a rating proposal (a report with `proposed_rating`): the post gets that rating and the report is resolved, together with the post's other pending proposals that are only about its rating (category `wrong_rating` alone).

- **Auth:** Moderator (`mod_reports`) who may also rate the post (`rate_any` or `mod_edit_items`).
- **Params:** path `id` (int).
- **Response:** `{"success":true,"rating":"nsfw","resolved":[5,7],"msg":"Post rated NSFW and report resolved."}`. 400 when the report proposes no rating, 409 when it was already handled, 404 for an unknown report or a deleted post.
- **Notes:** the rating change is logged like a normal one (`update_rating`, plus the live tag update); the report as `resolve_report` with `applied_rating`.

## Invites

Unused invite tokens expire 7 days after they were created, whoever made them: registration refuses them and an hourly job deletes them. An approved invite request whose token expires is set to `revoked` (without a notification).

### `GET /api/v2/admin/tokens`

Lists invite tokens.

- **Auth:** Admin
- **Response:** `{"success":true,"tokens":[{"id":1,"token":"9F2A...","created_at":1700000000,"created_by_name":"admin","used_by_name":null}]}`

### `POST /api/v2/admin/tokens/create`

Creates a 128-bit invite token (32 uppercase hex chars).

- **Auth:** Admin
- **Response:** `{"success":true,"token":"9F2A..."}`

### `POST /api/v2/admin/tokens/delete`

Deletes a token.

- **Auth:** Admin
- **Params:** `id` (int, required)
- **Response:** `{"success":true}`. A missing `id` returns `{"success":false}`.
- **Notes:** if the token came from an approved invite request, that request is set to `revoked` and the requester gets an `invite_denied` notification.

### `GET /api/v2/admin/invite-requests`

Lists invite requests from anonymous users. Pending requests come first, at most 200 rows.

- **Auth:** Admin
- **Response:** `{"success":true,"requests":[{"id":3,"fingerprint":"...","reason":"...","status":"pending","requester_login":"anon_x","reviewed_by_name":null}]}`

### `POST /api/v2/admin/invite-requests/approve`

Approves a pending request. This generates a token and notifies the requester.

- **Auth:** Admin
- **Params:** `id` (int, required)
- **Response:** `{"success":true,"token":"9F2A..."}`. A missing `id` returns 400, and a request that does not exist or is not pending returns 404.
- **Notes:** the token is delivered in an `invite_approved` notification to the anonymous account behind the request's fingerprint.

### `POST /api/v2/admin/invite-requests/deny`

- **Auth:** Admin
- **Params:** `id` (int, required)
- **Response:** `{"success":true}`. Returns 400 or 404 as for approve.
- **Notes:** sends an `invite_denied` notification.

### Account applications

With registration closed and applications on (`registration_applications`), `POST /register` without a `token` takes `application` (the message, 20 to 1000 characters) and optionally `email`, and stores an application instead of an account. Admins get an `account_application` notification and review them on `/admin/applications`. An approved applicant who left an email gets a mail (when SMTP is set up); a declined one gets none. The applicant logs in with the chosen name and password to see the state ("still under review" / "declined"). Per IP: one pending application, and 7 days pause after a declined one. Decided applications are deleted after 30 days, unanswered ones after 90.

### `POST /api/v2/admin/applications/approve`

Creates the account with the name, password and email of a pending application.

- **Auth:** Admin
- **Params:** `id` (int, required)
- **Response:** `{"success":true,"msg":"Approved: the account Name exists now."}`, otherwise `{"success":false,"msg":"..."}` (missing id, already answered, or the name or email is used by an account by now).
- **Notes:** mails the applicant when an address was given and SMTP is set up.

### `POST /api/v2/admin/applications/deny`

- **Auth:** Admin
- **Params:** `id` (int, required)
- **Response:** `{"success":true,"msg":"Application declined."}`, otherwise `{"success":false,"msg":"..."}`.
- **Notes:** mails the applicant as for approve.

## Approval queue and trash

Uploads wait in the queue as `active=false, is_deleted=false` while manual approval is on. Denied or deleted items are soft-deleted (`is_deleted=true`) and sit in the trash until they are purged.

### `POST /mod/approve`

Approves a queued item.

- **Auth:** Moderator
- **Params:** `id` (int, required, body)
- **Response:** with `X-Requested-With: XMLHttpRequest` or `Accept: application/json`, the response is `{"success":true,"item_id":123,"msg":"Item approved"}`. Otherwise it is a 302 to `/:id`. A missing `id` returns 400 JSON, and an item that is not in the queue returns 404 JSON.
- **Notes:**
  - Moves files out of the pending folders and sends an `approve` notification to the uploader.
  - For public items (`visibility = 0`), it is also announced in the chats that are set up for it ([[Chat clients|Chat-Clients#notifications-to-chat]]), and sends a `new_item` NOTIFY for live grids.
  - Audited as `approve_item`.

### `POST /mod/deny`

Denies a queued item by moving it to trash. If the item is already in trash, the call purges it instead.

- **Auth:** Moderator. Purging requires Admin and returns 403 JSON for moderators.
- **Params:** `id` (int, required), `reason` (string, default `Denied by moderator`. Sent to the uploader.)
- **Response:** with XHR or JSON Accept, `{"success":true,"action":"deny","msg":"Item denied"}` or `{"success":true,"action":"purge","msg":"Item purged"}`. Without them, the body is an empty 200. An unknown id also returns an empty 200 body, even for XHR requests.
- **Notes:** a deny sends a `deny` notification with the reason. Audited as `deny_item` or `purge_item`.

### `POST /mod/deny-multi`

Bulk version of `/mod/deny`: denies queued items and purges trashed ones.

- **Auth:** Moderator. Trashed items are skipped silently for non-admins.
- **Params:** `ids` (array of ints, required. Must be sent as a JSON body.)
- **Response:** always an empty 200 body. The handler passes its result object to `res.reply()` incorrectly, so neither `count` nor error messages are returned.
- **Notes:** audited per item as `deny_item_multi` or `purge_item_multi`. Purging also deletes the item's comments.

### `POST /mod/album-item/deny`

Removes one picture from a pending album. The rest of the album stays in the queue.

- **Auth:** Moderator
- **Params:** `item_id` (int, required), `album_item_id` (int, required), `reason` (string, required)
- **Response:** `{"success":true,"remaining":3,"cover_changed":false,"degraded":false}`
- **Notes:**
  - If the cover is removed, the next picture becomes the cover and thumbnails are regenerated.
  - With one picture left, the album becomes a normal single post (`degraded:true`).
  - Fails with 400 if only one picture remains, and 404 if the item is not a pending album.
  - Audited as `deny_album_item`.

### `POST /mod/trash/restore`

Restores a soft-deleted item to public. It sends no approval notification or webhook.

- **Auth:** Moderator
- **Params:** `id` (int, required)
- **Response:** `{"success":true,"item_id":123,"msg":"Item restored"}`. An item that is not in trash returns 404, and an item that was already restored returns 409.
- **Notes:** sends a `new_item` NOTIFY for public items. Audited as `restore_item`.

### `POST /mod/trash/purge`

Permanently purges one trashed item.

- **Auth:** Admin
- **Params:** `id` (int, required), `reason` (string, required)
- **Response:** `{"success":true,"item_id":123,"msg":"Item purged"}`. An item that is not in trash returns 404.
- **Notes:** audited as `purge_item`.

### `POST /mod/purge-trash-all`

Also registered as `POST /mod/trash/purge-all`. Purges every item in trash.

- **Auth:** Admin
- **Response:** `{"success":true,"count":42}`. A failure returns 500 `{"success":false,"msg":"Purge failed"}`.
- **Notes:** audited as `purge_trash`.

### `POST /admin/deny-multi`, `POST /admin/purge-trash-all`

Legacy aliases. Both answer `307` with `Location: /mod/deny-multi` or `/mod/purge-trash-all`. A 307 keeps the method and body.

- **Auth:** Admin

### `GET /mod/pending/:type/:file`

Streams a file from the pending (approval queue) folders. Supports `Range` requests.

- **Auth:** Moderator
- **Params:** path `type`, a single character `b` | `t` | `c` | `a`. In practice that is `b` (media) or `t` (thumbnail `<id>.webp`). Because the pattern is a character class, the two-letter `ca` cover-art folder cannot be reached. Path `file` is reduced to its basename.
- **Response:** the file bytes (200 or 206), `404 File not found`, or `403 Forbidden`.

### `GET /mod/deleted/:type/:file`

Same as above, but serves files from the trash folders.

- **Auth:** Moderator
- **Params:** path `type` (`b` | `t`), path `file` (URL-decoded, basename only)
- **Response:** the file bytes (200 or 206), or 404.

## Item moderation

### `POST /api/v2/admin/deletepost`

Soft-deletes a live item, moving it to trash.

- **Auth:** Moderator
- **Params:** `postid` (int, required), `reason` (string, default `No reason provided`)
- **Response:** `{"success":true}`. Errors return `{"success":false,"msg":"f0ck 123: f0ck not found"}` (HTTP 200).
- **Notes:** moves the files into the deleted folder and sends a `delete_item` NOTIFY so open pages remove the item. The uploader gets an `item_deleted` notification with the reason, unless they deleted it themselves. Audited as `delete_item`.

### `POST /api/v2/admin/delete-album-item`

Removes one picture from a live album post.

- **Auth:** Moderator, or the uploader of the post (checked inline after `lib.loggedin`. Others get 403.)
- **Params:**

  | Name | Type | Req. | Notes |
  |---|---|---|---|
  | `postid` | int | yes | the album item |
  | `sub_id` | int or string | one of these three | album_item id or slug. `subf0ck_id` is also accepted. |
  | `sub_slug` | string | one of these three | album_item slug |
  | `order_index` | int | one of these three | position in the album |
  | `reason` | string | no | default `No reason provided` |

- **Response:** `{"success":true,"post_deleted":false,"deleted_sub_id":55,"deleted_order_index":0,"remaining_count":2,"promoted_cover":true}`. If the last picture is removed, the whole post is deleted and the response is `{"success":true,"post_deleted":true,"msg":"..."}`.
- **Notes:** the media files are deleted, not moved to trash. Audited as `delete_album_item`, or `delete_item` when the whole post goes.

### `POST /mod/pin`

Pins an active item.

- **Auth:** Moderator
- **Params:** query `id` (int, required). The id goes in the query string, not the body.
- **Response:** `{"success":true,"pinned":true}`, or `{"success":false,"msg":"Item not found or not active"}`.
- **Notes:** pinned items are skipped by [Cleanup](#cleanup). Audited as `pin_item`.

### `POST /mod/unpin`

- **Auth:** Moderator
- **Params:** query `id` (int, required)
- **Response:** `{"success":true,"pinned":false}`
- **Notes:** audited as `unpin_item`.

## Audit log

Every moderation and admin action writes one row to `audit_log` (who, action, target type and id, details as JSON). New entries are pushed live as the event `{"type":"audit_entry","data":{"id":901,"action":"deny_item"}}` to every connected client whose session has the `mod_audit` permission.

### `GET /mod/audit`

The audit log page (HTML only), 50 entries per page, newest first. It shows a summary of the matching entries (total, by category, most active people), and for admins the export and the retention and pruning forms below.

- **Auth:** the `mod_audit` permission (Moderator)
- **Params:** query, all optional:
  - `category`: `items`, `tags`, `comments`, `lists`, `users`, `bans`, `reports`, `permissions`, `site`, `audit`, `other` (actions not in the catalog). Ignored when `action` belongs to another category.
  - `action`: exact action name, e.g. `ban_user`
  - `actor`: id of the user who acted
  - `target_type`, `target_id`: exact values. Both together give one target's history.
  - `q`: text in the target id or anywhere in the details (case-insensitive)
  - `from`, `to`: dates `YYYY-MM-DD`, inclusive
  - `page` (int)
- **Notes:** `/admin/audit` redirects here. The old JSON reply to `X-Requested-With: XMLHttpRequest` is gone; the page's script loads further pages as HTML.

### `GET /mod/audit/export`

Download of the entries matching the same filters as `GET /mod/audit`, newest first, at most 100,000.

- **Auth:** Admin
- **Params:** query `format` (`csv`, default, or `json`) plus the filters of `GET /mod/audit`
- **Response:** an attachment `audit-log-YYYYMMDD-HHMM.csv` / `.json`. CSV columns: `id,created_at,user_id,user,action,category,target_type,target_id,details` (`details` as JSON; cells starting with `=`, `+`, `-` or `@` get a leading `'`). JSON: an array of objects with the same keys, `details` as an object, `created_at` in RFC 3339.

### `POST /mod/audit/retention`

Sets how long entries are kept. Older entries are deleted right away, then every hour by the retention job.

- **Auth:** Admin
- **Params:** form or JSON body `days` (0 to 36500, 0 = keep forever)
- **Response:** `{"success":true,"msg":"Audit entries older than 90 days are deleted (12 deleted now)","days":90,"deleted":12}`. Invalid input returns 400 `{"success":false,"msg":"..."}`.
- **Notes:** stored as the site setting `audit_retention_days`. A change is audited as `audit_set_retention`. Plain form posts with `back` redirect (no JavaScript).

### `POST /mod/audit/prune`

Deletes entries older than a number of days, once.

- **Auth:** Admin
- **Params:** form or JSON body `days` (at least 1), `confirm` (must be truthy)
- **Response:** `{"success":true,"msg":"Deleted 340 entries older than 365 days","deleted":340}`. Missing `confirm` or a bad `days` returns 400.
- **Notes:** audited as `audit_prune` (with `days` and `count`).

## Halls

Halls are curated collections managed by staff. The `/api/v2/admin/lists*` endpoints below are bypass handlers. They exist only when `cfg.websrv.halls_enabled !== false`; otherwise those paths fall through to a 404. They do their own session lookup (Moderator or Admin, otherwise 403 `{"success":false,"msg":"Unauthorized"}`) and require the CSRF token in `X-CSRF-Token` or the `?csrf_token=` query. A body `csrf_token` is not accepted.

### `POST /api/v2/admin/lists`

Creates a hall. *Bypass.*

- **Auth:** Moderator
- **Params:** JSON body: `name` (string, required), `slug` (string. Slugified to `[a-z0-9-]`. In practice required, because the slug is not derived from `name`.), `rating` (`sfw` | `nsfw` | `nsfl`, default `sfw`)
- **Response:** `{"success":true,"msg":"Hall created","slug":"best-of"}`. Invalid JSON returns 400, and an existing slug returns 409.
- **Notes:** audited as `create_hall`.

### `PATCH /api/v2/admin/lists/:slug`

Updates a hall's name, description, rating or slug. *Bypass.*

- **Auth:** Moderator
- **Params:** path `slug`. JSON body with optional fields: `name` (string, ignored if blank), `description` (string), `rating` (`sfw` | `nsfw` | `nsfl`), `slug` (new slug, slugified)
- **Response:** `{"success":true,"msg":"Hall updated"}`. On a slug change, the response also contains `"newSlug":"..."`. A slug collision returns 409.
- **Notes:** renames the custom image file and clears the hall thumbnail cache. Audited as `update_hall` or `rename_hall`.

### `DELETE /api/v2/admin/lists/:slug`

Deletes a hall, its item assignments and its custom image. *Bypass.*

- **Auth:** Moderator
- **Response:** `{"success":true,"msg":"Hall deleted"}`. Succeeds even if the slug does not exist.
- **Notes:** not audited.

### `POST /api/v2/admin/lists/:slug/image`

Uploads a custom hall image. *Bypass.*

- **Auth:** Moderator
- **Params:** `multipart/form-data` with field `file` (gif, jpeg, png or webp, at most 10 MB)
- **Response:** `{"success":true,"msg":"Image uploaded","file":"best-of.webp"}`. An unknown hall returns 404, and a bad type or size returns 400.
- **Notes:** the image is converted to a 600x300 WebP (animated GIFs stay animated) and saved as `hall_custom/<slug>.webp`.

### `DELETE /api/v2/admin/lists/:slug/image`

Removes the custom hall image. *Bypass.*

- **Auth:** Moderator
- **Response:** `{"success":true,"msg":"Custom image removed"}`

### `POST /mod/lists/add`

Adds an item to a hall. Creates the hall if it does not exist yet.

- **Auth:** Moderator
- **Params:** `id` (int, required. Item id.), `hall` (string, required. An existing slug, or a name that is slugified and created if new.), `description` (string, optional. Overwrites the hall description.)
- **Response:** `{"success":true}`, or `{"success":false,"msg":"Item is already in this hall"}`. Always HTTP 200.
- **Notes:** audited as `add_to_hall`. This router endpoint is not gated by `halls_enabled`.

### `POST /mod/lists/remove`

- **Auth:** Moderator
- **Params:** `id` (int, required), `hall` (slug, required)
- **Response:** `{"success":true}`, or `{"success":false,"msg":"Hall not found"}`.
- **Notes:** audited as `remove_from_hall`.

### `POST /mod/lists/update`

Sets a hall's description.

- **Auth:** Moderator
- **Params:** `hall` (slug, required), `description` (string)
- **Response:** `{"success":true}`, or `{"success":false,"msg":"Hall not found"}`.
- **Notes:** audited as `update_hall_metadata`.

## Chat bots

What the page `/admin/chatbots` uses. All are **Admin** only. The changing ones take form fields and answer `{"success":true,"msg":"..."}` or, with status 200, `{"success":false,"msg":"...","field":"token"}` with the field that doesn't fit. Changes apply to the running bots at once and are in the audit log by field name, never with a token or password.

| Endpoint | Params | What it does |
|---|---|---|
| `GET /api/v2/admin/chatbots/status` | | `{"success":true,"bots":{"<id>":{"state":"online","text":"Connected as ..."}},"console":[...]}`. `state` is `off`, `connecting`, `online`, `warning` or `error`; `console` lists where each connected bot can write. |
| `POST /api/v2/admin/chatbots/add` | `type`: `irc`, `tg`, `matrix`, `discord` | Adds a bot, switched off. |
| `POST /api/v2/admin/chatbots/save` | `id`, `enabled` (`on`/`off`) and the bot's fields ([names](Configuration#clients)) | Saves a bot. A text field that isn't sent stays as it is, and so does `require_link`; any other switch that isn't sent is off. An empty token or password keeps the saved one, `<field>_clear=on` removes it. |
| `POST /api/v2/admin/chatbots/remove` | `id` | Removes a bot with its login. |
| `POST /api/v2/admin/chatbots/say` | `to` (`<bot id> <target>`), `other` (another target, optional), `text` (at most 2000 characters) | Writes as the bot. |
| `POST /api/v2/admin/chatbots/admins/set` | `prefix`, `level` (1-100) | Adds a bot admin or changes their level. |
| `POST /api/v2/admin/chatbots/admins/remove` | `prefix` | Removes a bot admin. |

---

## Emojis and sticker packs

Custom emojis are used as `:name:` in comments and chat. Changes send an `emojis_updated` NOTIFY so clients reload the emoji list. All endpoints in this section check `session.admin` inline: they return 403 `{"success":false,"message":"Forbidden"}`, or `"Unauthorized"` for the bypass handlers. They also require the CSRF token in the **`X-CSRF-Token` header**; a body token is not enough. The public emoji list (`GET /api/v2/emojis`) is documented elsewhere.

### `POST /api/v2/admin/emojis`

Adds an emoji. *Bypass.*

- **Auth:** Admin
- **Params:** `multipart/form-data`: `name` (required. Lowercased, `[a-z0-9_-]`.), `file` (image) **or** `url` (string). One of `file` or `url` is required.
- **Response:** `{"success":true,"emoji":{"id":9,"name":"kek","url":"/s/emojis/<hex>.webp"}}`. A duplicate name returns 400.
- **Notes:** uploaded files are converted to WebP with ImageMagick (animation is kept). A `url` is stored as given and not downloaded.

### `POST /api/v2/admin/emojis/:id/edit`

Renames an emoji and/or replaces its image. *Bypass.*

- **Auth:** Admin
- **Params:** path `id`. Multipart: `name` (required), optional `file` or `url`. If neither is given, the current image is kept.
- **Response:** `{"success":true,"emoji":{"id":9,"name":"kek2","url":"..."}}`. An unknown id returns 404, and a name collision returns 400.
- **Notes:** comments that use the old `:name:` are **not** rewritten. A replaced local file is deleted.

### `POST /api/v2/admin/emojis/:id/delete`

- **Auth:** Admin
- **Response:** `{"success":true}`
- **Notes:** deletes the database row only. The image file stays on disk.

### `POST /api/v2/admin/emojis/reconvert`

Converts every locally hosted emoji that is not WebP yet to WebP and updates its URL.

- **Auth:** Admin
- **Response:** `{"success":true,"converted":12,"skipped":80,"errors":1,"errorList":["name: reason"]}`
- **Notes:** runs synchronously and can take a while.

### `GET /api/v2/admin/sticker-packs`

Lists imported sticker packs.

- **Auth:** Admin (inline check, 403)
- **Response:** `{"success":true,"packs":[{"id":2,"name":"Cats","tg_name":"cats_by_x","tg_title":"Cats","thumb_url":"/s/emojis/..","sticker_count":30,"actual_count":30,"created_at":"..."}]}`

### `POST /api/v2/admin/sticker-packs/import`

Imports a Telegram sticker pack as custom emojis. *Bypass.*

- **Auth:** Admin
- **Params:** JSON body: `pack_name` (string, required. A pack short name or a `https://t.me/addstickers/<name>` URL.), `display_name` (string, optional. Used for the pack name and the emoji name prefix.)
- **Response:** `{"success":true,"pack":{"id":3,"name":"Cats","tg_name":"cats_by_x","tg_title":"Cats","sticker_count":28},"imported":28,"failed":0,"errors":[]}`. A pack that was already imported returns 409.
- **Notes:**
  - Requires a Telegram bot with a token on `/admin/chatbots`; it may be switched off. Without it, the call returns 500.
  - Emoji names are `<slug>_<NNN>`.
  - Animated TGS stickers are skipped. Video stickers are stored as `.webm`, and static stickers are converted to WebP.
  - Runs synchronously.

### `POST /api/v2/admin/sticker-packs/:id/rename`

Renames a pack. Can optionally rename its emojis and update comments that reference them.

- **Auth:** Admin
- **Params:** path `id`. JSON body: `name` (string, required), `backfill` (boolean. Must be JSON `true` to enable.)
- **Response:** `{"success":true}`. With backfill: `{"success":true,"emojiRenamed":28,"commentRowsUpdated":5}`.
- **Notes:** backfill renames emojis named `<anything>_<digits>` to `<newslug>_<NNN>` and replaces `:old:` with `:new:` in all comments, in one transaction. Emojis whose new name would collide are skipped.

### `POST /api/v2/admin/sticker-packs/:id/thumb`

Sets the pack's tab thumbnail.

- **Auth:** Admin
- **Params:** path `id`. JSON body: `thumb_url` (string, required. Must start with `/s/emojis/`.)
- **Response:** `{"success":true,"thumb_url":"/s/emojis/<hex>_thumb.webp"}`
- **Notes:** for a `.webm` sticker, the first frame is extracted (ffmpeg plus ImageMagick) and saved as a static WebP.

### `DELETE /api/v2/admin/sticker-packs/:id`

Deletes a pack, all of its emojis and their local files.

- **Auth:** Admin
- **Response:** `{"success":true}`

## Meme templates

Templates for the meme generator. All endpoints in this section check `session.admin` inline (403) and require the CSRF token in the `X-CSRF-Token` header. The public template list (`GET /api/v2/memes`) is documented elsewhere.

### `POST /api/v2/admin/memes`

Creates a template. *Bypass.*

- **Auth:** Admin
- **Params:** `multipart/form-data`:

  | Name | Type | Req. | Notes |
  |---|---|---|---|
  | `template_id` | string | yes | lowercased, `[a-z0-9-]` |
  | `name` | string | yes | display name |
  | `category` | string | no | default `General` |
  | `file` | file | one of these two | saved to `cfg.paths.memes` and served as `/memes/<file>` |
  | `url` | string | one of these two | used as given |

- **Response:** `{"success":true,"meme":{"id":4,"template_id":"drake","name":"Drake","url":"/memes/drake_x1y2.jpg","category":"General"}}`
- **Notes:** the file is written as-is, with no conversion or type check beyond the extension. A duplicate `template_id` is rejected by the database's unique constraint and comes back as 500 `{"success":false,"message":"duplicate key ..."}`.

### `POST /api/v2/admin/memes/:id/edit`

Updates a template. *Bypass.*

- **Auth:** Admin
- **Params:** path `id`. Same multipart fields as create. If neither `file` nor `url` is sent, the existing image is kept.
- **Response:** `{"success":true}`. An unknown id returns 404, and a `template_id` used by another template returns 400.

### `POST /api/v2/admin/memes/:id/delete`

- **Auth:** Admin
- **Response:** `{"success":true}`
- **Notes:** deletes the database row only. The image file stays on disk.

## Koepfe

"Koepfe" are the decorative head images stored in `cfg.paths.koepfe` and served from `/s/koepfe/`.

### `GET /api/v2/admin/koepfe`

- **Auth:** Admin
- **Response:** `{"koepfe":[{"filename":"a1b2c3d4e5f6a7b8.png","url":"/s/koepfe/a1b2c3d4e5f6a7b8.png"}]}`. There is no `success` field on success.

### `POST /api/v2/admin/koepfe/upload`

Uploads a Koepfe image. *Bypass.*

- **Auth:** Admin (session lookup in the handler. Otherwise 403 `{"success":false,"msg":"Forbidden"}`.)
- **Params:** `multipart/form-data`: `file` (png, jpg, jpeg, gif, webp or avif, judged by extension), `csrf_token` (form field, required)
- **Response:** `{"success":true,"file":"/s/koepfe/<hex>.png"}`. A bad token returns 403 `{"success":false,"msg":"Invalid CSRF"}`.
- **Notes:** send the CSRF token **both** as the `csrf_token` form field (which the handler checks) and as the `X-CSRF-Token` header (which the global CSRF middleware checks, because this path is not exempt). The file is stored unchanged under a random name.

### `POST /api/v2/admin/koepfe/delete`

- **Auth:** Admin
- **Params:** `filename` (string, required. No `/` or `..`.)
- **Response:** `{"success":true}`. Errors return 500 `{"success":false,"msg":"..."}`.

## Fonts

Website fonts offered in Settings → Website Font and for the navbar brand text. Built-in ones live in `public/s/fonts-builtin`, uploaded ones in `cfg.paths.fonts` (`public/s/fonts`, or `<STORAGE_DIR>/fonts`); both are served from `/s/fonts/`, and an uploaded file with the same name as a built-in one replaces it. Files named `<Family>-<Weight>.<ext>` (`Inter-Bold.woff2`) form one family. The manager page is `GET /admin/fonts`.

### `POST /admin/fonts/upload`

Uploads one or more font files. *Bypass.*

- **Auth:** Admin (session check in the handler, 401 JSON)
- **Params:** `multipart/form-data`: `file` (one or more; ttf, otf, woff or woff2, at most 50 MB together), `family` (optional), `weight` (optional, `100`–`900`, only used for a single file). CSRF token in the `X-CSRF-Token` header or the `csrf_token` field; `back` works as for `/admin/brand_image/upload`.
- **Response:** `{"success":true,"files":["Inter-Bold.woff2"],"msg":"Font uploaded: Inter-Bold.woff2"}`. Errors: 400 (not a font, no usable family name), 409 (the file exists, or the family already has that weight in another file).
- **Notes:**
  - The type is judged by the file's first bytes, not its name; font collections (`.ttc`) are refused.
  - Stored as `<Family>-<WeightName>.<ext>`: family and weight from the form, else from the uploaded file name. Family names keep only `A-Z a-z 0-9 _ -`.
  - All files are checked before any is written. Audited as `upload_font`.

### `POST /admin/fonts/delete`

- **Auth:** Admin. Normal CSRF check; `back` works as above.
- **Params:** `file` (an uploaded font's file name; built-in fonts can't be deleted)
- **Response:** `{"success":true,"msg":"Font deleted: Inter-Bold.woff2"}`
- **Notes:** users and the brand text still set to the font fall back to the default font. Audited as `delete_font`.

## Word filter

Text replacements applied to user content.

### `GET /api/v2/admin/wordfilter`

- **Auth:** Admin
- **Response:** `{"success":true,"filters":[{"id":1,"word":"foo","replacement":"bar","created_at":"..."}]}`

### `POST /api/v2/admin/wordfilter`

Adds a rule, or updates the replacement for an existing word.

- **Auth:** Admin
- **Params:** `word` (string, required), `replacement` (string, required. Must differ from `word`, case-insensitively.)
- **Response:** `{"success":true}`. A validation error returns 400.
- **Notes:** audited as `add_wordfilter`.

### `POST /api/v2/admin/wordfilter/delete`

- **Auth:** Admin
- **Params:** `id` (int, required)
- **Response:** `{"success":true}`
- **Notes:** audited as `delete_wordfilter`.

## NSFP tags

NSFP ("not safe for public") tags: items carrying any of these tag ids are hidden from the public. The list is stored in `site_settings.nsfp`.

### `GET /api/v2/admin/nsfp`

- **Auth:** Admin
- **Response:** `{"success":true,"nsfp":[{"id":17,"tag":"gore","normalized":"gore"}],"raw_ids":[17],"blocked_count":230}`
- **Notes:** `blocked_count` is the number of active items carrying at least one NSFP tag.

### `GET /api/v2/admin/nsfp/search`

Tag autocomplete.

- **Auth:** Admin
- **Params:** query `q` (string)
- **Response:** `{"success":true,"tags":[{"id":17,"tag":"gore","normalized":"gore"}]}`, at most 20 entries.

### `POST /api/v2/admin/nsfp/add`

- **Auth:** Admin
- **Params:** `tag_id` (int, required)
- **Response:** `{"success":true,"nsfp_ids":[17,23],"added":{"id":23,"tag":"..."}}`. An unknown tag returns 404, and a tag already in the list returns 409.
- **Notes:** audited as `nsfp_add`.

### `POST /api/v2/admin/nsfp/remove`

- **Auth:** Admin
- **Params:** `tag_id` (int, required)
- **Response:** `{"success":true,"nsfp_ids":[17]}`. A tag that is not in the list returns 404.
- **Notes:** audited as `nsfp_remove`.

## Site settings and texts

### `POST /admin/settings`

Saves the toggles on the admin dashboard.

- **Auth:** Admin
- **Params (form):**

  | Name | Notes |
  |---|---|
  | `manual_approval` | `on` enables it. Any other value, or no value, disables it. |
  | `registration_open` | `on` enables it. Only saved when `cfg.websrv.open_registration_web_toggle !== false`. |
  | `min_tags` | int, at least 0. Default 3 if not a number. |
  | `trusted_uploads` | int, at least 0. Send it every time: a missing value is stored as `NaN`. |

- **Response:** with XHR, `{"success":true,"manual_approval":true,"registration_open":false,"min_tags":3,"trusted_uploads":3}` (labelled `text/html`). Otherwise a 302 to `/admin`.
- **Notes:** every call rewrites all four values. Omitting a checkbox field turns that setting off.

### `POST /admin/motd`

Sets the message of the day exactly as given.

- **Auth:** Admin
- **Params:** `motd` (string. Empty clears it.)
- **Response:** with XHR, `{"success":true,"motd":"..."}`. Otherwise a 302 to `/admin/motd`.
- **Notes:** sends a `motd` NOTIFY so open pages update. Audited as `update_motd`.

### `POST /mod/motd`

Moderator version of the above. It appends ` t. <display name>` to a non-empty message.

- **Auth:** Moderator
- **Params:** `motd` (string)
- **Response:** with XHR, `{"success":true,"motd":"hello t. alice"}`. Otherwise a 302 to `/mod/motd`.
- **Notes:** audited as `update_motd`.

### `POST /admin/about`, `POST /admin/rules`, `POST /admin/terms`

Saves the text of the About, Rules or Terms page.

- **Auth:** Admin
- **Params:** `about_text`, `rules_text` or `terms_text` respectively (string)
- **Response:** with XHR, `{"success":true}`. Otherwise a 302 back to the editor page. Errors return 500.
- **Notes:** audited as `update_about_text`, `update_rules_text` or `update_terms_text`.

## Cleanup

Bulk purge of old uploads within a date range. The feature must be enabled through the site setting `enable_cleanup`; the dashboard only offers it when `cfg.websrv.enable_cleanup !== false`.

### `POST /admin/cleanup`

Saves the cleanup range.

- **Auth:** Admin
- **Params:** `cleanup_start_date`, `cleanup_end_date` (date strings such as `2024-01-31`), `cleanup_include_engaged` (`true`, `on` or `1`)
- **Response:** with XHR, `{"success":true,"enable_cleanup":true,"cleanup_start_date":"...","cleanup_end_date":"...","cleanup_include_engaged":false}`. Otherwise a 302 to `/admin/cleanup`.

### `POST /admin/cleanup/run`

Runs the cleanup now, using the saved range.

- **Auth:** Admin
- **Params:** `include_engaged` (optional. Overrides the saved setting.)
- **Response:** with XHR, `{"success":true,"count":120,"msg":"Successfully cleaned up 120 posts. (Total items: ..., In range: ...)"}`. Otherwise the cleanup page is rendered. Errors (cleanup disabled, missing dates) return 500.
- **Notes:**
  - Pinned items are never touched.
  - Without `include_engaged`, only these items are purged: unengaged live items (no comments and no favorites), trashed items and pending items.
  - Media files, thumbnails and tag assignments are deleted, and the item is marked `is_purged`.
  - Audited as `run_cleanup_manual`.

## Branding and tag images

### `POST /admin/brand_image/upload`

Replaces the navbar brand image. *Bypass.*

- **Auth:** Admin (session lookup in the handler, 401 JSON)
- **Params:** `multipart/form-data` with `file` (gif, jpeg, png, webp or svg, at most 5 MB). CSRF token in the `X-CSRF-Token` header; a form post without JavaScript sends it as the `csrf_token` field instead, plus `back` (the page to redirect to, with the reply's message as a flash).
- **Response:** `{"success":true,"url":"/s/img/navbar/brand.1730370000000.webp","msg":"Brand image updated"}`
- **Notes:**
  - Raster images are checked with `file(1)` and converted to WebP. SVG is stored unchanged (refused if it holds scripts or external references).
  - The previous brand file is deleted.
  - Sends a `brand_image` NOTIFY (`{"url": …}`). Audited as `update_brand_image`.

### `POST /admin/brand_image/delete`

Removes the brand image. The navbar then shows the brand text, or the site name. *Bypass.*

- **Auth:** Admin. CSRF token in the `X-CSRF-Token` header, the query or the urlencoded body (`back` works as above).
- **Response:** `{"success":true,"msg":"Brand image removed"}`
- **Notes:** sends a `brand_image` NOTIFY (`{"url": null}`). Audited as `delete_brand_image`.

### `POST /admin/brand_text`

Sets the navbar text shown next to the brand image (or on its own when there is no image).

- **Auth:** Admin. Normal CSRF check (header or `csrf_token` field); `back` works as above.
- **Params:** `text` (whitespace collapsed, at most 64 characters). Empty: only the image, or the site name without one. `case` (`upper`, `lower`, empty: the frontend's own), `font` (a font file, empty: the frontend's own) and `size` (a percent: `50`, `60`, `70`, `80`, `90`, `110`, `120`, `130`, `140`, `150`, `175` or `200`; anything else: the frontend's own size) are kept when not sent.
- **Response:** `{"success":true,"text":"f0ck","case":"","font":"","font_css":"","size":120,"msg":"Brand text saved"}`
- **Notes:** stored as the `brand_text` site setting (it replaces `websrv.custom_navbar_brand_text`), with `brand_case`, `brand_font` and `brand_size`. Sends a `brand_image` NOTIFY (`{"text", "case", "font", "font_css", "size"}`), so open pages update. Audited as `update_brand_text`.

### `POST /admin/brand_glitch`

Turns the w0bm frontend's glitch effect (`data-glitch`) on the navbar brand text and image on or off.

- **Auth:** Admin. Normal CSRF check; `back` works as above.
- **Params:** `glitch_text`, `glitch_image`: `1` or `0` (a hidden `0` before the checkbox: the last value wins). A missing field keeps its value.
- **Response:** `{"success":true,"glitch_text":true,"glitch_image":false,"msg":"Glitch effect saved"}`
- **Notes:** site settings `brand_glitch_text` / `brand_glitch_image`, both on by default. Applies on the next page load. Audited as `update_brand_glitch`.

### `POST /admin/favicon/upload`

Replaces the site favicon (also the icon of the PWA manifest). *Bypass.*

- **Auth and params:** like `/admin/brand_image/upload`; `file` is ico, png, gif, jpeg, webp or svg, at most 5 MB.
- **Response:** `{"success":true,"url":"/s/img/navbar/favicon.1730370000000.png","msg":"Favicon updated"}`
- **Notes:**
  - The type is checked with `file(1)`. `.ico` files are stored as they are; png/jpeg/webp become PNG and GIF stays GIF (animation kept), scaled down to 256 px at most. SVG as for the brand image.
  - The previous uploaded favicon is deleted. Stored as the `favicon_url` site setting (it replaces `websrv.custom_favicon`). Audited as `update_favicon`.

### `POST /admin/favicon/delete`

Removes the uploaded favicon: `websrv.custom_favicon` (or the built-in `/s/img/favicon.gif`) applies again.

- **Auth:** Admin. Normal CSRF check; `back` works as above.
- **Response:** `{"success":true,"url":"/s/img/favicon.gif","msg":"Custom favicon removed"}` (`url`: the favicon now in use)
- **Notes:** audited as `delete_favicon`.

### `GET /admin/tag_image/regenerate_all`

Clears and regenerates the cached preview images for every tag that is in use, in the background.

- **Auth:** Admin
- **Response:** `{"success":true,"message":"Started regeneration for 812 tags in background."}`
- **Notes:** this is a state-changing GET, so no CSRF token is needed. Generates modes 0, 1 and 3, 10 tags at a time.

### `GET /admin/tag_image/regenerate/:tag`

Regenerates the cached images for one tag. Runs synchronously.

- **Auth:** Admin
- **Params:** path `tag` (URL-encoded tag name)
- **Response:** `{"success":true,"message":"Regenerated images for tag \"foo\"."}`. Errors return 500 with a plain-text body.

## Admin pages

These routes render HTML for the staff UI and are not meant as an API.

- `GET /admin`: admin dashboard with counters and settings toggles. Admin.
- `GET /admin/sessions`: all login sessions and active users. Admin.
- `GET /admin/bans`: fingerprint, hardware and IP bans, plus anonymous identities and their activity. Moderator.
- `GET /admin/user/:userId/ips`: IP history of one user. Admin.
- `GET /admin/users`: user list. Query: `q` (wrap in quotes for an exact match), `page`, `status`/`filter`, `role`, `legacy`. Admin. With XHR it returns only the list as an HTML fragment, plus the headers `X-Total-Count`, `X-Total-Label`, `X-Empty-Msg` and `X-Has-More`.
- `GET /admin/tokens`: invite token manager. Admin.
- `GET /admin/motd`, `GET /mod/motd`: MOTD editor. Admin / Moderator.
- `GET /admin/about`, `GET /admin/rules`, `GET /admin/terms`: page text editors. Admin.
- `GET /admin/cleanup`: cleanup settings. Admin. Redirects to `/admin` when cleanup is disabled.
- `GET /admin/chat`: chat manager. Admin. Redirects to `/admin` unless `cfg.websrv.enable_global_chat` is set.
- `GET /admin/lists`, `GET /mod/lists`: hall manager. Moderator.
- `GET /admin/emojis`: emoji and sticker pack manager. Admin.
- `GET /admin/memes`: meme template manager. Admin.
- `GET /admin/koepfe`: Koepfe manager. Admin.
- `GET /admin/fonts`: font manager. Admin. `GET /admin/fonts/preview.css` holds an `@font-face` and a sample class per family for it.
- `GET /admin/wordfilter`: word filter manager. Admin.
- `GET /admin/nsfp`: NSFP tag manager. Admin.
- `GET /admin/approve`, `GET /admin/deny`: legacy redirects to `/mod/approve`, keeping `?id=` if given. Moderator. The `deny` redirect with an id points to `/mod/deny?id=`, which only exists as POST.
- `GET /mod`: moderator dashboard. Moderator.
- `GET /mod/approve`: approval queue, 20 per page (`?page=`). Moderator.
- `GET /mod/trash`: soft-deleted items, 20 per page (`?page=`). Moderator.
- `GET /mod/reports`: report review page. It uses `GET /api/v2/mod/reports`. Moderator.
- `GET /mod/audit`: audit log page. Moderator. Returns JSON with XHR; see [Audit log](#audit-log).
