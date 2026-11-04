# FAQ

## Project

**Is AgentPulse stable enough for daily use?**
The core — sessions, events, dashboard, hooks — is production-quality and dogfooded daily. The AI control plane (watcher, Ask, Telegram) is pre-1.0 and gated behind Labs flags that default off. Breaking changes are possible until 1.0; the CHANGELOG calls them out explicitly.

**Does it send data anywhere?**
Anonymous usage pings go to `telemetry-agentpulse.xmojo.net` (Cloudflare Worker + D1). Opt out with `AGENTPULSE_TELEMETRY=off`. Session contents, API keys, and LLM prompts **never** leave your instance.

**What's the license?**
MIT.

## Install / run

**Do I need Docker?**
No — `bun run start` works against a production build. Docker is the path of least resistance for most users. See [[Deployment]].

**Can I run it on a Raspberry Pi?**
Yes, if the image supports your architecture — the published image is `linux/amd64` today. A PR for multi-arch builds is welcome. The SQLite backend keeps the footprint small (~100MB RAM idle).

**Can two users share one instance?**
Yes. Local accounts and forwardauth SSO (Authentik or another supported IdP) are per person. Since v0.7.0 an instance can run in **team mode** (Settings → Team, or `AGENTPULSE_MODE=team`): it records who owns each session, API key and host, adds admins and members, and checks owner-or-admin before destructive changes. It is attribution, not privacy. Every signed-in member still reads every session, can prompt, stop or retry any managed session, and can launch on any host. In team mode, watcher decisions, the inbox, snoozes and Ask threads follow session ownership, and action requests are decided by admins. If you need strict isolation between people, run separate instances. Team mode needs authentication, and offboarding someone means disabling them in AgentPulse (removing them at the identity provider is not enough).

**How do I keep a project out of AgentPulse?**
List its directory in `~/.agentpulse/exclude` (`agentpulse exclude add <dir>`). Codex and Copilot hook commands, the relay and the supervisor check the rules on your machine before anything is sent, and the server never learns the rules. Claude Code posting straight to the server does not apply path rules; use the relay, or set `AGENTPULSE_SKIP=1` for a run. If the file can't be trusted (wrong owner, writable by others, a symlink, a bad line), those senders send nothing, and the Hosts page flags a host whose supervisor reports it. Rules apply to new events only. The PowerShell version has never been executed on Windows.

**Which machine is a session on?**
For a supervisor-launched session, the supervisor's host. For an observed one, the name its relay or the Codex observer reported (`X-AgentPulse-Host`). The name is self-declared, so the dashboard's Machine filter is a view and nothing about access reads it. Direct-mode hooks send no host. The filter appears once a second machine is seen.

## Hooks + agents

**Why doesn't my remote hook show up?**
Claude Code blocks hooks to non-localhost IPs as a security measure. Use `curl -sSL https://your-agentpulse/setup-relay.sh | bash -s -- --key ap_your_key` instead — it installs a localhost daemon that forwards events to your remote AgentPulse.

**Does AgentPulse work with agents other than Claude Code / Codex?**
As of the Copilot CLI release, GitHub Copilot CLI is observed too — its own hooks file (`~/.copilot/hooks/agentpulse.json`), a dedicated badge, and an "Observed only" hint, since AgentPulse can't launch or steer it. Beyond the three built-in agent types, any tool that can POST an HTTP hook with an `X-Agent-Type` header and a reasonable event shape will work in principle. The event processor normalizes fields per-agent (`src/server/services/agents/canonicalize.ts`) so adding a new agent type means adding a canonicalizer branch + hook-command generator + entries in `AGENT_METADATA`. PRs welcome.

**Why do Codex sessions I didn't launch not show approval requests?**
Approvals are for managed Codex sessions only, meaning ones AgentPulse launched. A Codex you start yourself is observed, and its approval prompts stay in its terminal.

**Why do Codex sessions stop appearing after I upgrade?**
Codex 0.145+ dropped support for AgentPulse's old `"type": "http"` hooks; the installer now writes `"type": "command"` hooks instead. Re-run `setup-hooks.sh` / `setup-relay.sh` / `/setup.sh`, then run `/hooks` inside Codex once to trust the new entries — Codex silently skips untrusted hooks. Re-running the installer with an unchanged URL/key just prints "Codex hooks unchanged — no re-trust needed" and doesn't touch the file, so you only need to re-trust after an actual rewrite.

