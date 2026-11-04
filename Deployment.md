# Deployment

Three deployment shapes are first-class: local Docker, Docker Compose behind Traefik, and Kubernetes with forwardauth SSO (Authentik by default; any forwardauth-capable IdP works — Authelia, oauth2-proxy, Pomerium, Cloudflare Access). Pick the lightest one that fits.

## Local (single user, single machine)

```bash
docker run -d \
  --name agentpulse \
  -p 127.0.0.1:3000:3000 \
  -v agentpulse-data:/app/data \
  -e DISABLE_AUTH=true \
  ghcr.io/jstuart0/agentpulse:latest
```

That's it. Open http://localhost:3000. The `127.0.0.1:` prefix keeps the auth-disabled port off your LAN — never publish it with bare `-p 3000:3000` while `DISABLE_AUTH=true`.

To persist AI features across restarts, also set:

```bash
  -e AGENTPULSE_AI_ENABLED=true \
  -e AGENTPULSE_SECRETS_KEY=$(openssl rand -hex 32) \
```

`AGENTPULSE_SECRETS_KEY` must be 32+ characters. **Write it down** — if you lose it, all encrypted credentials (LLM API keys, Telegram bot token) become unrecoverable. Store it in a password manager.

## Homelab (Docker Compose behind Traefik)

```yaml
# compose.yaml
services:
  agentpulse:
    image: ghcr.io/jstuart0/agentpulse:latest
    volumes:
      - agentpulse-data:/app/data
    environment:
      AGENTPULSE_AI_ENABLED: "true"
      AGENTPULSE_SECRETS_KEY: "${AGENTPULSE_SECRETS_KEY}"
    labels:
      traefik.enable: "true"
      # Dashboard (behind your forwardauth IdP)
      traefik.http.routers.agentpulse.rule: "Host(`agentpulse.example.com`)"
      traefik.http.routers.agentpulse.middlewares: "forwardauth@file"
      traefik.http.routers.agentpulse.tls.certresolver: "le"
      # Public hook + webhook paths — NO auth middleware
      traefik.http.routers.agentpulse-public.rule: "Host(`agentpulse.example.com`) && (PathPrefix(`/api/v1/hooks`) || PathPrefix(`/api/v1/channels/telegram/webhook`) || PathPrefix(`/setup`))"
      traefik.http.routers.agentpulse-public.tls.certresolver: "le"

volumes:
  agentpulse-data:
```

Two Traefik routers: one with forwardauth (Authentik by default) for the dashboard, one without for paths that need to be publicly reachable (hook ingest, Telegram webhook, setup scripts).

## Kubernetes (reference manifests)

The repo's `deploy/k8s/` directory has the manifests used in production:

- `00-namespace.yaml`
- `01-secret-template.yaml` — env vars + `AGENTPULSE_SECRETS_KEY` (create this out-of-band, never commit).
- `02-configmap.yaml` — non-secret config.
- `03-pvc.yaml` — persistent volume claim for `/app/data` (Ceph-backed in the reference setup).
- `04-deployment.yaml` — deployment (SQLite default; Postgres overlay enables multi-replica).
- `05-service.yaml` — ClusterIP.
- `06-middleware.yaml` — Traefik forwardauth + https-redirect middleware.
- `07-ingressroute.yaml` — multiple routes: public hooks, public Telegram webhook, public setup scripts, protected dashboard.

```bash
kubectl create secret generic agentpulse-secrets \
  -n agentpulse \
  --from-literal=AGENTPULSE_SECRETS_KEY=$(openssl rand -hex 32)

kubectl apply -k deploy/k8s/
```

### Postgres (multi-replica)

As of v0.4.0, multi-replica deployments are supported via the `deploy/overlays/postgres/` Kustomize overlay. The overlay:

- Sets `DATABASE_URL` to a Postgres connection string (fill in `secret-patch.yaml`, gitignored).
- Removes the SQLite backup sidecar.
- Switches the deployment strategy to `RollingUpdate`.

