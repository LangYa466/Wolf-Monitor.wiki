# Configuration

Two layers: a few **env vars** (infra) and everything else in the **dashboard / DB** (runtime config).

## Environment variables (master)

Only `DATABASE_URL` is required.

| Var | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | **yes** | PostgreSQL connection string (pooled on serverless) |
| `CRON_SECRET` | no | if set, `/api/cron/check` requires `Authorization: Bearer <secret>`. Vercel Cron sends it automatically. |
| `PG_CA_CERT` | no | CA cert (PEM or base64-PEM) for a private/managed CA |
| `PGSSL` | no | `disable` (plaintext) or `no-verify` (TLS, skip cert check) |
| `PG_POOL_MAX` | no | max pool connections, default `4` — keep small on serverless |
| `EVAL_INTERVAL_MS` | no | self-host eval loop interval, default `30000` |
| `PORT` / `HOST` | no | self-host (`server.js`) bind, default `8080` / `0.0.0.0` |
| `NOTIFY_TELEGRAM_TOKEN` / `NOTIFY_TELEGRAM_CHAT` / `NOTIFY_WEBHOOK_URL` | no | notification **fallback** if not set in Settings |
| `ID_ENCRYPTION_KEY` / `ID_ENCRYPTION_TWEAK` | no | hex key/tweak for the opaque server-id cipher. **Auto-generated and stored in the DB if unset** — only set these to pin the value across environments. Editable from Settings → Servers. |

Anything else you might expect as env — admin password, node token, ipinfo token, Telegram config — is **not** env. It's in the DB, edited from Settings.

Settings is organised into tabs (Servers / Notifications / Load alerts / Offline / Latency).

## Settings → Servers

- **Public dashboard** — off by default (the dashboard then requires login). Turn it on to let guests view live servers without an account; sensitive fields (IP) are stripped from the guest view.
- **Node token** — the shared secret nodes authenticate with. Copy it into install commands (`-t`). **Rotate** invalidates it immediately: every node must be updated with the new token or it stops reporting. Rotate if it leaks.
- **Per-server install script** — each listed server has a button to reveal its install command (Linux/macOS + Windows) for re-generating / reinstalling. (The command is the same token-based one; the node reports its own hostname.)
- **ipinfo.io token** — optional. Country resolution uses ipinfo's free, unauthenticated endpoint by default (rate-limited). Add a token for higher limits / reliability. Lookups are cached and only re-run when a node's IP changes.
- **Display name** — give each node a friendly name (shown across the dashboard, detail page, alerts; falls back to the hostname). Edit it inline in the server list.
- **Custom sort** — drag the handle to reorder nodes; persisted as each node's `sort_order`. Viewers can also sort/filter the dashboard (default / name / CPU / memory / region / status, region tabs, online/offline) — that choice is per-browser.
- **Server link ID (advanced)** — the hex key/tweak for the opaque-id cipher. Don't touch unless you know what it's for: changing it invalidates every existing `/server/<id>` link.

## Auth model

- One **admin account** (email/password) created at `/setup`. There's no multi-user UI; to add another admin, insert a row into `users` (hash with the app's scheme) or just share the one login. To reset a password, delete the `users` row and re-run `/setup`, or delete `sessions` to force re-login.
- **Login-required by default**: `/`, `/settings`, `/latency`, and the per-server detail pages. Enabling the **public dashboard** opens `/` and `/server/<id>` to guests (IP hidden); `/settings` and `/latency` stay admin-only (latency exposes monitor targets/topology).
- Server detail URLs use a **format-preserving cipher** (balanced Feistel + HMAC over a 10-digit domain) over the node's auto-increment `seq`, so the URL is a fixed-width number that can't be enumerated and the raw sequence is never sent to the client.
- Login rate limit: 5 failures per email + 12 per IP, per 15-minute window → 429. DB-backed, so it holds across serverless instances.

## Country flags & CDN

Country comes from **ipinfo.io**, flag images from **flagcdn.com**. The node's public IP is extracted CDN-aware, in this order: `cf-connecting-ip` → `true-client-ip` → `x-real-ip` → first `x-forwarded-for` → `x-vercel-forwarded-for`. Private/LAN IPs are skipped.

Consequence: behind Cloudflare/Vercel this "just works". On a **bare self-host with no trusted proxy**, these headers are client-settable, so a caller could spoof their IP — affecting the country flag and the per-IP login limit. The per-**email** login limit is unaffected, so account brute-force is still capped. If you expose the port directly, front it with a proxy that sets `X-Real-IP` and strips client-sent forwarding headers.

## Database tables (reference)

Auto-created; listed so you know where to poke for manual ops.

| Table | Holds |
|---|---|
| `nodes` | latest host/metrics JSON, `last_seen`, `ip`, `country`, `sort_order`, `seq` (auto-increment, hidden behind the opaque id), `name` (display name) |
| `metrics_history` | time series (cpu, mem, disk, net, disk IO, process count, TCP conns, mem/swap used); pruned by retention |
| `users` / `sessions` | admin accounts / login sessions |
| `app_settings` | node token, ipinfo token, public-dashboard flag, opaque-id key/tweak, notification config (key/value JSON) |
| `alert_rules` / `alert_state` | load alert rules + per-node firing state |
| `offline_settings` | per-node offline config + episode state |
| `ping_tasks` / `ping_results` | latency monitors (incl. `exclude` blacklist flag) + samples |
| `auth_attempts` | login rate-limit ledger (pruned by retention) |
