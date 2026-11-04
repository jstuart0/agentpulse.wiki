# Ask Assistant

A conversational interface layered on top of your live session state. Started life in v0.2.0-pre.1 as a read-only Q&A surface; v0.2.0-pre.3 turned it into a full **command surface** — every state-mutating action goes through the same approval pipeline as the watcher's HITL.

## When you want it

- You have 5+ agents running across projects and you want a quick status without scanning cards.
- You're away from the dashboard (phone, coffee shop) and want to check in.
- You want to launch a session, edit a project, set up an alert rule, or archive a batch of completed sessions in one sentence instead of navigating to the right UI.
- You want to triage HITL approvals but first need to know what a session is even doing.

## How it works

Each Ask turn runs through an **intent dispatch chain** before falling through to the normal LLM completion. The chain is ordered from highest-precision (heuristic gates with no LLM cost) to lowest:

```
user message
    │
    ▼
0. Open-draft continuation — is a multi-turn drafting flow active for this thread?
    │ (if yes, route to that handler — e.g. add-project answers, freeform-rule budget question)
    ▼
1. Heuristic gates (no LLM call)
    ├─ digest gate  — "what happened today" → buildDigest with 5s timeout
    ├─ search gate  — "show me failed sessions" → FTS query
    └─ channel gate — "set up a Telegram channel" → createPendingChannel
    ▼
2. LLM classifier gates (cheap classifier call, opt-in to reasoning_effort:none for local models)
    ├─ session-action — pin / note / rename / stop / archive / delete
    ├─ resume         — "continue X with: …"
    ├─ CRUD           — edit / delete project + template
    ├─ alert-rule     — "alert me when …"
    ├─ qa             — "summarize session X" / "why did Y fail"
    ├─ bulk-action    — "archive all completed sessions on Z"
    └─ launch         — "open a Claude session for Z"
    ▼
3. (Nothing matched) — normal Ask LLM completion
    │ — resolver: pick 5–20 candidate sessions
    │ — context builder: one markdown block per session
    │ — LLM call with ASK_SYSTEM_PROMPT
    ▼
persist assistant message
```

State-mutating intents create an `ai_action_requests` row (in team mode, action requests are decided by admins) and reply "Queued a *<action>* — approve in inbox." Non-destructive intents (pin, note, rename) execute directly with the resolved session name embedded in the reply for verification. Read-only intents (search, digest, qa) return formatted text directly.

**Classifier failure is visible**: if the LLM provider returns non-JSON (some local models do this when they emit chain-of-thought), the handler prepends a "*Heads up: I tried to detect X but the classifier failed — answering as a normal question*" preamble and falls through to the normal Ask completion. The user is never silently mis-classified.

## Behavior worth knowing

- **Questions about state use the dashboard's state.** "Which sessions are going / running / working / in progress / right now" lists the sessions the dashboard shows as Working; "which are waiting" and "what needs attention" use WAITING and ERROR. Filler words no longer become a text search.
- **Follow-ups keep their subject.** A message that points back ("what did it change?", "and the other one?") starts from up to two sessions the previous answer was built from. A new subject that the message names outranks them.
- **Models that think first.** Every call that produces an answer or a decision asks the provider to skip its reasoning phase. If a model still returns no answer text, Ask shows an error instead of the model's partial reasoning. Query expansion is optional and is skipped for two minutes after a failure.
- **A provider for quick calls.** Settings → AI → "Use for quick calls" sends the short helper calls (intent checks, query expansion, alert-rule checks) to a small, fast model first so they don't queue behind a long call. Answers and summaries stay on the default provider. If the quick provider fails or times out (`AGENTPULSE_AI_FAST_PROVIDER_TIMEOUT_SECONDS`, 5 s) the call repeats once on the default.
- **Replies outlive the page.** Once a turn has started it finishes and saves its reply even if you close the page, and a paired phone is notified. `POST /ai/ask/threads/:id/cancel` stops a running answer (the asker; an admin in team mode).
- **Threads belong to whoever asked them.** In team mode only the asker or an admin can read, list, archive or cancel a thread; anyone else gets the same 404 as for a thread that doesn't exist. Threads from before ownership existed are admin-only in team mode. A phone's `respond` key reads only threads its own person (or that exact key) asked.

## Limits

