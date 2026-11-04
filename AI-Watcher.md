# AI Watcher

A per-session, opt-in loop that reads your agent's transcript when a turn ends. It can write you a short status note (**Notify**), suggest the next prompt (**Continue**), or both. It asks for your approval before typing anything into a session.

## The problem it solves

You kick off a Claude Code session. Ten minutes later you're in a meeting and the agent has:

- finished the task and is sitting idle waiting for a prompt, or
- hit a compiler error and is asking whether to keep going, or
- completed the happy path and should be told to write tests.

Without a watcher you have to alt-tab to find out. With one you get a note in the inbox (and optionally Telegram) saying which of those happened, and a suggested next prompt you can approve.

## Two modes

Each watcher has two independent switches.

| Mode | What it does | Sends anything to the agent? |
|---|---|---|
| **Notify** | Writes a two-line status note when a turn ends: finished, looks stuck, or waiting for you. It reads only what happened since the last delivered note. The note shows in the session's AI tab, as an inbox item that clears when you open the session, and in Telegram if you assigned a channel. | No, never. |
| **Continue** | Asks the provider for the next prompt and opens a request for you to approve. | Only after you approve, or under the narrow `auto` rules below. |

New watchers follow **Settings → AI watcher → "New watchers start with"**. The shipped default is Notify on, Continue off. Watchers that existed before v0.9.0 kept Continue on and Notify off. Change either per session in the AI tab.

Every note starts with a fixed line saying the text after it came from session content AgentPulse doesn't control.

## When it runs

The watcher wakes only at turn boundaries:

- a Claude Code or Codex `Stop` hook, or a managed session's own turn end,
- a session ending.

It then waits 10 seconds for a follow-up (a newer prompt cancels the run), re-checks that the session is still watched and the AI switch is on, and queues one run. This works for hook-observed sessions as well as managed ones. Before v0.9.0 the watcher only woke for managed sessions' events, so hook-observed sessions were never watched.

A run does Notify first, then Continue. A run that did neither is recorded as cancelled.

## Pipeline

```
turn ends → wait 10 s → enqueue ai_watcher_runs row
       → lease claim (one worker per session)
       → Notify: build a bounded ledger of events since the last delivered note,
                 redact secrets, one provider call, strict JSON parse,
                 check every cited event exists, text tripwire, deliver
       → Continue: one provider call, sanitise the suggestion,
                   open a request (or send, under auto rules)
```

Notify makes one call with reasoning off and no repair call. A transient failure is retried once. If the turn moved on while the call ran, the note is dropped.

## Policies

Per-session, in the AI tab. The policy only matters for Continue.

| Policy | Behavior |
|---|---|
| `ask_always` | Every suggestion becomes a request for you. |
| `ask_on_risk` | Escalates to a request when the prompt or the last message hits a risk class (destructive command, credential reference, recent test failure). Existing `auto` watchers were switched to this in v0.9.0. |
| `auto` | Sends one of three fixed nudges without asking, under the rules below. |

### What `auto` can and can't do