**Why did my direct-install hooks stop authenticating?**
Codex and Copilot CLI hooks authenticate with `curl -H "@$f"`, reading the key from `~/.agentpulse/hook-auth-header` (mode `0600`) rather than argv. That form needs **curl >= 7.55** — an older curl silently sends no `Authorization` header at all instead of failing loudly, so every hook 401s with no obvious cause. The installer checks your curl version and refuses to write hooks below that floor; use the relay instead if you can't upgrade curl (it proxies hooks through itself, so the agent-side curl never needs to carry the header).

**Where does the API key live after setup?**
Direct Codex/Copilot installs: `~/.agentpulse/hook-auth-header` (mode `0600`), never in the hooks file or argv. Direct Claude Code installs: `~/.agentpulse/env` (mode `0600`), sourced by a key-free line added to `.zshrc`/`.bashrc`/`.profile` — the key itself is never written into a shell rc file. It's never plaintext-exported in a profile by current installers; an older plaintext `export AGENTPULSE_API_KEY=...` line is left alone with a warning and the `sed` command to remove it.

**What do WAITING, WORKING, IDLE and ERROR mean?**
One state per session, computed the same way on the server and in the dashboard. WORKING: the agent is mid-turn. WAITING: a turn finished and you haven't looked yet, or a permission prompt is open (a managed Codex approval counts). ERROR: the session failed and you haven't acknowledged it. IDLE: nothing has finished that you haven't seen. Sending a prompt, or marking the session seen, acknowledges it. The lifecycle value `idle` (from the inactivity sweep) is a different thing and can disagree.

**Why did sessions on a host complete after I upgraded to v0.8.1?**
A host counts as connected only while its heartbeat lease is unexpired. Managed sessions on a host that stopped heartbeating now age out like observed ones (idle after 5 minutes, completed after 30), and a managed session silent longer than `AGENTPULSE_MANAGED_SESSION_MAX_SILENCE_HOURS` (72 by default) also completes. The next hook reopens the session as active.

## AI watcher

**Does the watcher work without an internet connection?**
Yes if your LLM provider is local (Ollama, LM Studio, llama.cpp server). Point a provider at `http://<host>:11434/v1` and use Qwen / Llama / etc. Entirely offline.

**The watcher keeps firing — is that normal?**
Since v0.9.0 it wakes only when a turn ends (or a session ends), after a 10-second wait for a follow-up. Sustained runs more than once per turn are a bug. The old no-op `manual` run rows were deleted once at the first start of v0.9.0 (see the `watcher_maintenance` log line).

**What's the difference between Notify and Continue?**
Notify writes a two-line status note when a turn ends (finished, looks stuck, or waiting for you) and never sends anything to the agent. Continue suggests the next prompt and opens a request for you to approve. New watchers start with Notify on and Continue off.

**I approved a suggestion and nothing was typed into the session.**
Approve types the prompt only into a session AgentPulse launched, whose host is connected and whose control lock is free. For any other session Approve is replaced by Copy prompt. A request expires after 20 minutes, and is refused if the session moved on or the prompt changed after you opened it.

**Can I trust the watcher to auto-dispatch prompts?**
Narrowly. `auto` sends only three fixed nudges (retry the failed step, run the tests, summarize status), never text the model wrote, and never while the agent is asking a question or a permission prompt is open. A person has to confirm `auto` from the dashboard, and it is paused until you turn off "Pause automatic prompt sending" in Settings. It is limited to 6 sends an hour per session and 20 overall. See [[AI Watcher]] → Policies.

**What happens if the LLM hallucinates a destructive prompt?**
The dispatch filter rejects it. `rm -rf`, shell injection patterns, `curl | sh`, and credential references are hard-coded to require human approval regardless of policy. Test results + other risk classes are configurable. A prompt must also start with a letter or digit and can't hold control characters or line breaks. Every prompt sent or refused is written to an append-only audit table.

**Why is my first Ollama watcher call slow / failing?**
Ollama cold-loads models on first request. 8B models take 3–10s to warm. Set `OLLAMA_KEEP_ALIVE=30m` on the Ollama side, or pre-warm with `ollama run <model> ""` before starting sessions.

## Ask assistant

**Why does Ask say "No candidate sessions matched"?**
The resolver couldn't find a session whose name / cwd / branch / currentTask matched your query. Try naming the session explicitly ("how's `fast-hawk` going?"), or use a breadth hint ("across all active sessions") to bypass the keyword requirement.

**Can Ask stop a session?**
It can queue a stop, but not do it on its own: every state-changing Ask intent creates an approval card (`ai_action_requests`) that you approve in the inbox or in Telegram. Stopping a hook-only session is rejected up front because AgentPulse isn't holding a process for it. In team mode action requests are decided by admins; a session's owner stops it from the dashboard.

