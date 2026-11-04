# Getting Started

Get AgentPulse running and stream your first Claude Code / Codex / Copilot CLI session into it in ~5 minutes.

## 1. Run AgentPulse

### Local service (no Docker)

On macOS or Linux, one command installs AgentPulse with Bun and SQLite, starts the web app and a local supervisor as services, and sets up Claude Code and Codex hooks:

```bash
curl -fsSL https://raw.githubusercontent.com/jstuart0/agentpulse/main/scripts/install-local.sh | bash
```

It needs `curl` and `git`, plus `python3` for the supervisor and hooks. If it can't find a Bun 1.3.12 or newer that is owned by you or root and not writable by others, it installs a pinned Bun 1.3.12 (checked against its SHA-256) into `~/.agentpulse/bun`, which also needs `unzip` and `shasum` or `sha256sum`. It lists anything missing, with the command to install it, before it changes anything. Data lives in `~/.agentpulse/data`. Re-running the script is an upgrade and **restarts both services**, which ends sessions the supervisor launched, so finish or stop them first. Windows has `install-local.ps1`; the PowerShell paths have never been executed on Windows.

### Docker

The other fast path is Docker with auth disabled (safe for local-only use):

```bash
docker run -d \
  --name agentpulse \
  -p 127.0.0.1:3000:3000 \
  -v agentpulse-data:/app/data \
  -e DISABLE_AUTH=true \
  ghcr.io/jstuart0/agentpulse:latest
```

That's it. Open http://localhost:3000 — you'll see an empty dashboard with a **Getting Started** card.

> **Security note:** the `127.0.0.1:` prefix binds the port to localhost only. Bare `-p 3000:3000` publishes the auth-disabled server on every network interface — never combine that with `DISABLE_AUTH=true`.

> **Running it on a server you want to access remotely?** See [[Deployment]] for the forwardauth SSO (Authentik by default) + Traefik setup the reference k8s manifests use.

## 2. (Optional) Sign in

If you ran with `DISABLE_AUTH=true`, skip this.

If you ran without that flag, the dashboard redirects to `/login`. First-run signup is **off by default**. Either set `AGENTPULSE_ALLOW_SIGNUP=true` (the first account you create becomes the admin; once any user exists, signup needs a signed-in admin), or bootstrap an admin with `AGENTPULSE_LOCAL_ADMIN_USERNAME` and `AGENTPULSE_LOCAL_ADMIN_PASSWORD` (12+ characters). On first start the server also generates an API key and prints it in its logs.

## 3. Mint an API key (if auth is on)

The Dashboard's **Getting Started** card has an inline "Create new key" field — pick a name (like `macbook-pro`) and hit Create. The key is displayed once, copy it somewhere safe.

If `DISABLE_AUTH=true` you can skip this — hooks don't need a key.

## 4. Wire up an agent

