# Roadmap

> **Shipped in v0.10.0 (2026-11-04)** (see [[Upgrading]] for what to do first):
> - **Managed Codex approvals from the web.** Command and file-change requests from a Codex session
>   AgentPulse launched appear on the session page. Default-deny after 20 minutes, accept only by a
>   signed-in person, decline-only for anything the server had to change before showing it. MCP can
>   list and decline, not accept. Managed Codex now runs over stdio, closing a local listener an
>   older supervisor left open. Stop and prompt on an offline or removed host are refused at once
>   (`host_offline` / `host_gone`).
> - **Supervisor offline outbox.** A supervisor that loses the server keeps its agents running,
>   saves session state and events to disk, and replays them in order. The Hosts page shows
>   "Catching up" and "Back online"; the timeline marks late arrivals.
> - **Dashboard outage behavior.** The page stays on screen with "Can't reach the server" instead of
>   reloading into the browser's error page, and a paused live-update socket retries on its own.
> - **Launch privileges enforced (breaking).** A template's approval policy and sandbox mode now
>   take effect; unsupported combinations are refused.
> - **Server side of the mobile companion.** Pairing by QR code, the `respond` key scope, device
>   registration, push notifications (including stuck, risky and daily-digest pushes), and opt-in
>   lighter session reads. The phone app is a separate, closed-source project.
> - **Ask and inbox ownership.** Ask threads have owners; in team mode the inbox, snoozes and watcher
>   decisions follow session ownership; a HITL decision carries the hash of the prompt shown.
> - **Installer hardening.** `install-local.sh` and `setup-relay.sh` check prerequisites first,
>   install a pinned, checksummed Bun when needed, and validate their arguments.

> **Shipped in v0.9.0 (2026-10-24):** watcher **Notify** and **Continue** modes (a two-line status
> note when a turn ends; a suggested prompt you approve), approving a suggestion now types the prompt
> into sessions AgentPulse launched, a guarded `auto` that sends only three fixed nudges and is paused
> by default, an append-only dispatch audit, Telegram hardening (private chat and enrolled account
> only, redacted text, minimal or full detail per channel), a provider for quick calls, per-call time
> limits, and a fix so Ask no longer shows a model's partial reasoning as its answer.

> **Shipped in v0.8.1 (2026-10-20):** a host counts as connected only while its heartbeat lease is
> live, so sessions of a vanished host no longer stay Active forever; the MCP package is published as
> `@craze0/agentpulse-mcp`.

> **Shipped in v0.8.0 (2026-10-05):** **session summary** (Labs, off by default), an on-demand,
> checkable summary of one session with a copyable handoff; Anthropic spend is now counted correctly.

> **Shipped in v0.7.2 (2026-10-04) and v0.7.1 (2026-10-03):** filter or group the dashboard by
> machine; a bounded, paced Ask vector scan; sessions show the machine they run on; the Codex observer
> follows resumed sessions.

> **Shipped in v0.7.0 (2026-10-03):** **team mode** and user ownership; the **exclude rule**
> (`~/.agentpulse/exclude`); operational session state (WAITING / WORKING / IDLE / ERROR); enforced
> event retention (off by default); index-backed Postgres search; split-SQLite-database detection.

> **Shipped in v0.6.0 (2026-09-29):** observed-only **GitHub Copilot CLI** support; a **Codex CLI
> hooks overhaul** (native `command` hooks, needing a one-time `/hooks` re-trust); an **MCP server**
> with `observe` / `manage` scoped keys (see [[MCP Server]]); durable hook-delivery dedup; a fix for
> a mount-order bug that crash-looped supervisors; a fix closing a gap where one supervisor could act
> on a session another owned; strict `400` for an unknown `agent_type` filter; an observe-safe
> `GET /projects/summary`; and about a dozen breaking installer and relay changes.

> **Shipped in v0.5.0 (2026-07-17):** client-currency release — six new Claude Code hook events and
> five new Codex CLI hook events, permission-wait visibility on the dashboard, Claude native
> session-name sync (statusline → `displayName`), per-host client version capture, and a permanent
> hook-event parity CI guard.

> **Shipped in v0.4.0 (2026-05-05):** PostgreSQL backend at parity with SQLite — dual-dialect schema, Drizzle migration runner, advisory-lock rolling-deploy serialization, `PostgresSearchBackend` (ILIKE), two-job GHA CI, `deploy/overlays/postgres/` Kustomize overlay. See CHANGELOG for full details. Follow-ups: pgvector, tsvector search, jsonb payload, LISTEN/NOTIFY transcript sync, FOR UPDATE SKIP LOCKED leaser.

> **Shipped in v0.3.0 (2026-05-05):** audit-remediation campaign — HOST bind hardening, signup default off, settings allowlist, Authentik trust secret, CSP report-only, backup sidecar, restore runbook, and 15 other hardening items.

> **Shipped in v0.2.0-pre.3 (2026-04-27):** projects registry with cwd-based session resolution, template ↔ project linkage with live inheritance, AI Ask command surface (12 action_request kinds — launch / resume / pin / archive / stop / delete / edit-project / delete-project / edit-template / delete-template / add-channel / alert-rule / freeform-rule / bulk), project-level alert rules with periodic sweep + first-run backfill, search-result event highlight, telemetry install classification.

