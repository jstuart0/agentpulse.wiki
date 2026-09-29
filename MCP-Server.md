# MCP Server

AgentPulse ships a [Model Context Protocol](https://modelcontextprotocol.io) server so an external AI coding agent — Claude Code, Codex CLI, or any MCP-compliant client — can observe and orchestrate your fleet directly, without going through the dashboard. It talks stdio, wraps the same `/api/v1` REST surface the dashboard uses, and authenticates with a scoped AgentPulse API key.

This page is a wiki-level orientation. The canonical, always-current reference — full tool catalog, wrapped-endpoint table, and the security section you should read before minting an orchestration-capable key — lives in-repo at [`docs/MCP.md`](https://github.com/jstuart0/agentpulse/blob/main/docs/MCP.md). This page links out rather than duplicating it, so it can't drift out of sync with the tool registry.

## Two ways to run it

**From a checkout** (works today):

```bash
agentpulse mcp install --mint my-agent          # observe-only (read-only), the safe default
agentpulse mcp install --mint my-agent --orchestrate  # adds launch/steer/decide — read the security notes first
agentpulse mcp serve                            # run the server directly if you already have a key
```

**As a standalone npm package**, `@agentpulse/mcp` — installable without cloning this repo (`npx @agentpulse/mcp install`). The package lives in-repo at `packages/agentpulse-mcp/` and publishes via a tag-triggered release workflow. **It has not published its first version yet** — until it does, run the checkout path above. The package previously lived in a separate `jstuart0/agentpulse-mcp` repo; that repo is retired, and this one is now the only source.

## Scope model

Every AgentPulse API key carries an explicit scope set: `ingest` (hook events only), `observe` (read-only, provably secret-free at the REST boundary), `manage` (full operator control — the same scope dashboard sessions implicitly have). MCP tools are gated the same way:

- **Observe-tier reads** (11 tools) — session lists/detail/timeline, search, stats, AI digest/status/intelligence, and the observe-safe project summary. Available to both `observe`- and `manage`-scoped keys.
- **Manage-only reads** (5 more) — templates, launches, the operator inbox, full project detail, and host listing. Excluded from `observe` because their REST DTOs can carry secrets (`env`, `launchSpec`, `claimToken`, operator-authored `notes`/`metadata`).
- **Mutating tools** (12) — launch an agent, prompt/stop/retry a live session, template CRUD, HITL/action-request decisions. All require `manage`.

Mint `observe` unless you specifically need orchestration. A `manage`-scoped key can spawn and kill agent processes and inject prompts into a live session as if you'd typed them yourself.

## The one thing to actually read before minting `--orchestrate`

Claude Code prompts you for confirmation before a mutating MCP tool runs. **Codex CLI does not**, and Codex's own `approval_policy` setting does not gate MCP tool calls either — the only real lever is `default_tools_approval_mode = "writes"` under `[mcp_servers.agentpulse]` in `config.toml`, which `mcp install --orchestrate` emits automatically. Any other scripted or headless MCP client honors neither mechanism. `docs/MCP.md`'s Security section covers this in full, plus the current hardening roadmap (no env-var denylist on launch, no per-action MCP attribution, no rate limiting on mutating tools).

## Related

- [`docs/MCP.md`](https://github.com/jstuart0/agentpulse/blob/main/docs/MCP.md) — full tool catalog, wrapped-endpoint table, security section
- [`packages/agentpulse-mcp/README.md`](https://github.com/jstuart0/agentpulse/blob/main/packages/agentpulse-mcp/README.md) — standalone-package-specific concerns (supply-chain pinning, typosquat guidance)
- [[Projects]] — the observe-safe project summary DTO that `list_projects_summary` wraps
- Ticket: AGEN-12
