# Chat clients (bots)

f0ckm can connect to chat networks as a bot. The bot lets people post links and files from a chat to the site, answers with item info when someone pastes a link to your site, links chat accounts to website profiles, and gives admins a few maintenance commands. It can also post a message to a chat room when a new item goes public.

Four networks are supported: **IRC**, **Telegram**, **Matrix** and **Slack**. Discord has no bot, only an outgoing webhook for upload notices.

The bots run inside the f0ckm server process (`server/src/bot/`). There is no separate service to install.

## Contents

- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Setting up each network](#setting-up-each-network)
  - [IRC](#irc)
  - [Telegram](#telegram)
  - [Matrix](#matrix)
  - [Slack](#slack)
  - [Discord (webhook only)](#discord-webhook-only)
- [Uploading from chat](#uploading-from-chat)
  - [When an upload is triggered](#when-an-upload-is-triggered)
  - [Required rating and tags](#required-rating-and-tags)
  - [The `!w` command](#the-w-command)
  - [What happens during an upload](#what-happens-during-an-upload)
  - [Bot replies](#bot-replies)
- [Commands](#commands)
- [Linking chat accounts](#linking-chat-accounts)
- [Permissions and levels](#permissions-and-levels)
- [Notifications to chat](#notifications-to-chat)
- [Message formatting](#message-formatting)
- [Limits and filters](#limits-and-filters)
- [Related config keys](#related-config-keys)
- [Troubleshooting](#troubleshooting)

## Quick start

1. Add an entry to the `clients` list in `config.yaml` (the example config has one disabled entry per type) and set `enabled: true`.
2. Fill in the credentials for that network (see [Setting up each network](#setting-up-each-network)).
3. Check that `main.url.full`, `main.url.domain`, `main.url.regex` and `main.maxfilesize` are set. The bot uses them for every upload and reply.
4. Restart the server. Clients are only read at startup.
5. Look for `[BOT] starting <type> client` and then `[BOT] <type> ready` (or `[BOT] connected:` for IRC) in the log.
6. In a chat the bot is in, send `!self`. The bot answers with your chat identity, including the `prefix`. Put that prefix into `admins` to give yourself a level (see [Permissions and levels](#permissions-and-levels)).

```yaml
clients:
  - type: tg
    enabled: true
    token: "123456:ABC-your-bot-token"
    pollrate: 1001
admins:
  - prefix: "alice!123456789@Telegram"
    level: 100
```

## How it works

### Startup

At startup the server walks the `clients` list. Every entry with `enabled: true` and a known `type` (`irc`, `tg`, `matrix`, `slack`) gets its own background task. An enabled entry with any other `type` is skipped with `[BOT] not supported client: <type>` in the log. If no client is enabled, the log says `[BOT] no chat clients enabled` and nothing else happens.

You can list several entries of the same type, for example two IRC networks. Each one starts its own connection. Settings that the web side reads from "the" client of a type (`upload_channel_id`, `notification_channel_id`, the Telegram token for sticker imports, the account-linking section on `/settings`) always come from the **first** entry of that type.

Changes to `clients` need a restart. The config watcher reloads `config.yaml`, but the clients are not restarted.

### Connection and reconnects

Each client keeps itself connected. When a connection fails or drops, it waits and tries again: 5 s, 10 s, 20 s, and so on, doubling up to 5 minutes. The wait resets after a successful connection. A broken chat connection never stops or slows the web server.

| Network | Transport |
|---|---|
| IRC | TCP or TLS socket. Sends its own `PING` after 3 minutes of silence and reconnects if nothing comes back. |
| Telegram | Bot API long polling (`getUpdates`, 25 s timeout). Only `message` updates are requested. |
| Matrix | Client-server API `/sync` long polling (30 s timeout). |
| Slack | Socket Mode websocket (`apps.connections.open`). Sends are done with the Web API. |

### From chat message to action

```
chat message
  └─ client turns it into a message object (network, channel, user, text, …)
       └─ dispatcher logs it:  <network> -> <channel> -> <nick>: <text>
            └─ every trigger whose pattern matches and whose level/network fit runs
                 ├─ !del, !help, !link, … (commands)
                 ├─ link to your own site  → item info reply
                 └─ any other link / !w    → upload parser
```

1. The client receives a message and builds a message object: network name, channel name and id, the sender (nick, username, account, prefix), the text, and for Telegram and Matrix any attached or replied-to file.
2. The dispatcher writes the message to the log at info level. **Every message in every channel the bot is in is logged**, not only commands. Keep that in mind for your privacy policy.
3. On Matrix, the reply quote (`> <@user:server> …` lines) is stripped from the text first, so a reply that says `!w -sfw -t a,b,c` is seen as exactly that.
4. The text is split into a command (first word, with a leading `!`, `.` or `/` removed) and arguments (the remaining words).
5. Every trigger is checked. A trigger runs when all of these are true:
   - its regular expression matches the message text,
   - the message came from one of the networks the trigger is for,
   - the sender's level is at least the trigger's level.
6. All matching triggers run at the same time. A message that contains a link to your site **and** a link to YouTube gets an item-info reply and an upload.
7. If a trigger fails with an error, the error goes to the log and the bot replies `<trigger name>: An error occured.`

Telegram messages that carry a file (photo, video, audio, document) are an exception: they only go to the upload parser, never to the other triggers.

### What each client ignores

| Network | Ignored |
|---|---|
| IRC | Nothing is filtered. CTCP `VERSION` and `PING` are answered instead of being treated as messages. |
| Telegram | Messages older than 10 seconds (so a backlog after downtime is dropped), duplicates, and every update type other than `message` (no edited messages, no channel posts). |
| Matrix | The bot's own messages, messages older than 60 seconds, everything from the first sync after the server starts (reconnects resume where they left off), and every message type except `m.text`, `m.notice` and `m.emote`. Images and videos posted directly are not delivered; reply to them instead (see [Uploading from chat](#uploading-from-chat)). |
| Slack | Messages from bots, edits, deletions, joins and every other message subtype. |

## Setting up each network

### IRC

```yaml
  - type: irc
    enabled: true
    network: libera          # label; stored with uploads and appended to user prefixes
    host: irc.libera.chat
    port: 6697
    ssl: true
    selfSigned: false
    sasl: true
    nickname: f0ckbot
    username: f0ckbot        # also the SASL account name
    password: "secret"
    realname: f0ckm bot
    channels:
      - "#f0ckm"
      - "#f0ckm-w0bm"
```

| Key | Default if missing | Notes |
|---|---|---|
| `network` | `test` | Free-form label. Shows up in the log, in `usernetwork` of uploaded items, and at the end of IRC user prefixes. |
| `host` | `127.0.0.1` | |
| `port` | `6667` | |
| `ssl` | `false` | TLS with the built-in web PKI root store. |
| `selfSigned` | `false` | `true` accepts any certificate (self-signed, expired, wrong host). Signatures are still checked. |
| `sasl` | `false` | SASL PLAIN with `username` as both identities and `password`. If the server doesn't offer SASL, or SASL fails, the bot logs an error and continues without it. |
| `password` | empty | With `sasl: false`, a non-empty password is sent as server `PASS`. |
| `nickname`, `username`, `realname` | `test` | If the nick is taken during registration, `_` is appended until one is free. |
| `channels` | none | A list, or one comma-separated string. Joined after registration. |

Behaviour on IRC:

- **Invites:** when someone invites the bot to a channel it isn't in, it joins and says `Hi. Wurde von <nick> eingeladen.`
- **User cache:** on join the bot sends `WHO` for the channel, then `WHOIS` for its members in batches of 10. It also WHOISes users who join later and anyone who changes nick. The cache holds services account, host and channel modes. Entries are refreshed after 30 minutes.
- **CTCP:** `VERSION` gets a joke client name back (`AmIRC.1 (8 Bit) for Commodore Amiga 500` or `HexChat 0.72 [x86] / Windows 95c [500MHz]`). `PING` is echoed.
- **Private messages:** replies go to the sender.
- **Outgoing text:** messages with 5 or more lines are refused, so `!help` answers on one line here. Long lines are split into 400-byte chunks. CR and NUL characters are removed so message text can't inject IRC commands.

### Telegram

```yaml
  - type: tg
    enabled: true
    token: "123456789:AA..."   # from @BotFather
    pollrate: 1001             # ms; pause after a failed poll
```

1. Create a bot with [@BotFather](https://t.me/BotFather) (`/newbot`) and copy the token.
2. **Turn privacy mode off** (`/setprivacy` → your bot → `Disable`), or make the bot a group admin. With privacy mode on, Telegram only passes `/commands` to bots in groups, and the f0ckm commands start with `!`. After changing it, remove the bot from the group and add it again.
3. Add the bot to your groups, or let people message it directly.
4. Make sure no webhook is set for the bot. Telegram refuses long polling while a webhook is active (`Conflict: can't use getUpdates method while webhook is active`). Only one process may poll a token at a time, so don't run two f0ckm instances with the same token.

| Key | Notes |
|---|---|
| `token` | Bot token. Also used by the admin sticker-pack import (`/api/v2/admin/sticker-packs`), even when `enabled` is `false`. With an empty token the client logs `[tg] no token configured` and stops. |
| `pollrate` | Milliseconds to wait after a failed poll before retrying (at least the reconnect backoff, so 5 s or more). Polling itself is long polling, not a timer. Default 1000. |

Behaviour on Telegram:

- `enabled: true` also shows the **Linked accounts** section on `/settings`.
- **Files:** a message with a photo (largest size), video, audio or document gets its file URL resolved through `getFile`, and its caption is used as the message text. The Bot API only serves files up to **20 MB**; bigger files can't be uploaded from Telegram.
- **Albums:** when the first message of a media group has `!w` in its caption, the other files of the same group are uploaded too.
- **Progress message:** uploads show `[charging my lazor] downloading` (sent without notification). It is edited to the error text if the upload fails, and deleted when it succeeds.
- **Outgoing text:** sent as HTML. Messages longer than 2048 characters (UTF-16 units) are not sent. Replies are threaded to the message that triggered them.
- The channel name of a private chat is empty. Group messages carry the group title.

### Matrix

```yaml
  - type: matrix
    enabled: true
    baseUrl: https://matrix.example.org
    token: "syt_..."               # access token of the bot account
    userId: "@f0ckbot:example.org"
    channels:
      - "!AbCdEf:example.org"      # room id or alias
      - "#f0ckm:example.org"
    upload_channel_id: "!AbCdEf:example.org"
    notification_channel_id: "!GhIjKl:example.org"
```

1. Register an account for the bot on your homeserver.
2. Get an access token for it, for example in Element under *Settings → Help & About → Access Token*, or with a `POST /_matrix/client/v3/login`. Log out of Element afterwards **without** signing out that session, or the token is revoked.
3. Invite the bot to the rooms (for private rooms) and list them under `channels`. The bot joins them at startup. It does **not** accept invites by itself.
4. Don't use end-to-end encrypted rooms. The client has no E2EE support and can't read encrypted messages.

| Key | Notes |
|---|---|
| `baseUrl` | Homeserver URL. Default `https://matrix.org`. |
| `token` | Access token. With an empty token the client logs `[Matrix] no token configured` and stops. |
| `userId` | The bot's Matrix ID. Replaced at login by what the server reports (`whoami`). |
| `channels` | Rooms to join at startup (room IDs or aliases). Join failures are logged and skipped. |
| `upload_channel_id` | If set, uploads from Matrix are only accepted in this room (room ID, `!…:server`). Anyone there may `!w` anyone else's message. |
| `notification_channel_id` | Room that gets `<user> uploaded a new item <url>` for new public items. See [Notifications to chat](#notifications-to-chat). |

Behaviour on Matrix:

- `enabled: true` also shows the **Linked accounts** section on `/settings`.
- The bot keeps a cache of room names (from `m.room.name`, else the canonical alias, else `Room`), member display names, and the last 100 messages per room. Replies are resolved from that cache, or fetched from the server if they're older.
- **Files:** posting a file does nothing by itself. Reply to the file with `!w …` and the bot downloads it through the authenticated media API (`/_matrix/client/v1/media/download`, then the legacy `/_matrix/media/v3/download`), up to the size limit.
- **DMs:** `!link` and `!invite` answers are sent privately. Each one creates a new direct room and invites you to it.
- **Outgoing text:** `*italic*` and `**bold**` are turned into HTML. The text is HTML-escaped first, so user-supplied text can't inject markup. On rate limiting the request is retried once after the delay the server asks for (at most 30 s).

### Slack

```yaml
  - type: slack
    enabled: true
    token: "xoxb-..."      # bot token
    appToken: "xapp-..."   # app-level token for Socket Mode
```

The old RTM API is retired, so the bot uses Socket Mode. It needs no public URL.

1. Create an app at <https://api.slack.com/apps>.
2. *Socket Mode*: enable it, and create an app-level token with the `connections:write` scope. That is `appToken`.
3. *OAuth & Permissions* → bot token scopes: `chat:write`, `channels:read`, `users:read`. Add `groups:read` if the bot should see private channel names.
4. *Event Subscriptions*: enable, and subscribe to the bot events `message.channels` and `message.groups` (add `message.im` for direct messages).
5. Install the app to the workspace. The bot user OAuth token is `token`.
6. Invite the bot into channels with `/invite @yourbot`.

Both tokens are required. If one is missing, the client logs `[slack] token and appToken (Socket Mode) are required` and stops.

Behaviour on Slack:

- Channel names (`conversations.info`) and user names (`users.info`) are looked up once and cached. If a lookup fails, the raw ID is used. The channel name has no `#`.
- The user's `account` is the Slack user name, `nick` is the real name.
- Every Socket Mode envelope is acknowledged immediately.
- **Outgoing text:** messages with more than one line are sent inside a code block. Messages over 40,000 characters are not sent.

### Discord (webhook only)

There is no Discord bot. You can get an upload notice in a Discord channel through a webhook:

```yaml
  - type: discord
    enabled: false        # keep false; there is no client to start
    webhook_url: "https://discord.com/api/webhooks/..."
```

`enabled` is not checked for the webhook. Setting it to `true` only adds a `not supported client: discord` line to the log. When the webhook fires is described under [Notifications to chat](#notifications-to-chat).

The website also has `/api/v2/settings/discord/*` endpoints that create link tokens and list or remove `discord` aliases, for an external Discord bot to use. Nothing in f0ckm itself redeems them.

## Uploading from chat

The upload parser is the main feature. It takes links (and, on Telegram and Matrix, files) from chat, downloads them, runs the usual checks and adds an item to the site.

### When an upload is triggered

The parser looks at every message that contains a link or starts with the trigger word (`main.trigger`, default `!w`; `!w0bm` works too). Links to your own site (anything containing `main.url.domain`) are never uploaded. A message containing `!i` or `!ignore` is skipped entirely, so you can share a link in an upload channel without uploading it.

Whether it actually uploads depends on the network:

| Network | Uploads | Rating and tags | Account link |
|---|---|---|---|
| IRC | Every link posted in a channel whose name contains `main.upload_channel_keyword` (default `w0bm`, case-insensitive). Anywhere else, only with `!w <link>`. | Same rules as a web upload (see [Required rating and tags](#required-rating-and-tags)). Tags only after `-t`. | Not used. The item is stored under the IRC nick. |
| Slack | Every link in a channel whose name contains `main.upload_channel_keyword`. Anywhere else, only with `!w <link>`. | Not supported. Items arrive untagged. | Not used. Stored under the Slack real name. |
| Telegram | Only with `!w`: in the message text, in a file's caption, or as a reply to a message with a file or links. Also **any forwarded message** with links or a file, and the remaining files of an album started with `!w`. | With `!w`: same rules as a web upload. Forwarded messages and the rest of an album are uploaded without tags. | Required for `!w`. Forwarded messages from unlinked users are uploaded under their Telegram username. |
| Matrix | Only with `!w`: with links in the same message, or as a reply to a message with a file or links. Only in `upload_channel_id` if that is set. | Same rules as a web upload. | Required. |

More rules for Matrix replies: outside the upload room (that is, when `upload_channel_id` is empty), you can only `!w` your own messages. Users with a level above 10 can `!w` anyone's message. In the upload room anyone may `!w` any message.

`main.upload_channel_keyword` has no effect on Telegram and Matrix.

### Required rating and tags

Chat uploads on IRC, Telegram and Matrix follow the same rules as an upload on the website:

| Site config | Rating (`-sfw` / `-nsfw` / `-nsfl`) | Tags |
|---|---|---|
| Normal | required | at least `min_tags` (admin setting) |
| `websrv.shitpost_mode: true` | required only with `websrv.shitpost_require_rating: true` | at least `websrv.shitpost_min_tags` |

- The rules are read for every message, so changes in the admin panel or `config.yaml` apply at once.
- On IRC they apply to every upload, including links in upload channels. With no requirement left (shitpost mode, no rating or tag minimum), a plain link uploads as before.
- They don't apply to Slack uploads or to Telegram forwards and the rest of an album, which arrive untagged.
- `sfw`, `nsfw` and `nsfl` written as tags don't count as tags. The rating comes only from the flag.
- `!help` shows the current requirements.

### The `!w` command

```
!w -sfw -t tag one, tag two, tag three
!w https://example.com/video.mp4 -nsfw -t cats, funny, loop
https://example.com/video.mp4 -sfw -t cats, loop        (IRC upload channel)
```

- At most one rating: `-sfw`, `-nsfw`, or `-nsfl` when `enable_nsfl` is on. The rating tag is `sfw` (ID 1), `nsfw` (ID 2), or the tag `nsfl_tag_id` points to (default 3), like on the website.
- Tags go after `-t`, separated by commas. Spaces inside a tag are kept (`tag one` is one tag). Duplicates are dropped.
- Telegram and Matrix: without `-t`, everything left after removing links, the trigger and the rating flag is read as the comma-separated tag list.
- IRC: tags are only read after `-t`, so the rest of a chat line never becomes tags.
- New tags are created. All tags, including the rating tag, are assigned in the name of the linked website user. IRC users have no website account, so their tags are assigned as user ID 1.
- On IRC, add `!i` to a message to share a link in an upload channel without uploading it or getting a usage answer.

Errors the bot answers with (the usage part shows the current requirements):

| Message | Cause |
|---|---|
| `!w -sfw/-nsfw -t tag1, tag2 (rating and at least 3 tags required)` | Neither a rating nor tags given, but something is required. Works as a usage hint. On IRC it includes `<url>`; with NSFL on it lists `-sfw/-nsfw/-nsfl`. |
| `pick one: -sfw or -nsfw, not both` | More than one rating flag. With NSFL on: `pick one: -sfw, -nsfw or -nsfl`. |
| `NSFL mode is currently disabled` | `-nsfl` while `enable_nsfl` is off. |
| `missing rating: …` | Tags but no rating, and a rating is required. |
| `at least N tags required (got M): …` | Too few tags. |
| `You must link your account to use this command. Go to <site>/settings …` | No linked website account (see [Linking chat accounts](#linking-chat-accounts)). |
| `You can only !w your own messages in this room.` | Matrix reply to someone else's message outside the upload room. |

On Slack, `!w <link>` only forces the upload. Rating and tag flags are ignored.

### What happens during an upload

Each link in the message is handled in order. The first failure stops the rest; a repost does not.

1. **Repost by link:** if an item with the same source URL exists, the bot replies `repost motherf0cker (link): <url>` and moves on to the next link.
   - **YouTube links** stop here unless `main.bot_youtube_download` is `true`: they become an embedded YouTube item (`video/youtube`), the same as a YouTube link in the web upload. Nothing is downloaded and yt-dlp is not run. Rating, tags, comment subscription, thumbnails, approval queue and notifications work as below. The bot replies `youtube | link: <url>` (with `[approval pending] ` in front under manual approval). A video that is already embedded counts as a repost, also when linked through `youtu.be`. When `websrv.enable_youtube_upload` is `false` the bot replies `youtube embeds are disabled` and skips the link.
2. **Type probe:** yt-dlp reads the metadata (`--dump-json`, 3 minute timeout). If that fails, a `HEAD` request with curl reads the `Content-Type`. The extension must be one of the values in `mimes`. Matrix files use the mimetype from the event, or the file name.
3. **Download** to `tmp/`, limited to `main.maxfilesize`, 150 MiB if unset (users with level above 50: times `main.adminmultiplier`):
   - yt-dlp, best video up to 1080p plus best audio, merged to MP4, 30 minute timeout.
   - YouTube links (only with `main.bot_youtube_download: true`) use only the first item of a playlist.
   - YouTube, Imgur, Instagram and 4chan go through `main.socks` if it is set. Everything else goes through the SSRF guard, so links to private or local addresses are refused.
   - Pornhub gets a desktop user agent and referer.
   - Imgur falls back to a plain curl download if yt-dlp fails.
   - Matrix files are downloaded with the bot's access token.
   - Only files that yt-dlp wrote inside the `tmp/` directory are accepted.
4. **Size check** against the same limit.
5. **Conversion:** Matroska is remuxed to MP4, MPEG video is transcoded to H.264 MP4, `.opus` is remuxed to Ogg.
6. **Type check:** the real type (from `file --mime-type`) must be in `mimes` and allowed by `allowedMimes`.
7. **Repost by content:** same SHA-256 checksum, or a perceptual-hash match with an existing item. The bot replies `repost motherf0cker (checksum): <url>`.
8. **Insert:** the file goes to the public folder, or to the pending folder when the admin setting **manual approval** is on. The item stores the source link (empty for Telegram and Matrix files), the uploader name (linked website user, else the chat nick), the channel and the network.
9. **Tags:** the rating and tags from `!w`, if any.
10. **Comment subscription:** a linked website user is subscribed to the new item's comments (when `enable_comments` is on).
11. **Thumbnails:** normal and blurred. If that fails, a placeholder is used.
12. **Notify:** with manual approval, admins and moderators get an "approval pending" notification. Otherwise the item is pushed to open pages (the `new_item` live event, the same as a web upload, so the main page shows it without a reload) and the Matrix notification room gets `<user> uploaded a new video <url>`.

Bot uploads skip the `trusted_uploads` rule: they go to the queue only when manual approval is on for everyone.

### Bot replies

| Reply | Meaning |
|---|---|
| `[charging my lazor] downloading` | Download started. |
| `size: 12.3 MB \| speed: 8.42 Mbit/s \| link: <url>` | Done. Prefixed with `[approval pending]` when the item waits in the queue. |
| `repost motherf0cker (link): <url>` / `(checksum): <url>` | Already on the site. |
| `too large lol` / `too large lol. (size / limit)` | Over the size limit. |
| `lol, go f0ck yourself (mime schmime: <ext> for <link>)` | The probe found no allowed file type. |
| `lol, go f0ck yourself (<mime>)` / `(blocked type: <mime>)` | The downloaded file's type isn't in `mimes` / not allowed by `allowedMimes`. |
| `Matrix download failed: …` | Matrix media download failed. |
| `Could not resolve the replied-to file. It may be too large (>20MB) for the Telegram Bot API.` | Telegram reply to a file that `getFile` can't serve. |
| `something went wrong lol` | Any other error. Details are in the log under `[PARSER]`. |

## Commands

The level column is the minimum level from `admins` (see [Permissions and levels](#permissions-and-levels)). Below that level a command is ignored silently and not listed by `!help`. Commands are matched case-insensitively and must start at the beginning of the message unless noted.

Wherever a command takes an item, you can give its numeric ID or its 11-character slug. Every link the bot posts (upload replies, repost answers, item info, `!tags show`, Matrix and Discord notices) uses the slug when `enable_item_slugs` is on and the item has one, and the ID otherwise, the same as the website's own links.

| Command | Level | Networks | What it does |
|---|---|---|---|
| `!w …` / `!w0bm …` | 0 | all | Upload. See [Uploading from chat](#uploading-from-chat). The word is `main.trigger`. |
| *(link to your site)* | 0 | all | Item info. Matches anywhere in the message. |
| `!help` | 0 | all | Lists the commands you can use. One line on IRC, a code block elsewhere. |
| `!self` | 0 | all | Shows your chat identity as JSON: `prefix`, `nick`, `username`, `account`, `hostname`. |
| `!level <name>` | 0 | all | Shows the level of a user from the bot's user cache: `{"level":100,"verified":true}`. |
| `!link <token>` | 0 | Telegram, Matrix | Links your chat account to a website account. See [Linking chat accounts](#linking-chat-accounts). |
| `!invite` | 0 | Matrix | Sends you a registration invite token by DM. |
| `!del <item> [<item> …]` / `!rm …` | 100 | all | Deletes items. |
| `!recover <item> [<item> …]` | 100 | all | Restores deleted items. |
| `!tags show <item>` | 100 | all | Lists an item's tags. |
| `!thumb <item> [<item> …]` | 100 | all | Regenerates thumbnails. |
| `!f0ck <subcommand>` | 100 | all | Server maintenance. |

### Item info (links to your site)

When a message contains a link to your site, the bot answers with the item's ID or link, rating, uploader, size, type and upload date:

```
https://example.com/AbC_dEf-123 - sfw - user: alice - ~4.2 MB - video/mp4 - Mon Nov 02 2026 12:34:56
```

On IRC the rating is coloured (green `sfw`, red `nsfw`, brown otherwise); on Matrix it is bold and coloured. Items without a rating tag show `untagged`.

Recognised URL forms (host from `main.url.regex`, or the escaped `main.url.domain` if that's empty):

- `/<item>`, where `<item>` is the numeric ID or the 11-character slug
- `/video/<item>`, `/image/<item>`, `/audio/<item>`
- `/tag/<tag>/<item>`, `/user/<name>/<item>`, `/user/<name>/favs/<item>`, `/h/<hall>/<item>`
- `/b/<8 chars>.<ext>` (direct file links: jpg, webm, gif, mp4, png, mov, mp3, ogg, flac)

An unknown ID or slug gets `no f0cks given! lol D:`.

### `!del` / `!rm`

Level 100: chat admins only, like on the website, where only admins and moderators delete items. Uploaders can't delete their own uploads from chat. IRC nicks aren't authenticated, so "same nick" is no proof of who uploaded something.

Deletes one or more active items by ID or slug (IDs 0 and 1 are never touched). Each item is marked deleted, and its file, thumbnail and cover art move to the `deleted/` folders. If other items share the file through repost symlinks, one of them takes over the file.

Answers: `f0ck <item>: f0ck not found` per item, and at the end `deleted 2/3 f0cks (12,AbC_dEf-123)`.

### `!recover`

Level 100. Moves the files of deleted items (by ID or slug) back from `deleted/` and makes the items active again. Answer: `recovered 1/1 f0cks (12)`.

### `!tags show <item>`

Level 100. `item <url> is tagged as: sfw, cats, loop`, or `item <url> has no tags!`.

### `!thumb <item> …`

Level 100. Regenerates the thumbnail of each active item. Answer: `thumbnails: 2/2 (12,13)`.

### `!f0ck <subcommand>`

Level 100.

| Subcommand | Answer |
|---|---|
| `stats` | Number and total size of files in the media, thumbnail and cover art folders. |
| `limit` | Upload size limit for normal users and for admins (`maxfilesize` × `adminmultiplier`). |
| `status` | Item counts: tagged, untagged, sfw, nsfw, total. |
| `thumb` | Three numbers: items without a thumbnail file, total items, thumbnail files. |
| `clearTmp` | Deletes all files in `tmp/` (except `.empty`). |
| `uptime` | Runs `sudo -n systemctl status f0ck` and shows the "Active:" line. |
| `restart` | Runs `sudo -n systemctl restart f0ck`. |
| `help` | Lists the subcommands. |

`uptime` and `restart` only work on a bare-metal install with a systemd unit named `f0ck` and passwordless sudo for those commands. In Docker they do nothing useful.

### `!invite` (Matrix)

Creates a registration invite token for your Matrix account and sends it by DM together with the link `<site>/register?token=<TOKEN>`. Each Matrix account gets **one** token. A second `!invite` answers `You have already generated an invite token.` An unused token expires after 7 days and is deleted, after which `!invite` hands out a new one. The command doesn't check `open_registration` or the invite settings.

### `!level <name>` and `!self`

`!self` is the easiest way to find the prefix to put into `admins`. `!level` looks the name up in the bot's user cache: the IRC nick, the Telegram username (or first name for users without one), or the Slack user ID. On Matrix there is no cache, so it always reports level 0.

## Linking chat accounts

On Telegram and Matrix, `!w` needs a website account. Linking connects a chat account to a website profile. One chat account can be linked to only one website profile; a website profile can have several chat accounts.

The **Linked accounts** section on `/settings` appears for registered (not anonymous) users when a `tg` or `matrix` client is enabled.

1. On `/settings`, click **Generate token** (`POST /api/v2/settings/link/token`). The token is valid for 10 minutes and works once.
2. Send it to the bot **in a direct message**:
   - Telegram: `!link <TOKEN>`
   - Matrix: `!link <TOKEN>`. Or send `!link` alone (in any room): the bot opens a DM with you and asks for the token, and you paste the bare token there.
3. The bot answers `Successfully linked … to your website profile!`. The account shows up under *Active links* on `/settings`, where it can also be removed.

Send the token privately. Whoever sends it first gets linked, so a token posted in a public room can be used by someone else to link **their** chat account to **your** profile and upload in your name.

Answers: `Invalid or expired token`, `already linked to your website profile`, `already linked to a different website profile`.

What a link stores: the Telegram numeric user ID, or the Matrix user ID (`@name:server`, compared case-insensitively). Uploads by a linked account are stored under the website user name, their tags are assigned by that user, and that user is subscribed to the item's comments.

## Permissions and levels

Chat permissions don't come from the website. They come from the `admins` list in `config.yaml`:

```yaml
admins:
  - prefix: "alice!~alice@user/alice@libera"   # IRC
    level: 100
  - prefix: "alice!123456789@Telegram"          # Telegram
    level: 100
  - prefix: "@alice:example.org!@alice:example.org"  # Matrix
    level: 100
  - prefix: "alice!U0123ABCD@Slack"             # Slack
    level: 20
```

The prefix must match **exactly**. Users not in the list have level 0. The prefix formats are:

| Network | Prefix |
|---|---|
| IRC | `nick!user@host@<network>`, where `<network>` is the client's `network` key. A different nick or host gives a different prefix, so use a services cloak or vhost. |
| Telegram | `username!numericid@Telegram` (`undefined!numericid@Telegram` for users without a username). |
| Matrix | `@user:server!@user:server` |
| Slack | `username!USERID@Slack` |

Send `!self` to see your exact prefix. The list is read on every message, so changes to `admins` apply without a restart.

What the levels unlock:

| Level | Unlocks |
|---|---|
| above 10 | Matrix: `!w` other people's messages outside the upload room. |
| above 50 | Uploads up to `main.maxfilesize` × `main.adminmultiplier`. |
| 100 or more | `!del`, `!recover`, `!tags show`, `!thumb`, `!f0ck`. |

Website admins and moderators are managed in the database and have no effect in chat.

## Notifications to chat

| Event | Matrix (`notification_channel_id`) | Discord (`webhook_url`) |
|---|---|---|
| Website upload, public, no approval needed | `<user> uploaded a new item <url>` | `<user> uploaded a new <image\|video\|audio\|…>: <url>` |
| Website upload, public, waiting for approval | — | Same message as above, sent right away |
| URL upload, public, no approval needed | `<user> uploaded a new item <url>` | — |
| Rehost (external viewer), no approval needed | `<user> uploaded a new item <url>` | — |
| Moderator approves a public item | `<user> uploaded a new video <url>` | Same text |
| Chat (bot) upload, no approval needed | `<user> uploaded a new video <url>` | — |

`<url>` is the item link: `<main.url.full>/<slug>` with `enable_item_slugs` on, else `<main.url.full>/<id>`. "Public" means upload visibility 0. Unlisted and private uploads never notify. An item that goes through the approval queue can reach Discord twice: once at upload, once at approval.

## Message formatting

The bot writes its replies with simple tags. Each client converts them:

| Tag | IRC | Telegram | Matrix | Slack |
|---|---|---|---|---|
| `[b]…[/b]` | bold (`^B`) | `<b>` | `**…**` → `<b>` | `*…*` |
| `[i]…[/i]` | italic (`^]`) | `<i>` | `*…*` → `<i>` | `_…_` |
| `[color=red]…[/color]` | mIRC colour (white, black, navy, green, red, brown, purple, orange, yellow, lightgreen, teal, cyan, blue, magenta, gray, lightgray) | colour dropped | colour dropped | colour dropped |
| `[pre]…[/pre]` | kept as text | `<pre>` | kept as text | kept as text |
| `[s]…[/s]` | kept as text | kept as text | kept as text | `~…~` |

Telegram replies are HTML-escaped before the tags are converted. Matrix replies are HTML-escaped before `*`/`**` are converted.

## Limits and filters

| Limit | Value |
|---|---|
| Ignored if older than | Telegram 10 s, Matrix 60 s |
| Outgoing message length | IRC: under 5 lines, split into 400-byte chunks. Telegram: 2048 characters. Slack: 40,000 characters. |
| Upload size | `main.maxfilesize` (150 MiB if missing or 0); above level 50 × `main.adminmultiplier`. |
| Telegram file size | 20 MB (Bot API limit) |
| yt-dlp timeouts | 3 min metadata probe, 30 min download |
| Video quality | up to 1080p |
| Link token lifetime | 10 minutes, single use |
| Reconnect delay | 5 s doubling up to 5 min |

## Related config keys

| Key | Used for |
|---|---|
| `clients` | The client list. See [Configuration](Configuration#clients). |
| `admins` | Chat permission levels. |
| `main.trigger` | Upload command word (default `!w`). |
| `main.upload_channel_keyword` | IRC/Slack channels whose links are uploaded automatically (default `w0bm`; on IRC only with the required rating and tags). |
| `main.url.full` | Links in replies. `http://` is rewritten to `https://` in item info replies. |
| `enable_item_slugs` | Links use the item slug instead of the ID. |
| `main.url.domain` | Links to this domain are never uploaded. |
| `main.url.regex` | Recognising links to your own site for item info. |
| `main.maxfilesize`, `main.adminmultiplier` | Upload size limit. |
| `main.socks` | Proxy for YouTube, Imgur, Instagram and 4chan downloads. |
| `main.bot_youtube_download` | `true`: YouTube links are downloaded with yt-dlp. Default `false`: they become YouTube embeds like in the web upload. |
| `websrv.enable_youtube_upload` | `false` turns off YouTube embeds, so the bot skips YouTube links unless `main.bot_youtube_download` is on. |
| `mimes`, `allowedMimes` | Accepted file types. |
| `enable_comments` | Subscribing linked uploaders to comments. |
| Admin settings `manual_approval`, `min_tags` | Approval queue for bot uploads, minimum tags. |
| `websrv.shitpost_mode`, `websrv.shitpost_require_rating`, `websrv.shitpost_min_tags` | Rating and tag requirements in shitpost mode. |
| `enable_nsfl`, `nsfl_tag_id` | Whether `-nsfl` is accepted, and its rating tag. |

## Troubleshooting

**Nothing happens at all.** Check the log for `[BOT] starting …` and `ready`/`connected`. If neither appears, the entry isn't `enabled: true`, the type is misspelled, or you didn't restart. Every received message is logged as `<network> -> <channel> -> <nick>: <text>`. If your message isn't there, the bot never got it.

**Telegram bot ignores `!w` in a group.** Privacy mode is on. Disable it with @BotFather and re-add the bot to the group.

**Telegram: `Conflict: terminated by other getUpdates request` or `webhook is active`.** Another process uses the same token, or a webhook is set. Remove the webhook (`deleteWebhook`) or stop the other instance.

**Matrix bot doesn't react in a room.** The room is encrypted, the bot isn't joined (check `[Matrix] Failed to join room`), or `upload_channel_id` points to another room (for uploads only).

**Matrix: posting a video does nothing.** Expected. Reply to it with `!w -sfw -t …`.

**IRC/Slack: links aren't uploaded.** The channel name has to contain `main.upload_channel_keyword`. Otherwise use `!w <link>`. On IRC the message also needs what the site requires (see [Required rating and tags](#required-rating-and-tags)).

**Every upload says "too large".** Compare the file with `!f0ck limit`. The limit is `main.maxfilesize` (150 MiB when unset), times `main.adminmultiplier` above level 50.

**Commands for level 100 don't work.** Send `!self` and compare the prefix character by character with your `admins` entry. On IRC, a changed host or nick breaks the match.

**`!f0ck uptime` / `restart` do nothing.** They need systemd, a unit named `f0ck` and passwordless sudo.