Living document. Priorities shift based on user signal (issues, Ask usage, what breaks for real people). "Next" = probably this quarter; "Later" = on the list but no commitment.

## 🚀 Near-term (next few weeks)

### Reliability
- **Transient-retry** at the LLM adapter level — auto-retry once on rate-limit / 5xx / Ollama cold-start errors so cold starts don't surface as user-visible failures. ([issue TBD])
- **Multi-arch Docker builds** — `linux/arm64` for Raspberry Pi / M-series Linux VMs.
- **Postgres follow-ups** (from v0.4.0): pgvector event embeddings (vector search is still SQLite-only), jsonb `raw_payload` + GIN index, LISTEN/NOTIFY transcript sync, FOR UPDATE SKIP LOCKED leaser, legacy-init removal after soak period. (Trigram-indexed search shipped in v0.7.0.)

### Follow-ups from recent releases
- **Answer Codex approvals from a phone.** Today a phone gets the notification and sees the session waiting; the approval routes are in no phone scope grant, and a phone client has to ship with its guard.
- **Measure Codex approvals on Linux and Windows,** with a Codex that has its own approval settings, with streamed patch updates, and with a screen reader. Only macOS and Codex 0.163.0 were measured; PowerShell paths have never been executed.
- **Dashboard badge while an approval is pending on a host whose lease has expired** can read COMPLETED; the sweep's liveness rule is unchanged.
- **Dead hosts:** mark the completed sessions of a dead host as uncontrollable, and move swept rows out of a live managed state.
- **Externalise process-local state** (watcher timers, Ask turn limiter, summary breaker, push schedulers, several rate limits) so more than one replica is supported for the AI and mobile features.
- **Offline outbox:** a live events batch over the server's 2 MiB limit is refused and lost, not queued.

### Integrations
- **Mistral adapter** ([#1](https://github.com/jstuart0/agentpulse/issues/1))
- **Cohere adapter** ([#7](https://github.com/jstuart0/agentpulse/issues/7))
- **Slack channel** ([#2](https://github.com/jstuart0/agentpulse/issues/2))
- **Discord channel** ([#3](https://github.com/jstuart0/agentpulse/issues/3))

### DX
- **Diagnostic CLI** (`bun run diagnose`) ([#6](https://github.com/jstuart0/agentpulse/issues/6)).
- **Linux install script** ([#4](https://github.com/jstuart0/agentpulse/issues/4)).

### UX
- **Syntax-highlighted code blocks** in Ask markdown rendering ([#8](https://github.com/jstuart0/agentpulse/issues/8)).
- **SVG a11y pass** ([#5](https://github.com/jstuart0/agentpulse/issues/5)).

## 📅 Medium-term (quarter-ish)

### Session control
- **Session groups** — explicit grouping beyond the automatic project color tint; think Linear cycles for agents.
- **Long-running process awareness** — detect when the agent is running a dev-server loop and separate that from real work.

### AI
- **Retrospective memory** — give the watcher context from past sessions in the same repo, not just the current session.
- **Batched classifier** — right now the classifier computes per-session health on demand. Batch it on a schedule so the dashboard can pre-render health chips without a fan-out per tile.
- **Cost telemetry** — per-provider, per-feature. Right now spend is tracked per-session for the watcher; Ask and classifier calls aren't charged back to any budget.

### Channels
- **Email channel** for digest delivery. Less interactive, but useful for passive-catch-up flows.
- **Webhook channel** — generic POST-this-JSON-wherever for users who want to pipe HITL into a custom endpoint.

### Deployment
- **Kube-native HPA** — watcher leaser scales horizontally already; the ingest path is the remaining bottleneck.
- **ARM docker builds** — published multi-arch.

## 🔮 Later / speculative

- **Desktop app** — Electron or Tauri wrapper so the dashboard lives in the system tray. Useful mostly for "bring notifications to the user" — Telegram already does that remotely.
- **VS Code / Cursor extension** — show live AgentPulse session state for the current workspace next to your editor.
- **Fine-tuning export** — with user consent, export the transcript + outcome of sessions into a training format (OpenAI JSONL, Claude messages) for fine-tuning a local model on "how this user actually codes with Claude".
- **Replay mode** — re-render a session as a slideshow. Useful for retrospectives ("why did we take that path?") and onboarding new team members.

## What's explicitly NOT on the roadmap

- **Running the agents themselves.** AgentPulse observes and orchestrates sessions — it doesn't BE the agent. Claude Code and Codex CLI each already run fine; the goal is visibility and control around them, not replacement.
- **Cloud SaaS hosting.** The project is self-hosted by design. If you want "AgentPulse as a service" that's a fork you're welcome to ship.
- **IDE-integrated chat UI.** That's Cursor's / Copilot's job. AgentPulse is a *separate* window you glance at.

## How priorities get set

Three inputs, roughly in this order:

1. **Things that break on real instances** (mine, other early users). These jump the queue.
2. **Unlocking integrations** (new LLMs, new channels). Expands the addressable population.
3. **Polish + DX**. Everything in this bucket matters but also compounds over time — never urgent until a contributor ships it.

If you care about something not on this list, open an issue with the `enhancement` label — if the write-up is concrete enough it becomes a good-first-issue candidate directly.