Rolling deploys are safe: each replica acquires a session-level `pg_advisory_lock` on its migration client connection before running Drizzle migrations. Two replicas booting simultaneously serialize on that lock; no external coordination needed.

```bash
# Fill in deploy/overlays/postgres/secret-patch.yaml (see the .example file)
kubectl apply -f deploy/overlays/postgres/secret-patch.yaml -n agentpulse
kubectl apply -k deploy/overlays/postgres/
```

See `deploy/overlays/postgres/README.md` for the full pre-flight checklist.

**Connection pool tuning**: `AGENTPULSE_PG_POOL_MAX` (integer [1, 100], default 10). Size based on your Postgres `max_connections` and replica count.

SQLite + `WAL` continues to handle single-pod deployments fine. Use the base manifests (`kubectl apply -k deploy/k8s/`) for single-replica SQLite deployments.

### Upgrading

Release-by-release notes, including the migrations added since 0004, are on [[Upgrading]]. In short: v0.6.0 added migration 0003 and 0004, v0.7.0 added 0005 to 0009 (retention index, search indexes, ownership, acknowledgement timestamps, exclude flag), v0.7.1 added the reported-host column, v0.8.0 added session summaries, v0.9.0 added the watcher tables, and main since then adds 0013 to 0020.

### Upgrading to migration 0003 / 0004

If you're upgrading across the release that added `events.dedup_key` (hook-delivery
dedup, migration 0003) or the one that added Copilot CLI support and an
`(agent_type, last_activity_at)` sessions index (migration 0004), read
[[Upgrading]] first — Postgres deployments with a large `events`/`sessions`
table may want to build the new indexes out-of-band before rolling out.
**Re-run every installer after upgrading past migration 0004** — Codex's hooks
are rewritten in the new `command` shape and need a `/hooks` re-trust inside
Codex once.

## Env vars reference

