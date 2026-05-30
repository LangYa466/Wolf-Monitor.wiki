# Install nodes

The node is a single static Go binary (no CGO, no deps). Get the **node token** from Settings → Servers first; it's the `-t` value below.

`-e` is the master endpoint, `-t` the token (Komari-compatible flag names).

## One-click install (recommended)

Installs a prebuilt binary from GitHub Releases as a **boot-autostart service**.

**Linux / macOS** — systemd (Linux) or launchd (macOS):
```sh
wget -qO- https://raw.githubusercontent.com/LangYa466/Wolf-Monitor/main/node/install.sh \
  | sudo bash -s -- -e https://your-master -t <NODE_TOKEN>
```

**Windows** — elevated PowerShell, installs a Windows service:
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "iwr 'https://raw.githubusercontent.com/LangYa466/Wolf-Monitor/main/node/install.ps1' -UseBasicParsing -OutFile 'install.ps1'; & '.\install.ps1' '-e' 'https://your-master' '-t' '<NODE_TOKEN>'"
```

### Installer flags

| Flag (sh) | Flag (ps1) | Meaning | Default |
|---|---|---|---|
| `-e` | `-e` / `-Endpoint` | master URL (`ws://`, `wss://`, `http://`, `https://`) | — (required) |
| `-t` | `-t` / `-Token` | node token | — (required) |
| `-T` | `-T` / `-Transport` | `ws` or `http` — use **`http`** for a Vercel master | `ws` |
| `-i` | `-i` / `-Interval` | report interval (seconds) | `3` |
| `-p` | `-Proxy` | GitHub download proxy, e.g. `https://ghfast.top` | none |
| `-V` | `-V` / `-Version` | pin a release tag, e.g. `v1.0.0` | `latest` |
| `--insecure` | `-Insecure` | skip TLS verification (self-signed master) | off |

China / slow GitHub: add `-p https://ghfast.top` (sh) or `'-Proxy' 'https://ghfast.top'` (ps1).

### Service management

- **Linux**: `systemctl status|restart|stop wolf-node`, logs `journalctl -u wolf-node -f`. Installed with `systemctl enable` → starts on boot.
- **macOS**: `launchctl list | grep io.wolf.node`; plist at `/Library/LaunchDaemons/io.wolf.node.plist` (`RunAtLoad` → boots).
- **Windows**: `Get-Service wolf-node`, `Restart-Service wolf-node`; `sc.exe` service with `start=auto` → boots. Binary at `%ProgramData%\wolf\wolf-node.exe`.

Re-running the installer upgrades in place (stops, replaces the binary, restarts).

## Manual / build from source

```sh
cd node
go build -o wolf-node .
GOOS=linux   GOARCH=arm64 go build -o wolf-node-arm64 .   # cross-compile examples
GOOS=windows GOARCH=amd64 go build -o wolf-node.exe .
./wolf-node -e wss://your-master -t <NODE_TOKEN>
```

## Configuration (manual runs)

Resolution order, later wins: defaults → `config.json` → `WOLF_*` env → flags.

| Flag | Env | Default | Notes |
|---|---|---|---|
| `-master` / `-e` | `WOLF_MASTER` | `ws://127.0.0.1:8080` | scheme auto-normalised to the transport |
| `-token` / `-t` | `WOLF_TOKEN` | — | must match the master's node token |
| `-transport` | `WOLF_TRANSPORT` | `ws` | `http` for Vercel |
| `-interval` | `WOLF_INTERVAL` | `3` | seconds |
| `-insecure` | `WOLF_INSECURE` | `false` | skip master TLS verify |
| — | `WOLF_CONFIG` | `./config.json` | config file path |

## Latency probes (ICMP/TCP)

Nodes also run latency monitors assigned in Settings → Latency. No node-side config needed. But ICMP has privilege requirements:

- **Windows**: needs raw sockets → run the service (it runs with sufficient privilege as a service) or elevated. TCP probes need nothing special.
- **Linux**: unprivileged ICMP works only if `net.ipv4.ping_group_range` allows your group. Otherwise run the node as root (the installer's systemd unit does), or grant `CAP_NET_RAW` and set `WOLF_ICMP_PRIVILEGED=1`.
- **TCP probes** work everywhere with no privileges (a bare host defaults to port 80; use `host:port` to override).

## Identity

A node is identified by its **hostname**. Run multiple nodes only with **distinct hostnames** — two machines sharing a hostname collide into one dashboard entry. The node's public IP (for the country flag) is taken from the request, CDN-aware.
