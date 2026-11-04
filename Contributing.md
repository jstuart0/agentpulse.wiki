# Contributing

AgentPulse is early — a small cohesive codebase where each feature touches 3–8 files. That's a great place to learn Bun + Hono + Drizzle + React 19 by shipping real features, and a frustrating place to drop a monster PR that touches 80 files. Both can happen; pick one.

## Before you start

- [10 good first issues](https://github.com/jstuart0/agentpulse/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are tagged with file paths + acceptance criteria. Start with those.
- Open-source contributions of any size are welcome — small ones land fast, big ones need a short design comment on the issue first.

## Dev setup

```bash
# Requires Bun 1.x and Node 20+ for the Vite dev server proxy.
git clone https://github.com/jstuart0/agentpulse
cd agentpulse
bun install

# Local SQLite DB at ./data/agentpulse.db
bun run dev
```

`bun run dev` starts the API (port 3000) + Vite dev server (port 5173) concurrently. The frontend proxies `/app-api/v1/*` to the API so cookie auth works.

For the AI control plane to actually work, also set:

```bash
export AGENTPULSE_AI_ENABLED=true
export AGENTPULSE_SECRETS_KEY=test-key-32-chars-long-dev-only-yeah
```

## Commands you'll run

| | |
|---|---|
| `bun run dev` | API + Vite dev server |
| `bun run dev:server` | API only |
| `bun run typecheck` | `tsc --noEmit` — pre-commit sanity |
| `bun test` | Full test suite |
| `bunx biome check --fix src/` | Lint + auto-fix |
| `bun run build` | Production build (catches Vite errors) |

## Repo layout

```
src/
├── server/
│   ├── routes/            HTTP endpoints (Hono routers)
│   ├── services/          Business logic
│   │   ├── ai/            Watcher, LLM adapters, classifier, inbox, digest
│   │   ├── ask/           Global Ask chat (resolver, context, service)
│   │   ├── channels/      Notification channels (Telegram today)
│   │   └── *.ts           Session tracker, name generator, telemetry, …
│   ├── db/                Drizzle schema (SQLite + Postgres, per-dialect) + client + migrations
│   ├── auth/              API key (ingest/observe/manage scopes), forwardauth header trust, local session, supervisor token
│   └── ws/                WebSocket handler with pub/sub
├── web/
│   ├── pages/             Top-level routes (Dashboard, SessionDetail, Ask, …)
│   ├── components/        Reusable UI
│   ├── stores/            Zustand stores (sessions, events, labs, user, prefs, tabs, reachability, ...)
│   ├── hooks/             useSessions, useWebSocket
│   └── lib/               API client, theme, utils
├── shared/                Types shared between server + web
└── supervisor/            Per-machine supervisor: launch/control, the report gate, offline outbox, Codex approvals

packages/agentpulse-mcp/   MCP server package (publishes as @craze0/agentpulse-mcp)
deploy/k8s/                Reference k8s manifests
deploy/overlays/postgres/  Kustomize overlay for Postgres-backed deployments
scripts/                   setup.sh, setup-relay.sh, relay.ts, statusline.sh, …
telemetry-worker/          Cloudflare Worker (opt-out usage pings)
thoughts/                  Research + plans (mostly gitignored; a small number of
                            already-merged follow-up stubs remain tracked)
```

## Conventions

- **Biome** for formatting (tabs, double quotes, semicolons). Run `bunx biome check --fix` before committing.
- **Drizzle schema, two dialects** — schema lives in `src/server/db/schema/{core,ai,ask-projects}/`, one file per table, with per-dialect entry files (`schema/sqlite.ts`, `schema/postgres.ts`). A schema change needs migrations generated for **both** dialects in lockstep: `bun run db:generate:sqlite` and `bun run db:generate:postgres` (writes to `drizzle/sqlite/` and `drizzle/postgres/`). CI fails a PR that adds one without the other. See the repo's `CONTRIBUTING.md` → "Database migrations" for the full workflow, including the legacy SQLite `initializeDatabase()` path still used by existing (non-fresh) SQLite installs.
- **No floating promises** — use `void foo()` or `await`.
- **Tests live next to code** — `foo.test.ts` beside `foo.ts`. Use the shared `src/server/services/ai/__test_db.ts` helper for tests that need a real DB.
- **Hook ingest must be fast** — < 50ms response, always return 200. Real work goes into the event processor which runs async after the response.
- **SQLite datetime** — `YYYY-MM-DD HH:MM:SS` with no T/Z. Use `parseDate()` in the frontend.
- **Session names** generated from adjective-noun pairs (`name-generator.ts`). Don't expose raw UUIDs in UI copy.
- **Feature flags** — Labs flags (`labs-service.ts`) gate *UI visibility*. AI runtime toggles gate *behavior*. `AGENTPULSE_AI_ENABLED` gates *whether the feature is compiled in at all*.
- **Secrets encrypted at rest** — anything sensitive (LLM keys, bot tokens, webhook secrets) goes through `services/ai/secrets.ts` (AES-256-GCM with scrypt-derived keys). Store in `notification_channels.credential_ciphertext` or `settings` JSON blobs.

## Adding a new LLM adapter

See [good-first-issue #1](https://github.com/jstuart0/agentpulse/issues/1) (Mistral) for the walkthrough. Short version:

1. New file under `src/server/services/ai/llm/<name>.ts` implementing `LlmAdapter`.
2. Add the kind to `ProviderKind` in `types.ts`.
3. Wire it into `registry.ts`'s `getAdapter()`.
4. Pricing in `pricing.ts`.
5. UI dropdown entry in `AiSettingsPanel.tsx`.
6. Tests mocking happy-path + a 5xx + auth failure.
7. If the provider supports streaming, implement `completeStream()` for Ask.

## Adding a new notification channel

See [good-first-issue #2](https://github.com/jstuart0/agentpulse/issues/2) (Slack) for the walkthrough. Short version:

1. New file under `src/server/services/channels/<name>.ts` implementing `NotificationChannelAdapter`.
2. Add the kind to `NotificationChannelKind` in `channels/types.ts`.
3. Wire into the registry + channel routes.
4. Build a `<Name>ChannelPanel.tsx` modeled on `TelegramChannelPanel.tsx`.
5. If the channel has interactive callbacks (button taps), add a signed webhook route outside the `api` auth bundle.
6. Tests for signature verification + message formatting.

## Adding an MCP tool

See [[MCP Server]] for the tool catalog and scope model. Short version:

1. New tools live in `packages/agentpulse-mcp/src/tools/<domain>.ts`, registered via
   `registerReadTool()` (observe-eligible reads) or `registerMutatingTool()` (manage-only
   writes) — never a raw `.registerTool()` call outside `server.ts`; a guard
   (`check:mcp-no-raw-register-tool`) fails CI on that.
2. A read tool whose REST DTO carries secrets, env vars, launch specs, or claim tokens must
   register under `flags.hasManage` only, not `flags.hasObserve` — see the file-level comments
   in `tools/catalog.ts` for the audited exclusion list and why.
3. `packages/agentpulse-mcp/` is a self-contained, separately-publishable package: it must not
   import from the main app's `src/server/` or `src/shared/` (`check:mcp-no-cross-boundary-import`
   guards this) and must never write to stdout outside `log.ts`/`cli.ts` (`check:no-console-log-mcp`
   guards this — the stdio transport owns stdout for the JSON-RPC stream).
4. Add the tool to the drift-guard test's expected tool-name set (`tool-invariants.test.ts`) and to
   the catalog table in `docs/MCP.md`.

## Design notes — things that will save you time

- The `api` Hono sub-bundle gets mounted under both `/api` and `/app-api`. Public routes (webhooks, hooks) must be mounted **outside** it because sibling routers' `.use("*", requireAuth())` cascade across the whole bundle when merged via `api.route()`.
- When returning streaming responses, **don't** use Hono's `streamSSE` helper — it sets `Transfer-Encoding: chunked`, forbidden on HTTP/2. Use a plain `new Response(readableStream, { headers })` with `Content-Type: text/event-stream`.
- The watcher should **never** subscribe to `session_updated` — every hook ingest and the 60-second stale sweeper emit that event, flooding the queue. It wakes only at turn boundaries (`turn-identity.ts`).
- **Prompts to a session leave through one function**, `dispatchPrompt` (`proposal-resolution.ts`). A drift test pins its callers; don't add another path.
- **Session rows leave the server through `mapSessionDto`** and `ingest_key_id` never does. Anything that decides access must not read `reported_host`: it is self-declared.
- **A feature touches every client.** Plans carry a Client parity section covering the web dashboard, the MCP package (its wire types are vendored, with parity tests), the phone app, and Telegram/Ask. A contract change (a DTO field, a refusal code, a push payload) counts even when nothing new is visible.
- **Two dialects, in lockstep.** Migrations for SQLite and Postgres are numbered together from `0011` on; list both folders for the next number.
- **Never commit real domains, internal IPs, hostnames or keys.** Replace private values with placeholders before committing.

## PR workflow

1. Fork, branch from `main`.
2. Ship the smallest unit that makes sense as a PR. 3–8 files is great. 50+ files needs a design comment on the issue first.
3. Write tests for the happy path + the edge case you thought about while writing the feature.
4. Biome clean, typecheck clean, tests green locally.
5. Open the PR against `main`. CI runs the same checks.
6. Maintainer review usually within 48h.

## Code of conduct

Be nice. Be specific. Ship small. Reality-check your own PRs before submitting — if you wouldn't review this in 10 minutes, break it up.