- At most two Ask turns run at once across the web and Telegram (`AGENTPULSE_ASK_MAX_CONCURRENT`, 1 to 8). A turn that finds both slots taken waits up to 30 seconds, then is refused: the web answers `503` with `Retry-After`, the streaming reply sends an error, and Telegram replies that Ask is busy.
- A message over 8,000 characters is refused (`400 message_too_long`; a reply on Telegram). Pinned `sessionIds` are at most 20 strings of 128 characters. A request body over 256 KiB is `413`.
- A failed turn answers with a fixed message and the detail goes to the server log, not the chat. Two known exceptions: a model provider's error text is shown inline on a failed assistant message, and some launch set-up failures (scratch workspace or clone) include the underlying message.
- Model calls have time limits: `AGENTPULSE_ASK_ANSWER_TIMEOUT_SECONDS` (180 s) for the answer and per-session Q&A, `AGENTPULSE_AI_HELPER_TIMEOUT_SECONDS` (20 s) for the helper calls.
- Semantic (vector) search is SQLite-only. When it is on, a scan covers the newest 50,000 vectors of the active model within a 4-second budget and a bounded CPU share; older events are still found by keyword search. A background pass keeps the index current. See [[Deployment]] for the variables.

## Two surfaces, one thread model

Every Ask thread has an `origin`: `web` or `telegram`. **Delivery follows origin** — a Telegram-originated thread's replies go back through Telegram only; a web-originated thread's replies come back in the HTTP response only. No cross-posting.

On the web sidebar you see both (Telegram threads show a blue badge) but the composer is disabled for Telegram-origin threads — new messages have to come through Telegram itself.

Approvals (`act:approve:<id>` / `act:decline:<id>` Telegram callbacks) reach the same atomic-claim resolver regardless of origin, so you can request from web and approve from Telegram (or vice versa) without double-execution.

## Command surface reference

### Read-only (no approval, no mutation)

- *"show me failed sessions"* / *"stuck sessions"* / *"find sessions about auth on agentpulse"* — heuristic gate, FTS-backed result list with status + agentType per hit.
- *"what happened today"* / *"give me a digest"* — wraps `buildDigest` with a 5s timeout; returns per-project counts of active / completed / failed.
- *"summarize session brave-falcon"* / *"why did session amber-wolf fail"* — bounded transcript (10k-token tail-truncated), provenance footer in every reply, response cached per `(session, normalized question)` for 15 minutes (invalidated by new events on the session). Sweep purges expired rows hourly.

### Direct execute (no approval)

These execute immediately when the resolved session is unambiguous. Resolved session name is always embedded in the reply for verification. Multiple matches or near-tied BM25 ranks → clarification reply ("Did you mean X, Y, or Z?").

- *"pin brave-falcon"* / *"unpin slate-bear"*
- *"add a note to brave-falcon: needs review"* — append semantics; existing notes preserved with `\n` separator.
- *"rename auth-worker to auth-refactor"* — reply includes an explicit undo hint.

### Through approval (`ai_action_requests`)

All of these create an inbox card with Approve / Decline. Approve runs the executor; decline drops the card.

- **Launch** — *"open a Claude Code session for agentpulse"* / *"spin up codex for myapp headless"*. Re-validates the supervisor at execute time and reroutes to a different host if the originally-validated one is gone.
- **Resume** — *"continue brave-falcon with: refactor the auth module"*. New session in the same cwd with the new prompt. Inbox card shows "Resume of *brave-falcon*" so the approver sees the parent context.
- **Add project** (multi-turn) — *"add a project myapp at /tmp/myapp"*. The AI walks you through missing fields one turn at a time. Reply `cancel` / `abort` / `stop drafting` / `never mind` to abort from any question.
- **Edit / delete project + template** — *"edit project agentpulse and change the default model to claude-haiku-4-5"* / *"delete template auth-setup"*. Delete cards include affected-template and affected-session counts.
- **Stop / archive / delete sessions** — *"stop the auth session"*. Hook-only sessions (no `managed_sessions` row) are pre-flight rejected before creating an action_request.
- **Bulk session ops** — *"archive all completed sessions older than 3 days on agentpulse"*. Cap at 50 targets, 20-name preview with "+N more" footer. Per-action exclusions (delete excludes active sessions; stop excludes hook-only; archive accepts any).
- **Notification channel setup** — *"set up a Telegram channel called personal"* / *"add a webhook for alerts"*. Heuristic kind detection (telegram / webhook / email); the executor returns per-kind enrollment instructions.
- **Project alert rules** — *"alert me when any session on agentpulse fails"* / *"alert when the agent mentions a security concern"*. Constrained types (status_failed / status_completed / status_stuck / no_activity_minutes) plus freeform rules with per-rule daily token budget. See [[Projects]] for the full alert-rule semantics.

