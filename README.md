# Temporary Voice Access Bot

A TypeScript and discord.js bot that grants temporary Discord roles after approval from an authorized member who is currently in the requested voice channel. Requests can come from slash commands or a persistent request-panel button, so no waiting-room channel is required.

**Features**

- SQLite-backed role/channel mappings, server settings, requests, grants, and deadlines
- Approval by role holders who are currently inside the requested voice channel
- Temporary role assignment with join, departure-grace, and expiration lifecycles
- Automatic restart recovery and retryable cleanup when Discord rejects a role removal
- English and German bot messages, configured per server
- Optional authenticated web administration interface
- Docker support with persistent SQLite storage

**How it works**

1. An administrator maps access roles to voice channels.
2. A member requests a role with `/request-access` or the request-panel button.
3. The bot sends an approval request to the target voice channel's attached text chat.
4. An authorized role holder in that voice channel approves or denies the request.
5. After approval, the bot assigns the role for the configured grace period and removes it when the deadline is reached or the member leaves the channel.

## Architecture and lifecycle

- `src/commands` defines the slash-command schemas. `src/interactions` handles requests, role autocomplete, administrative configuration, and approval buttons.
- `src/services/grant-lifecycle.ts` serializes grant transitions per grant, watches voice/role events, resumes persisted deadlines, and retries failed cleanup.
- `src/persistence/database.ts` owns the SQLite schema and migration version. SQLite is the source of truth; in-memory timers are only wake-up optimizations.
- `src/config.ts` validates environment variables and `src/logger.ts` emits structured JSON logs.

Requests transition from `pending` to `approved`, `denied`, `expired`, or `cancelled`. A successful approval creates an `assignment_pending` grant before calling Discord, making interrupted assignment recoverable. Grants transition through `awaiting_initial_join`, `active`, and `grace_period`, then to `expired` or `revoked`; failed cleanup stays retryable in `cleanup_pending`. Ambiguous role ownership is retained in `ownership_uncertain` for administrator review.

SQLite stores guild timer/approval settings, configured role-to-voice-channel mappings, request and message IDs, decisions, role ownership observations, grant states, and deadline timestamps. The DB is created at `DATABASE_PATH`; SQLite WAL mode and foreign keys are enabled. Schema upgrades use `PRAGMA user_version`.

## Requirements and setup