**Are my Ask conversations sent to the LLM provider?**
Yes — each turn includes recent conversation (the newest 12 messages) plus the context block (resolved session metadata + recent events). For cloud providers that's real data egress. Use a local Ollama provider if that's a concern. At most two Ask turns run at once; a third waits up to 30 seconds, then is refused as busy.

## Telegram

**Why is polling the default?**
Because most home-lab deployments don't have a public hostname that resolves to a routable IP. Telegram rejects webhook URLs pointing at reserved IPs (192.168.x.x, 10.x.x.x, etc.). Polling works from any network. See [[Telegram Channel]].

**Can one bot serve multiple AgentPulse instances?**
No — each bot's webhook / polling is instance-wide. Run separate bots for separate instances.

**The bot answered a HITL once and now it ignores me.**
You might have disabled the per-channel `askEnabled` toggle (Settings → Telegram). That silences free-form messages but keeps HITL delivery active. Flip it back on.

## Deployment

**Can I use Postgres instead of SQLite?**
Yes, as of v0.4.0. Set `DATABASE_URL=postgres://user:password@host:5432/dbname?sslmode=require` and AgentPulse uses PostgreSQL. SQLite remains the default when `DATABASE_URL` is unset or empty.

For Kubernetes deployments, use the `deploy/overlays/postgres/` Kustomize overlay — it wires up `DATABASE_URL`, removes the SQLite backup sidecar, and switches the deployment to `RollingUpdate`. See `deploy/overlays/postgres/README.md` and [[Deployment]] → Postgres.

**Limits on Postgres**: vector search (`event_embeddings`) is SQLite-only. Postgres search uses ILIKE backed by `pg_trgm` indexes (since v0.7.0); an adaptive two-plan strategy keeps rare terms fast. There is no SQLite→Postgres data migrator — Postgres installs start fresh. Several features hold state in process memory (the watcher's timers, the Ask turn limiter, the summary breaker, push schedulers), so keep one replica for those; rolling updates are safe for migrations.

**How do I upgrade?**
`docker pull && docker-compose up -d` (or `kubectl rollout restart` on k8s). Migrations are idempotent. **Upgrade the server first, then the supervisors**, and read [[Upgrading]] for the release you're crossing. A re-run of `install-local.sh` also restarts the services and ends sessions the supervisor launched.

**The dashboard says "Can't reach the server. Retrying…"**
The page couldn't get an answer from the server. It no longer reloads into the browser's error page. A request that gets no answer first triggers a probe of `/api/v1/health` (5-second timeout). If the server answers, the page reloads once (at most once a minute) in case your single-sign-on session expired. If it doesn't, the page stays on screen with the notice and probes again after 1 s, 2 s, 4 s, then every 30 s, and recovers by itself. "Can't confirm you're still signed in. Retrying…" is the same idea when the sign-in check failed. The connection chip may read "paused": after three failed WebSocket reconnects the dashboard refreshes every 30 seconds by polling, tries the socket again every two minutes (skipping a hidden tab), and retries at once when the server recovers. A sign-in redirect or refusal counts as an answer (that is the expired-session case); a proxy's gateway error while the app is down does not.

**What happens to my agents if the server goes down?**
Agents keep running. Observed sessions' relays queue events on disk. A supervisor keeps the sessions it launched running and saves session state and events to `~/.agentpulse/supervisor-outbox/`, then sends them in order when the server returns (bounded: 8 MiB or 2,000 entries per session, 64 MiB in all, 24 hours). Launch status and control results aren't saved. See [[Supervisor Troubleshooting]].

**Does AgentPulse work behind a reverse proxy other than Traefik?**
Yes — nginx, Caddy, Cloudflare Tunnel all work. The only constraint is keeping `/api/v1/hooks`, `/api/v1/hooks/status`, `/api/v1/channels/telegram/webhook`, and `/setup*.sh` publicly reachable with no SSO layer (they have their own auth).

**Can I run it behind Cloudflare with `Full (strict)` mode?**
Yes — use a cert-manager or Cloudflare Origin cert on your ingress. Cloudflare Tunnel also works if you don't want to open ports.

## Contributing

**How do I get involved?**
[10 starter issues](https://github.com/jstuart0/agentpulse/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are tagged `good first issue` with file paths + acceptance criteria. Pick one that interests you. See [[Contributing]].

**Is there a Discord?**
Not yet. GitHub Discussions / Issues are the canonical channels today. A Discord would need a moderator first.
