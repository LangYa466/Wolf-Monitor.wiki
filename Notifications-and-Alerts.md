# Notifications & Alerts

All configured in **Settings**, evaluated on a schedule (Vercel Cron or the self-host loop), delivered to Telegram and/or a webhook. Nothing fires unless the evaluation tick runs — see the cron note in [Deploy-Master](Deploy-Master).

## Channels (Settings → Notifications)

Enable the toggle, then fill at least one channel:

- **Telegram** — Bot Token, Chat ID, optional `message_thread_id` (for supergroup topics), and the API endpoint (default `https://api.telegram.org/bot`; change it only if you proxy the Telegram API).
- **Webhook** — a URL that receives `POST {"level","event","client","message","text","ts"}`.

Hit **Send test** to verify before saving. Env vars (`NOTIFY_TELEGRAM_*`, `NOTIFY_WEBHOOK_URL`) act as a fallback only if nothing is configured in Settings.

### Message template

Placeholders: `{{emoji}}` `{{event}}` `{{client}}` `{{message}}` `{{time}}`. Default:
```
{{emoji}}
Event: {{event}}
Clients: {{client}}
Message: {{message}}
Time: {{time}}
```
`{{emoji}}` is the severity tag — a plain-text label (`[ALERT]`, `[RECOVERED]`, `[OFFLINE]`, `[ONLINE]`), not an emoji (the project is emoji-free). Values are substituted literally and once — a node literally named `{{time}}` won't expand. Telegram messages are sent as plain text (no Markdown/HTML parse mode), so special characters are safe.

Notifications fire on **state transitions** (problem → fires once, recovery → fires once), and a sustained problem re-notifies every **30 min**.

## Load alerts (负载通知)

Fire when a metric stays at/above a threshold for at least a time-ratio of the samples in a trailing window.

| Field | Example | Meaning |
|---|---|---|
| Metric | CPU / RAM / DISK | which signal |
| Threshold | `80` | percent |
| Ratio | `0.8` | fraction of samples in the window that must be over threshold |
| Window | `15` | minutes |
| Servers | blank = all, or a list of hostnames | scope |

Example: CPU ≥ 80% for 80% of the last 15 minutes. The ratio smooths over spikes — a single blip won't page you; sustained load will. Needs at least a couple of samples in the window to evaluate.

## Offline alerts (离线通知)

Per server: enable + a **grace period** (e.g. 180s). If no report arrives within the grace window the node is marked offline and you're notified; a recovery notice is sent when it reports again. Set grace comfortably above the node's report interval (default 3s) plus normal network jitter.

## Latency monitors (延迟监测)

Selected nodes probe a target on an interval and the results show on `/latency` (login required).

| Field | Notes |
|---|---|
| Target | `ip` / `host` / `host:port` (TCP bare host → :80) |
| Type | `tcp` (no privileges) or `icmp` (see ICMP notes in [Install-Nodes](Install-Nodes)) |
| Interval | seconds |
| Servers | a grouped, searchable picker with two modes: **Include** (allowlist — blank = all nodes) or **Blacklist** (every node probes the target except those selected). Group the list by region or status. |

Nodes pull their assignments from the master and post samples back; if a probe times out it's recorded as unreachable. Use this to watch reachability between your fleet and external endpoints (gateways, peers, upstreams). The per-server detail page's **Network** tab also shows that server's own latency results.

## Scheduling recap

Evaluation runs from three sources (whichever fires first; all are throttled/idempotent):
- **Node reports** — every report triggers a throttled evaluation (~once/min). This is the primary driver and means alerts work on **Vercel Hobby** with no cron setup, as long as a node is reporting.
- **Vercel Cron** — `/api/cron/check` every minute (Pro) / daily (Hobby). Backstop + retention cleanup.
- **Self-host loop** — `server.js` runs every `EVAL_INTERVAL_MS` (30s default).

Edge case: if **no** node is reporting at all (everything down, or a single node that died), report-driven evaluation can't run — cover it with an external ping to `/api/cron/check` if you need it. See [Deploy-Master](Deploy-Master).

If alerts never arrive, first **Send test** to confirm the channel, then confirm nodes are reporting and the rule's window/ratio is actually met.
