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
| Real-time | Native Bun WebSocket + 30 s polling | Low-latency UI updates without a separate pubsub. The dashboard polls every 30 s whether or not the socket is up. |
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
| `users` / `auth_sessions` | Local accounts and SSO users (one row per person, keyed by provider and subject), plus dashboard sessions. |
| `watcher_configs` | Per-session AI watcher policy (provider, continuations, HITL policy). |
| `watcher_proposals` | LLM decisions — continue / ask / report / stop. |
| `ai_hitl_requests` | Open HITL asks, split from proposals so future channels can reuse. |
| `ai_watcher_runs` | Durable queue with lease-based claim so horizontal scale-out works. |
| `notification_channels` | Per-channel encrypted credentials (Telegram chat id today). |
| `ask_threads` / `ask_messages` | Conversation state for the Ask assistant. Threads have an owner. |
| `ai_watcher_reports` / `ai_dispatch_audit` | One Notify report per turn; an append-only record of every prompt the watcher sent or refused. |
| `ai_session_summaries` | At most one stored session summary per session. |
| `pairing_codes` / `mobile_devices` / `mobile_device_activities` | Phone pairing, registered phones and their Live Activities. |
| `managed_delivery_receipts` | One row per accepted managed events delivery, pruned after 72 h. |
| `codex_approvals` / `codex_approval_audit` | Managed Codex approval requests and the append-only record of who answered what. |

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
          │ turn boundary         │   ← Stop / managed turn end / session end
          │ (in-process bus)      │
          └───────────┬───────────┘
                      │ wait 10 s for a follow-up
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
                    Notify                  Continue             (neither:
                (two-line status       (suggest next prompt;     run cancelled)
                 note, never sent       request for a person,
                 to the agent)          or a fixed nudge)
