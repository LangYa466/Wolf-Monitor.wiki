# Deploy the master

The master is the `master/` directory (Next.js App Router). Two ways to run it. Choose based on whether you can hold a long-lived WebSocket:

| | Vercel / serverless | Self-host (`server.js`) |
|---|---|---|
| Node transport | **`http`** only (no persistent WS) | `ws` (default) **or** `http` |
| Alert evaluation | automatic, driven by node reports | report-driven **+** a 30s loop |
| Best for | zero-ops, free tier | full control, WebSocket |

Either way you need a **remote PostgreSQL** first.

---

## 1. PostgreSQL

Any reachable Postgres works (Neon, Supabase, RDS, self-hosted). The schema auto-creates on first request — you don't run migrations.

**On serverless (Vercel) use a POOLED connection string.** Functions are short-lived and a direct connection per invocation will exhaust the server. Neon: use the `-pooler` host. Supabase: use the connection pooler URI (port 6543, "Transaction" mode).

TLS is **verified by default** since v1.0.0. If your provider ships an incomplete chain you'll get a cert error — fix it with one of:
- `PG_CA_CERT` = the CA cert (PEM, or base64 of the PEM), or
- `PGSSL=no-verify` (keeps encryption, skips verification — last resort), or
- `PGSSL=disable` / `?sslmode=disable` for a local plaintext DB.

---

## 2a. Deploy on Vercel

1. Push the repo to GitHub and **Import Project** on Vercel. Set **Root Directory = `master`**.
2. Add the one env var: `DATABASE_URL` (pooled). Optionally `CRON_SECRET` (see below).
3. Deploy → open `https://<app>.vercel.app` → you're redirected to **`/setup`**. Create the admin account.
4. Settings → Servers → copy the **node token**. Run nodes with **`-transport http`**:
   ```sh
   wolf-node -e https://<app>.vercel.app -t <NODE_TOKEN> -transport http
   ```

**Alert evaluation needs no cron.** It's **driven by node reports**: every report triggers a throttled evaluation (at most ~once/minute, claimed atomically so concurrent reports don't double-run, executed after the response so it never delays the node), plus an hourly retention cleanup. So as long as **any node is reporting**, alerts and offline detection keep ticking — no Vercel Pro, no Vercel Cron, no external pinger. (There is no `crons` entry in `vercel.json`.)

The one gap: if **every** node stops reporting (or a **single-node** deployment whose only node dies), there's no report to trigger evaluation, so that final offline can't be detected by this mechanism. If you need that covered, add a cheap external ping every few minutes to `GET https://<app>.vercel.app/api/cron/check` (cron-job.org, UptimeRobot, or a GitHub Actions `schedule`; send `Authorization: Bearer <CRON_SECRET>` if you set one). For most multi-node setups you don't need it.

Behind **Cloudflare or any CDN**: point the CDN at the Vercel app and use the CDN hostname as the node endpoint. Real client IP is read from `cf-connecting-ip` / `x-forwarded-for`, so country lookup and login rate-limiting stay correct.

---

## 2b. Self-host (with node WebSocket)

`server.js` serves the dashboard **and** the `/api/ws/node` WebSocket on one port, and runs the alert-evaluation loop itself.

```sh
cd master
pnpm install
pnpm build
DATABASE_URL=postgres://user:pass@host:5432/wolf PORT=8080 pnpm start:ws
```

Open `http://<host>:8080`, complete `/setup`, copy the node token, then run nodes with the default `ws` transport:
```sh
wolf-node -e ws://<host>:8080 -t <NODE_TOKEN>          # ws:// → also wss:// if behind TLS
```

Put it behind nginx/Caddy for TLS. Forward the upgrade headers so WebSockets work and the real IP reaches the app:
```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Run it under a process manager (systemd / pm2) so it restarts. Minimal systemd unit:
```ini
[Service]
WorkingDirectory=/opt/wolf-monitor/master
Environment=DATABASE_URL=postgres://... 
Environment=PORT=8080
ExecStart=/usr/bin/pnpm start:ws
Restart=always
[Install]
WantedBy=multi-user.target
```

Self-host tunables: `EVAL_INTERVAL_MS` (eval loop, default 30000), `PORT`/`HOST`, `PG_POOL_MAX`. If you don't set `CRON_SECRET`, `server.js` prints a warning because `/api/cron/check` is then unauthenticated (low risk — it only triggers evaluation — but set it if the port is exposed).

---

## First-run setup

On first visit with no admin, every path redirects to **`/setup`**. Enter email + password (≥ 8 chars; the form is wired for the browser's password generator). That account:
- gets you into **Settings**,
- generates the **node token**,
- is the login for the whole app — by default the dashboard requires login too. To publish a guest status page, enable **Settings → Servers → Public dashboard** (the guest view hides IPs); `/settings` and `/latency` stay admin-only.

Login is rate-limited (5 failures/email and 12/IP per 15 min → HTTP 429). There's no "forgot password" — to reset, delete the row from the `users` table (and `sessions` to force re-login).
