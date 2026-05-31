# Wolf-Monitor

Self-hosted server monitoring: a Go probe (`node`) reports CPU / memory / disk usage + IO / network and runs TCP/ICMP latency probes; a Next.js master stores everything in PostgreSQL and serves a live dashboard — an overview grid plus a per-server detail page with live charts — with load/offline/latency alerts and Telegram notifications. The UI is bilingual (繁體中文 / English, toggled from the header).

The master needs **one** env var — `DATABASE_URL`. Everything else (admin login, node token, ipinfo token, notification channels) is configured in the dashboard and lives in the DB.

## Pick your path

- **[Deploy the master](Deploy-Master)** — Vercel (serverless) or self-host (with the node WebSocket). Includes the PostgreSQL setup.
- **[Install nodes](Install-Nodes)** — one-click installers for Linux/macOS/Windows, flags, services, ICMP.
- **[Configuration](Configuration)** — env vars, DB-backed settings, token rotation, ipinfo, CDN.
- **[Notifications & Alerts](Notifications-and-Alerts)** — load/offline/latency rules, Telegram/webhook, templates.
- **[Caveats & Troubleshooting](Caveats-and-Troubleshooting)** — the gotchas that actually bite. Read this.

## 60-second mental model

```
 wolf-node ──ws (self-host) / http (Vercel)──► master ──► PostgreSQL
  (Go agent)        token auth                 (Next.js)      (remote)
                                                   │ SSR + poll
                                                   ▼
                                              browser dashboard
```

- Node → master auth = a shared **node token** (generated at first-run setup, shown in Settings → Servers).
- Browser → master auth = an **email/password admin account** (first visit forces `/setup`). The dashboard is **login-required by default**; an admin can turn on a **public (guest) view** in Settings, which shows live servers with sensitive fields (IP) hidden. Settings and the Latency page are always admin-only.
- Server detail URLs use an opaque fixed-width id (e.g. `/server/7484127525`) so the internal sequence isn't exposed or enumerable.
- Evaluation (alerts/offline) is driven by node reports (no cron needed on Vercel), with the self-host `server.js` loop / `/api/cron/check` as a backstop.

First deploy? Go to **[Deploy-Master](Deploy-Master)**, then **[Install-Nodes](Install-Nodes)**.