```

The diagram above is the v0.2 shape. Since v0.9.0 the watcher has two modes, **Notify** and **Continue**, and wakes only at turn boundaries (after a 10 s wait), not on every event. Prompts leave only through one function, `dispatchPrompt`, which sanitises, audits, checks the kill switches and the turn, and takes the control lock in one transaction. See [[AI Watcher]].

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

Threads are **origin-scoped**: a thread started from the web never delivers to Telegram and vice versa, enforced in the service (`runAskTurn` rejects cross-origin replies). Threads also have an owner: in team mode only the asker or an admin can read, list, archive or cancel one. A turn that has started finishes and saves its reply even if the page closes, and a phone is notified. At most two Ask turns run at once per process (`AGENTPULSE_ASK_MAX_CONCURRENT`).

See [[Ask Assistant]] for deeper detail.

## Auth modes, key scopes and instance mode

- `DISABLE_AUTH=true`: no auth, local use only. With it on, the same-origin check for state-changing routes accepts a request only from a loopback or allowlisted host.
- Auth on: an API key for hooks, forwardauth SSO or a local account for the dashboard.

API keys carry an explicit scope set:

| Scope | Reaches |
|---|---|
| `ingest` | Posting hook events. |
| `observe` | Read-only routes whose responses are free of secrets. |
| `respond` | What the mobile companion needs: the observe reads, marking a session seen, device registration, decisions on the inbox, and a filtered live feed. It never implies `manage`. |
| `manage` | Full operator control. |

Unclassified routes default to `manage`. The route classification lives in `src/server/auth/route-scope-policy.ts`.

### Solo and team mode

An instance is **solo** (the default; nothing about ownership is enforced) or **team**. Team mode records who owns each session, API key and host, adds admins and members, and checks owner-or-admin before delete, archive, rename, pin, notes, key revoke, and host rotate or revoke. It is set in Settings → Team or fixed with `AGENTPULSE_MODE`; the server refuses team mode with `DISABLE_AUTH=true`. The mode is read from the database on every request, so a switch is immediate.

A session's owner is whoever's API key first reported it (the first write wins); a launched session belongs to whoever launched it. **This is attribution, not privacy.** Every signed-in member still reads every session in team mode, and any member can launch on any host. Ask threads, the inbox, snoozes and watcher decisions are owner-scoped as described on [[AI Watcher]] and [[Ask Assistant]].

## Dashboard views and live updates

- **Operational state.** Each session shows one of WAITING, WORKING, IDLE or ERROR, computed identically on the server and in the dashboard from two acknowledgement timestamps (`last_agent_turn_completed_at`, stamped on Stop; `last_user_acknowledged_at`, stamped on a new prompt or on marking seen). The four status cards are a single-select filter. Idle sessions are listed under Active.
- **Machine filter.** A Machine select (and Group by Machine) narrows every list, tab, card count and search to one machine. A machine is the supervisor's host for a launched session, otherwise the name a relay or the Codex observer reported. That name is self-declared, so the filter is a view and no access check reads it. It stays out of the way until a second machine appears.
- **Live updates.** A WebSocket carries updates, and the dashboard also polls every 30 seconds whether or not the socket is up. After three failed reconnects the socket shows "paused" and polling carries the page; one quiet attempt is then made every two minutes (skipped for a hidden tab or while the server is unreachable), and a recovery retries at once.
- **Outage behavior.** A request that gets no answer used to reload the page, which lands on the browser's own error page when the server is down. Now the dashboard first probes `/api/v1/health`; it reloads (once a minute at most, to pick up an expired single sign-on session) only if the server answers. Otherwise the page stays on screen with "Can't reach the server. Retrying…" and probes after 1 s, 2 s, 4 s, then every 30 s. A viewer whose sign-in can't be confirmed sees "Can't confirm you're still signed in. Retrying…".

## Managed Codex approvals

When a **managed** Codex session (one AgentPulse launched) asks to run a command or change files, the session page shows what it wants and a signed-in person accepts or declines. Claude Code sessions and a Codex you started yourself are not covered.

How it flows: the supervisor sees the request from Codex's app-server, applies the exclude rules, and reports it live to the server (`POST /supervisors/:id/managed-sessions/:sessionId/approvals`). It polls once a second while it holds a request. The server builds, redacts and hashes the text a person is shown, stores it in `codex_approvals` (migration 0020), and the answer travels back on the next poll. Every answer is written to the append-only `codex_approval_audit` table in the same transaction.

What a person sees: the whole command (wrapped, never cut) or each file's diff, the working directory, and Codex's reason. Files outside the working directory are listed first and marked. Accept and "decline and stop" ask for a confirmation whose button arms after 700 ms; a plain decline sends at once.

Rules:

- **Default-deny after 20 minutes.** A request that isn't answered is declined.
- **Accept is human-only.** It needs a signed-in person and the hash of the text they saw. An API key, an admin's included, gets `human_required`. MCP can list pending approvals and decline, and has no accept tool on purpose (see [[MCP Server]]). No AI path can answer.
- **Nothing queues.** If the host is offline or can't reach the server, the card says so and offers no answer; the request is declined at its deadline. An accept must reach the host within a minute of the click, or the host declines instead.
- **Decline-only requests.** If the server had to change anything before showing it, the request can only be declined. The reasons are `redacted`, `invisible_chars`, `padded_text`, `lookalike_text`, `too_long` (over 4 KiB), `no_diff`, `no_command`, `no_cwd`, `write_stdin`, `network`, `grant_root`, `unknown_param` and `accept_not_offered`. A reason this build doesn't know still reads as "can't be approved".
- **Stop is not instant.** After the server accepts a Stop, no accept is issued and pending requests close. An accept issued just before may still run, for a few seconds at most; the card says "may have run" until the host reports.
- **Team mode.** The list and the answer are for the session's owner or an admin.
- **Operational state.** An open approval counts as a permission wait, so the session reads WAITING and a phone gets the permission-wait push. A dashboard card says "Codex is asking for approval. Open the session to answer."

### Which Codex, which transport

The supervisor answers approvals only when it recognizes the Codex it is talking to: Codex 0.163 or newer, whose approval protocol matches a shape AgentPulse has recorded, and not on the blocked list. The session page shows a hint when it doesn't:

| Hint | Meaning |
|---|---|
| `unsupported` | Codex on that host isn't a version AgentPulse can answer approvals for (below 0.163, an unknown shape, a blocked version, or the check couldn't run). Its requests are declined automatically, without being shown. Update AgentPulse, or if you just updated Codex, wait for a release that lists it. |
| `insecure_transport` | The host reaches the server over plain `http://` to another machine. Its requests are declined on the host. Approvals need https, or the server on the same machine. |
| "Update the supervisor" | The host runs a supervisor from before approvals existed. |

