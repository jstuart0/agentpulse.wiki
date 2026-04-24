# Ask Assistant

A conversational interface layered on top of your live session state. Ask it "how's the auth refactor going?" or "any stuck agents?" and get grounded answers — no hallucinated sessions, no hallucinated file paths.

## When you want it

- You have 5+ agents running across projects and you want a quick status without scanning cards.
- You're away from the dashboard (phone, coffee shop) and want to check in.
- You want to triage HITL approvals but first need to know what a session is even doing.

## How it works

```
user message
    │
    ▼
resolver: pick 5–20 candidate sessions
    │   — fuzzy match on displayName / cwd / branch / currentTask / agentType
    │   — boost for working + recent sessions
    │   — "all / every / across" bumps the cap to 20
    ▼
context builder: one markdown block per session
    │   — metadata, plan, tail of meaningful events
    │   — wrapped in <sessions>…</sessions> as untrusted data
    ▼
LLM call with ASK_SYSTEM_PROMPT
    │   — streaming on web, non-streaming on Telegram
    ▼
persist assistant message + provenance (contextSessionIds)
```

The system prompt enforces:

- Base every claim on the `<sessions>` block — never invent sessions, files, or tasks.
- Be concise (1–4 short paragraphs unless asked for more).
- Quote displayNames so the UI can linkify.
- Read-only — if the user asks to change something, explain it can't and point them at the right UI.

## Two surfaces, one thread model

Every Ask thread has an `origin`: `web` or `telegram`. **Delivery follows origin** — a Telegram-originated thread's replies go back through Telegram only; a web-originated thread's replies come back in the HTTP response only. No cross-posting.

On the web sidebar you see both (Telegram threads show a blue badge) but the composer is disabled for Telegram-origin threads — new messages have to come through Telegram itself.

## Web surface (`/ask`)

- Sidebar: thread list, latest first, with project color hint if enabled.
- Main pane: chat with markdown rendering (headers, lists, code blocks, GFM tables).
- Composer: Enter to send, Shift+Enter for newline.
- Clickable session ID chips on assistant replies → jump to the session detail page.
- Streaming via SSE — tokens render live. Gated on HTTP/2-safe headers (no `Transfer-Encoding` which breaks HTTP/2 through Traefik).

## Telegram surface

DM the enrolled bot any question. Each chat maps 1:1 to a persistent thread, so follow-ups carry context. The bot shows a `typing…` indicator while the LLM generates, then replies with the answer (chunked at 3800 chars with newline-preferred boundaries).

Requires:
- Settings → Labs → **Ask assistant** enabled.
- Settings → Telegram → channel enrolled AND `askEnabled` toggle on (default on).

Turn off the per-channel `askEnabled` to silence the bot for free-form messages while keeping HITL delivery active.

## Example prompts that work well

- *"How is the agentpulse session progressing?"* — resolver picks the session whose cwd ends in `agentpulse`, the LLM answers based on recent events + plan.
- *"Give me a status across all active tabs"* — breadth hint (`all`) widens the resolver pool; you get a short summary per session.
- *"Any stuck sessions I should look at?"* — the classifier-derived health tags are included in the context block, so the LLM can flag them.
- *"What's the last thing the watcher proposed on the auth refactor?"* — recent AI events are in the context, so it can cite the specific decision.

## Example prompts that *don't* work yet

- *"Stop the build session"* — the LLM is read-only and will tell you it can't. (Future: action permissions via a tool-calling path.)
- *"What did I work on yesterday?"* — context is short (most-recent-N events). For retrospective questions, use `/digest` instead.

## Costs

Every Ask turn is one LLM call. Token footprint per turn:

- System prompt: ~300 tokens
- Context block: ~700 tokens per session × N resolved sessions
- Recent thread history: up to 6 turns × ~300 tokens
- Output: up to 800 tokens

For a local Ollama Qwen 8B: free, 3–6 seconds per turn on a Mac Studio.

For cloud providers (Anthropic, OpenAI): $0.001–$0.01 per turn depending on context size and tier.

## Where the code lives

- `src/server/services/ask/resolver.ts` — session scoring + fallback logic.
- `src/server/services/ask/context-builder.ts` — system prompt + `<sessions>` block renderer.
- `src/server/services/ask/ask-service.ts` — thread/message persistence, `runAskTurn` (sync) and `runAskTurnStream` (SSE).
- `src/server/routes/ask.ts` — REST + SSE endpoints.
- `src/web/pages/AskPage.tsx` — chat UI + SSE consumer.
- `src/web/components/MarkdownContent.tsx` — markdown renderer.