| Name | Default | Required | Description |
|---|---|---|---|
| `PORT` | `3000` | | Bun HTTP port. |
| `HOST` | `127.0.0.1` | | Bind address. The published Docker image overrides this to `0.0.0.0` via `ENV HOST=0.0.0.0`; a bare `bun run start` binds localhost only. |
| `DISABLE_AUTH` | unset | | `true` skips all dashboard + hook auth. Local only. Never combine with binding `0.0.0.0`/publishing the port to your LAN. |
| `DATABASE_URL` | `""` (SQLite) | | Postgres connection string. When set to a `postgres://...` URL, AgentPulse uses PostgreSQL. Leave unset for SQLite. Example: `postgres://agentpulse:pw@host:5432/agentpulse?sslmode=require`. |
| `AGENTPULSE_PG_POOL_MAX` | `10` | | Postgres connection pool size. Integer [1, 100]. Only relevant when `DATABASE_URL` is set. |
| `AGENTPULSE_LEGACY_INIT` | unset | | SQLite existing-install path. Set `"false"` to force Drizzle migrate on an existing SQLite install. |
| `DATA_DIR` | `/app/data` | | SQLite file location (ignored when Postgres is active). |
| `PUBLIC_URL` | unset | for webhook mode | Canonical external URL. If unset, the Telegram wizard accepts the browser's `window.location.origin`. |
| `AGENTPULSE_AI_ENABLED` | `false` | to enable AI | Compile-time toggle for the whole AI control plane. |
| `AGENTPULSE_SECRETS_KEY` | unset | if AI is on | 32+ char key used to encrypt LLM API keys, Telegram tokens, webhook secrets. **Losing it breaks all stored credentials.** |
| `AGENTPULSE_ALLOW_SIGNUP` | `false` | | Set `true` to allow first-run signup when the users table is empty. Once any user exists, `/auth/signup` needs a signed-in human admin. |
| `AGENTPULSE_LOCAL_ADMIN_USERNAME` | unset | | Bootstrap admin — recreated each boot from env. |
| `AGENTPULSE_LOCAL_ADMIN_PASSWORD` | unset | | Paired with above. 12+ chars required. |
| `AGENTPULSE_OTEL_ENDPOINT` | unset | | OpenTelemetry collector URL for `ai_metric` events. |
| `AGENTPULSE_MODE` | unset | | `solo` or `team`. Fixes the instance mode and stops the UI changing it; anything else stops boot. With `team` the server also refuses to start unless someone can sign in as an admin. |
| `AGENTPULSE_ADMIN_SSO_SUBJECTS` | unset | | Comma-separated identity-provider uids (never usernames) that are admins. Needs the uid header configured; see `deploy/k8s/FORWARDAUTH.md`. |
| `AGENTPULSE_SESSION_CREATE_LIMIT` | `120` | | Team mode: new sessions per person (or ownerless key) per minute. Counted per process. |
| `AGENTPULSE_PUSH_RELAY_URL` | unset | | https URL of the push relay for the companion app. Push is off unless this and `AGENTPULSE_SECRETS_KEY` are both set. |
| `AGENTPULSE_TRUSTED_PROXIES` | unset | | Addresses of your ingress, so the client address used for rate limits (pairing, login) is the real one. The bundled ConfigMap sets a placeholder; narrow it to your ingress's CIDR. |
| `AGENTPULSE_MANAGED_SESSION_MAX_SILENCE_HOURS` | `72` | | A supervisor-launched session silent longer than this stops being exempt from the inactivity sweep and completes. Range 1 to 720. |
| `AGENTPULSE_RETENTION_INTERVAL_MS` | `3600000` | | How often the retention pass runs, clamped to 60 s to 24 h. Retention itself is off until `eventsRetentionDays` is set to a positive number in Settings. |
| `AGENTPULSE_WATCHER_TIMEOUT_SECONDS` | `90` | | Time limit of each watcher model call. Range 10 to 1800. |
| `AGENTPULSE_ASK_ANSWER_TIMEOUT_SECONDS` | `180` | | Time limit of the model call that writes an Ask answer. Range 30 to 1800. |
| `AGENTPULSE_AI_HELPER_TIMEOUT_SECONDS` | `20` | | Time limit of the short helper calls (intent checks, query expansion, alert-rule check). Range 5 to 300. |
| `AGENTPULSE_AI_FAST_PROVIDER_TIMEOUT_SECONDS` | `5` | | Time limit of the attempt on the provider chosen for quick calls. Range 1 to 60. |
| `AGENTPULSE_SESSION_SUMMARY_TIMEOUT_SECONDS` | `360` | | Time limit of one session-summary model call, per call. Range 30 to 1800. Use the same value on every replica. |
| `AGENTPULSE_ASK_MAX_CONCURRENT` | `2` | | Ask turns that may run at once per process. Range 1 to 8. |
| `AGENTPULSE_VECTOR_SCAN_MAX_ROWS` / `_MAX_MS` / `_CPU_SHARE` | `50000` / `4000` / `0.3` | | SQLite vector search: bounds on one Ask semantic scan. Vector search itself needs `AGENTPULSE_VECTOR_SEARCH=true`. |
| `AGENTPULSE_CODEX_RESUME_WINDOW_HOURS` | `24` | | Supervisor's Codex observer: follow a rollout file written to within this many hours, wherever it sits. `0` turns it off. |

Client-side settings (`AGENTPULSE_SKIP`, the `~/.agentpulse/exclude` file) are set on each machine, not on the server. The README's configuration table is the complete list.
| `AGENTPULSE_TELEMETRY` | `on` | | Set `off` to opt out of anonymous usage pings. |
| `TELEGRAM_BOT_TOKEN` | unset | | Legacy bootstrap — prefer the in-app paste-token wizard. |
| `TELEGRAM_WEBHOOK_SECRET` | unset | | Same — legacy. |