Managed Codex now runs `codex app-server` over **stdio**, with no listening socket. Earlier supervisors started it with a local `--listen ws://` listener that any process on the machine could connect to, and which could have answered an approval. After upgrading a supervisor, kill any `codex app-server --listen` process an older one left behind.

### What this does and doesn't establish

The hash is an ETag for what the server showed: it stops a stale view, a changed revision and a replay. It doesn't prove a person read the text, or that the display matches execution on the host, because the host supplies both. Executed-equals-shown was measured for one command shape.

**Not measured:** Linux and Windows hosts (results are macOS only; the PowerShell paths for approvals have not been run), a Codex with its own approval settings in `config.toml`, Codex's streamed patch updates (never seen in recorded runs), answering from a phone (no phone client can answer yet; a phone gets the notification and sees the session waiting), a screen reader (driven in an emulated browser only), commands whose parse differs from the shell's, and any Codex other than 0.163.0.

## Supervisors: liveness, control and the offline outbox

**Liveness.** A supervisor counts as connected only while its heartbeat lease is unexpired. One module decides this for the inactivity sweep, the AI watcher and classifier, and the launch recommender. A managed session whose host stopped heartbeating ages out like an observed one (idle after 5 minutes, completed after 30); the next hook reopens it. A managed session silent longer than `AGENTPULSE_MANAGED_SESSION_MAX_SILENCE_HOURS` (default 72) also stops being exempt.

**Control refusals.** Stop and prompt on a session whose host isn't live are refused at once with `409 host_offline`, or `409 host_gone` if the host was revoked or removed, instead of failing 90 seconds later. Retry is refused only for `host_gone`, and still queues for an offline host.

**Offline outbox.** When the server can't take a report, the supervisor keeps it on disk (`~/.agentpulse/supervisor-outbox/`, one private directory per session) and sends it in order when the server is back. The agents it launched keep running.

- Kept: managed session state reports and session events. Not kept: launch status, control results, the closing report, heartbeats and approval requests (a late one could overwrite a newer one or present a dead request as answerable).
- Bounds: about 4 MiB per entry, 8 MiB and 2,000 entries per session, 64 MiB and 256 sessions in all, 24 hours of age. Past a bound, older state reports are merged, then the oldest events become one "events were lost" entry. The first state report of a session is never merged, so the session is still created when it is sent.
- Replay: after a short random wait, oldest first, at most about 33 requests a second per host, each marked as a replay. Events carry a delivery id so a batch the server already stored isn't stored twice, and keep the time they happened (`occurredAt`). Receipts (`managed_delivery_receipts`) are pruned after 72 hours.
- Exclude rules are applied again when a queued report is sent.
- Interactive terminals: the terminal bridge no longer holds the supervisor's credential. It writes each report to a spool directory and the supervisor sends them through the same gate.
- The supervisor stays up through an outage if it holds a managed Codex session, a headless Claude session or a live terminal. It exits for the service manager to restart only after the heartbeat has been stale for more than 90 seconds and it holds none of those.
- Hosts page: "Catching up" while a host sends what it saved, "Back online" (for a day) with how many events were sent and lost, and an "offline" note while the lease is expired. A session timeline marks events that reached AgentPulse more than a minute after they happened ("arrived 7m late").

See [[Supervisor Troubleshooting]] for symptoms and [[Upgrading]] for the order to upgrade in.

## Mobile companion (server side)

The iOS companion app is a separate, closed-source client that uses the same REST, WebSocket and push contract. The server side lives in this repository:

