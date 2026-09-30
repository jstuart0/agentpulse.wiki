# Architecture

High-level map of how AgentPulse is built. If you're contributing, start here before diving into the source.

## Stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | Bun | One binary, native SQLite, fast TypeScript. |
| HTTP | Hono | Small, fast, composes cleanly with Bun.serve. |
| Frontend | React 19 + Vite + TailwindCSS + Zustand | Fast dev loop, tiny runtime, no Redux ceremony. |
| ORM | Drizzle | Type-safe SQL that doesn't lie to you at runtime. |
| DB | SQLite (default) or PostgreSQL | SQLite: single-file, zero-config, OSS quickstart. Postgres: multi-replica, managed DB deployments. Set `DATABASE_URL=postgres://...` to opt in. Added in v0.4.0. |
| Real-time | Native Bun WebSocket | Low-latency UI updates without a separate pubsub. |
| Telemetry | Cloudflare Worker + D1 | Anonymous opt-out usage metrics. |

## Event flow

```
┌───────────────┐   HTTP hook    ┌───────────────┐  async    ┌──────────────┐
│ Claude Code   │ ──────────────>│  AgentPulse   │─────────> │ Event        │
│               │                │  /api/v1/hooks │           │ Processor    │
├───────────────┤                └───────┬───────┘           └──────┬───────┘
│ Codex CLI /   │  detached          │                          │
│ Copilot CLI   │  command hook      │                          │
│ (curl, backgrounded, always exits 0)  │                          │
└───────┬───────┘                        │                          │
       │                                 │                          │
       │ (if remote machine)             │                          │
       ▼                                 ▼                          ▼
┌───────────────┐               ┌────────────────┐         ┌─────────────────┐
│ localhost     │               │ 200 OK (fast)  │         │ DB + WS         │
│ relay daemon  │               └────────────────┘         │ broadcast       │
└───────────────┘                                          └────────┬────────┘
                                                                    ▼
                                                             ┌──────────────┐
                                                             │ Dashboard UI │
                                                             └──────────────┘
```