- Node.js 22 LTS and npm.
- A Discord application and bot. In the [Developer Portal](https://discord.com/developers/applications), enable the **Server Members Intent** under Bot → Privileged Gateway Intents. Guilds, guild members, and guild voice states are the only gateway intents requested by this project.

```sh
npm ci
cp .env.example .env
# Edit .env with the bot token and application ID.
npm run dev
```

To build and run the production JavaScript:

```sh
npm run build
npm start
```

For a test server, set `DISCORD_DEFAULT_GUILD_ID` to register slash commands immediately in that guild. Leave it blank to register globally; global command propagation can take longer. The bot registers its application commands on startup.

## Bot permissions and invitation

Invite the application with the `bot` and `applications.commands` OAuth scopes and only these permissions:

- View Channels
- Send Messages
- Embed Links
- Read Message History
- Manage Roles

The bot's highest role must be above every requestable access role. Do not grant Administrator. The target voice channel's attached text chat must permit the bot to view, send, embed, and read message history. Enable the Server Members privileged intent in the Developer Portal before running the bot.

## Environment variables

| Variable                         | Required | Default                    | Description                                                                            |
| -------------------------------- | -------- | -------------------------- | -------------------------------------------------------------------------------------- |
| `APP_ENV`                        | No       | `local`                    | `local`, `dev`, or `prod`; production requires the web-admin auth secret.              |
| `DISCORD_TOKEN`                  | Yes      | —                          | Bot token; keep it private and out of source control.                                  |
| `DISCORD_APPLICATION_ID`         | Yes      | —                          | Discord application/client ID.                                                         |
| `DISCORD_DEFAULT_GUILD_ID`       | No       | Global commands            | Optional guild for rapid command registration.                                         |
| `DATABASE_PATH`                  | No       | `./data/access-bot.sqlite` | Persistent SQLite database file.                                                       |
| `INITIAL_JOIN_TIMEOUT_SECONDS`   | No       | `90`                       | Default initial-join timeout for newly configured guilds.                              |
| `DEPARTURE_GRACE_PERIOD_SECONDS` | No       | `90`                       | Default grace period for newly configured guilds.                                      |
| `REQUEST_EXPIRATION_SECONDS`     | No       | `300`                      | Default approval-request expiration for newly configured guilds.                       |
| `LOG_LEVEL`                      | No       | `info`                     | `debug`, `info`, `warn`, or `error`.                                                   |
| `WEB_ADMIN_HOST`                 | No       | `127.0.0.1`                | Address for the optional web admin service. Use `0.0.0.0` only behind a trusted proxy. |
| `WEB_ADMIN_PORT`                 | No       | `8787`                     | Port for the optional web admin service; set host and port both empty to disable it.   |
| `WEB_ADMIN_AUTH_HEADER`          | No       | `X-Website-Admin`          | Header the reverse proxy injects for authenticated requests.                           |
| `WEB_ADMIN_AUTH_SECRET`          | No       | Empty                      | 32+ characters when set; mandatory in `prod`, and for non-loopback access.             |

Per-server timer values are persisted and changed with `/access-config timers`; changing environment defaults does not overwrite existing guild configuration.

The bot's user-facing language is configured separately for each server. New server configurations default to English; use `/access-config language language:Deutsch` or choose **English** to switch it. The setting is stored in SQLite and applies to generated command responses, approval messages, and lifecycle notifications. Existing request-panel messages are not edited when the language changes, but new interactions use the current setting.

`DISCORD_TOKEN` and `DISCORD_APPLICATION_ID` must be configured in `.env` and are never managed by the web interface.

## Web administration

An optional web interface is available at `/` on the bot's web-admin listener when both `WEB_ADMIN_HOST` and `WEB_ADMIN_PORT` are configured. Set both to empty to disable it. It can edit per-server language and timers, role/channel mappings, and post request panels. Set `APP_ENV` to `local`, `dev`, or `prod` (default: `local`). In `local` and `dev`, a web auth secret is optional; in `prod`, `WEB_ADMIN_AUTH_SECRET` is strictly required when the web interface is enabled and must be at least 32 characters. When bound to a loopback address (`localhost`, `127.0.0.1`, or `::1`) without a secret, the interface accepts requests made over loopback only. Discord credentials, including the bot token and application/server IDs, remain in `.env` and are not accessible or editable through the web interface.

Generate secrets, for example:

```sh
openssl rand -hex 32
```

For local testing, set `APP_ENV=local` and use the default listener (`127.0.0.1`) without an auth secret; open `http://localhost:8787`. Unauthenticated access is allowed only when both the configured bind address and actual connection are loopback. For a reverse proxy running in another container, set `APP_ENV=prod`, `WEB_ADMIN_HOST=0.0.0.0`, and configure `WEB_ADMIN_AUTH_SECRET` using `openssl rand -hex 32`. Keep the bot and proxy on a private Docker network; do not publish port 8787 publicly. Configure the proxy to require the existing website login, **remove any client-supplied `X-Website-Admin` header**, and inject the configured `WEB_ADMIN_AUTH_SECRET` value to the upstream on every request. Forward the original `Host` header and strip the website mount prefix before proxying (for example, map `/bot-settings/` to upstream `/`); the bot also checks same-origin on state-changing browser requests. Use HTTPS between users and the proxy. To disable the interface entirely, set both `WEB_ADMIN_HOST` and `WEB_ADMIN_PORT` to empty.

The interface lists only servers the bot is currently connected to. Server settings are persisted in SQLite and take effect immediately. Keep Discord credentials in `.env`; do not embed the web-admin auth secret in browser code or expose the upstream listener directly to the internet.

## Docker

Build the production image from the repository root:

```sh
docker build -t temporary-voice-access-bot .
```

Or build and start the configured Compose service:

```sh
cp .env.example .env
# Set DISCORD_TOKEN, DISCORD_APPLICATION_ID, and WEB_ADMIN_AUTH_SECRET.
docker compose up -d --build
docker compose logs -f bot
```

Create `.env` from `.env.example`, set the Discord credentials, and configure
`APP_ENV=prod`, `WEB_ADMIN_HOST=0.0.0.0`, and a `WEB_ADMIN_AUTH_SECRET` of at
least 32 characters. `WEB_ADMIN_HOST` must listen on the container interface;
the example below limits published access to host loopback. The container
binds the web interface to port 8787 internally; set `WEB_ADMIN_HOST=0.0.0.0`
in `.env` so it is reachable inside the container. This example
publishes it only on the host loopback interface and persists SQLite data in a
Docker volume:

```sh
docker run -d \
  --name temporary-voice-access-bot \
  --restart unless-stopped \
  --env-file .env \
  -p 127.0.0.1:8787:8787 \
  -v temporary-voice-access-data:/app/data \
  temporary-voice-access-bot
```

Use the configured reverse proxy and auth header for web access when running
with a production secret. Back up the persistent volume before upgrading or
restoring the database.

## Commands

- `/request-access role:<autocomplete> [channel:<voice channel>]` submits a request. The optional channel is required when the selected role has multiple configured target channels.
- `/access-config role-channel role:<role> channel:<voice channel>` registers a requestable role/channel mapping. Repeat for additional channels; each voice channel can be assigned to only one access role.
- `/access-config remove-mapping role:<role> channel:<voice channel>` removes one mapping; the role stops being requestable when its final mapping is removed.
- `/access-config request-panel channel:<text channel>` posts a persistent **Request access** button. Members click it and choose a voice channel from an ephemeral menu; its uniquely mapped role is requested automatically, using the normal validation and approval workflow.
- `/access-config timers initial-join-seconds:<n> departure-grace-seconds:<n> request-expiration-seconds:<n>` changes per-server timers.
- `/access-config language language:<English|Deutsch>` sets the per-server language used for bot messages. English is the default for new server configurations.
- `/access-config view` displays configured settings.
- `/access-status` displays pending requests, live grants, deadlines, and cleanup problems.
- `/access-cancel id:<request-or-grant-id>` cancels a pending request or revokes a temporary grant.

All `/access-config`, `/access-status`, and `/access-cancel` operations require the Discord Administrator permission. Configuration also validates channel types, managed/privileged roles, and bot role hierarchy. An approval message pings only members currently in the requested voice channel who hold the requested role (up to Discord's 100-user mention limit); it never pings the entire role. Members can approve or deny only while holding that exact requested role and currently occupying the request's target voice channel. Both conditions are rechecked when they click.

Repeated requests for the same role are rate-limited for 30 seconds, including after a prior request has been decided.

Approval requests are posted in the attached text chat of the requested voice channel, whether submitted with `/request-access` or the request panel. The command or panel channel is only where the request starts; the bot needs View Channel, Send Messages, Embed Links, and Read Message History in the target voice channel's chat. After an approval or denial, the message displays the decision for 30 seconds and is then deleted to reduce channel clutter. This cleanup resumes after a restart; if Discord temporarily rejects deletion, the bot retries. Expired and administrator-cancelled requests remain in the channel. The panel is a regular bot message and its button remains usable across bot restarts. Run `/access-config request-panel` again to post another copy in a different text channel. Discord select menus support at most 25 options, so the panel displays up to 25 configured voice channels.

Discord only permits autocomplete for string, integer, and number slash-command options—not role-typed options. Therefore the request role is selected from Discord's dynamic string autocomplete, populated exclusively from the configured roles, and the selected role ID is revalidated on command execution. This is not treated as authorization.

## Role ownership safety limitation

The bot rejects requests when the member already has the role and records that the role was absent before its own assignment. It never removes roles known to predate a grant. It also watches member role updates; an observed independent role addition during a live grant marks ownership ambiguous and the bot preserves the role rather than removing it.

Discord does not expose role-assignment provenance. If an administrator or another bot independently adds the same role while the temporary role is already present, that change can be indistinguishable from the bot's own assignment (including if gateway events are unavailable during downtime). No implementation can reliably infer that ownership after the fact. This bot makes a best-effort observation and errs on the side of retaining access when it detects ambiguity. Inspect `ownership_uncertain` grants with `/access-status`; resolve them manually after confirming the member's access should end.

## Restart recovery, operations, and troubleshooting

On startup, the bot registers commands, expires overdue requests and disables their buttons, resumes request/grant deadlines, and reconciles each live grant against current guild membership, role assignment, and voice state. An expired deadline is never trusted by itself: current member and voice state are fetched before role removal. Failed removals remain in `cleanup_pending` with an error and retry deadline; review these with `/access-status` and check the bot's Manage Roles permission and role hierarchy.

Keep the `data` directory on persistent storage and run only one bot process against a given SQLite database. SQLite uses a local file and WAL; do not place it on an unreliable network filesystem. SIGINT/SIGTERM shut down the Discord client and close the database. Logs are JSON and do not include tokens.

Common issues:

- **Commands do not appear:** verify `DISCORD_APPLICATION_ID`, bot invitation scope `applications.commands`, and (for guild registration) `DISCORD_DEFAULT_GUILD_ID`.
- **Requests cannot be posted:** grant the bot View Channel, Send Messages, Embed Links, and Read Message History in the requested voice channel's attached text chat.
- **Roles cannot be granted or removed:** grant Manage Roles and move the bot's highest role above every managed role.
- **No one can decide a request:** ensure a member has the requested access role and is currently in the exact target voice channel.
- **Member state is unavailable:** enable the Server Members privileged intent in the Developer Portal and retain the configured gateway intents.
- **A role remains after timeout:** inspect the grant state. `ownership_uncertain` is deliberate safe retention; `cleanup_pending` means Discord rejected or could not complete cleanup and will be retried.

## Tests, lint, formatting

```sh
npm test
npm run typecheck
npm run lint
npm run format:check
```

Tests use temporary SQLite files and mock Discord-facing behavior; no real 90-second waits or bot token are needed.

`./data` is mounted persistently at `/app/data`. Back up the database file and stop the bot before restoring an older copy.