One-liner from the Dashboard card (paste it into your agent's terminal). Prefer the env-var form — `--key` is briefly visible in `ps` during the install:

```bash
AGENTPULSE_KEY=ap_your_key curl -sSL http://localhost:3000/setup.sh | bash
```

That writes:
- `~/.claude/settings.json` with async HTTP hook entries that POST to your AgentPulse (16 events).
- `~/.codex/hooks.json` (if Codex is installed) — 12 `command`-type hooks, not the old HTTP type. **Codex 0.145+ requires you to run `/hooks` inside Codex once afterward** to trust the new entries; untrusted hooks are silently skipped. Re-running the installer with an unchanged URL/key prints "Codex hooks unchanged — no re-trust needed" and leaves the file alone.
- `~/.copilot/hooks/agentpulse.json` (if `copilot` is on `PATH` or `~/.copilot` exists) — 10 `command`-type hooks. **Copilot CLI is observed only** — AgentPulse can't launch or steer it, and it shows an "Observed only" badge on the dashboard. Pass `--agent copilot_cli` to `scripts/setup-hooks.sh` to target it explicitly.

Codex and Copilot hooks run a small detached shell command (not AgentPulse's own async HTTP hook type, which only Claude Code supports) so a slow or unreachable AgentPulse can never block a tool call. They authenticate by reading a key from `~/.agentpulse/hook-auth-header` (mode `0600`) via `curl -H "@file"`, which needs **curl >= 7.55** — older curl silently sends no auth header at all. The installers check your curl version and refuse to write below that floor. The key itself is never written to any hooks file, and — for Claude Code — lives in `~/.agentpulse/env` (mode `0600`, sourced by a key-free line added to your `.zshrc`/`.bashrc`/`.profile`), never in a plaintext shell-rc export.

**No key, no write.** Before writing any hook, the installer probes `/api/v1/auth/me`. With a key supplied, the probe is informational only. With no key, it proceeds only if the probe confirms `disableAuth: true`; otherwise it exits without writing anything, so you never end up with hooks silently 401ing forever. Pass `--no-auth-check` to skip the probe (e.g. a server that isn't reachable yet).

**Remote server?** Claude Code blocks hooks to non-localhost IPs as a security measure. The relay handles that — use `setup-relay.sh` instead:

```bash
curl -sSL https://your-agentpulse/setup-relay.sh | bash
```

It asks for the API key on the terminal (input hidden) if `AGENTPULSE_KEY`/`--key` isn't set. **The relay key needs `Hook ingest` + `Observe`** — the installer refuses a key missing `Observe` (pass `--allow-missing-observe` to install anyway, with name/CLAUDE.md sync off). It installs a localhost daemon (default port 4000) that forwards events to your remote AgentPulse, and configures Claude Code, Codex, and Copilot CLI hooks (Copilot detection-gated, same as above) to point at `localhost:4000`. On macOS it auto-starts via LaunchAgent; on Linux, a systemd user service.

`curl -s http://localhost:4000/api/v1/relay/diagnostics` reports the key's scopes, name/CLAUDE.md sync status, relay/statusline version drift against the server (via `/health`'s `clients` field), and `agents.codex_cli.status: "hooks_not_firing"` when Codex has clearly been active but no Codex hook has ever reached the relay — almost always the un-trusted-hooks gap above. When something needs attention, the relay writes a one-line hint to `~/.agentpulse/status`, shown by the statusline as a dim `· agentpulse: …` note.

## 5. Start an agent

Open Claude Code, Codex, or Copilot CLI (if you set it up) in any project. Within seconds you'll see a new session card appear on the Dashboard with the project name, agent type, and a live activity count. Click in for the full transcript + timeline. Copilot's card carries an "Observed only" hint — there's no prompt/stop/retry control for it.

## 6. What next?

- **Keep a directory out of AgentPulse** — `agentpulse exclude add ~/scratch` writes `~/.agentpulse/exclude`. Sessions in listed directories are never reported; the rules are checked on your machine and the server never learns them. `agentpulse exclude check` tells you which senders enforce them. `AGENTPULSE_SKIP=1` skips a single run. Claude Code posting straight to the server does not apply path rules; use the relay. The Setup page has an "Exclude directories" card.
- **Share it with a team** — Settings → Team switches the instance from solo to team mode (or set `AGENTPULSE_MODE=team`). Needs authentication. See [[Architecture]] → "Solo and team mode".
- **Pair a phone** — Settings → Mobile → "Pair a phone" shows a one-time QR code for the companion app. See [[Architecture]] → "Mobile companion".
- **Answer Codex approvals** — for Codex sessions AgentPulse launches, requests to run commands or change files appear on the session page. See [[Architecture]] → "Managed Codex approvals".

- **Enable the AI watcher** — Settings → AI. Paste an LLM provider (Anthropic / OpenAI / Ollama / LM Studio / etc.), flip AI enabled on, enable the watcher per session and pick Notify and/or Continue. Needs `AGENTPULSE_AI_ENABLED=true` and `AGENTPULSE_SECRETS_KEY`. See [[AI Watcher]].
- **Summarize a session** — Settings → Labs → Session summary, then press **Summarize this session** on a session's Summary tab. Nothing is sent to your provider until you do.
- **Connect Telegram** — Settings → Telegram. Paste a bot token from @BotFather, pick polling mode (works from any network), enroll a chat by scanning the QR. HITL approvals + conversational Ask land in your phone. See [[Telegram Channel]].
- **Try Ask** — Settings → Labs → Ask assistant. Then `/ask` becomes a chat panel over your live session state. See [[Ask Assistant]].

## Troubleshooting

**Dashboard is empty after setup.sh**
- Check hook install: `cat ~/.claude/settings.json` — should have a `hooks` key pointing at your AgentPulse URL.
- Run `curl -X POST http://localhost:3000/api/v1/health` — should return `{"status":"ok"}`.
- Check the AgentPulse container logs for `POST /api/v1/hooks` entries.

**Remote hooks not arriving**
- Claude Code blocks non-localhost hook URLs. Use `setup-relay.sh` instead of `setup.sh`.
- Check the relay daemon is running: `launchctl list | grep agentpulse` on macOS.
- `curl -s http://localhost:4000/api/v1/relay/diagnostics` — look at `auth.missing`, `drift`, and `agents.codex_cli.status`.

**Codex sessions not appearing (or stopped, after upgrading)**
- Codex 0.145+ needs `/hooks` run once inside Codex to trust AgentPulse's entries — a rewritten `hooks.json` is silently skipped otherwise. Re-run the setup/relay installer, then `/hooks`.
- Direct (non-relay) Codex and Copilot hooks need **curl >= 7.55**; an older curl sends no auth header and every hook silently 401s. The installer refuses to write below that floor — use the relay instead if you can't upgrade curl.

**Copilot CLI sessions not appearing**
- Setup only writes Copilot hooks when it detects `copilot` on `PATH` or a `~/.copilot` directory. Install Copilot CLI first, then re-run the installer (or `scripts/setup-hooks.sh --agent copilot_cli` directly).
- Copilot is observed only — a session shows up, but there's no launch/prompt/stop control for it.

**The dashboard says "Can't reach the server. Retrying…"**
- The server isn't answering. The page stays on screen and probes `/api/v1/health` after 1 s, 2 s, 4 s, then every 30 s, and recovers by itself when the server returns. See [[FAQ]].

**Forwardauth / SSO deployment**
- See [[Deployment]] for the Traefik forwardauth + wildcard-cert setup.
- The `/api/v1/hooks` path must remain publicly reachable (no forwardauth middleware) — hooks authenticate via API key.

## Driving AgentPulse from an AI agent (MCP)

Once you have a key, an external Claude Code / Codex CLI session (or any MCP client) can observe and optionally orchestrate this instance directly instead of going through the dashboard. `list_sessions` can filter by `agent_type: "copilot_cli"` too — Copilot just can't be a target for the launch/template orchestration tools, since it isn't launchable:

```bash
agentpulse mcp install --mint my-agent   # from a checkout; observe-only by default
```

See [[MCP Server]] for the full tool catalog and the security notes to read before minting an orchestration-capable key.