- **Pairing.** Settings → Mobile → "Pair a phone" shows a one-time code as a QR (`agentpulse://pair?...`). The code is 100 bits, valid for five minutes, redeemed once at the edge-public `POST /api/v1/pair`, and dies if the credential that minted it is revoked. Redeeming creates a `respond` or `manage` key for that phone. Every failure answers the same `invalid_code`.
- **Devices.** A paired phone registers with `POST /api/v1/devices`. Its push send token is encrypted at rest under `AGENTPULSE_SECRETS_KEY`, so registering a phone needs that variable. A device is revoked, not deleted, and revoking the key revokes its phones.
- **Push.** Off unless `AGENTPULSE_PUSH_RELAY_URL` (https) and `AGENTPULSE_SECRETS_KEY` are both set. Payloads are sealed to the phone's key before they leave the server. Categories include permission wait, turn completed, session failed or completed, HITL opened, Ask reply, launch status, stuck and risky sessions, and a daily digest at the hour the phone chose. Eligibility, per-session and per-category rate limits, and de-duplication are enforced in `services/push/`. A push is a hint: it carries ids and a hash, never authority.
- **Lighter reads.** Opt-in query parameters give a phone card-shaped session lists, fewer embedded events, keyset timeline paging and compact tool output. Without the parameters every response is unchanged.
- **Capabilities.** `GET /api/v1/capabilities` lists what this server supports, so a client can gate screens on it.
- **No approvals from a phone yet.** The Codex approval routes are in no phone scope grant.

## Exclude rule

The exclude rule (`~/.agentpulse/exclude`, one absolute directory per line) is evaluated on each machine and the server never learns what is excluded. See the README's "Excluding directories" section for who applies it; Claude Code posting straight to the server does not apply path rules. `AGENTPULSE_SKIP=1` skips a single run. An invalid rules file fails closed for the senders that apply it, and the Hosts page flags a host whose supervisor reports its file as invalid.

## Session summary (Labs, off by default)

A **Summary** tab on each session produces an on-demand summary: what the session set out to do, what changed, what was checked, what is unfinished, the next actions, and a handoff to paste into another agent. Turn it on under Settings → Labs → Session summary (AI must be enabled with a default provider). Nothing is sent to your provider until you press **Summarize this session**, and the button shows the most one summary can cost.

What is sent: the session's prompts, agent replies, notes, current task, plan summary, commands and file paths, with known secret patterns masked first. Command output is sent only for a failing test or build (first and last 300 characters). A command that reads a credential file is withheld.

How it is checked: the model cites numbered events, and the server confirms each exists and what kind it was and how it ended. A claim nothing recorded confirms is marked "Agent's claim only". A failed test can't be reported as passed (the result becomes "unknown"), and an outcome of "completed" is held to "in progress" while the session is still working. It is a summary of what hooks reported, not an audit; the "check before pasting" notice is a heuristic tripwire. A summary is a snapshot, visible to anyone who can read the session, and stored summaries are deleted by the retention pass when retention is on. Each call has a time limit (`AGENTPULSE_SESSION_SUMMARY_TIMEOUT_SECONDS`, default 360), and spend counts against the shared daily AI cap. The README's "Session summary" section lists the limits.

## Deployment shapes

- **Local** — `docker run` with `DISABLE_AUTH=true`. Fine for a single user on a laptop.
- **Homelab** — docker-compose behind Traefik with the IngressRoute manifests in `deploy/k8s/`. Authentik SSO for the dashboard; API-key auth for hook ingest.
- **K8s cluster** — same manifests, Ceph-backed PVC for persistence, MetalLB for load-balancer IPs. See [[Deployment]].

## Where feature-flags live

Three layers of gating, in descending order of permanence:

1. **AGENTPULSE_AI_ENABLED env var** — compile-time-ish. Unset it and AI code paths return 404.
2. **AI runtime toggle** (Settings → AI) — flip at runtime. Kills the watcher loop without restarting.
3. **Labs flags** (Settings → Labs) — per-feature UI visibility. `askAssistant`, `intelligenceBadges`, `telegramChannel`, `sessionSummary`, etc.

Defaults are conservative — Labs flags default off for experimental features, on for shipped ones.
