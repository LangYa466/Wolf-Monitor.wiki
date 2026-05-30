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

Anything else you might expect as env — admin password, node token, ipinfo token, Telegram config — is **not** env. It's in the DB, edited from Settings.

## Settings → Servers

- **Node token** — the shared secret nodes authenticate with. Copy it into install commands (`-t`). **Rotate** invalidates it immediately: every node must be updated with the new token or it stops reporting. Rotate if it leaks.
- **ipinfo.io token** — optional. Country resolution uses ipinfo's free, unauthenticated endpoint by default (rate-limited). Add a token for higher limits / reliability. Lookups are cached and only re-run when a node's IP changes.
- **Custom sort** — drag to reorder nodes; persisted as each node's `sort_order`. Viewers can also sort the public dashboard (name / CPU / memory / country / status / your custom order) — that choice is per-browser.

## Auth model

- One **admin account** (email/password) created at `/setup`. There's no multi-user UI; to add another admin, insert a row into `users` (hash with the app's scheme) or just share the one login. To reset a password, delete the `users` row and re-run `/setup`, or delete `sessions` to force re-login.
- **Public**: the main dashboard (`/`). **Login-required**: `/settings` and `/latency` (the latency page exposes monitor targets/topology, so it's gated).
- Login rate limit: 5 failures per email + 12 per IP, per 15-minute window → 429. DB-backed, so it holds across serverless instances.

## Country flags & CDN

Country comes from **ipinfo.io**, flag images from **flagcdn.com**. The node's public IP is extracted CDN-aware, in this order: `cf-connecting-ip` → `true-client-ip` → `x-real-ip` → first `x-forwarded-for` → `x-vercel-forwarded-for`. Private/LAN IPs are skipped.

Consequence: behind Cloudflare/Vercel this "just works". On a **bare self-host with no trusted proxy**, these headers are client-settable, so a caller could spoof their IP — affecting the country flag and the per-IP login limit. The per-**email** login limit is unaffected, so account brute-force is still capped. If you expose the port directly, front it with a proxy that sets `X-Real-IP` and strips client-sent forwarding headers.

## Database tables (reference)

Auto-created; listed so you know where to poke for manual ops.

| Table | Holds |
|---|---|
| `nodes` | latest host/metrics JSON, `last_seen`, `ip`, `country`, `sort_order` |
| `metrics_history` | time series (cpu, mem, disk, net, disk IO); pruned by the cron |
| `users` / `sessions` | admin accounts / login sessions |
| `app_settings` | node token, ipinfo token, notification config (key/value JSON) |
| `alert_rules` / `alert_state` | load alert rules + per-node firing state |
| `offline_settings` | per-node offline config + episode state |
| `ping_tasks` / `ping_results` | latency monitors + samples |
| `auth_attempts` | login rate-limit ledger (pruned by the cron) |
