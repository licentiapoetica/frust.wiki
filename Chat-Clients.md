# Chat clients (bots)

f0ckm can connect to chat networks as a bot. The bot lets people post links and files from a chat to the site, answers with item info when someone pastes a link to your site, links chat accounts to website profiles, and gives admins a few maintenance commands. It can also post a message to a chat room when a new item goes public.

Four networks are supported: **IRC**, **Telegram**, **Matrix** and **Discord**. For upload notices alone, Discord also works with a webhook and no bot.

Everything is set in the admin panel under **Admin → Chat bots** (`/admin/chatbots`).

The bots run inside the f0ckm server process (`server/src/bot/`). There is no separate service to install.

## Contents

- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Setting up each network](#setting-up-each-network)
  - [IRC](#irc)
  - [Telegram](#telegram)
  - [Matrix](#matrix)
  - [Discord](#discord)
  - [Settings every bot has](#settings-every-bot-has)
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
- [Related settings](#related-settings)
- [Troubleshooting](#troubleshooting)

## Quick start

1. Open `/admin/chatbots` and add a bot with **+ IRC**, **+ Telegram**, **+ Matrix** or **+ Discord**. It starts switched off.
2. Fill in its fields (see [Setting up each network](#setting-up-each-network)), switch it on and click **Save** at the bottom of that bot's box. Each box has its own Save button.
3. The line under the bot's name shows how it is doing: *Connecting*, *Connected as …*, or why it can't connect.
4. Check that `main.url.full`, `main.url.domain` and `main.url.regex` are set in `config.yaml`. The bots use them for links.
5. In a chat the bot is in, send `!self`. The answer contains your `prefix`. Enter it under **Bot admins** on the same page to give yourself a level (see [Permissions and levels](#permissions-and-levels)).

A saved change applies at once, without a server restart. A bot reconnects only when something about its connection changed.

### Coming from config.yaml

Bots used to be the lists `clients` and `admins` in `config.yaml`. They are taken over once, at the first start of a version with the page. From then on the page decides and the two keys in the file are ignored. Tokens and passwords are then stored in the database, and so in its backups. The page and the audit log never show them.

## How it works

### Starting and changing bots

Every bot that is switched on gets its own background task. When the settings change, bots that were switched off or removed stop, new ones start, and one whose connection changed starts again.

There can be up to 20 bots, also several of the same type, for example two IRC networks. There can be only one Discord bot; it can be in any number of servers. What the web side reads from "the" bot of a type (upload and notice channel, the Telegram token for sticker imports) comes from the first one that is switched on.

### The console

**Console** on `/admin/chatbots` writes a message as one of the connected bots: to a channel or room it is in, a recent Telegram chat, or anyone else by nick or id. `/me text` sends an action. The audit log keeps who wrote what where; of private messages on IRC only the receiver.

### Connection and reconnects

Each client keeps itself connected. When a connection fails or drops, it waits and tries again: 5 s, 10 s, 20 s, and so on, doubling up to 5 minutes. The wait resets after a successful connection. A broken chat connection never stops or slows the web server.

| Network | Transport |
|---|---|
| IRC | TCP or TLS socket. Sends its own `PING` after 3 minutes of silence and reconnects if nothing comes back. |
| Telegram | Bot API long polling (`getUpdates`, 25 s timeout). Only `message` updates are requested. |
| Matrix | Client-server API `/sync` long polling (30 s timeout). |
| Discord | Gateway v10 (WebSocket) for incoming messages, REST for everything it sends. A dropped connection is resumed where it was, so nothing is missed. |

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

1. The client receives a message and builds a message object: network name, channel name and id, the sender (nick, username, account, prefix), the text, and any attached or replied-to file (not on IRC).
2. The dispatcher writes the message to the log at info level. **Every message in every channel the bot is in is logged**, not only commands. Keep that in mind for your privacy policy.
3. On Matrix, the reply quote (`> <@user:server> …` lines) is stripped from the text first, so a reply that says `!w -sfw -t a,b,c` is seen as exactly that.
4. The text is split into a command (first word, with a leading `!`, `.` or `/` removed) and arguments (the remaining words).
5. Every trigger is checked. A trigger runs when all of these are true:
   - its regular expression matches the message text,
   - the message came from one of the networks the trigger is for,
   - the sender's level is at least the trigger's level. On IRC, commands above level 0 also need the sender to be logged in to NickServ right now.
6. All matching triggers run at the same time. A message that contains a link to your site **and** a link to YouTube gets an item-info reply and an upload.
7. If a trigger fails with an error, the error goes to the log and the bot replies `<trigger name>: An error occured.`

Telegram messages that carry a file (photo, video, audio, document) are an exception: they only go to the upload parser, never to the other triggers.

### What each client ignores

| Network | Ignored |
|---|---|
| IRC | Nothing is filtered. CTCP `VERSION` and `PING` are answered instead of being treated as messages. |
| Telegram | Messages older than 10 seconds (so a backlog after downtime is dropped), duplicates, and every update type other than `message` (no edited messages, no channel posts). |
| Matrix | The bot's own messages, messages older than 60 seconds, everything from the first sync after the server starts (reconnects resume where they left off), and every message type except `m.text`, `m.notice` and `m.emote`. Images and videos posted directly are not delivered; reply to them instead (see [Uploading from chat](#uploading-from-chat)). |
| Discord | Messages of bots and webhooks, messages older than 60 seconds, edits, and everything that isn't an ordinary message or a reply. |

## Setting up each network

### IRC

| Field | Notes |
|---|---|
| Network name | A name of your own. Shown in the log, in `usernetwork` of uploaded items and at the end of IRC prefixes. Linked accounts and bot admins belong to it: after changing it they have to be set up again. |
| Server, Port | Usually port 6697 with TLS, 6667 without. |
| TLS | Checked against the built-in web PKI root store. |
| Accept any certificate | For self-signed or expired certificates. Anyone in between could pose as the server. |
| Nick, User name, Real name | If the nick is taken, `_` is appended until one is free. User name and real name default to the nick. |
| Log in with SASL | SASL PLAIN with user name and password. If the server doesn't offer SASL, or it fails, the bot goes on without it and the status says so. |
| Password | With SASL the services account's. Without, it is sent as server `PASS`. |
| Channels | One per line. Joined after connecting. |

Behaviour on IRC:

- **Invites:** when someone invites the bot to a channel it isn't in, it joins and says `Hi. Wurde von <nick> eingeladen.`
- **User cache:** on join the bot sends `WHO` for the channel, then `WHOIS` for its members in batches of 10. It also WHOISes users who join later and anyone who changes nick. The cache holds services account, host and channel modes. Entries are refreshed after 30 minutes.
- **CTCP:** `VERSION` gets a joke client name back (`AmIRC.1 (8 Bit) for Commodore Amiga 500` or `HexChat 0.72 [x86] / Windows 95c [500MHz]`). `PING` is echoed.
- **Private messages:** replies go to the sender.
- **Outgoing text:** messages with 5 or more lines are refused, so `!help` answers on one line here. Long lines are split into 400-byte chunks. CR and NUL characters are removed so message text can't inject IRC commands.

### Telegram

1. Create a bot with [@BotFather](https://t.me/BotFather) (`/newbot`) and copy the token.
2. **Turn privacy mode off** (`/setprivacy` → your bot → `Disable`), or make the bot a group admin. With privacy mode on, Telegram only passes `/commands` to bots in groups, and the f0ckm commands start with `!`. After changing it, remove the bot from the group and add it again.
3. Add the bot to your groups, or let people message it directly.
4. Make sure no webhook is set for the bot. Telegram refuses long polling while a webhook is active (`Conflict: can't use getUpdates method while webhook is active`). Only one process may poll a token at a time, so don't run two f0ckm instances with the same token.

| Field | Notes |
|---|---|
| Bot token | Also used by the admin sticker-pack import, even while the bot is switched off. |

Behaviour on Telegram:

- **Files:** a message with a photo (largest size), video, audio or document gets its file URL resolved through `getFile`, and its caption is used as the message text. The Bot API only serves files up to **20 MB**; bigger files can't be uploaded from Telegram.
- **Albums:** when the first message of a media group has the upload command in its caption, the other files of the same group are uploaded too.
- **Progress message:** uploads show `[charging my lazor] downloading` (sent without notification). It is edited to the error text if the upload fails, and deleted when it succeeds.
- **Outgoing text:** sent as HTML. Messages longer than 2048 characters (UTF-16 units) are not sent. Replies are threaded to the message that triggered them.
- The channel name of a private chat is empty. Group messages carry the group title.

### Matrix

1. Register an account for the bot on your homeserver.
2. Get an access token for it, for example in Element under *Settings → Help & About → Access Token*, or with a `POST /_matrix/client/v3/login`. Log out of Element afterwards **without** signing out that session, or the token is revoked.
3. Invite the bot to the rooms (for private rooms) and list them under **Rooms**. The bot joins them after connecting. It does **not** accept invites by itself.
4. Don't use end-to-end encrypted rooms. The client has no E2EE support and can't read encrypted messages.

| Field | Notes |
|---|---|
| Homeserver | Like `https://matrix.org`. |
| Access token | Of the bot's own account. After changing the homeserver it has to be entered again. |
| Rooms | Room ids or aliases, one per line. A failed join shows in the status. |
| Upload room | If set, uploads from Matrix are only accepted in this room (its id, `!…:server`). Anyone there may upload anyone else's message. |
| Notice room | Gets a message for new public uploads, by its id. See [Notifications to chat](#notifications-to-chat). |

Behaviour on Matrix:

- The bot keeps a cache of room names (from `m.room.name`, else the canonical alias, else `Room`), member display names, and the last 100 messages per room. Replies are resolved from that cache, or fetched from the server if they're older.
- **Files:** posting a file does nothing by itself. Reply to the file with `!w …` and the bot downloads it through the authenticated media API (`/_matrix/client/v1/media/download`, then the legacy `/_matrix/media/v3/download`), up to the size limit.
- **DMs:** `!link` and `!invite` answers are sent privately. Each one creates a new direct room and invites you to it.
- **Outgoing text:** `*italic*` and `**bold**` are turned into HTML. The text is HTML-escaped first, so user-supplied text can't inject markup. On rate limiting the request is retried once after the delay the server asks for (at most 30 s).

### Discord

1. On [discord.com/developers/applications](https://discord.com/developers/applications) create an application, open **Bot**, click **Reset Token** and copy the token.
2. On the same page switch on **Message Content Intent** and save. Without it Discord refuses the connection, and the bot's status says so. It tries again every 5 minutes, or at once when you switch it off and on.
3. On `/admin/chatbots`, paste the token into the Discord box, switch the bot on and save.
4. While the bot is in no server, its status shows the link to add it. Open it, pick your server and click **Authorize** (you need *Manage Server* there). The link has this form:

   ```
   https://discord.com/oauth2/authorize?client_id=<APPLICATION ID>&scope=bot&permissions=274877975552
   ```

   The permissions are: see channels, write in channels and threads, read the message history.
5. For a private channel, add the bot or its role in that channel's permissions.

| Field | Notes |
|---|---|
| Bot token | Without it there is no bot, only the webhook. |
| Upload channel | If set, uploads are only accepted in this channel and its threads, and in direct messages. Anyone there may upload anyone else's message. |
| Notice channel | Gets a message for new public uploads from the bot. |
| Webhook | Announces new public uploads without a bot (channel settings → Integrations → Webhooks). With a notice channel set too, both announce. |

Channels are given by their id: switch on *Developer Mode* in Discord under Settings → Advanced, then right-click the channel → *Copy Channel ID*.

Behaviour on Discord:

- **Files:** attach them to the message with the upload command, or reply to a message that has some. Forwarded messages count too. Their addresses expire on Discord, so they aren't stored as the item's source.
- **Commands** are ordinary messages starting with `!`. There are no slash commands. `@bot !help` works like `!help`.
- **Progress message:** edited to the error text if the upload fails, deleted when it succeeds.
- **Pings:** the bot's messages ping nobody. Messages from the console ping the people named in them, never `@everyone`.
- **Outgoing text:** long answers are split into messages of 2000 characters, at most five. Replies are threaded to the message that triggered them.

### Settings every bot has

| Field | Default | Notes |
|---|---|---|
| Upload command | empty | This bot's own word for uploading: any single word up to 20 characters, like `!up`, `.w` or `yoink`. Not one of the other commands. One that starts with a letter or number has to be the first word of the message. Empty: the command for all bots under *Uploads from chat* (`main.trigger`, `!w`). |
| Only linked accounts upload | on | On: uploading needs a linked website account. Off: everyone can upload, see [Uploads without a linked account](#uploads-without-a-linked-account). |

This page writes `!w` for the upload command everywhere.

## Uploading from chat

The upload parser is the main feature. It takes links (and, except on IRC, files) from chat, downloads them, runs the usual checks and adds an item to the site.

### When an upload is triggered

The parser looks at every message that contains a link or starts with the bot's upload command (default `!w`; `!w0bm` works too). Links to your own site (anything containing `main.url.domain`) are never uploaded. A message containing `!i` or `!ignore` is skipped entirely, so you can share a link in an upload channel without uploading it.

Whether it actually uploads depends on the network:

| Network | Uploads | Rating and tags | Account link |
|---|---|---|---|
| IRC | Every link posted in a channel whose name contains `main.upload_channel_keyword` (default `w0bm`, case-insensitive). Anywhere else, only with `!w <link>`. | Same rules as a web upload (see [Required rating and tags](#required-rating-and-tags)). Tags only after `-t`. | Needed, and the nick has to be logged in to NickServ. |
| Telegram | Only with `!w`: in the message text, in a file's caption, or as a reply to a message with a file or links. Also **any forwarded message** with links or a file, and the remaining files of an album started with `!w`. | With `!w`: same rules as a web upload. Forwarded messages and the rest of an album are uploaded without tags. | Needed for `!w`. Forwarded messages follow their own setting, see below. |
| Matrix | Only with `!w`: with links in the same message, or as a reply to a message with a file or links. Only in the upload room if that is set. | Same rules as a web upload. | Needed. |
| Discord | Only with `!w`: with links or attached files in the same message, or as a reply to a message with a file or links. Only in the upload channel, its threads and direct messages if that is set. | Same rules as a web upload. | Needed. |

"Needed" means while **Only linked accounts upload** is on for that bot.

More rules for replies on Matrix and Discord: outside the upload room or channel, you can only upload your own messages. Users with a level above 10 can upload anyone's. In the upload room or channel, and in direct messages on Discord, anyone may upload any message.

`main.upload_channel_keyword` only has an effect on IRC.

**Messages forwarded to the Telegram bot** have a setting of their own under *Uploads from chat*: *anyone* (default; also people without a linked account, whatever that bot's switch says), *linked accounts*, or *off*.

### Uploads without a linked account

With **Only linked accounts upload** off, an upload by someone without a linked account carries the network and the chat name, like `discord:alice`, `tg:alice` or `irc:nick`, and belongs to no website account. People who linked theirs still upload as themselves. Before switching it off, consider:

- A banned member can unlink their chat account and upload without one.
- These uploads go live at once unless manual approval is on or the *trusted uploads* rule applies. Both count for chat names too.
- On IRC nobody has to be logged in to NickServ then, and anyone can take a nick, so `irc:nick` is no proof of who uploaded something.

### Required rating and tags

Chat uploads follow the same rules as an upload on the website:

| Site config | Rating (`-sfw` / `-nsfw` / `-nsfl`) | Tags |
|---|---|---|
| Normal | required | at least `min_tags` (admin setting) |
| `websrv.shitpost_mode: true` | required only with `websrv.shitpost_require_rating: true` | at least `websrv.shitpost_min_tags` |

- The rules are read for every message, so changes in the admin panel apply at once.
- On IRC they apply to every upload, including links in upload channels. With no requirement left (shitpost mode, no rating or tag minimum), a plain link uploads as before.
- They don't apply to Telegram forwards and the rest of an album, which arrive untagged.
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
- Telegram, Matrix and Discord: without `-t`, everything left after removing links, the trigger and the rating flag is read as the comma-separated tag list.
- IRC: tags are only read after `-t`, so the rest of a chat line never becomes tags.
- New tags are created. All tags, including the rating tag, are assigned in the name of the linked website user. Without a linked account they are assigned as user ID 1.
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
| `You can only !w your own messages in this room.` / `… in this channel.` | Reply to someone else's message outside the upload room (Matrix) or channel (Discord). |
| `…: with a link or a file, or as a reply to one` | Discord: `!w` without anything to upload. |
| `<nick>: you must be identified with NickServ …` / `… isn't linked to a website account …` | IRC, while a linked account is needed. |

### What happens during an upload

Each link in the message is handled in order. The first failure stops the rest; a repost does not.

1. **Repost by link:** if an item with the same source URL exists, the bot replies `repost motherf0cker (link): <url>` and moves on to the next link.
   - **YouTube links** stop here unless `main.bot_youtube_download` is `true`: they become an embedded YouTube item (`video/youtube`), the same as a YouTube link in the web upload. Nothing is downloaded and yt-dlp is not run. Rating, tags, comment subscription, thumbnails, approval queue and notifications work as below. The bot replies `youtube | link: <url>` (with `[approval pending] ` in front under manual approval). A video that is already embedded counts as a repost, also when linked through `youtu.be`. When `websrv.enable_youtube_upload` is `false` the bot replies `youtube embeds are disabled` and skips the link.
2. **Type probe:** yt-dlp reads the metadata (`--dump-json`, 3 minute timeout). If that fails, a `HEAD` request with curl reads the `Content-Type`. The extension must be one of the values in `mimes`. Matrix files use the mimetype from the event, or the file name. Discord files are judged by their content after the download.
3. **Download** to `tmp/`, limited to the site's upload size (the big one for linked accounts with the *upload large* permission and for bot admins above level 50):
   - yt-dlp, best video up to 1080p plus best audio, merged to MP4, 30 minute timeout.
   - YouTube links (only with `main.bot_youtube_download: true`) use only the first item of a playlist.
   - YouTube, Imgur, Instagram and 4chan go through `main.socks` if it is set. Everything else goes through the SSRF guard, so links to private or local addresses are refused.
   - Pornhub gets a desktop user agent and referer.
   - Imgur falls back to a plain curl download if yt-dlp fails.
   - Matrix files are downloaded with the bot's access token, Discord files straight from Discord's file server.
   - Only files that yt-dlp wrote inside the `tmp/` directory are accepted.
4. **Size check** against the same limit.
5. **Conversion:** Matroska is remuxed to MP4, MPEG video is transcoded to H.264 MP4, `.opus` is remuxed to Ogg.
6. **Type check:** the real type (from `file --mime-type`) must be in `mimes` and allowed by `allowedMimes`.
7. **Repost by content:** same SHA-256 checksum, or a perceptual-hash match with an existing item. The bot replies `repost motherf0cker (checksum): <url>`.
8. **Insert:** the file goes to the public folder, or to the pending folder when it needs approval. The item stores the source link (empty for files from Telegram, Matrix and Discord), the uploader name (linked website user, else network and chat name like `tg:alice`), the channel and the network.
9. **Tags:** the rating and tags from `!w`, if any.
10. **Comment subscription:** a linked website user is subscribed to the new item's comments (when `enable_comments` is on).
11. **Thumbnails:** normal and blurred. If that fails, a placeholder is used.
12. **Notify:** if it needs approval, admins and moderators get an "approval pending" notification. Otherwise the item is pushed to open pages (the `new_item` live event, the same as a web upload, so the main page shows it without a reload) and it is announced (see [Notifications to chat](#notifications-to-chat)).

Approval follows the web upload's rules: everything while manual approval is on, else uploads of people with fewer approved uploads than *trusted uploads*. Linked accounts with the permission to skip approval always go live. A banned website account can't upload, nor can one without the upload permission.

### Bot replies

| Reply | Meaning |
|---|---|
| `[charging my lazor] downloading` | Download started. |
| `size: 12.3 MB \| speed: 8.42 Mbit/s \| link: <url>` | Done. Prefixed with `[approval pending]` when the item waits in the queue. |
| `repost motherf0cker (link): <url>` / `(checksum): <url>` | Already on the site. |
| `too large lol` / `too large lol. (size / limit)` | Over the size limit. |
| `lol, go f0ck yourself (mime schmime: <ext> for <link>)` | The probe found no allowed file type. |
| `lol, go f0ck yourself (<mime>)` / `(blocked type: <mime>)` | The downloaded file's type isn't in `mimes` / not allowed by `allowedMimes`. |
| `Matrix download failed: …` / `Discord download failed: …` | The file couldn't be fetched. |
| `Could not resolve the replied-to file. It may be too large (>20MB) for the Telegram Bot API.` | Telegram reply to a file that `getFile` can't serve. |
| `something went wrong lol` | Any other error. Details are in the log under `[PARSER]`. |

## Commands

The level column is the minimum level under **Bot admins** (see [Permissions and levels](#permissions-and-levels)). Below that level a command is ignored silently and not listed by `!help`. Commands are matched case-insensitively and must start at the beginning of the message unless noted.

Wherever a command takes an item, you can give its numeric ID or its 11-character slug. Every link the bot posts (upload replies, repost answers, item info, `!tags show`, Matrix and Discord notices) uses the slug when `enable_item_slugs` is on and the item has one, and the ID otherwise, the same as the website's own links.

| Command | Level | Networks | What it does |
|---|---|---|---|
| `!w …` / `!w0bm …` | 0 | all | Upload. See [Uploading from chat](#uploading-from-chat). Each bot can have its own word. |
| *(link to your site)* | 0 | all | Item info. Matches anywhere in the message. |
| `!help` | 0 | all | Lists the commands you can use. One line on IRC, a code block elsewhere. |
| `!self` | 0 | all | Shows your chat identity as JSON: `prefix`, `nick`, `username`, `account`, `hostname`. |
| `!level <name>` | 0 | all | Shows the level of a user from the bot's user cache: `{"level":100,"verified":true}`. |
| `!link <token>` | 0 | all | Links your chat account to a website account. See [Linking chat accounts](#linking-chat-accounts). |
| `!invite` | 0 | Matrix, Discord | Sends you a registration invite by direct message. |
| `!del <item> [<item> …]` / `!rm …` | 100 | all | Deletes items. |
| `!recover <item> [<item> …]` | 100 | all | Restores deleted items. |
| `!tags show <item>` | 100 | all | Lists an item's tags. |
| `!thumb <item> [<item> …]` | 100 | all | Regenerates thumbnails. |
| `!f0ck <subcommand>` | 100 | all | Server maintenance. |

### Item info (links to your site)

When a message contains a link to your site, the bot answers with its title (if it has one), rating, ID, uploader, size, type and upload date:

```
Cat in space - sfw - [1234] - by alice - ~4.2 MB - video/mp4 - Mon Nov 02 2026 12:34:56
```

On IRC the rating is coloured (green `sfw`, red `nsfw`, brown otherwise); on Matrix it is bold and coloured, on Discord bold. Telegram shows the link instead of the ID. Items without a rating tag show `untagged`.

Recognised URL forms (host from `main.url.regex`, or the escaped `main.url.domain` if that's empty):

- `/<item>`, where `<item>` is the numeric ID or the 11-character slug
- `/video/<item>`, `/image/<item>`, `/audio/<item>`
- `/tag/<tag>/<item>`, `/user/<name>/<item>`, `/user/<name>/favs/<item>`, `/list/<list>/<item>` (also the older `/h/<list>/<item>`), `/user/<name>/list/<list>/<item>`
- `/b/<file>.<ext>` (direct file links)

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
| `limit` | Upload size limit, normal and with big uploads. |
| `status` | Item counts: tagged, untagged, sfw, nsfw, total. |
| `thumb` | Three numbers: items without a thumbnail file, total items, thumbnail files. |
| `clearTmp` | Deletes all files in `tmp/` (except `.empty`). |
| `uptime` | Runs `sudo -n systemctl status f0ck` and shows the "Active:" line. |
| `restart` | Runs `sudo -n systemctl restart f0ck`. |
| `help` | Lists the subcommands. |

`uptime` and `restart` only work on a bare-metal install with a systemd unit named `f0ck` and passwordless sudo for those commands. In Docker they do nothing useful.

### `!invite` (Matrix, Discord)

Creates a registration invite of your **linked** website account and sends it by direct message together with the link `<site>/register?token=<TOKEN>`. The same rules and invite slots count as on the settings page: invites have to be switched on, and the account needs the permission and the required activity. On Discord the bot has to be allowed to write to you; if it isn't, no invite is used up.

### `!level <name>` and `!self`

`!self` is the easiest way to find the prefix to enter under **Bot admins**. `!level` looks the name up in the bot's user cache: the IRC nick, the Telegram username (or first name for users without one), or the Discord username. On Matrix there is no cache, so it always reports level 0.

## Linking chat accounts

Uploading from chat needs a website account, unless **Only linked accounts upload** is off for the bot. Linking connects a chat account to a website profile. One chat account can be linked to only one website profile; a website profile can have several chat accounts.

The **Linked accounts** section on `/settings` appears for registered (not anonymous) users when a bot is switched on (a Discord webhook alone doesn't count).

1. On `/settings`, click **Generate token** (`POST /api/v2/settings/link/token`). The token is valid for 10 minutes and works once.
2. Send it to the bot **in a direct message**:
   - Telegram: `!link <TOKEN>`
   - Matrix: `!link <TOKEN>`. Or send `!link` alone (in any room): the bot opens a DM with you and asks for the token, and you paste the bare token there.
   - Discord: `!link <TOKEN>` or the bare token in a direct message. `!link` alone in a server makes the bot write to you first.
   - IRC: `/msg <bot> !link <TOKEN>`, while you are logged in to NickServ (user mode +r).
3. The bot answers `Successfully linked … to your website profile!`. The account shows up under *Active links* on `/settings`, where it can also be removed.

Send the token privately. On IRC and Discord a token posted where others can read it is deleted and no longer works. On Telegram and Matrix whoever sends it first gets linked, so a token posted in a public room can be used by someone else to link **their** chat account to **your** profile and upload in your name.

Answers: `Invalid or expired token`, `already linked to your website profile`, `already linked to a different website profile`.

What a link stores: the numeric user ID (Telegram, Discord), the Matrix user ID (`@name:server`, compared case-insensitively), or the IRC services account with the network name. Uploads by a linked account are stored under the website user name, their tags are assigned by that user, and that user is subscribed to the item's comments.

## Permissions and levels

Chat permissions don't come from the website. They come from **Bot admins** on `/admin/chatbots`: an identity (the prefix `!self` shows) and a level from 1 to 100.

The prefix must match **exactly**. Users not in the list have level 0. The prefix formats are:

| Network | Prefix |
|---|---|
| IRC | `nick!user@host@<network>`, where `<network>` is the client's `network` key. A different nick or host gives a different prefix, so use a services cloak or vhost. |
| Telegram | `username!numericid@Telegram` (`undefined!numericid@Telegram` for users without a username). |
| Matrix | `@user:server!@user:server` |
| Discord | `username!numericid@Discord`. A new username gives a different prefix. |

Send `!self` to see your exact prefix. Changes apply at once. On IRC, commands above level 0 also need you to be logged in to NickServ (user mode +r).

What the levels unlock:

| Level | Unlocks |
|---|---|
| above 10 | Matrix and Discord: upload other people's messages outside the upload room or channel. |
| above 50 | The big upload size. |
| 100 | `!del`, `!recover`, `!tags show`, `!thumb`, `!f0ck`. |

Website admins and moderators are managed in the database and have no effect in chat.

## Notifications to chat

A new public item is announced in the notice room of Matrix, the notice channel of Discord and through the Discord webhook, wherever one is set. All get the same text:

```
<user> uploaded a new item <url> - title: <title>
```

The title part is left out when the item has none. Uploads from chat and approved items say `video` instead of `item`, and those from chat have no title.

- Announced are uploads on the website, by URL, rehosts and uploads from chat, once they are live. One that needs approval is announced when a moderator approves it.
- Unlisted and private uploads are never announced.
- `<url>` is `<main.url.full>/<slug>` with `enable_item_slugs` on, else `<main.url.full>/<id>`.

## Message formatting

The bot writes its replies with simple tags. Each client converts them:

| Tag | IRC | Telegram | Matrix | Discord |
|---|---|---|---|---|
| `[b]…[/b]` | bold (`^B`) | `<b>` | `**…**` → `<b>` | `**…**` |
| `[i]…[/i]` | italic (`^]`) | `<i>` | `*…*` → `<i>` | `*…*` |
| `[color=red]…[/color]` | mIRC colour (white, black, navy, green, red, brown, purple, orange, yellow, lightgreen, teal, cyan, blue, magenta, gray, lightgray) | colour dropped | kept as text | colour dropped |
| `[pre]…[/pre]` | kept as text | `<pre>` | kept as text | code block |

Telegram replies are HTML-escaped before the tags are converted. Matrix replies are HTML-escaped before `*`/`**` are converted. On Discord, `[text](address)` in a title or name doesn't become a link.

## Limits and filters

| Limit | Value |
|---|---|
| Ignored if older than | Telegram 10 s, Matrix and Discord 60 s |
| Outgoing message length | IRC: under 5 lines, split into 400-byte chunks. Telegram: 2048 characters. Discord: split into 2000 characters, at most 5 messages. |
| Upload size | The site's upload size; the big one above level 50 or with the *upload large* permission. `!f0ck limit` shows both. |
| Telegram file size | 20 MB (Bot API limit) |
| yt-dlp timeouts | 3 min metadata probe, 30 min download |
| Video quality | up to 1080p |
| Link token lifetime | 10 minutes, single use |
| Reconnect delay | 5 s doubling up to 5 min |

## Related settings

`main.trigger`, `main.upload_channel_keyword`, `main.bot_youtube_download` and `main.telegram_forwards` are set under *Uploads from chat* on `/admin/chatbots`, most others on the Site settings page.

| Key | Used for |
|---|---|
| `clients`, `admins` | The bots and bot admins. See [Configuration](Configuration#clients). |
| `main.trigger` | Upload command of the bots that have none of their own (default `!w`). |
| `main.telegram_forwards` | Who uploads by forwarding to the Telegram bot: `anyone`, `linked`, `off`. |
| `main.upload_channel_keyword` | IRC channels whose links are uploaded automatically (default `w0bm`, only with the required rating and tags). |
| `main.url.full` | Links in replies. `http://` is rewritten to `https://` in item info replies. |
| `enable_item_slugs` | Links use the item slug instead of the ID. |
| `main.url.domain` | Links to this domain are never uploaded. |
| `main.url.regex` | Recognising links to your own site for item info. |
| `main.socks` | Proxy for YouTube, Imgur, Instagram and 4chan downloads. |
| `main.bot_youtube_download` | `true`: YouTube links are downloaded with yt-dlp. Default `false`: they become YouTube embeds like in the web upload. |
| `websrv.enable_youtube_upload` | `false` turns off YouTube embeds, so the bot skips YouTube links unless `main.bot_youtube_download` is on. |
| `mimes`, `allowedMimes` | Accepted file types. |
| `enable_comments` | Subscribing linked uploaders to comments. |
| Admin settings `manual_approval`, `trusted_uploads`, `min_tags` | Approval queue for bot uploads, minimum tags. |
| `websrv.shitpost_mode`, `websrv.shitpost_require_rating`, `websrv.shitpost_min_tags` | Rating and tag requirements in shitpost mode. |
| `enable_nsfl`, `nsfl_tag_id` | Whether `-nsfl` is accepted, and its rating tag. |

## Troubleshooting

**Nothing happens at all.** Look at the bot's status on `/admin/chatbots`; it says why a bot isn't connected. Every received message is logged as `<network> -> <channel> -> <nick>: <text>`. If your message isn't there, the bot never got it.

**Telegram bot ignores `!w` in a group.** Privacy mode is on. Disable it with @BotFather and re-add the bot to the group.

**Telegram: `Conflict: terminated by other getUpdates request` or `webhook is active`.** Another process uses the same token, or a webhook is set. Remove the webhook (`deleteWebhook`) or stop the other instance.

**Matrix bot doesn't react in a room.** The room is encrypted, the bot isn't joined (check `[Matrix] Failed to join room`), or the upload room is another one (for uploads only).

**Matrix: posting a video does nothing.** Expected. Reply to it with `!w -sfw -t …`.

**Discord: the status says the bot may not read messages.** Switch on *Message Content Intent* (see [Discord](#discord)), then switch the bot off and on.

**Discord bot is online but doesn't answer.** It can't see the channel or write there: check the channel's permissions. For uploads, also check the bot's own upload command and upload channel.

**A changed setting has no effect.** Click **Save** at the bottom of that bot's box; the page doesn't save by itself.

**IRC: links aren't uploaded.** The channel name has to contain `main.upload_channel_keyword`. Otherwise use `!w <link>`. The message also needs what the site requires (see [Required rating and tags](#required-rating-and-tags)).

**Every upload says "too large".** Compare the file with `!f0ck limit`. 

**Commands for level 100 don't work.** Send `!self` and compare the prefix character by character with your entry under **Bot admins**. On IRC, a changed host or nick breaks the match, and you have to be logged in to NickServ.

**`!f0ck uptime` / `restart` do nothing.** They need systemd, a unit named `f0ck` and passwordless sudo.