## Forwardauth SSO trust gate (Kubernetes)

The Kubernetes manifests use three Traefik middlewares to wire forwardauth SSO for the dashboard —
provider-agnostic: Authentik is the documented default (zero config needed), but Authelia,
oauth2-proxy, Pomerium, and Cloudflare Access all work via `FORWARDAUTH_HEADER_*` env overrides. The
chain runs in this order on every protected route:

1. `agentpulse-strip-client-forwardauth` — removes any client-supplied IdP identity headers,
   preventing header-forgery attacks.
2. `agentpulse-forwardauth` — your IdP validates the session and injects identity headers
   (username, email, groups, etc.) in its response; Traefik copies them upstream.
3. `agentpulse-inject-verify` — Traefik appends a shared-secret verify header. AgentPulse verifies
   this value against `FORWARDAUTH_TRUST_SECRET` before admitting the identity (legacy alias
   `AGENTPULSE_AUTHENTIK_TRUST_SECRET` still accepted for one release).

The inject-verify middleware is the key piece: an IdP's own property-mapping/claims config populates
JWT tokens, not forwardauth response headers, so the header injection must happen at the Traefik
layer instead. See `deploy/k8s/FORWARDAUTH.md` in the repo for the full setup steps (generic
concepts plus per-provider configuration), the Kustomize overlay pattern for the shared secret, and
the secret-rotation runbook (`deploy/k8s/RUNBOOK-secrets-rotation.md`).

**Setup summary (Authentik, the default)**:

```bash
# 1. Generate shared secret
SECRET=$(openssl rand -hex 32)

# 2. Add to the agentpulse Secret
kubectl -n agentpulse patch secret agentpulse-secrets \
  --type='json' \
  -p='[{"op":"add","path":"/data/FORWARDAUTH_TRUST_SECRET","value":"'"$(echo -n "$SECRET" | base64)"'"}]'

# 3. Inject the same value into agentpulse-inject-verify via your private Kustomize overlay
#    (do not commit it to the base manifest — base uses an empty placeholder)

# 4. Apply and restart
kubectl apply -k deploy/k8s-homelab/
kubectl -n agentpulse rollout restart deployment/agentpulse
```

## Public-facing routes (must bypass auth)

| Path | Why |
|---|---|
| `/api/v1/health` | Liveness / startup probes. |
| `/api/v1/ready` | Readiness probe — kubelet has no forwardauth session. |
| `/api/v1/hooks` | Hook ingest. Authenticated by API key bearer (`ingest` scope). |
| `/api/v1/hooks/status` | Semantic status updates. Same auth. |
| `/assets/*` | Vite-built JS/CSS chunks. Browsers need these before any auth session exists; a forwardauth redirect breaks Vite's dynamic import with a MIME mismatch otherwise. |
| `/api/v1/auth/me`, `/api/v1/auth/login`, `/api/v1/auth/logout`, `/api/v1/auth/signup` | Login-page bootstrap and local-account auth flows. The login page calls `/auth/me` to detect whether the user is already signed in. |
| `/api/v1/channels/telegram/webhook` | Telegram bot callback. Authenticated by HMAC secret header. |
| `/setup.sh`, `/setup-relay.sh`, `/install-local.sh`, `/install-local.ps1` | Setup scripts. Anyone who can reach the server can pull them. |
| `/api/v1/pair` | A phone redeeming a one-time pairing code has no session yet. The code is the credential: 100 bits, five minutes, single use, and every failure answers the same `invalid_code`. Root-mounted and exempted in `07-ingressroute.yaml`. |
| `/api/v1/supervisors/*` | Supervisor agents on remote machines have no forwardauth session; per-endpoint `requireSupervisorAuth()` is the auth boundary. Root-mounted ahead of the operator route bundle (AGEN-17) so it can never be shadowed by the operator scope gate. |

`/api/v1/auth/change-password` is intentionally **not** bypassed — it enforces `requireAuth()` in-handler.

