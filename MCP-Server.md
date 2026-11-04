# MCP Server

AgentPulse ships a [Model Context Protocol](https://modelcontextprotocol.io) server so an external AI coding agent — Claude Code, Codex CLI, or any MCP-compliant client — can observe and orchestrate your fleet directly, without going through the dashboard. It talks stdio, wraps the same `/api/v1` REST surface the dashboard uses, and authenticates with a scoped AgentPulse API key.

This page is a wiki-level orientation. The canonical, always-current reference — full tool catalog, wrapped-endpoint table, and the security section you should read before minting an orchestration-capable key — lives in-repo at [`docs/MCP.md`](https://github.com/jstuart0/agentpulse/blob/main/docs/MCP.md). This page links out rather than duplicating it, so it can't drift out of sync with the tool registry.

## Two ways to run it

**As a standalone npm package**, `@craze0/agentpulse-mcp`, with no checkout needed. It is published to npm with provenance (first version 0.2.0; the latest tag is `mcp-v0.2.1`) by a tag-triggered release workflow using npm trusted publishing. `agentpulse mcp install` prints a command pinned to an exact version:

```bash
npx -y @craze0/agentpulse-mcp@<version> serve
```

The installed command is `agentpulse-mcp`. Pin an exact version, especially for an orchestration-capable key. **Nothing was ever published under `@agentpulse/mcp`**, and that npm scope belongs to an unrelated project: don't install from it. The unscoped `agentpulse-mcp` isn't ours either.

**From a checkout** (this repository):

```bash
agentpulse mcp install --mint my-agent          # observe-only (read-only), the safe default
agentpulse mcp install --mint my-agent --orchestrate  # adds launch/steer/decide, read the security notes first
agentpulse mcp serve                            # run the server directly if you already have a key
```

The package source is `packages/agentpulse-mcp/` in this repo. It needs an AgentPulse server of v0.6.0 or newer (earlier servers don't report key scopes).

## Scope model

Every AgentPulse API key carries an explicit scope set: `ingest` (hook events only), `observe` (read-only, provably secret-free at the REST boundary), `respond` (the mobile companion's scope), `manage` (full operator control, the same scope dashboard sessions implicitly have). MCP tools are registered for `observe` and `manage` only. A `respond`-only or `ingest`-only key fails startup scope discovery.

- **Observe-tier reads**: session lists/detail/timeline, search, stats, AI digest/status/intelligence, and the observe-safe project summary. Available to both `observe`- and `manage`-scoped keys. `list_sessions` and `get_stats` also take `owner` (team mode) and `host` / `no_host` (machine filter); the tool refuses an answer that doesn't echo the filter it asked for, so an older server can't pass everyone's sessions off as one person's or one machine's.
- **Manage-only reads**: templates, launches, the operator inbox, full project detail, host listing, and **`list_pending_approvals`**. Excluded from `observe` because their REST DTOs can carry secrets (`env`, `launchSpec`, `claimToken`, operator-authored `notes`/`metadata`) or, for approvals, the text of commands.
- **Mutating tools**: launch an agent, prompt/stop/retry a live session, template CRUD, HITL/action-request decisions, and **`decline_approval`**. All require `manage`.

Mint `observe` unless you specifically need orchestration. A `manage`-scoped key can spawn and kill agent processes and inject prompts into a live session as if you'd typed them yourself.

### Codex approvals: read and decline only

Two tools cover managed Codex approvals (the command and file-change requests described on [[Architecture]] → "Managed Codex approvals"):

| Tool | What it does |
|---|---|
| `list_pending_approvals` | Lists a managed Codex session's open approvals: a preview of the command or files (cut to 4 KiB), the `presentationHash`, whether the request is approvable and why not, the time left, and the host's state. On a server that predates the routes it returns a fixed "doesn't support Codex approvals" message. In team mode only the session's owner or an admin. |
| `decline_approval` | Declines one pending approval: the command isn't run, the files aren't written, and the agent is told. It needs the host connected (`host_offline` or `host_gone` otherwise; the request is then declined at its 20-minute deadline). One at a time. |

**There is no accept tool, on purpose.** The server accepts only from a signed-in person who has seen the exact text, and refuses every API key, an admin's included (`human_required`). `agentpulse mcp install` puts a `manage` key in an agent's own configuration, so a tool that could accept would let an agent approve its own command. A test walks the tool registry and fails on an accept-shaped name.

## The one thing to actually read before minting `--orchestrate`

Claude Code prompts you for confirmation before a mutating MCP tool runs. **Codex CLI does not**, and Codex's own `approval_policy` setting does not gate MCP tool calls either — the only real lever is `default_tools_approval_mode = "writes"` under `[mcp_servers.agentpulse]` in `config.toml`, which `mcp install --orchestrate` emits automatically. Any other scripted or headless MCP client honors neither mechanism. `docs/MCP.md`'s Security section covers this in full, plus the current hardening roadmap (no env-var denylist on launch, no per-action MCP attribution, no rate limiting on mutating tools).

## Related

- [`docs/MCP.md`](https://github.com/jstuart0/agentpulse/blob/main/docs/MCP.md) — full tool catalog, wrapped-endpoint table, security section
- [`packages/agentpulse-mcp/README.md`](https://github.com/jstuart0/agentpulse/blob/main/packages/agentpulse-mcp/README.md) — standalone-package-specific concerns (supply-chain pinning, typosquat guidance)
- [[Projects]] — the observe-safe project summary DTO that `list_projects_summary` wraps
- Tickets: AGEN-12 (scope model), AGEN-87 (approval tools)
