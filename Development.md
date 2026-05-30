# Development

## Layout

```
node/      Go probe — collector (gopsutil), reporter (ws/http), pinger (tcp/icmp)
master/    Next.js App Router — app/ (pages + api routes), components/, lib/
.github/   release workflow (tag → cross-platform binaries)
```

The wire contract lives in two files that must stay in sync:
`node/collector/types.go` (JSON tags) ↔ `master/lib/types.ts`. Change one, change the other.

## Stack

- **Node**: Go 1.26, no CGO. `gopsutil/v4` for metrics, `gorilla/websocket`, `prometheus-community/pro-bing` for ICMP. Builds static for linux/darwin/windows × amd64/arm64.
- **Master**: Next.js 15 (App Router, RSC), React 19, TypeScript, Tailwind + a small shadcn-style `components/ui` set, `pg` for Postgres, `ws` for the self-host node socket. Node.js runtime on all API routes (they touch `pg`).

## Run locally

**Master**
```sh
cd master
cp .env.example .env          # set DATABASE_URL
npm install
npm run dev:ws                # custom server: http://localhost:8080 + /api/ws/node
# or: npm run dev              # plain Next on :3000 (nodes must use -transport http)
```
Open it, complete `/setup`, copy the node token from Settings → Servers.

**Node**
```sh
cd node
go run . -e ws://localhost:8080 -t <NODE_TOKEN>
```

## Build & release

Binaries are built by `.github/workflows/release.yml` on a version tag:
```sh
git tag -a v1.2.0 -m "v1.2.0" && git push origin v1.2.0
```
The matrix builds `wolf-node_<os>_<arch>[.exe]` for linux/darwin/windows × amd64/arm64 with `-trimpath -ldflags "-s -w"` and attaches them to the GitHub Release. The install scripts download `latest` (or a pinned `-V` tag) from there — keep the asset names in sync with the installers if you touch the matrix.

Master deploys via Vercel (push to `main`) or `npm run build && npm run start:ws` self-hosted.

## API surface

**Node-facing (node token, `Authorization: Bearer`)**
- `POST /api/report` — submit a metrics sample (http transport)
- `GET /api/ws/node` — WebSocket ingestion (self-host `server.js` only)
- `GET /api/tasks` — fetch this node's latency assignments (`?host=`)
- `POST /api/ping` — submit latency samples

**Admin-facing (session cookie)** — `alerts`, `offline`, `ping-tasks`, `notify-config`, `notify-test`, `settings`, `nodes/order`, `auth/*`.

**Public** — `GET /api/nodes` (dashboard), `GET /api/auth/status`.

**Scheduled** — `GET|POST /api/cron/check` (optional `CRON_SECRET`).

The schema auto-creates/extends with `CREATE TABLE / ADD COLUMN IF NOT EXISTS`, so changes are additive — add new columns the same way, never assume a migration step runs.

## Contributing

1. Branch off `main` (`feat/...`, `fix/...`).
2. Keep the change focused; match surrounding style (the master uses Prettier-ish 2-space TS; the node is gofmt).
3. Before pushing: `cd node && go vet ./... && go build ./...` and `cd master && npm run build`.
4. Open a PR against `main` with a short, plain description of what and why.

Commit messages: imperative, no noise. PRs that touch the wire format must update **both** `types.go` and `types.ts`.

## Conventions

- Master env is intentionally minimal — only `DATABASE_URL` is required; everything user-facing is DB-backed config, not new env vars. Don't add env unless it's pure infra.
- API routes return JSON `{ error }` with a proper status; admin routes check `currentUser()` first, node routes check `nodeTokenValid()`.
- Secrets (node token, Telegram) never go in env defaults or logs.