Everything else must be behind whatever dashboard auth you use (forwardauth SSO, local accounts, `DISABLE_AUTH`).

## Backups

One file: `/app/data/agentpulse.db` (plus `.db-shm` and `.db-wal` during operation). Stop the container, copy it, start it back. Or use SQLite's `.backup` command for online backups.

The encrypted credentials are useless without the `AGENTPULSE_SECRETS_KEY` — store it somewhere separate from your DB backups.

## Upgrades

Pull the new image, run the old container down, start the new one up. Migrations are idempotent (`CREATE TABLE IF NOT EXISTS` + `ALTER TABLE ADD COLUMN` with retry-on-lock). **No downtime migration step required.**

**SQLite**: rolling k8s upgrades work but hit brief write contention during the migration window — the migration loop retries locks with exponential backoff so the new pod never starts against a stale schema. For this reason, the SQLite base manifests use `Recreate` strategy.

**Postgres**: rolling upgrades are safe (no write contention during migration) because the `pg_advisory_lock` serializes replica boot across the migration step. The Postgres overlay uses `RollingUpdate`.

### Upgrade order and what restarts

- **Server first, then supervisors.** This holds for the offline outbox and for Codex approvals. An older server ignores the delivery id, replay header and `occurredAt` a new supervisor sends, and doesn't tell supervisors it supports approvals.
- **A re-run of `install-local.sh` is an upgrade and restarts both services** (systemd and launchd). That ends the sessions the supervisor launched: headless and Codex sessions on both platforms and, on Linux, terminal sessions it started as its own children. Terminals it opened on macOS keep running. Finish or stop managed sessions first.
- **Postgres migrations take locks.** `0018` adds a column to `events` and `0020` adds a foreign key to `sessions`, each a brief lock held until the whole migration batch commits. Set `lock_timeout` for the migrating role for the deploy so it fails fast instead of queueing behind a long query. See `deploy/k8s/README.md`.
- **Take a backup before** v0.9.0's migration 0012 (it deletes old no-op watcher rows) and before migration 0020 (forward-only).
- **Keep one replica for the AI and mobile features.** Rolling updates on the Postgres overlay are safe for migrations, but the watcher's timers, the Ask turn limiter, the summary breaker, the push schedulers and several rate limits are per process memory. With N replicas those limits are N times looser, and a push scheduler runs once per replica.

## Pairing a phone and push notifications

Settings → Mobile → "Pair a phone" needs nothing special beyond a reachable server URL. Registering the phone needs `AGENTPULSE_SECRETS_KEY` (it encrypts the phone's push send token). Push notifications additionally need `AGENTPULSE_PUSH_RELAY_URL`. Set `AGENTPULSE_TRUSTED_PROXIES` so the pairing rate limit sees the real client address. The server-side design is in [[Architecture]].

## Managed Codex approvals: deployment notes

- The supervisor answers approvals only over https to the server, or when the server is on the same machine. Plain `http://` to another machine makes the host decline every request and the session page says so.
- Managed Codex runs over stdio. After upgrading a supervisor, kill any `codex app-server --listen` process an older one left behind.
- `codex_approval_audit` is append-only (triggers refuse deletes and most updates). The triggers stop the application, not a database owner: run the application as a role that doesn't own the tables.
- Release checklist for new Codex versions: `deploy/k8s/README.md` → "Release checklist: Codex approvals".

## Observability

- **Health** — `GET /api/v1/health`. It also reports `retention` (the last retention pass: rows, summaries and receipts deleted).
- **Logs** — structured JSON on stdout (one `{"type":"ai_metric",...}` per watcher run, standard Hono access logs).
- **OTel** — set `AGENTPULSE_OTEL_ENDPOINT` to forward metrics + traces to your collector.
- **Diagnostics** — `GET /api/v1/ai/diagnostics` returns queue depth, flags, provider reachability.