## Web surface (`/ask`)

- Sidebar: thread list, latest first, with project color hint if enabled.
- Main pane: chat with markdown rendering (headers, lists, code blocks, GFM tables).
- Composer: Enter to send, Shift+Enter for newline.
- Clickable session ID chips on assistant replies → jump to the session detail page.
- Streaming via SSE — tokens render live for the normal Ask completion path. Intent short-circuits emit one SSE event then close.

## Telegram surface

DM the enrolled bot any question. Each chat maps 1:1 to a persistent thread, so follow-ups carry context. The bot shows a `typing…` indicator while the LLM generates, then replies with the answer (chunked at 3800 chars with newline-preferred boundaries).

Approval cards land as inline-button messages on Telegram automatically when an Ask intent on a Telegram-origin thread queues an action_request.

Requires:
- Settings → Labs → **Ask assistant** enabled.
- Settings → Telegram → channel enrolled AND `askEnabled` toggle on (default on).

Turn off the per-channel `askEnabled` to silence the bot for free-form messages while keeping HITL delivery active.

## Spend cap

Every classifier and Q&A call goes through `checkSpendBudget` (preflight) and `addGlobalSpendCents` (postflight). Over-cap gates degrade silently to `kind: "none"` and fall through to normal Ask completion. The daily-spend warning surface is at `/api/v1/ai/diagnostics`.

Heuristic gates (search, digest, channel-setup) make no LLM call and are free.

## Local-model thinking suppression

When the configured provider is OpenAI-compatible (Ollama, vLLM, llama.cpp), classifier calls send `reasoning_effort: "none"` so qwen3 and similar reasoning models return clean JSON. Empirically `/no_think` slash directives and Ollama's `think: false` flag are silently ignored by Ollama's `/v1/chat/completions` endpoint — `reasoning_effort` is the parameter that actually disables reasoning on that endpoint.

Anthropic / OpenAI / Google / OpenRouter providers receive prompts unchanged (they don't have a thinking-mode toggle to suppress).

## Costs

- **Heuristic intents** (search / digest / channel-setup): free, no LLM call.
- **Classifier intents**: one cheap classifier call per turn, ~$0.001 on cloud providers, free on local Ollama. Spend tracked.
- **Per-session Q&A**: one LLM call with up to 10k-token bounded transcript. ~$0.01 on cloud providers, ~5–15s on local Ollama Qwen 8B.
- **Normal Ask completion** (when no intent matches): one LLM call with ~700 tokens × N resolved sessions. ~$0.001–$0.01 per turn on cloud providers, 3–6 seconds on local Ollama Qwen 8B.

## Where the code lives

- `src/server/services/ask/launch-intent-detector.ts` — every intent gate + classifier
- `src/server/services/ask/ask-resolver.ts` — shared FTS-backed session picker (with ambiguity protocol)
- `src/server/services/ask/ask-search-handler.ts` / `ask-digest-handler.ts` — heuristic read-only handlers
- `src/server/services/ask/ask-launch-handler.ts` / `ask-resume-handler.ts` / `ask-session-action-handler.ts` / `ask-add-project-handler.ts` / `ask-crud-handler.ts` / `ask-channel-handler.ts` / `ask-alert-rule-handler.ts` / `ask-bulk-action-handler.ts` / `ask-qa-handler.ts` — per-intent handlers
- `src/server/services/ai/action-requests-service.ts` — atomic-claim approval pipeline + KIND_EXECUTORS registry
- `src/server/services/ai/alert-rule-evaluator.ts` — periodic-sweep evaluators (status_stuck, no_activity_minutes, freeform_match)
- `src/server/services/ask/ask-service.ts` — `runAskTurn` (sync) and `runAskTurnStream` (SSE) — the dispatch chain itself
- `src/server/routes/ask.ts` — REST + SSE endpoints
- `src/web/pages/AskPage.tsx` — chat UI + SSE consumer
- `src/web/components/inbox/` — per-kind approval card renderers
