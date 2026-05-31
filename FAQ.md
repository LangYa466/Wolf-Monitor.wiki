# FAQ

**Is the dashboard public?**
Not by default — `/` and the per-server detail pages require login. Flip **Settings → Servers → Public dashboard** to turn `/` into a public status page; the guest view hides sensitive fields (IP). **Settings** and the **Latency** page always require login (latency exposes monitor targets/topology). Want everything private regardless? Leave the public toggle off, or front it with an auth proxy.

**How do I rename a server / why is the URL a random number?**
Set a **Display name** in Settings → Servers (shown on the dashboard, detail page and alerts; falls back to the hostname). Server detail URLs like `/server/7484127525` are the node's internal id run through a format-preserving cipher, so the real sequence isn't exposed or enumerable — the number looks random but maps 1:1. Changing the cipher key/tweak (Settings → Servers, advanced) invalidates existing links.

**Can a target skip certain servers (blacklist)?**
Yes. A latency monitor's server picker has an **Include** mode (allowlist, blank = all) and a **Blacklist** mode (all nodes except the selected ones probe the target).

**Can I have more than one admin?**
Setup creates one account. There's no multi-user UI. Add more by inserting rows into `users` (password hashed with the app's scheme), or just share the one login. Reset a forgotten password by deleting the `users` row and redoing `/setup`.

**How many nodes can it handle?**
It scales with your Postgres, not the app. Each node writes one row + one history row per interval (default 3s), and each browser polls every 3s. Hundreds of nodes are fine on a modest DB; raise the node `-interval` and `PG_POOL_MAX` if you push it.

**How long is history kept?**
`metrics_history` is pruned by the evaluation cron (default ~6h retention). Latency and node state are kept current. If you want long-term graphs, lengthen retention in the prune call or ship the table elsewhere.

**Do I need Telegram?**
No. Use a webhook, both, or neither. Alerts still show as state on the dashboard regardless.

**Does the node need root?**
Only for ICMP latency probes on Linux (or set `net.ipv4.ping_group_range` / `CAP_NET_RAW`), and for some privileged host metrics. Basic CPU/mem/disk/net + TCP probes need no privileges. The installer's systemd unit runs as root for convenience — tighten it if you don't need that (see Caveats).

**Will antivirus flag `wolf-node.exe`?**
Unsigned Go binaries sometimes trip heuristic AV (false positive). Build from source if your policy requires it, or allowlist the binary.

**Do nodes behind NAT / firewalls work?**
Yes. The node dials **out** to the master (ws or http); no inbound ports on the node. Only the master needs to be reachable.

**IPv6?**
Connections work over IPv6; country lookup handles v6 addresses. Private/ULA/link-local addresses are skipped for geo.

**Two machines show as one node — why?**
Identity is the **hostname**. Give each machine a unique hostname.

**How do I uninstall a node?**
- Linux: `systemctl disable --now wolf-node && rm /etc/systemd/system/wolf-node.service /opt/wolf/wolf-node`
- Windows: `sc.exe stop wolf-node && sc.exe delete wolf-node` then remove `%ProgramData%\wolf`
- macOS: `launchctl unload /Library/LaunchDaemons/io.wolf.node.plist && rm` the plist + binary

**How do I change the report interval?**
`-i <seconds>` (installer) / `-interval` (binary) / `WOLF_INTERVAL`. Higher = less DB load and coarser graphs.

**Can one node report to multiple masters?**
No — one master per node process. Run two node processes (distinct config) if you really need it.

**What does it cost?**
$0 is realistic: a free Postgres (Neon/Supabase free tier) + Vercel Hobby (mind the cron limit) or a small VPS for self-host. The node is a few MB of RAM.

**Is there an API?**
Yes, the same routes the UI uses: node ingestion (`/api/report`, `/api/ws/node`, `/api/tasks`, `/api/ping`, token auth), and admin routes (session auth). See [Configuration](Configuration) for the table list and [Development](Development) for the wire contract.

**HTTP vs WebSocket transport — which?**
`ws` = lowest latency, persistent, self-host only. `http` = one POST per sample, required on Vercel/serverless. Functionally identical data; pick by where the master runs.
