# Check Up Film Crew — self-hosted Craig

Our fork of [CraigChat/craig](https://github.com/CraigChat/craig) running on the MGT dev box.
This is the owned replacement for the hosted craig.chat bot in the Film Room pipeline
(`2k-hub/workers/film-room/` — see its README for the downstream flow). The public repo
ships working DAVE E2EE voice receive via `@snazzah/davey` (apps/bot/src/modules/recorder),
which is exactly what py-cord / discord.js still lack.

**Branch layout:** fork `master` tracks upstream; our changes live on `checkup-selfhost`
(this file + `docker-compose.override.yml` port shifts + recordings bind mount).
Rebase `checkup-selfhost` onto upstream master to pick up fixes:
`git fetch upstream && git rebase upstream/master`.

## Ports on this box (overridden — Mission Control owns 3000/5433/6380)

| Service | Host port |
|---|---|
| Dashboard / download UI | http://localhost:3020 |
| Download API | 5031 |
| Postgres | 5434 |
| Redis | 6381 |

## David's one-time setup (~10 min)

1. discord.com/developers/applications → **New Application** → name it `Check Up Film Crew`.
2. Copy into `install.config` (gitignored, never commit):
   - General Information → **APPLICATION ID** → `DISCORD_APP_ID`
   - Bot → **TOKEN** (Reset Token) → `DISCORD_BOT_TOKEN`
   - OAuth2 → **CLIENT ID** → `CLIENT_ID`, **CLIENT SECRET** → `CLIENT_SECRET`
   - Optional: Check Up guild id → `DEVELOPMENT_GUILD_ID` (faster slash-command sync)
3. OAuth2 → General → Add Redirect: `http://localhost:3020/api/login`
4. Bot page: enable **Server Members Intent** off is fine; Craig needs no privileged intents.
5. Invite the bot to the Check Up guild (Connect/Speak/View Channels + applications.commands):
   `https://discord.com/oauth2/authorize?client_id=<CLIENT_ID>&scope=bot%20applications.commands&permissions=3146752`
6. From this directory: `docker compose up -d --build` (first build takes a while — audio toolchain).
7. Sync slash commands: `docker compose exec craig yarn sync` (or `sync:dev` if DEVELOPMENT_GUILD_ID set).
8. Test: join a voice channel, `/join` from our bot, talk 30s, `/stop`, download from the DM link
   (now served from localhost:3020) and run it through `film-room ingest-craig` as usual.

## Why both bots can coexist

Hosted Craig stays invited as the fallback. Our instance is a separate bot user, so
both can record different channels simultaneously — which also solves the
two-team-channels-at-once problem without Giarc (hosted Craig takes one channel,
Film Crew takes the other, or run two recordings from ours sequentially).

## Roadmap (post-season-opener)

- Auto-record: Craig has built-in autorecord per channel — point it at the 16 team VCs
  so game nights need zero manual `/join`.
- Direct ingest: recordings land in the `craig_rec` volume; wire a cook → FLAC →
  `ingest-craig` watcher so exports skip the manual download step entirely.
- Trim the dashboard/Patreon surface we don't use (it runs fine with the `test`
  placeholder creds; low priority).

## install.config gotchas (hit during 2026-06-10 setup)

- **LF endings only.** Git on Windows checks the repo out with CRLF; a CRLF
  `install.sh`/`install.config` makes the Docker build die with
  `./install.sh: not found` (exit 127 — shebang reads `/bin/bash\r`). This repo
  now has `core.autocrlf false` set locally; keep it that way.
- **Compose networking.** The example config points `DATABASE_URL` at
  `localhost:5432` and leaves `REDIS_HOST` empty — inside the craig container
  those must be the compose service names: `@db:5432` and `REDIS_HOST=redis`,
  `REDIS_PORT=6379`. Otherwise prisma dies with `P1001: Can't reach database`.
- First boot takes ~10-15 min (node toolchain + yarn workspaces build inside
  the container before the bot logs in). Subsequent restarts are fast.
- **Download links.** The example's `API_HOMEPAGE=https://craig.chat/` makes the
  bot DM download links that point at the REAL craig.chat (where your recordings
  don't exist). Set `API_HOMEPAGE=http://localhost:5031/` and `API_HOST=0.0.0.0`
  so links resolve to our instance (works on the dev box, which is where the
  film-room ingest runs anyway). After changing install.config, the generated
  files inside the container (`/app/apps/bot/config/default.js` downloadProtocol/
  downloadDomain + `/app/apps/download/.env` API_HOST) only refresh on container
  recreation — patch live with sed + `pm2 restart all` to avoid the rebuild.

## Live-test findings (2026-06-11, recording ZXO4Y9BCgpiy)

- **Voice receive through DAVE works** in this fork — "User davidgrinds joined
  recording" confirmed live. Voice SEND also works (py-cord speaker bot played
  audio that Craig recorded on its own track).
- **Team voice channels are private.** The Film Crew bot is NOT admin (by
  design); it needs per-channel overwrites (View/Send/Connect/Speak) on the 16
  team rooms. Granted via the Check Up Bot REST — script pattern at
  `C:\Users\Mgtda\tmp\fr_grant_vc_perms.py`. New franchises need the same grant.
- **Autorecord is tier-gated.** `checkAutorecord` requires the requesting
  user's `rewardTier` to include the `auto` feature, else it silently DELETES
  the AutoRecord row. Self-host fix: set the requester to tier -1 (all
  features) in OUR craig db:
  `INSERT INTO "User" (id, "rewardTier", "tierManuallySet", "updatedAt") VALUES ('<discord id>', -1, true, now()) ON CONFLICT (id) DO UPDATE SET "rewardTier" = -1;`
  AutoRecord rows can be inserted directly too (see same script dir); pm2
  restart the bot afterwards — the in-memory map loads on boot.
- Autorecord triggers ONLY on voiceChannelJoin/Leave/Switch events of non-bot
  users — someone already in the channel when the bot boots will not trigger
  it until they bounce.

## Ops notes

- Logs: `docker compose logs -f craig`
- Recordings persist in the `craig_rec` Docker volume; `C:\Users\Mgtda\film-room-recordings`
  is bind-mounted at `/app/rec-export` for the future auto-ingest path.
- Docker Desktop AutoStart must stay enabled on this box (see MGT memory:
  the whole cron stack dies silently without it).
- Never commit `install.config` — it holds the live bot token (gitignored already).
