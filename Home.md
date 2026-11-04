# AgentPulse

**A self-hosted command center for AI coding agents.** Monitor, orchestrate, and talk back to Claude Code / Codex CLI sessions across every machine you run them on — from a single dashboard. GitHub Copilot CLI sessions show up too, observed (not launchable).

If you run AI coding agents and you're tired of:

- Alt-tabbing between terminals to see which agent is stuck
- Not knowing what your agent just did while you were in a meeting
- Paying attention to HITL approvals that should happen on your phone
- Re-reading a session transcript to figure out why the build failed

AgentPulse is for you.

## What it does

- **Dashboard** — every session (Claude Code, Codex, and observed-only Copilot CLI) across every machine, live. One state per session (WAITING, WORKING, IDLE, ERROR), current-task summary, tool-use counts, plan progress. Filter or group by machine; stays on screen and recovers by itself when the server restarts.
- **Multi-machine** — hooks fire from any laptop / VM / container and stream to one place. A relay tunnels localhost-only hooks through to a remote server. A supervisor that loses the server keeps its agents running and sends what it saved when the server returns.
- **Team mode** — optional. Records who owns each session, key and host, with admins and members. Attribution, not privacy: every signed-in member still sees every session.
- **Exclude rule** — list directories in `~/.agentpulse/exclude` and their sessions are never reported. Checked on your own machine.
- **AI watcher** — opt-in per session. When a turn ends it can write you a two-line status note (Notify) and/or suggest the next prompt for you to approve (Continue). Approving types the prompt into sessions AgentPulse launched.
- **Session summary** (Labs, off by default) — an on-demand, checkable summary of one session with a handoff you can paste into another agent.
- **Codex approvals** — answer a managed Codex session's command and file-change requests from the session page. Default-deny after 20 minutes; only a signed-in person can accept.
- **Projects** — first-class projects with cwd-based session resolution. Templates inherit project defaults with per-field overrides. Auto-created on template save when no project exists for the cwd.
- **Ask assistant** — chat with your session state. Now also a command surface: launch sessions, edit projects, set up alert rules, archive in bulk, summarize past sessions — all in natural language with HITL approval. "How's the auth refactor going?" / "Any stuck agents?" / "Status across all active tabs?"
- **Telegram integration** — DM the bot to ask questions or approve HITL requests. Inline buttons, grounded replies.
- **MCP server** — let an external AI agent (Claude Code, Codex CLI, or any MCP client) observe and orchestrate your fleet directly, gated behind a scoped API key. See [[MCP Server]].
- **Mobile companion (server side)** — pairing by QR code, a `respond` key scope, push notifications and lighter reads for a phone app. The iOS app itself is a separate, closed-source project.
- **Self-hosted** — Bun + Hono + SQLite (or PostgreSQL for multi-replica). Single container. Runs on a $100 mini PC.

## Start here

- [[Getting Started]] — install, wire up your first agent, see sessions stream in
- [[Architecture]] — event flow, data model, auth and team mode, offline outbox, Codex approvals, mobile companion
- [[Projects]] — projects registry, template linkage, alert rules
- [[AI Watcher]] — autonomous session observer + HITL loop
- [[Ask Assistant]] — the global / Telegram chat on top of your session state
- [[Telegram Channel]] — bot setup, webhook vs. polling, Ask-via-Telegram
- [[MCP Server]] — drive AgentPulse from Claude Code / Codex CLI over the Model Context Protocol
- [[Deployment]] — Docker, Kubernetes, reverse-proxy auth
- [[Upgrading]] — release-by-release upgrade notes (start here before pulling a new image)
- [[Supervisor Troubleshooting]] — crash loops, ownership errors, credential rotation, offline outbox, Codex approvals
- [[Contributing]] — repo layout, dev setup, conventions, where to start
- [[FAQ]] · [[Roadmap]]

## Target audience

AgentPulse is built for **home-labbers running AI tooling for themselves** and **developers building agentic infrastructure**. It's dogfooded daily on a self-hosted Kubernetes cluster behind forwardauth SSO (Authentik by default; any forwardauth-capable IdP works), and deliberately kept to one container + one SQLite file (or Postgres, for multi-replica) so you can run it anywhere you'd run a reverse proxy.

## Project status

Pre-1.0. The latest tagged release is `v0.10.0` (2026-11-04): the supervisor offline outbox, managed Codex approvals from the web, enforced launch privileges, the server side of the mobile companion, and installer hardening (see the [CHANGELOG](https://github.com/jstuart0/agentpulse/blob/main/CHANGELOG.md), which lists breaking changes; read it before upgrading, and [[Upgrading]] for what to do). Breaking changes are still possible pre-1.0. The core (sessions, events, dashboard, hooks) is stable and used in production daily; the AI features (watcher, Ask, Telegram, session summary) are gated behind Labs flags, and several default off for exactly that reason.

Shipping cadence is high. See the CHANGELOG for what landed recently, or [[Roadmap]] for what shipped release by release and what's next.

## Get involved

- **Try it** — [[Getting Started]] walks you through the one-liner install.
- **Contribute** — [10 starter issues](https://github.com/jstuart0/agentpulse/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are tagged `good first issue` with file paths + acceptance criteria. New LLM adapters, new notification channels, CLI tools, a11y work.
- **Ask** — open an issue with the `question` label, or message me on GitHub.
