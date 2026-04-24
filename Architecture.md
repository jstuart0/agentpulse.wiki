# Architecture

High-level map of how AgentPulse is built. If you're contributing, start here before diving into the source.

## Stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | Bun | One binary, native SQLite, fast TypeScript. |
| HTTP | Hono | Small, fast, composes cleanly with Bun.serve. |
| Frontend | React 19 + Vite + TailwindCSS + Zustand | Fast dev loop, tiny runtime, no Redux ceremony. |
| ORM | Drizzle | Type-safe SQL that doesn't lie to you at runtime. |
| DB | SQLite | Single-file, zero-config, comfortable at home-lab scale. Postgres backend is on the roadmap but not implemented yet. |
| Real-time | Native Bun WebSocket | Low-latency UI updates without a separate pubsub. |
| Telemetry | Cloudflare Worker + D1 | Anonymous opt-out usage metrics. |

## Event flow

```
┌───────────────┐   HTTP hook    ┌───────────────┐  async    ┌──────────────┐
│ Claude Code   │ ──────────────>│  AgentPulse   │─────────> │ Event        │
│ or Codex CLI  │                │  /api/v1/hooks │           │ Processor    │
└───────────────┘                └───────┬───────┘           └──────┬───────┘
       │                                 │                          │
       │ (if remote machine)             │                          │
       ▼                                 ▼                          ▼
┌───────────────┐               ┌────────────────┐         ┌─────────────────┐
│ localhost     │               │ 200 OK (fast)  │         │ SQLite + WS     │
│ relay daemon  │               └────────────────┘         │ broadcast       │
└───────────────┘                                          └────────┬────────┘
                                                                    ▼
                                                             ┌──────────────┐
                                                             │ Dashboard UI │
                                                             └──────────────┘
```

Three guarantees the hook path must uphold:

1. **Fast** — response in <50ms, always return 200. Hook failures must not block the agent.
2. **Idempotent** — hooks may arrive out of order or duplicated; the event processor deduplicates on `trigger_event_id`.
3. **Auth-optional** — if `DISABLE_AUTH=true`, any localhost client can post. Otherwise API key via `Authorization: Bearer ap_xxx`.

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
├── /app-api/v1/channels/telegram/webhook — mirror of the above
└── api (sub-router, merged twice)
    ├── mounted at /api   (no Traefik auth → hooks, supervisors)
    └── mounted at /app-api (Traefik forwardauth → dashboard)
        ├── /v1/health
        ├── /v1/hooks           — API key
        ├── /v1/supervisors/*   — supervisor credential
        ├── /v1/sessions/*      — requireAuth()
        ├── /v1/ai/*            — requireAuth() + AI build enabled
        ├── /v1/ai/ask/*        — requireAuth() + askAssistant labs flag
        ├── /v1/labs/*          — requireAuth()
        └── …
```

The public Telegram webhook is mounted **outside** the `api` sub-bundle because sibling routers (sessions, settings, ai, etc.) use `.use("*", requireAuth())` — wildcard middleware that cascades across the whole bundle when merged with `api.route()`. Bundle isolation is the fix.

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