Codex and Copilot CLI don't get AgentPulse's own async HTTP hook type — only Claude Code supports it. Instead their `hooks.json`/`~/.copilot/hooks/agentpulse.json` entries run a small detached shell `command` that drains the payload, backgrounds a `curl` POST (2s max-time, independent of the outer hook's own timeout), never writes to stdout/stderr, and always exits `0` — so a hook can never fail an agent's turn or block on a slow AgentPulse. Copilot CLI is observed only (`copilot_cli` in `AGENT_METADATA`, excluded from `LAUNCHABLE_AGENT_TYPES`): it has no launch/prompt/stop path through AgentPulse.

Three guarantees the hook path must uphold:

1. **Fast** — response in <50ms, always return 200. Hook failures must not block the agent.
2. **Idempotent** — hooks may arrive out of order or duplicated. Every stored event carries a server-derived `dedup_key` (a hash of the tool's own `tool_use_id` for tool/permission events, or of the whole delivery body otherwise), backed by a `UNIQUE(session_id, dedup_key)` index — a retried delivery is never stored twice, and this survives process restarts. Optional `X-AgentPulse-Delivery-Id`/`X-AgentPulse-Origin` request headers improve dedup for non-tool events from a caller that can retry a delivery (a relay, the built-in Codex observer).
3. **Auth-optional** — if `DISABLE_AUTH=true`, any localhost client can post. Otherwise API key via `Authorization: Bearer ap_xxx` (an `ingest`-scoped key is enough).

## Data model (condensed)

| Table | Purpose |
|---|---|
| `sessions` | One row per agent session. Status, cwd, is_working, plan, display_name, etc. |
| `events` | Everything the agent emitted — UserPromptSubmit, PreToolUse, PostToolUse, Stop, TaskCreated, TaskCompleted, AssistantMessage. |
| `api_keys` | Hashed API keys for hook-ingest auth. |
| `settings` | Kv store: theme, feature flags, encrypted credentials. |
| `users` / `auth_sessions` | Local username+password accounts. |
| `watcher_configs` | Per-session AI watcher policy (provider, continuations, HITL policy). |
| `watcher_proposals` | LLM decisions — continue / ask / report / stop. |
| `ai_hitl_requests` | Open HITL asks, split from proposals so future channels can reuse. |
| `ai_watcher_runs` | Durable queue with lease-based claim so horizontal scale-out works. |
| `notification_channels` | Per-channel encrypted credentials (Telegram chat id today). |
| `ask_threads` / `ask_messages` | Conversation state for the Ask assistant. |

See [[Data Model]] for the full schema (coming soon).

## Hono routing layout

```
app (root)
├── /api/v1/channels/telegram/webhook   — public, HMAC-auth'd
├── /api/v1/csp-report                  — public (CSP violation receiver)
├── /api/v1/auth/*                      — authRouter, public (login, logout, me, signup)
│                                          /auth/change-password carries requireAuth() in-handler
├── /api/v1/internal/*                  — internalRouter, loopback-only (drain, shutdown)
├── /api/v1/supervisors/*               — supervisorsAgentRouter, supervisor-credential auth
│                                          (root-mounted ahead of the api bundle — AGEN-17, see below)
└── api (sub-router)
    └── mounted at /api/v1 (and /app-api/v1)
        ├── /health                     — public
        ├── /ready                      — public
        ├── /hooks                      — API key (ingest scope)
        ├── /admin/supervisors/*        — requireAuth() + requireScope("manage")
        ├── /sessions/*                 — requireAuth() + requireOperatorScope() (observe/manage)
        ├── /projects/summary           — requireAuth(), observe-scoped
        ├── /projects/*                 — requireAuth() + manage scope
        ├── /ai/*                       — requireAuth() + AI build enabled
        ├── /ai/ask/*                   — requireAuth() + askAssistant labs flag
        ├── /labs/*                     — requireAuth()
        └── …
```

Several routers are mounted directly on `app` (root) rather than via `api.route()`:
`telegramWebhookRouter`, `cspReportRouter`, `authRouter`, `internalRouter`, and — as of the AGEN-17
fix — `supervisorsAgentRouter`. This is intentional. Sibling routers inside the `api` bundle use
`.use("*", requireAuth())`/`requireOperatorScope()` wildcard middleware that Hono cascades across the
entire parent router when merged with `api.route()`. Any router that must expose endpoints with a
*different* auth model (public, loopback-only, or supervisor-credential rather than operator API key)
must escape this by mounting on the root app instead, ahead of `api.route("/api", api)`. (`403a4d5`;
AGEN-17 root-mounted the supervisor agent router the same way after a mount-order bug briefly put it
*inside* the operator bundle, where the wildcard operator gate shadowed every agent-route handler.)
The dashboard-management supervisor routes (`/admin/supervisors/*` — enroll, rotate, revoke) stay
inside the `api` bundle deliberately, since they're operator actions that should go through the
regular SSO/API-key gate.

## AI control plane (v0.2)

```
                  hook event
                     │
                     ▼
          ┌───────────────────────┐
          │ session_event bus     │   ← in-process, not a DB queue
          └───────────┬───────────┘
                      │ debounce 1s
                      ▼
          ┌───────────────────────┐
          │ watcher runner        │   ← enqueues ai_watcher_runs row
          └───────────┬───────────┘
                      │ lease claim
                      ▼
          ┌───────────────────────┐   ┌─────────────────┐
          │ context builder       │──>│ redactor        │
          │ (session metadata +   │   │ (strip secrets) │
          │  tail of events +     │   └────────┬────────┘
          │  plan)                │            │
          └───────────┬───────────┘            ▼
                      │                ┌─────────────────┐
                      └───────────────>│ LLM adapter     │
                                       │ (Anthropic /    │
                                       │  OpenAI-compat) │
                                       └────────┬────────┘
                                                │
                                                ▼
                                       ┌─────────────────┐
                                       │ decision parser │
                                       └────────┬────────┘
                                                │
                       ┌────────────────────────┼──────────────────┐
                       ▼                        ▼                  ▼
                  continue                    ask                report
                 (dispatch                  (create             (write
                  prompt)                   hitl_request)       summary)
```

The watcher's `session_updated` subscription was removed in 0.2 because every hook ingest + every 60-second stale-session tick emitted that event, flooding the queue with no-op "manual" trigger runs. Only `session_event` (real hook events) drives the runner now.

### Action-request approval pipeline (v0.2.0-pre.3)

Every Ask-driven state mutation routes through `ai_action_requests`, an atomic-claim approval table separate from the session-scoped `ai_hitl_requests`:

```
Ask intent → handler → createActionRequest({kind, payload})
                              │
                              ▼ (sits as awaiting_reply)
                       inbox card + Telegram inline buttons
                              │
                          Approve
                              │
                              ▼
                conditional UPDATE awaiting_reply → applying
                       (atomic claim — only one approval wins)
                              │
                              ▼
                       KIND_EXECUTORS[request.kind]
                              │
                              ▼
                    applied / failed / expired
                              │
                              ▼
                  notifyOriginUser(reply text)
```

`KIND_EXECUTORS` is a registry object keyed by `kind`. Adding a new action kind is a one-line registry entry plus an executor function — no dispatch refactor needed. Concurrent web + Telegram approvals can't double-execute because the conditional UPDATE returns 0 rows on the loser.

The 13 action kinds today: `launch_request`, `add_project`, `session_stop`, `session_archive`, `session_delete`, `edit_project`, `delete_project`, `edit_template`, `delete_template`, `add_channel`, `create_alert_rule`, `create_freeform_alert_rule`, `bulk_session_action`.

### Project-level alert rules (v0.2.0-pre.3)

Separate from the per-session watcher. `WatcherRunner` runs a 60-second sweep with re-entry guard that evaluates every active rule against the project's sessions:

- `status_failed` / `status_completed` — fired from `event-processor.markSessionFailed` and the SessionEnd handler, NOT from the periodic sweep (event-driven).
- `status_stuck` — periodic sweep calls `intelligenceForSession` for each candidate.
- `no_activity_minutes` — periodic sweep checks `endedAt IS NULL AND lastActivityAt < cutoff`.
- `freeform_match` — periodic sweep classifies new events with a small yes/no LLM call, gated by per-rule daily token budget.

`project_alert_rule_fires` has a UNIQUE constraint on `(rule_id, session_id)` so each rule fires exactly once per session lifetime. First-run backfill at rule creation pre-populates fire rows for currently-matching sessions so a freshly-created rule doesn't notification-storm.

See [[Projects]] for the data model and [[Ask Assistant]] for the natural-language UX.

## Ask assistant (v0.2)

Different pipeline from the watcher:

```
user prompt
    │
    ▼
resolveCandidateSessions(message)
    │  — tokenize, score, pick top-N
    ▼
buildAskContext(resolved)
    │  — one markdown block per session
    ▼
run LLM via default provider
    │  — streaming on web, non-streaming on Telegram
    ▼
persist assistant message + contextSessionIds
```

Threads are **origin-scoped**: a thread started from the web never delivers to Telegram and vice versa, enforced in the service (`runAskTurn` rejects cross-origin replies).

See [[Ask Assistant]] for deeper detail.

## Deployment shapes

- **Local** — `docker run` with `DISABLE_AUTH=true`. Fine for a single user on a laptop.
- **Homelab** — docker-compose behind Traefik with the IngressRoute manifests in `deploy/k8s/`. Authentik SSO for the dashboard; API-key auth for hook ingest.
- **K8s cluster** — same manifests, Ceph-backed PVC for persistence, MetalLB for load-balancer IPs. See [[Deployment]].

## Where feature-flags live

Three layers of gating, in descending order of permanence:

1. **AGENTPULSE_AI_ENABLED env var** — compile-time-ish. Unset it and AI code paths return 404.
2. **AI runtime toggle** (Settings → AI) — flip at runtime. Kills the watcher loop without restarting.
3. **Labs flags** (Settings → Labs) — per-feature UI visibility. `askAssistant`, `intelligenceBadges`, `telegramChannel`, etc.

Defaults are conservative — Labs flags default off for experimental features, on for shipped ones.
