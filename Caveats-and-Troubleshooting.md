# Caveats & Troubleshooting

The things that actually break deployments. Skim before you ship.

## Hard rules

- **Vercel can't hold a WebSocket.** Nodes against a Vercel master **must** use `-transport http`. The `ws` transport only works against a self-hosted `server.js`.
- **Vercel Hobby cron = once per day — but alerts still work.** Evaluation is driven by node reports (throttled ~once/min), so as long as any node reports, alerts/offline fire fine on Hobby with no extra setup. The only gap is "all nodes silent" / single-node death — add an external ping to `/api/cron/check` only if you need that edge covered.
- **Use a pooled Postgres connection string on serverless.** A direct connection per function invocation exhausts the DB. Neon `-pooler` host / Supabase port 6543.
- **Node identity = hostname.** Distinct hostnames per machine, or they merge into one entry.
- **Rotating the node token logs out every node** until each is updated with the new token.

## Symptom → cause

**Master 500s / dashboard shows a DB error**
DB unreachable or TLS. Since v1.0.0 the cert is verified by default — a managed provider with an incomplete chain throws. Fix: set `PG_CA_CERT`, or `PGSSL=no-verify`, or check the host/credentials. `PGSSL=disable` only for local plaintext.

**Stuck on `/setup` or can't log in**
`/setup` only works when zero users exist. If you created an admin and forgot it: delete the row from `users` (and `sessions`), reload, redo setup. Hitting **429** on login = rate limit (5/email, 12/IP per 15 min); wait out the 15-minute window or clear `auth_attempts`.

**Node says "report failed" / 401**
Token mismatch. Re-copy the token from Settings → Servers into the node's `-t`. Check the endpoint scheme matches the transport (ws master ↔ `ws://`/`wss://`; http master ↔ `http://`/`https://`) — though the node auto-normalises, a wrong host/port still fails. For a self-signed master use `--insecure`.

**Node connects but nothing on the dashboard**
The dashboard polls every 3s; give it a few seconds. If still empty, the report is being rejected — check the node log (it prints failures) and the master logs. Confirm the DB is writable.

**WebSocket won't connect (self-host behind a proxy)**
The proxy must forward the upgrade: `Upgrade`/`Connection` headers, HTTP/1.1. See the nginx snippet in [Deploy-Master](Deploy-Master). Otherwise switch that node to `-transport http`.

**Country flag missing / wrong**
ipinfo returned nothing (rate limited → add a token), the IP is private/LAN (skipped by design), or the real IP isn't reaching the app. Country only re-resolves when the node's IP changes; if an IP change coincided with an ipinfo timeout the old flag can persist until the next IP change.

**ICMP latency monitor always times out**
Privileges. Windows: run the node as a service/elevated. Linux: run as root, or set `net.ipv4.ping_group_range`, or grant `CAP_NET_RAW` + `WOLF_ICMP_PRIVILEGED=1`. Or just use a **TCP** probe, which needs nothing.

**Alerts never fire (but Send test works)**
The evaluation tick isn't running. Evaluation is driven by node reports (throttled ~1/min) and, as a backstop, the cron / self-host loop. So check: are nodes actually reporting? (No reports → no evaluation on Hobby.) Is a rule's window/ratio actually met? You can force a tick by hitting `/api/cron/check` and watching the JSON summary.

**Notifications never arrive (Send test fails too)**
Channel config. Wrong Telegram bot token / chat id, or the bot was never started / added to the group. For supergroup topics set `message_thread_id`. Webhook URL unreachable.

## Security notes

- `/api/cron/check` is **open if `CRON_SECRET` is unset** (self-host prints a warning). It only triggers evaluation — low blast radius — but set `CRON_SECRET` if the port is public.
- On a **bare self-host without a trusted proxy**, forwarding headers (`x-forwarded-for`, etc.) are client-spoofable, weakening the per-IP login limit and country accuracy. The per-email login limit still caps account brute-force. Front the app with a proxy that sets `X-Real-IP` and strips inbound forwarding headers.
- The installer's Linux systemd unit runs the probe as **root** (some host metrics need it). If you don't need privileged metrics/ICMP, run it as a dedicated unprivileged user and add systemd hardening (`NoNewPrivileges`, `ProtectSystem`).
- Node token and Telegram secrets live in the DB, not env — protect DB access and backups accordingly.
- **Public dashboard** is opt-in. When on, anyone can see live servers (hostnames, OS, region, metrics) with the IP stripped. Leave it off for a private deployment.
- **Opaque server-id key/tweak**: changing them (or `ID_ENCRYPTION_KEY`/`ID_ENCRYPTION_TWEAK`) re-maps every `/server/<id>` URL, so old links / bookmarks break. They're auto-generated and stored in the DB on first use — you normally never touch them.
- **External requests from the browser**: the UI pulls fonts from Google Fonts, OS/distro logos from the font-logos CDN (jsDelivr), and flag images from flagcdn.com. Air-gapped/locked-down deployments should self-host or remove these.

## Upgrades & versions

- Pin a node version with the installer's `-V vX.Y.Z`; omit for `latest`. Re-running the installer upgrades in place.
- The master upgrades by redeploying (Vercel) or `git pull && pnpm install && pnpm build && restart` (self-host). The DB schema is additive (`CREATE TABLE/ADD COLUMN IF NOT EXISTS`) — no manual migrations.
