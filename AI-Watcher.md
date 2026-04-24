# AI Watcher

A per-session, opt-in loop that reads your agent's transcript, decides what should happen next, and asks your approval before acting.

## The problem it solves

You kick off a Claude Code session. Ten minutes later you're in a meeting and the agent has:

- finished the task and is sitting idle waiting for a prompt, or
- hit a compiler error and is asking whether to keep going, or
- completed the happy path and should be told to write tests.

Without a watcher you have to alt-tab to find out. With a watcher you get a push to your phone with Approve / Decline buttons, or the session auto-continues with a next prompt the watcher decided is obvious (and you trust it to decide that).

## Decision model

On each trigger, the watcher builds context (session metadata + plan + tail of meaningful events) and asks the LLM to pick one of five outcomes:

| Decision | When | What happens |
|---|---|---|
| `continue` | Agent clearly finished a turn with an obvious follow-up | Dispatch `nextPrompt` — but **only** if the policy permits unattended dispatch. |
| `ask` | Ambiguous, risky, or high-impact next step | Create an HITL request, deliver to the configured channel (dashboard + Telegram). |
| `report` | Something noteworthy happened (tests passed / error hit) | Post a summary to the timeline. No dispatch. |
| `stop` | Nothing more should happen — turn off the watcher. | Watcher disarms for this session. |
| `wait` | Between actions — re-evaluate soon. | No-op this tick. |

The watcher is **read-only by default** — it cannot dispatch prompts unless the session is in a managed mode (`managed` or `interactive`) AND the channel accepts it. Observed-only sessions (the default) always surface as HITL proposals for you to paste manually.

## Triggers

The watcher is debounced per-session at 1 second. It runs when:

- A **session_event** arrives — meaningful hook events (UserPromptSubmit, Stop, TaskCompleted, plan updates, AI errors).
- The session enters a **managed state transition** (running → cooling_down, etc.).

It **does not** run on arbitrary session-row updates (that was the 0.2 fix — old behavior enqueued ~19 no-op runs/minute per active session).

## Pipeline

```
trigger → debounce 1s → enqueue ai_watcher_runs row
       → lease claim (only one worker processes a session at a time)
       → build context (events + plan + metadata + intelligence hint)
       → redact secrets (default deny-list + user regex rules)
       → call LLM (streaming not needed — short JSON decisions)
       → parse decision (strict JSON, retry once on schema violation)
       → persist proposal + optional HITL request
       → dispatch prompt (only when policy permits)
```

## Guards that keep it safe

- **Durable run queue** (`ai_watcher_runs`) with lease-based claim so two instances can run side-by-side without duplicating LLM calls.
- **Kill switch** (Settings → AI) — cancels every open HITL and ignores new triggers until flipped off.
- **Daily spend cap** (per-session `max_daily_cents` in `watcher_configs`).
- **Redactor** — default rules strip AWS keys, JWTs, bearer tokens, long hex strings. User rules are parsed from regex strings; invalid patterns are logged and skipped, not crashed.
- **Dispatch filter** — the watcher's `nextPrompt` can't contain shell metacharacters pointing at destructive ops (`rm -rf`, credential env vars, curl-pipe-sh). Reject + mark as ask-required.
- **Prompt injection hardening** — the `<transcript>` block in the system prompt is explicitly marked as untrusted data, and the system prompt tells the LLM to ignore instructions inside.

## Policies

Per-session, configurable in the session's AI tab:

| Policy | Behavior |
|---|---|
| `ask_always` | Every decision surfaces as HITL, even `continue`. Default and safest. |
| `ask_on_risk` | Continue is auto-dispatched unless the proposed prompt hits a risk class (destructive command, credential reference, recent test failure). Requires Labs → risk classes. |
| `auto` | Continue auto-dispatches without checking. Only use in fully-managed flows you trust. |

## HITL (human-in-the-loop)

When the watcher decides `ask`, an `ai_hitl_requests` row is created in `awaiting_reply`. It's delivered to:

- The **Session detail → AI tab** — inline Approve / Decline / custom-prompt.
- The **Operator inbox** at `/inbox` — consolidated queue across all sessions.
- **Telegram** (if enabled for the session's channel) — inline buttons via bot API.

First resolution wins — the other surfaces mark it "resolved elsewhere". Audit events (`AiHitlResponse`, `AiContinueSent`) land on the session timeline so you can see who approved what where.

## Observability

- **Diagnostics** — `GET /api/v1/ai/diagnostics` returns queue depth, flag state, OTel config.
- **Structured metrics** — every wake enqueue and run completion emits an `ai_metric` log event (`watcher_run_queued` / `watcher_run_completed` with `outcome`, `durationMs`, `errorSubType`).
- **OTel forwarding** — opt-in via `AGENTPULSE_OTEL_ENDPOINT`.

## Known limitations

- **Local-model cold starts** — first LLM call to an Ollama instance that hasn't loaded your model yet can fail with "no available server". Increase `OLLAMA_KEEP_ALIVE` to 30m, or pre-warm with a quick `ollama run <model> ""`.
- **Provider rate limits** — no built-in exponential backoff yet; rate-limit errors surface as watcher_run_completed failures. Open an issue if you hit this.
- **Single-user** — watcher configs aren't scoped per-user today. Sharing an instance across teammates means sharing HITL approvals.

## Where the code lives

- `src/server/services/ai/runner.ts` — event loop, debounce, enqueue.
- `src/server/services/ai/run-leaser.ts` — claim + dispatch to processRun.
- `src/server/services/ai/context.ts` — context builder + system prompt.
- `src/server/services/ai/redactor.ts` — secret scrubbing.
- `src/server/services/ai/parser.ts` — JSON decision parsing.
- `src/server/services/ai/dispatch-filter.ts` — risk-class enforcement.
- `src/server/services/ai/hitl-service.ts` — HITL lifecycle.
- `src/server/services/ai/proposals-service.ts` — watcher_proposals CRUD.