- It sends only three fixed texts: retry the failed step, run the tests, summarize status. It never sends text the model wrote. "Keep going" (`proceed`) is for a person only.
- It never sends while the agent's last message asks a question, a permission prompt is open, or a risk class matches.
- A person must confirm `auto` from the dashboard (an API key can't). Editing the system prompt, provider or limit asks for a new confirmation.
- It is paused by default. **Settings → AI watcher → "Pause automatic prompt sending"** is on until you turn it off. While paused, an `auto` session opens a request instead.
- Limits: 6 automatic sends an hour per session and 20 across sessions. "Max continuations" counts automatic sends only; approving a suggestion yourself doesn't use it up, and the AI tab has a Reset button.

## Approving a suggestion

Approve **types the prompt into the session**, but only for a session AgentPulse launched, whose host is connected and whose control lock is free. For any other session (a hook-observed one, or a launched one whose host is offline) Approve is replaced by **Copy prompt** and **Dismiss**, and the Telegram message has no Approve button. A send to an offline host is refused and the request stays open.

Rules every approval goes through (dashboard, inbox, phone and Telegram share one send path):

- The approve call must carry the hash of the prompt text you saw (`promptHash`, or `promptSha256` from the web). A changed prompt is refused (`prompt_changed`).
- A request the watcher opens expires after 20 minutes; any other request after a day.
- It is refused if the session has moved on since the request was made.
- In team mode only the session's owner or an admin can answer. A custom prompt needs a signed-in person or a `manage` key.
- If the delivery fails after approval, the request shows where the prompt went and offers a retry. A delivery that timed out reads "unknown" (it may have run) and a retry asks for confirmation.

Every prompt the watcher sent, or refused to send, is written to an append-only audit table that isn't deleted with the session.

## HITL (human-in-the-loop) surfaces

A request is delivered to:

- The **Session detail → AI tab**: Approve / Dismiss / custom prompt.
- The **Operator inbox** at `/inbox`: one queue across sessions. In team mode you see only items for sessions you can read.
- **Telegram**, if the session's channel has one: see [[Telegram Channel]].
- A **phone** running the companion app, through push notifications.

First answer wins; the others show it as resolved elsewhere. `AiHitlResponse` and `AiContinueSent` events land on the session timeline and name who answered and where.

## Guards that keep it safe

- **Durable run queue** (`ai_watcher_runs`) with lease-based claim, so two instances don't duplicate provider calls.
- **Kill switch** (Settings → AI) cancels open requests and ignores new triggers. A corrupted switch value now fails closed. Turning `auto` on, resetting the counter, and un-pausing or un-killing need a signed-in person, not an API key. In team mode only an admin changes the global switches.
- **Daily spend cap** shared with Ask and session summaries, plus a per-session `max_daily_cents`.
- **Redactor**: default rules strip AWS keys, JWTs, bearer tokens and long hex strings. Your own regex rules are added; invalid ones are logged and skipped.
- **Dispatch filter**: before anything is queued, a prompt is refused if it doesn't start with a letter or digit, contains control characters or line breaks, or matches the destructive-command patterns (`rm -rf`, curl-pipe-shell, credential references).
- **Prompt-injection hardening**: transcript text is marked as untrusted data, and Notify output is checked by a text tripwire.
- **Audit**: config changes are logged (the system prompt as a hash), and each dispatch has an audit row.

## Provider for quick calls

Settings → AI → **Use for quick calls** on a provider sends the short helper calls (Ask intent checks, query expansion, alert-rule checks) to it first, so they don't queue behind a long call on a single model server. The watcher's own calls, Ask answers and summaries stay on the default provider. If the quick provider fails, the call repeats once on the default and the quick one is skipped for a minute. Its limit is `AGENTPULSE_AI_FAST_PROVIDER_TIMEOUT_SECONDS` (default 5).

## Time limits

| Variable | Default | Range | Covers |
|---|---|---|---|
| `AGENTPULSE_WATCHER_TIMEOUT_SECONDS` | 90 | 10 to 1800 | Each watcher model call |
| `AGENTPULSE_AI_HELPER_TIMEOUT_SECONDS` | 20 | 5 to 300 | Ask intent checks, query expansion, alert-rule yes/no |
| `AGENTPULSE_ASK_ANSWER_TIMEOUT_SECONDS` | 180 | 30 to 1800 | Ask answers and per-session Q&A |
| `AGENTPULSE_SESSION_SUMMARY_TIMEOUT_SECONDS` | 360 | 30 to 1800 | One session-summary call |

## Observability

- `GET /api/v1/ai/diagnostics`: queue depth, flag state, OTel config.
- Every wake enqueue and run completion emits an `ai_metric` log event (`watcher_run_queued` / `watcher_run_completed` with `outcome`, `durationMs`, `errorSubType`).
- Opt-in OTel forwarding with `AGENTPULSE_OTEL_ENDPOINT`.
- On first start after v0.9.0 the log line `watcher_maintenance` reports the old no-op run rows that were removed.

## Known limitations

- **Local-model cold starts**: the first call to an Ollama model that isn't loaded can fail. Set `OLLAMA_KEEP_ALIVE=30m` or pre-warm with `ollama run <model> ""`.
- **Provider rate limits**: no built-in backoff beyond one retry; failures show as `watcher_run_completed` with an error outcome.
- **Single replica**: the wake timers, retry timers and lease bookkeeping live in the process. Multi-replica operation of the watcher is unsupported.
- **Not a security boundary on content**: the watcher reads session content that an agent or a file can influence. The redactor and tripwires are heuristics.

## Where the code lives

- `src/server/services/ai/runner.ts`: wake path, debounce, enqueue.
- `src/server/services/ai/turn-identity.ts`: turn boundaries and turn keys.
- `src/server/services/ai/notify/`: Notify prompt, strict parser, Telegram rate rule.
- `src/server/services/ai/proposal-resolution.ts`: the only prompt send path.
- `src/server/services/ai/human-gate.ts`, `continue-checks.ts`: the `auto` gates.
- `src/server/services/ai/redactor.ts`, `dispatch-filter.ts`: scrubbing and filtering.
- `src/server/services/ai/hitl-service.ts`, `hitl-decision-service.ts`: request lifecycle and decisions.
