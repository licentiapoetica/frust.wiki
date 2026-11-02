# API: Comments, chat and messaging

This page covers the interactive parts of f0ckm: comment threads and their attachments, polls and thread subscriptions, the site-wide chat (including the upload-key API for external chat clients), end-to-end encrypted direct messages, notifications, anonymous passkey identities, Square Clicker beatmaps, and the Server-Sent Events stream that pushes all of these live. Most endpoints use the browser session cookie. The exceptions are chat uploads, which use an upload-only API key, and the anonymous login endpoints, which create the session.

See [[API]] for authentication, CSRF and error format.

## Contents

- [Conventions on this page](#conventions-on-this-page)
- [Comments](#comments)
- [Comment uploads](#comment-uploads)
- [Global chat](#global-chat)
- [Chat uploads (external clients)](#chat-uploads-external-clients)
- [Direct messages](#direct-messages)
- [DM attachments](#dm-attachments)
- [Notifications](#notifications)
- [Subscriptions](#subscriptions)
- [Polls](#polls)
- [Anonymous identities](#anonymous-identities)
- [Square clicker](#square-clicker)
- [Real-time events](#real-time-events)

## Conventions on this page

**Auth labels**

| Label | Meaning |
|---|---|
| Public | No session needed. |
| Logged in | Any session, including anonymous passkey identities. Without one: 401. |
| Registered | Logged in and not an anonymous identity. |
| Moderator | `admin` or `is_moderator` on the session. |
| Admin | `admin` on the session. |
| Upload key | `X-API-Key` header with a chat upload key; the session cookie is ignored. |

Unless a section says otherwise, the handlers in this page check auth themselves and do not use the `lib.*` middlewares. Two global checks apply before any handler runs. A banned session gets 403 `{"success":false,"banned":true,"msg":"YOU ARE BANNED!",...}` on every `/api/` path. A session with a forced password change gets 403 `{"success":false,"msg":"Password change required","force_password_change":true}`.

**CSRF.** Every POST, PUT, PATCH and DELETE made with a session needs `X-CSRF-Token`. Endpoints are only marked here if they deviate from that rule.

**Request bodies.** The router parses a body as JSON only when `Content-Type` is exactly `application/json`. A charset suffix such as `application/json; charset=utf-8` makes it fall back to URL-encoded parsing. Anything else is parsed as `application/x-www-form-urlencoded`. Endpoints that take arrays or objects (polls, Square Clicker, anonymous login) need the JSON form.

**Response content type.** Many handlers here send a JSON body with `Content-Type: text/html; charset=utf-8`, because the router ignores the headers those handlers try to set. Parse the body as JSON whatever the header says.

**Feature flags.** Config keys are written as `websrv.x` for keys under `websrv:` and `main.x` for keys under `main:` in `config.yaml`. Top-level keys are written without a prefix. When `enable_comments: false`, every path under `/api/comments`, `/api/comment/`, `/api/subscribe/`, `/api/subscriptions`, `/api/polls/`, `/api/v2/comments` and `/api/v2/user/subscribe-all-uploads` returns 404 `{"success":false,"message":"Comments are disabled"}`.

---

## Comments

Comments belong to an item (numeric `item_id`) and can be threaded with `parent_id`. Deleting a comment is a soft delete: the content becomes `[deleted]`, and deleted comments are left out of every listing.

### `GET /api/comments/:itemId`

All non-deleted comments of an item. Pinned comments come first.

- **Auth**: Public. When `main.hide_comments_from_public` is true and there is no session, the response is `{"success":true,"comments":[],"require_login":true,...}` with status 200.
- **Params**:
  - `itemId` (path, integer)
  - `sort` (query, optional): `new` (default) for newest first; any other value gives oldest first.
- **Response**:
  ```json
  {
    "success": true,
    "comments": [
      {
        "id": 812, "parent_id": null, "content": "nice", "created_at": "2026-10-30T12:00:00.000Z",
        "vote_score": 0, "is_deleted": false, "is_pinned": false, "video_time": 12.5,
        "username": "alice", "user_id": 4, "avatar": 1234, "avatar_file": null,
        "username_color": "#ff0", "display_name": null, "banner_file": null,
        "reply_count": "0", "files": [], "poll": null
      }
    ],
    "is_subscribed": true,
    "is_locked": false,
    "user_id": 4,
    "is_admin": false
  }
  ```
- **Notes**:
  - Comments by anonymous identities have `is_anon: true`, `username: "anonymous"`, `display_name: "Anonymous"` and `anon_short_fingerprint` (8 characters).
  - When the session is anonymized (`anonymous_permissions.anonymize_users`, or `main.guest_anonymize` for guests), every author is shown as `anonymous` with no avatar or colour.
  - `poll.user_vote_option_id` is filled in for logged-in callers when `websrv.enable_comment_polls` is on.

### `GET /api/comment/:id`

A single non-deleted comment, with `item_id` and `files`.

- **Auth**: Public. Returns 401 `{"success":false,"message":"Unauthorized"}` for guests when `main.hide_comments_from_public` is true.
- **Response**: `{"success": true, "comment": {"id": 812, "item_id": 55, "content": "...", "username": "alice", "files": [], ...}}`. Returns 404 `{"success":false,"message":"Comment not found"}` if the comment does not exist or was deleted.
- **Notes**: this endpoint does not hide anonymous identities. `username` is the shadow account name (`anon_xxxxxxxx`).

### `POST /api/comments`

Post a comment or a reply.

- **Auth**: Logged in. Anonymous identities need `anonymous_permissions.comment`, otherwise 403 `"Anonymous commenting is disabled"`.
- **Params** (body):
  - `item_id` (integer, required)
  - `content` (string). Passed through the word filter. Max length is `main.comment_max_length` (no limit when unset); longer content returns 400.
  - `parent_id` (integer, optional): the comment being replied to.
  - `video_time` (number, optional): a timestamp in the video, in seconds.
  - `file_ids` (string, optional): comma-separated IDs from [`POST /api/v2/comments/upload`](#post-apiv2commentsupload). Only the caller's own unlinked files are attached.
  - `has_poll` (`1` or `true`, optional): lets the comment be empty because a poll will be attached with [`POST /api/polls/attach/:commentId`](#post-apipollsattachcommentid).
- **Response**:
  ```json
  {
    "success": true,
    "comment": { "id": 813, "created_at": "...", "video_time": null, "user_id": 4,
                 "username_color": null, "content": "hello @bob", "files": [], "banner_file": null },
    "xd_score": 3,
    "is_new_subscription": true
  }
  ```
  An empty comment (no content, no files and no poll) returns status 200 with `{"success":false,"message":"Empty comment"}`.
- **Notes**:
  - Rate limit: 25 comments per 60 seconds per user, in a sliding window. Over the limit returns 429. Moderators and admins are exempt.
  - Locked threads return 403 `"This thread is locked"` to everyone except moderators.
  - The author is automatically subscribed to the item's thread.
  - Notifications, at most one per user, in priority order: `mention` for `@name` or `[@Name With Spaces]` (mentions inside `[spoiler]` count); `comment_reply` for the parent comment's author; then `upload_comment` for the uploader or `subscription` for other subscribers. Unread `upload_comment` notifications for the same item are bundled into one.
  - Sends the `comments` (type `comment`) and `activity` [real-time events](#real-time-events).

### `POST /api/comments/:id/delete`

Soft-delete a comment and remove its attachments.

- **Auth**: Moderator, or the comment's author when `websrv.allow_comment_deletion` is true. Otherwise 403.
- **Params**: `reason` (body or query, optional). Stored in the audit log.
- **Response**: `{"success": true}`. Returns 404 if the comment does not exist.
- **Notes**: every deletion is written to the audit log. Attachment files are deleted from disk unless another comment or item still references them. Sends a `comments` event of type `delete`.

### `POST /api/comments/:id/edit`

Replace a comment's content.

- **Auth**: Moderator. Users cannot edit their own comments.
- **Params**: `content` (body, required, word-filtered).
- **Response**: `{"success": true}`. Empty content returns status 200 with `{"success":false,"message":"Empty content"}`.
- **Notes**: audit-logged. Sends a `comments` event of type `edit`.

### `POST /api/comments/:id/pin`

Toggle a comment's pinned state.

- **Auth**: Moderator.
- **Response**: `{"success": true, "is_pinned": true}`
- **Notes**: audit-logged.

### `POST /api/comments/:itemId/lock`

Toggle whether an item's thread is locked. The path takes an **item** ID, not a comment ID.

- **Auth**: Moderator.
- **Response**: `{"success": true, "is_locked": true}`
- **Notes**: audit-logged as `lock_thread` or `unlock_thread`.

### `POST /api/comments/attachment/delete`

Remove one comment attachment. Wherever comment text links to the file (`/c/<filename>`), the link is replaced with `[attachment removed]`.

- **Auth**: Moderator.
- **Params**: `filename` (body, required): the stored file name (`dest`). Anything after `#` is ignored.
- **Response**: `{"success": true}`, or `{"success":true,"message":"Orphaned attachment deleted"}` when no comment uses the file. Returns 404 if the file is unknown.
- **Notes**: audit-logged. Sends `comments` events of type `edit` for the comments it changed.

---

## Comment uploads

Attachments are uploaded before the comment is posted. The upload returns file IDs, which you then pass as `file_ids` to `POST /api/comments`. Stored files are served from `/c/<dest>` and their thumbnails from `/t/cf_<uuid>.webp`.

### `POST /api/v2/comments/upload`

Stage one or more files for a comment.

- **Auth**: Logged in. Anonymous identities need both `anonymous_permissions.comment` and `anonymous_permissions.comment_attachments`.
- **CSRF**: the global middleware skips this path, but the handler checks `X-CSRF-Token` itself. The token must be in the header; a body field is not read. A missing or wrong token returns 403 `{"success":false,"msg":"Invalid CSRF token"}`.
- **Params**: `multipart/form-data`. Every part that has a filename is treated as a file, whatever its field name.
- **Response**:
  ```json
  {"success": true, "files": [
    {"id": 991, "dest": "3f2a...e1.webp", "mime": "image/webp",
     "thumbnail": "/t/cf_3f2a...e1.webp", "converted_gif": true}
  ]}
  ```
- **Notes**:
  - Disabled (403) unless `websrv.allow_fileupload_comments` is true.
  - Maximum size per file is `websrv.fileupload_comments_size` (10 MB if unset). Admins get that times `main.adminmultiplier` (default 3.5). Too large returns 413.
  - More than one file returns 400 unless `websrv.fileupload_comments_multifile` is true. `websrv.fileupload_comments_max` is only enforced by the web client.
  - Allowed types come from `websrv.fileupload_comments_mimes`, as categories such as `image` or exact types such as `application/pdf`. The default is image, video and audio. Both the declared part type and the type detected with `file --mime-type` must be allowed; otherwise 400.
  - Processing: GIFs up to 5 MB are converted to WebP and larger GIFs to WebM, but only when the result is smaller. Other images over 1280 px are scaled down. Files identical to an existing comment file or item are stored as symlinks.

### `DELETE /api/v2/comments/upload/:id`

Discard a staged attachment that has not been attached to a comment yet.

- **Auth**: Logged in. The CSRF token is checked by the global middleware.
- **Response**: always `{"success": true}`, including when the ID is unknown, belongs to someone else, or is already attached (in those cases nothing is deleted).

---

## Global chat

A single site-wide chat room. Every endpoint returns 404 `{"success":false}` when `websrv.enable_global_chat` is false. Messages, deletions, topic and background changes are delivered live as `global_chat*` [real-time events](#real-time-events). The REST endpoints are used for history and for writing.

### `GET /api/chat`

The 50 most recent messages, oldest first.

- **Auth**: Logged in. Without a session: 401 `{"success":false,"msg":"Login required"}`.
- **Response**:
  ```json
  {"success": true, "messages": [
    {"id": 120, "user_id": 4, "message": "hi", "created_at": "...",
     "username": "alice", "avatar": 1234, "avatar_file": null,
     "username_color": null, "display_name": null}
  ]}
  ```
- **Notes**: messages from anonymous identities show the shadow account name (`anon_xxxxxxxx`) as `username`, with `display_name: "Anonymous"`.

### `POST /api/chat`

Send a message.

- **Auth**: Logged in and not banned.
- **Params**: `message` (body, required, 1 to 500 characters after trimming). Otherwise 400 `"Invalid message"`.
- **Response**: `{"success": true}`. The message itself arrives through the `global_chat` event.
- **Notes**: rate limit is one message per second per user. Faster sends get 429 `{"success":false,"msg":"Slow down!"}`.

### `DELETE /api/chat/:id`

Delete one message.

- **Auth**: Moderator. Otherwise 403 `{"success":false,"msg":"Forbidden"}`.
- **Response**: `{"success": true}`. Sends `global_chat_delete` with `{"id": 120}`.

### `DELETE /api/chat`

Delete all messages. The table is truncated and its IDs restart from 1.

- **Auth**: Moderator.
- **Response**: `{"success": true}`. Sends `global_chat_clear`.

### `GET /api/chat/background`

The current CSS background of the chat panel.

- **Auth**: Public.
- **Response**: `{"success": true, "background": "url(\"https://host/b/x.webp\") center / cover no-repeat"}`. `background` is `null` when none is set.

### `POST /api/chat/background`

Set or clear the chat panel background.

- **Auth**: Moderator.
- **Params** (body):
  - `url` (optional): omit it to clear the background. Must start with `http(s)://` and be on the site's own host or a host in `websrv.allowed_comment_images`; otherwise 400.
  - `opts` (optional): the rest of the CSS `background` shorthand. Default `center / cover no-repeat`. The characters `;<>{}` are removed.
- **Response**: `{"success": true, "background": "url(...) center / cover no-repeat"}`. Sends `global_chat_background`.

### `GET /api/chat/topic`

The pinned topic.

- **Auth**: Public.
- **Response**: `{"success": true, "topic": "Movie night at 20:00"}`. `topic` is `null` when none is set.

### `POST /api/chat/topic`

Set the pinned topic, or clear it.

- **Auth**: Moderator.
- **Params**: `topic` (body). An empty value clears the topic.
- **Response**: `{"success": true, "topic": "..."}`. Sends `global_chat_topic`.

---

## Chat uploads (external clients)

Temporary public file hosting for external chat clients. Uploaded files never appear on the imageboard and always expire. These endpoints are handled before the router: they authenticate with an **upload key**, ignore the session cookie, and skip CSRF.

Every endpoint returns 404 when `websrv.chat_uploads` is false.

**Upload keys** are stored hashed in the `upload_api_keys` table. They are separate from user API keys and are only good for these endpoints. Manage them on the server:

```bash
node scripts/chat-upload-key.mjs create <name> [max_mb]   # prints the key (cu_...) once
node scripts/chat-upload-key.mjs list                     # usage per key
node scripts/chat-upload-key.mjs revoke <id>
```

A key's size limit is the smaller of its own `max_mb` and `websrv.chat_upload_max_bytes`.

| Config | Default | Effect |
|---|---|---|
| `websrv.chat_uploads` | `true` | Turns the whole feature on or off. |
| `websrv.chat_upload_max_bytes` | 100 MB | Size limit per file. |
| `websrv.chat_upload_expiry_days` | 30 | Lifetime when `X-Upload-Expiry` is not sent. |
| `websrv.chat_upload_max_expiry_days` | 30 | Upper limit for `X-Upload-Expiry`. |
| `websrv.chat_upload_rate_per_minute` | 30 | Uploads per key per minute. |
| `websrv.chat_upload_mimes` | `allowedMimes` | Allowed types, as categories (`image`) or exact types. |
| `websrv.chat_link_previews` | `true` | Turns the link preview endpoints on or off. |

An unknown or revoked key returns 401 `{"success":false,"msg":"Invalid API key"}`.

### `GET /api/chat/upload`

The limits that apply to this key. Clients can use it to check files before uploading, and to check that a key works.

- **Auth**: Upload key.
- **Response**:
  ```json
  {"success": true, "allowed_mimes": ["image/png", "video/webm", "..."],
   "allowed_extensions": ["png", "webm", "..."], "max_bytes": 104857600,
   "default_expiry": 2592000, "max_expiry": 2592000}
  ```

### `POST /api/chat/upload`

Upload one file. The request body is the raw file, not multipart.

- **Auth**: Upload key.
- **Headers**:
  - `X-API-Key` (required)
  - `Content-Type`: the file's type. A disallowed type is rejected with 415 before the body is read. `application/octet-stream` skips this early check.
  - `X-Filename` (optional): the original file name, URI-encoded. It is shortened to 120 characters and used in the download URL and `Content-Disposition`.
  - `X-Upload-Expiry` (optional): the lifetime, either as seconds or with a suffix `s`, `m`, `h`, `d` or `w` (for example `30m`, `24h`, `7d`). It is clamped between 60 seconds and the maximum. An unparseable value means the default.
- **Response**:
  ```json
  {"success": true, "slug": "Ab3dE_fGh1jK",
   "url": "https://your.host/cu/Ab3dE_fGh1jK/clip.webm", "name": "clip.webm",
   "mime": "video/webm", "inline": true, "size": 482113,
   "expires_at": 1764000000, "delete_token": "..."}
  ```
  `expires_at` is a Unix timestamp in seconds. `delete_token` is returned only here; store it if you may want to delete the file.
- **Errors**: 413 when the file is too large (the response includes `max_bytes`); 415 when the type is not allowed (the detected type is checked again after the upload); 400 for an empty body; 429 `"Rate limit exceeded"`.

```bash
curl -X POST https://your.host/api/chat/upload \
  -H "X-API-Key: cu_..." -H "Content-Type: video/webm" \
  -H "X-Filename: clip.webm" -H "X-Upload-Expiry: 7d" \
  --data-binary @clip.webm
```

### `DELETE /api/chat/upload/:slug`

Delete an uploaded file before it expires.

- **Auth**: `X-Delete-Token` header with the token returned by the upload. No API key is needed.
- **Response**: `{"success": true}`. A missing token returns 401. A wrong token or unknown slug returns 404.

```bash
curl -X DELETE https://your.host/api/chat/upload/Ab3dE_fGh1jK -H "X-Delete-Token: ..."
```

### `GET /cu/:slug/:name`

Download an uploaded file. `HEAD` also works, and `:name` is optional.

- **Auth**: Public.
- **Notes**: supports `Range` requests (206 and 416). Images (except SVG), video and audio are sent with `Content-Disposition: inline`; everything else is sent as a download. Responses include `Access-Control-Allow-Origin: *`, a sandboxing `Content-Security-Policy`, and `Cache-Control` of up to one day, capped at the time remaining before expiry. Expired files return 404. Expired files are deleted every hour.

### `GET /api/chat/preview`

A link preview (title, description, image) fetched by the server, so that people posting links cannot learn the IP addresses of chat participants.

- **Auth**: Upload key. Also requires `websrv.chat_link_previews`.
- **Params**: `url` (query, required, `http` or `https`, at most 2048 characters).
- **Response**:
  ```json
  {"success": true, "title": "...", "description": "...", "site": "example.com",
   "image": "https://your.host/api/chat/preview/image?url=...&sig=...",
   "large": true, "color": "#1d9bf0", "url": "https://example.com/final"}
  ```
  When a preview cannot be built, the status is still 200, with `{"success":false,"msg":"Not an HTML page"}` (or another reason).
- **Notes**: the server refuses private, loopback and link-local addresses, checking again after each redirect. It follows at most 4 redirects, gives up after 6 seconds, and reads at most 768 KB of HTML. Results are cached for 6 hours, and failures for 30 minutes.

### `GET /api/chat/preview/image`

Proxies the preview image. Only URLs returned by `/api/chat/preview` work, because they are signed.

- **Auth**: Public, with a valid `sig`.
- **Params**: `url`, `sig` (query).
- **Notes**: only PNG, JPEG, GIF, WebP and AVIF up to 5 MB are served. A bad signature returns 403; a fetch error returns 502. Signatures are signed with a key generated at startup, so preview image URLs stop working after a server restart.

---

## Direct messages

DMs are end-to-end encrypted in the browser, so the server only stores ciphertext. The web client works like this:

1. Each user generates an ECDH P-256 key pair and uploads the public key as a JWK with `POST /api/dm/pubkey`.
2. To write to someone, the client fetches the recipient's public key and derives a shared AES-GCM-256 key with ECDH.
3. Each message is encrypted with a random 12-byte IV, and the ciphertext and IV are sent base64url-encoded.
4. The private key can be backed up on the server, encrypted with a key derived by PBKDF2-SHA256 (600,000 iterations) from a seed phrase (the key vault).

When `websrv.dm_unencrypted` is true, the web client sends plaintext as `ciphertext` with `iv: "unencrypted"`. The server stores whatever it receives either way.

Attachments are referenced inside the encrypted text as `[attachment:<id>:<base64 filename>:<mime>:<size>]` (see [DM attachments](#dm-attachments)).

Every endpoint below requires a session and returns 404 `{"success":false,"msg":"Not found"}` when `websrv.private_messages` is false. That setting is read once at startup. Anonymous passkey identities are not blocked from DMs by the server.

### `POST /api/dm/pubkey`

Upload or replace your public key.

- **Auth**: Logged in.
- **Params** (body):
  - `pubkey` (string, required, at most 4096 characters): a JSON-encoded JWK with `kty: "EC"` and `crv: "P-256"`.
  - `fingerprint` (string, optional): a display fingerprint of the key.
- **Response**: `{"success": true}`. A bad key returns 400 `"Invalid key type — expected EC P-256"` or `"Invalid JSON"`.

### `GET /api/dm/pubkey/:userId`

Another user's public key.

- **Auth**: Logged in.
- **Response**: `{"success": true, "pubkey": "{\"kty\":\"EC\",...}", "fingerprint": "..."}`. Returns 404 `"No key registered for this user"` if the user has not uploaded one.

### `POST /api/dm/keyvault`

Store or replace your encrypted private-key backup.

- **Auth**: Logged in.
- **Params** (body, all strings, all required): `salt` (at most 32 characters), `iv` (at most 24), `ciphertext` (at most 1024). Longer values return 400 `"Payload out of bounds"`.
- **Response**: `{"success": true}`

### `GET /api/dm/keyvault`

Your encrypted private-key backup.

- **Auth**: Logged in.
- **Response**: `{"success": true, "vault": {"salt": "...", "iv": "...", "ciphertext": "...", "version": 1}}`. Returns 404 `"No vault found"` if there is no backup.

### `DELETE /api/dm/keyvault`

Delete your key backup.

- **Auth**: Logged in.
- **Response**: `{"success": true}`

### `GET /api/dm/conversations`

Your conversations, most recent first. Conversations you have hidden are left out.

- **Auth**: Logged in.
- **Response**:
  ```json
  {"success": true, "conversations": [
    {"user_id": 9, "username": "bob", "avatar": null, "avatar_file": null,
     "username_color": null, "display_name": null,
     "last_message_at": "...", "unread_count": "2"}
  ]}
  ```

### `GET /api/dm/thread/:userId`

Messages between you and another user. Opening a thread also unhides the conversation for you.

- **Auth**: Logged in.
- **Params** (query, both optional):
  - `before` (message ID): page backwards. Returns up to 50 messages, oldest first, and `hasMore`.
  - `after` (message ID): only messages newer than this, up to 200, oldest first. Use this to catch up after a `private_message` event. `hasMore` is always false in this mode.
- **Response**:
  ```json
  {"success": true, "messages": [
    {"id": 301, "sender_id": 4, "recipient_id": 9, "ciphertext": "...", "iv": "...",
     "is_read": false, "created_at": "...", "edited_at": null}
  ], "hasMore": false, "other": {"id": 9, "user": "bob"}}
  ```
  Returns 404 `"User not found"` if the other user does not exist.

### `POST /api/dm/send/:userId`

Send a message.

- **Auth**: Logged in.
- **Params** (body, required):
  - `ciphertext` (string, at most 65,536 characters)
  - `iv` (string, at most 32 characters)
- **Response**: `{"success": true, "id": 302, "created_at": "..."}`
- **Errors**: 400 when sending to yourself, 413 when the payload is too large, 404 when the recipient does not exist.
- **Notes**: unhides the conversation for both users. Sends a `private_message` event to the recipient.

### `POST /api/dm/read/:userId`

Mark every message from that user to you as read.

- **Auth**: Logged in.
- **Response**: `{"success": true}`

### `PATCH /api/dm/message/:msgId`

Replace the content of one of your own messages. The client re-encrypts the new text.

- **Auth**: Logged in. The handler also checks the CSRF token itself, and it must be in the `X-CSRF-Token` header. A failure returns 403 `"CSRF mismatch"`.
- **Params**: `ciphertext` and `iv` (body, same limits as send).
- **Response**: `{"success": true, "id": 302, "edited_at": "..."}`. Returns 404 `"Not found or not yours"` if the message does not exist or is not yours.

### `DELETE /api/dm/message/:msgId`

Delete one of your own messages, and optionally its attachments.

- **Auth**: Logged in. The CSRF token must be in the header, as for `PATCH`.
- **Params**: `attachment_ids[]` or `attachment_ids` (body, optional): IDs of attachments to delete with the message. Only attachments you sent are deleted.
- **Response**: `{"success": true}`. Returns 404 `"Not found or not yours"`.

### `POST /api/dm/conversation/:userId/delete`

Hide a conversation from your list. Messages are kept, and the conversation reappears when a new message arrives or when you open the thread.

- **Auth**: Logged in.
- **Response**: `{"success": true}`

### `GET /api/dm/presence/:userId`

Whether a user is online, meaning seen within the last 5 minutes.

- **Auth**: Logged in.
- **Response**: `{"success": true, "online": true, "last_seen": 1761900000}`. `last_seen` is a Unix timestamp in seconds. Banned users return 404.

### `GET /api/dm/unread`

Your total number of unread messages, for a badge.

- **Auth**: Logged in. Without a session: 401 `{"success":false,"count":0}`.
- **Response**: `{"success": true, "count": 3}`. When DMs are disabled, the response is `{"success":true,"count":0}` instead of 404.

### `GET /api/dm/resolve/:username`

Look up a user ID by login name. The lookup is case-insensitive.

- **Auth**: Logged in.
- **Response**: `{"success": true, "user_id": 9, "username": "bob"}`. Returns 404 `"User not found"`.

---

## DM attachments

Encrypted files for DMs. These endpoints are handled before the router and look up the session themselves. The server stores the blob as it receives it, without reading it.

All three return 404 when `websrv.dm_attachments` is false. Attachments are deleted after `websrv.dm_attachment_expiry_days` days (default 90); the cleanup runs every 6 hours.

### `POST /api/dm/attachment/upload/:recipientId`

Upload an encrypted attachment for a message to `recipientId`.

- **Auth**: Logged in.
- **CSRF**: the handler checks `X-CSRF-Token` itself, and it must be in the header. A failure returns 403 `"CSRF mismatch"`.
- **Params**: `multipart/form-data`:
  - `file` (required): the encrypted bytes. Only the first part with a filename is used.
  - `iv` (required, at most 32 characters): base64url, or `unencrypted`.
  - `original_name` (at most 255 characters), `mime_hint` (at most 100), `size_bytes` (plaintext size). These are stored for the download headers.
- **Response**: `{"success": true, "id": "57"}`. Note that `id` is a string.
- **Errors**: 400 for an invalid recipient (yourself, or not a number), 404 when the recipient does not exist, 413 above about 50 MB of plaintext.

### `GET /api/dm/attachment/:id`

Download the encrypted blob.

- **Auth**: Logged in. Only the sender, the recipient or an admin can download; anyone else gets 403.
- **Response**: `application/octet-stream` with these headers:
  - `X-DM-IV`: the IV to decrypt with
  - `X-Original-Name`: URI-encoded original file name
  - `X-Mime-Hint`: the original type
  - `Cache-Control: private, no-store`

### `DELETE /api/dm/attachment/:id`

Delete an attachment.

- **Auth**: the sender or an admin. CSRF is checked both by the global middleware and by the handler.
- **Response**: `{"success": true}`

---

## Notifications

Notification `type` values are grouped into tabs:

| Tab | Types |
|---|---|
| `user` | `comment_reply`, `subscription`, `mention`, `upload_comment` |
| `system` | `approve`, `deny`, `item_deleted`, `upload_success`, `upload_error`, `admin_pending`, `report`, `warning`, `invite_approved`, `invite_denied` |
| `admin` | `invite_request` |

New notifications are pushed as `notify` [real-time events](#real-time-events). The list endpoint below is for loading the current state.

### `GET /api/notifications`

Your unread notifications, newest first, up to 1000.

- **Auth**: Logged in.
- **Response**:
  ```json
  {"success": true, "notifications": [
    {"id": 7001, "type": "mention", "item_id": 55, "item_slug": "aB3dE_fGh1j",
     "reference_id": 813, "created_at": "...", "is_read": false, "data": {},
     "from_user": "alice", "from_display_name": "", "from_user_id": 4,
     "username_color": null, "dest": "x.mp4", "mime": "video/mp4",
     "item_mode": "sfw", "reason": "No reason provided"}
  ]}
  ```
- **Notes**:
  - The list respects the user's settings: with `do_not_disturb`, user and upload notifications are left out; `receive_user_notifications` and `receive_system_notifications` filter their groups. Staff and moderation types (`admin_pending`, `deny`, `item_deleted`, `report`, `approve`, `warning`, `invite_*`) are always included.
  - Report notifications are only shown while the report is pending.
  - `from_user` is `System` when there is no comment behind the notification.
  - `reference_id` is the comment ID for comment notifications.
  - `reason` comes from `data.reason`.

### `POST /api/notifications/read`

Mark all your notifications as read, or only one tab.

- **Auth**: Logged in.
- **Params**: `tab` (**query**, optional): `user`, `system` or `admin`.
- **Response**: `{"success": true, "tab": "user"}`. `tab` is `null` when none was given.

### `POST /api/notifications/:id/read`

Mark one notification as read.

- **Auth**: Logged in. Only your own notifications are affected.
- **Response**: `{"success": true}`

### `POST /api/notifications/item/:itemId/read`

Mark your notifications for one item as read. `itemId` can be a numeric ID or an 11-character slug.

- **Auth**: Logged in.
- **Response**: `{"success": true}`. Returns 404 if the item does not exist.
- **Notes**: `item_deleted`, `deny`, `admin_pending`, `report` and `warning` notifications are not affected, because they have to be acknowledged one by one.

### `GET /api/notifications/stream`

The Server-Sent Events stream. See [Real-time events](#real-time-events).

### `GET /api/notifications/active`

Tells the server which browser tab has focus.

- **Auth**: Public. Has no effect without a session.
- **Params**: `tabId` (query).
- **Response**: `{"success": true}`
- **Notes**: purely informational. The server does not close other tabs' streams.

---

## Subscriptions

A subscription is per item: it means the user gets `subscription` notifications (or `upload_comment` for the uploader) for new comments on that item. Posting a comment subscribes the author automatically.

### `POST /api/subscribe/:itemId`

Toggle your subscription to an item's thread.

- **Auth**: Logged in.
- **Response**: `{"success": true, "subscribed": true}`

### `POST /api/subscriptions/:itemId/delete`

Unsubscribe from an item. Unlike `/api/subscribe`, this never subscribes.

- **Auth**: Logged in.
- **Response**: `{"success": true}`

### `POST /api/v2/user/subscribe-all-uploads`

Subscribe to the threads of every item you uploaded.

- **Auth**: Logged in.
- **Response**: `{"success": true, "message": "Successfully subscribed to your uploads"}`

---

## Polls

A poll is attached to a comment. Every endpoint needs `websrv.enable_comment_polls`; when it is off, they return 403. Polls are also included in comment listings as `comment.poll`.

### `POST /api/polls/attach/:commentId`

Add a poll to a comment. The web client posts the comment with `has_poll=1` and then calls this.

- **Auth**: the comment's author, or a Moderator.
- **Params**: `poll` (body, required), either as a JSON object in a JSON request or as a JSON string in a form request:
  - `question` (string, required)
  - `options` (array of 2 to 10 strings, required). Empty strings are removed before the count is checked.
  - `is_anonymous` (boolean, optional, default `true`). When false, voters' names are shown.
- **Response**:
  ```json
  {"success": true, "poll": {"id": 12, "question": "Best format?", "is_anonymous": true,
   "options": [{"id": 40, "text": "webm", "sort_order": 0, "vote_count": 0, "voters": []}],
   "total_votes": 0, "user_vote_option_id": null}}
  ```
- **Errors**: 409 when the comment already has a poll; 400 for invalid poll JSON or data.
- **Notes**: the API cannot set `expires_at`, so polls created here never expire.

```bash
curl -X POST https://your.host/api/polls/attach/813 \
  -H "Cookie: session=..." -H "X-CSRF-Token: ..." -H "Content-Type: application/json" \
  -d '{"poll":{"question":"Best format?","options":["webm","mp4"],"is_anonymous":false}}'
```

### `GET /api/polls/:pollId`

A poll with its current counts.

- **Auth**: Public. `user_vote_option_id` is filled in when the caller is logged in.
- **Response**: `{"success": true, "poll": {"id": 12, "comment_id": 813, "question": "...", "expires_at": null, "is_anonymous": false, "options": [{"id": 40, "text": "webm", "sort_order": 0, "vote_count": 3, "voters": [{"username": "bob", "avatar": null, "avatar_file": null}]}], "total_votes": 3, "user_vote_option_id": 40}}`. `voters` is only present for polls that are not anonymous.

### `POST /api/polls/:pollId/vote`

Vote, or change your vote.

- **Auth**: Logged in. Anonymous identities need `anonymous_permissions.poll_vote`.
- **Params**: `option_id` (body, required). Must be an option of this poll; otherwise 400.
- **Response**: `{"success": true, "is_anonymous": true, "options": [{"id": 40, "text": "webm", "sort_order": 0, "vote_count": 4}], "total_votes": 4, "user_vote_option_id": 40}`
- **Notes**: voting on an expired poll returns 403 `"Poll has expired"`.

### `POST /api/polls/:pollId/delete`

Delete a poll.

- **Auth**: the author of the poll's comment, or a Moderator.
- **Response**: `{"success": true}`. Sends a `comments` event of type `poll_deleted`.

---

## Anonymous identities

Instead of registering, a visitor can get an **anonymous identity** backed by a WebAuthn passkey. There is no username or password.

- The server creates a shadow user named `anon_<8 hex>` and links the passkey to it.
- The identity is shown as `anonymous` / `Anonymous`, with a short fingerprint. The fingerprint is `SHA256:` followed by the base64 SHA-256 of the credential ID; the short form is 8 characters of it.
- A successful login sets the normal `session` cookie. Anonymous sessions therefore count as **Logged in** for every endpoint, but not as **Registered**.
- What anonymous users may do is set under `anonymous_permissions` in `config.yaml` (`comment`, `comment_attachments`, `poll_vote`, `upload`, and so on).

Everything here requires `enable_anonymous_access` (default `true`). When it is off, the endpoints return 403 `{"success":false,"msg":"Anonymous access is disabled"}`, and existing anonymous sessions are logged out on their next request.

### How the flow works

```text
First visit                              Return visit
-----------                              ------------
POST /api/v2/anon/passkey/register/begin POST /api/v2/anon/passkey/auth/begin
  -> options (challenge, rp, user)         -> options (challenge, rpId)
navigator.credentials.create(options)    navigator.credentials.get(options)
POST /api/v2/anon/passkey/register/finish POST /api/v2/anon/passkey/auth/finish
  -> Set-Cookie: session=..., csrf_token   -> Set-Cookie: session=..., csrf_token
```

- **Encoding.** Binary values in both directions are base64url strings: `challenge` and `user.id` in the options, and `credentialId` (the credential's `rawId`), `clientDataJSON`, `attestationObject`, `authenticatorData` and `signature` in the finish request. Decode them into `ArrayBuffer`s before passing them to the browser API.
- **Challenges** are single-use and expire after 5 minutes. They are kept in process memory, so they do not survive a restart and are not shared between server processes. Send the `challenge` string from `begin` back unchanged in `finish`.
- **Relying party.** The RP ID is the request's `Host` header without the port. The expected origin is `https://<host>`; `http` is also accepted for localhost. More origins can be allowed with `websrv.passkey_extra_origins`. Only ES256 (`alg: -7`) keys are accepted, with attestation `none`.
- **CSRF.** `register/*`, `auth/*`, `logout` and the old `session` endpoint skip the CSRF check. The `add/*` endpoints do not.
- **Bans.** Every step checks IP bans. The finish steps also check bans on the passkey fingerprint, on the device fingerprint (`hw_fingerprint`), and on a ban "tombstone" that the client kept from an earlier ban; a ban found through one of these is copied to the others. A banned client gets 403 `{"success":false,"banned":true,"msg":"YOU ARE BANNED!","reason":"...","expires":"...","redirect":"/banned"}` and a `f0ck_banned` cookie.

### `POST /api/v2/anon/passkey/register/begin`

Start creating a new anonymous identity.

- **Auth**: Public.
- **Params**: none.
- **Response**:
  ```json
  {"success": true, "options": {
    "rp": {"name": "f0ck", "id": "your.host"},
    "user": {"id": "q1w2e3...", "name": "anon_new@your.host", "displayName": "Anonymous"},
    "challenge": "Zx9...", "pubKeyCredParams": [{"type": "public-key", "alg": -7}],
    "timeout": 60000, "excludeCredentials": [],
    "authenticatorSelection": {"residentKey": "preferred", "userVerification": "preferred"},
    "attestation": "none"}}
  ```

### `POST /api/v2/anon/passkey/register/finish`

Verify the new passkey, create (or reuse) the identity, and log in.

- **Auth**: Public.
- **Params** (JSON body):
  - `challenge`, `credentialId`, `clientDataJSON`, `attestationObject` (required)
  - `hw_fingerprint` (optional, at most 128 characters): a device fingerprint. Ignored unless device fingerprinting is enabled on the server.
  - `tombstone` (optional): `{"banned": true, "fingerprint": "...", "hw_fingerprint": "..."}` from an earlier ban.
- **Response**: sets the `session` cookie.
  ```json
  {"success": true, "is_new": true, "user_id": 812, "fingerprint": "SHA256:...",
   "short_fingerprint": "Ab12Cd34", "credential_id": "...", "hw_fingerprint": null,
   "csrf_token": "..."}
  ```
- **Errors**: 400 when fields are missing, the challenge is expired or of the wrong type, or verification fails.

### `POST /api/v2/anon/passkey/auth/begin`

Start logging in with an existing passkey. `allowCredentials` is empty, so the browser or password manager lets the user choose a passkey.

- **Auth**: Public.
- **Response**: `{"success": true, "options": {"challenge": "...", "rpId": "your.host", "allowCredentials": [], "userVerification": "preferred", "timeout": 60000}}`

### `POST /api/v2/anon/passkey/auth/finish`

Verify the passkey assertion and log in.

- **Auth**: Public.
- **Params** (JSON body): `challenge`, `credentialId`, `clientDataJSON`, `authenticatorData`, `signature` (required); `hw_fingerprint` and `tombstone` (optional). `userHandle` is not read.
- **Response**: sets the `session` cookie. `{"success": true, "user_id": 812, "fingerprint": "SHA256:...", "short_fingerprint": "Ab12Cd34", "credential_id": "...", "hw_fingerprint": null, "csrf_token": "..."}`
- **Errors**: 401 `"Passkey not registered. Please register first."` for an unknown credential; 401 when verification fails.

### `POST /api/v2/anon/passkey/add/begin`

Start adding another passkey to the current identity, for example from a second device. An identity can have at most 4 passkeys.

- **Auth**: Logged in as an anonymous identity. Otherwise 401 `"Not logged in as anonymous"`. The CSRF token is required.
- **Response**: like `register/begin`, with `excludeCredentials` listing the passkeys the identity already has. Returns 400 when the identity already has 4.

### `POST /api/v2/anon/passkey/add/finish`

Verify the additional passkey and attach it to the current identity.

- **Auth**: Logged in as an anonymous identity. The handler also requires `X-CSRF-Token` in the header.
- **Params** (JSON body): `challenge`, `credentialId`, `clientDataJSON`, `attestationObject` (required); `hw_fingerprint` (optional).
- **Response**: `{"success": true, "passkey_count": 2, "passkey_max": 4}`. Returns 409 when the passkey is already registered.

### `GET /api/v2/anon/passkeys`

The current identity's passkeys.

- **Auth**: Logged in as an anonymous identity.
- **Response**:
  ```json
  {"success": true, "max": 4, "passkeys": [
    {"id": 3, "credential_id": "...", "name": "Passkey", "aaguid": "d548826e...",
     "created_at": "...", "last_used": "...", "primary": true,
     "provider": "Bitwarden", "current": true}
  ]}
  ```
  `primary` marks the passkey the identity's fingerprint is derived from. `current` marks the passkey used for this session.

### `GET /api/v2/anon/identity`

Who the current session is. This works for any visitor, and it is also a convenient way to get the CSRF token.

- **Auth**: Public.
- **Response** for an anonymous identity:
  ```json
  {"logged_in": true, "is_anon": true, "user_id": 812, "fingerprint": "SHA256:...",
   "short_fingerprint": "Ab12Cd34", "hw_fingerprint": null, "credential_id": "...",
   "passkey_name": "Passkey", "passkey_count": 1, "passkey_max": 4, "csrf_token": "..."}
  ```
  For a registered user: `{"logged_in": true, "is_anon": false, "user": "alice", "user_id": 4, "csrf_token": "..."}`. For a guest: `{"logged_in": false, "is_anon": false}`. With anonymous access disabled, `"disabled": true` is added. None of these responses include a `success` field.

### `POST /api/v2/anon/logout`

End the current session and clear the cookie. It works for any session type.

- **Auth**: Public. No CSRF token is needed.
- **Response**: `{"success": true}`

### `POST /api/v2/anon/session`

The old SSH-key login. It has been removed.

- **Auth**: Public.
- **Response**: always 410 `{"success":false,"msg":"SSH-key anonymous authentication has been replaced by passkeys. Please refresh the page."}`

---

## Square clicker

Square Clicker is a rhythm game played on audio and video items. Users create beatmaps ("maps") for an item, or for one entry of an album, and submit scores. YouTube items cannot have maps.

Every endpoint returns 404 `{"success":false,"msg":"Not found"}` when `websrv.square_clicker_enabled` is false. Items with visibility 2 (private) are only visible to their owner and to staff.

Write endpoints use `lib.loggedin`: without a session, the response is 401 with a plain-text body (`401 - Unauthorized`). They take JSON bodies, so send `Content-Type: application/json`.

**Note format.** `notes` is an array of 1 to 3000 objects:

```json
{"t": 1500, "x": 0.42, "y": 0.6, "d": 0, "p": [[0, 0.42, 0.6], [400, 0.55, 0.6]]}
```

- `t`: time in milliseconds.
- `x`, `y`: position from 0 to 1, rounded to 4 decimal places.
- `d`: hold duration in milliseconds, at most 60,000.
- `p` (optional): a slider path of `[dt, x, y]` points, with `dt` between 0 and `d`. A path keeps at most 1000 points and is dropped if it has fewer than 2. A whole map can have at most 50,000 path points.

Notes are sorted by `t`. Notes more than 1 second after `duration_ms` are dropped. Titles are trimmed to 80 characters, and an empty title becomes `Untitled`.

### `GET /api/v2/sqc/maps`

The maps of an item, newest first, up to 100.

- **Auth**: Public.
- **Params** (query): `item_id` (required); `album_item_id` (optional; without it you get the item's own maps).
- **Response**: `{"success": true, "maps": [{"id": 5, "title": "Hard", "note_count": 312, "duration_ms": 184000, "plays": 9, "created_at": 1761900000, "user_id": 4, "album_item_id": null, "username": "alice", "best": 152000}]}`

### `GET /api/v2/sqc/maps/:id`

One map, with its notes and the top 10 scores.

- **Auth**: Public.
- **Response**: `{"success": true, "map": {"id": 5, "item_id": 55, "album_item_id": null, "title": "Hard", "notes": [...], "note_count": 312, "duration_ms": 184000, "plays": 9, "created_at": 1761900000, "user_id": 4, "username": "alice"}, "scores": [{"score": 152000, "accuracy": 97.4, "max_combo": 300, "created_at": 1761900500, "username": "bob"}]}`

### `POST /api/v2/sqc/maps`

Create a map.

- **Auth**: Logged in.
- **Params** (JSON body): `item_id` (required), `album_item_id` (optional), `title`, `duration_ms` (clamped to 0 to 6 hours), `notes` (required).
- **Response**: `{"success": true, "id": 6}`
- **Errors**: 400 for a non-audio or non-video target or invalid notes; 404 for an unknown or hidden item.

### `POST /api/v2/sqc/import`

Import osu! beatmap difficulties (`.osu` files) as maps. The web client unpacks `.osz` archives in the browser and sends only the `.osu` text.

- **Auth**: Logged in.
- **Params** (JSON body):
  - `item_id` (required), `album_item_id` (optional), `duration_ms` (optional)
  - `files` (required): an array of `{"name": "...", "text": "<.osu contents>"}`. At most 40 files are used, and their combined text may be at most 16 MB; above that, 413.
- **Response**: `{"success": true, "imported": 2, "ids": [7, 8], "skipped": [{"version": "Taiko", "reason": "..."}]}`
- **Notes**: only osu!standard mode is supported. A difficulty with the same title and note count as an existing map of the target is skipped as `already imported`.

### `PUT /api/v2/sqc/maps/:id`

Change a map's title, notes, or both.

- **Auth**: the map's creator, or a Moderator (edits by staff are audit-logged). Anyone else gets 403.
- **Params** (JSON body): `title` and/or `notes`. Sending neither returns 400 `"Nothing to change"`.
- **Response**: `{"success": true, "id": 5, "scores_cleared": 14}`
- **Notes**: changing `notes` deletes the map's scores and resets `plays` to 0.

### `POST /api/v2/sqc/maps/:id/scores`

Submit a score.

- **Auth**: Logged in.
- **Params** (JSON body):
  - `hits` (required): `{"300": n, "100": n, "50": n, "miss": n}`. The four counts must add up to the map's `note_count`; otherwise 400 `"Score does not match the map"`.
  - `score` (required)
  - `max_combo` (optional)
- **Response**: `{"success": true, "score": 150210, "accuracy": 97.44}`
- **Notes**: the server recalculates accuracy from `hits`. `score` is clamped to the maximum possible for the map, `note_count × 300 × (1 + note_count / 25)`, and `max_combo` to `note_count`. Each submission adds one to `plays`.

### `DELETE /api/v2/sqc/maps/:id`

Delete a map.

- **Auth**: the map's creator, or a Moderator (deletions by staff are audit-logged).
- **Response**: `{"success": true}`

---

## Real-time events

f0ckm pushes live updates over a single **Server-Sent Events** stream. There is no WebSocket endpoint. Internally, handlers and database triggers publish with Postgres `NOTIFY`, and the web process forwards each message (received with `LISTEN`) to the matching connected clients.

### `GET /api/notifications/stream`

- **Auth**: Public. Guests receive the public events. Send the `session` cookie to also get your notifications, DMs and warnings.
- **Params** (query, all optional):
  - `tabId`: a random ID per browser tab
  - `fp`: an anonymous fingerprint, used for ban matching
  - `hw`: a device fingerprint, used only when device fingerprinting is enabled
- **Protocol**: `Content-Type: text/event-stream`. Every event is an unnamed `message` whose `data` is JSON `{"type": "...", "data": {...}}`. The server sends a `: ping` comment every 30 seconds. A session can have at most 10 open streams; when an 11th connects, the oldest is closed.
- **On connect**: if the user, IP or fingerprint is banned, the server sends a `banned` event and closes the stream after 1 second. Logged-in users receive one `warning` event for each warning they have not acknowledged.

```js
const es = new EventSource('/api/notifications/stream?tabId=' + crypto.randomUUID());
es.onmessage = (e) => {
  const { type, data } = JSON.parse(e.data);
  if (type === 'global_chat') console.log(data.username, data.message);
};
```

```bash
curl -N -H "Cookie: session=..." "https://your.host/api/notifications/stream?tabId=cli"
```

### Events for features on this page

| `type` | Delivered to | `data` |
|---|---|---|
| `notify` | The notification's recipient | `{id, user_id, type, item_id, is_read, created_at}`. Sent when a notification is created and again when it is marked read (`is_read: true`). Skipped when the user has do-not-disturb on or has muted that group. Fetch `GET /api/notifications` for the full rows. |
| `private_message` | The recipient only | `{id, sender_id, created_at}`, without content. Fetch the thread with `?after=`. Usually arrives **twice** per message (once from the handler, once from a database trigger), so de-duplicate by `id`. Skipped under do-not-disturb. |
| `global_chat` | Everyone | `{id, user_id, message, created_at, username, avatar, avatar_file, username_color, display_name}` |
| `global_chat_delete` | Everyone | `{id}` |
| `global_chat_clear` | Everyone | none |
| `global_chat_topic` | Everyone | `{topic}` |
| `global_chat_background` | Everyone | `{background}` |
| `global_chat_presence` | Everyone, whenever a stream opens or closes | `{users: [{id, username, display_name, avatar_file, avatar, username_color}], guestCount}`. `guestCount` is the number of distinct guest IP addresses. |
| `comments` | Everyone | `data.type` is one of: `comment` (a new comment: `id`, `item_id`, `item_slug`, `parent_id`, `body` truncated to 500 characters, author fields, `files`, `xd_score`, `video_time`, `is_anon`, `anon_short_fingerprint`); `edit` (`comment_id`, `content`, and `item_id` except for edits caused by attachment removal); `delete` (`item_id`, `comment_id`); `poll_deleted` (`poll_id`, `comment_id`). |
| `activity` | Clients allowed to see the item: public items, or the author, item owner and staff | A comment summary for the activity sidebar. Usually arrives **twice** per comment: a short version from a database trigger, then a full version with rating and `is_long`. De-duplicate by `id`. |
| `warning` | The warned user | `{warning_id, reason}`. Live warnings also include `user_id`. |
| `banned` | The banned user, IP or fingerprint | `{reason, expires, redirect: "/banned"}`. The stream closes right after. |
| `profile_update` | Everyone | The full row for the user it belongs to; for everyone else, only public profile fields (`user_id`, `user`, `display_name`, banner fields, `avatar_file`, `username_color`, `description`). |

The same stream also carries events documented on the other API pages: `tags`, `favorites`, `motd`, `brand_image`, `new_item`, `delete_item`, `rethumb` and `emojis_updated`.
