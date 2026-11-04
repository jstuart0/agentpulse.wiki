# Telegram Channel

HITL (human-in-the-loop) delivery + the Ask assistant over Telegram. Inline buttons, grounded replies, no command line.

## What it's for

- **Watcher reports and HITL approvals** — the watcher's Notify reports (finished, looks stuck, waiting for you) and its Continue requests land in your chat. A request has **Approve** and **Dismiss** buttons; Approve appears only when the session can take a prompt (one AgentPulse launched, with a live host) and the message shows the exact text that would be sent. Tap Approve and the prompt is typed into the session.
- **Ask chat** (optional) — DM the bot any question about your sessions. See [[Ask Assistant]].

## Setup — two minutes, no CLI

1. **Create the bot** — DM [@BotFather](https://t.me/BotFather) on Telegram, `/newbot`, pick a name, copy the token (looks like `123456:ABC-DEF…`).
2. **Paste it in AgentPulse** — Settings → Telegram → paste the token in the wizard.
3. **Pick a delivery mode** — two options, both supported:
   - **Polling** (default) — AgentPulse dials out to Telegram on a 25-second long-poll. Works from **any network**: home-lab, NAT'd, private-DNS, air-gapped. No public URL needed. 1–2 second delivery latency.
   - **Webhook** — Telegram pushes updates to `<your-url>/api/v1/channels/telegram/webhook`. Instant delivery, no constant outbound traffic, but your instance must be reachable from the public internet.
4. **Click Save & activate** — AgentPulse validates the token via `getMe`, generates a strong webhook secret (if webhook mode), encrypts everything into the settings table. You'll see the bot's `@username` and a green status light.
5. **Enroll a chat** — click **Generate code** in the Add-a-channel card. Scan the QR with your phone, or tap the deep link. Send `/start <code>` to the bot **from a private chat**. The code is single-use and expires after 15 minutes. The channel flips to verified and is tied to that Telegram account.

Done. New HITL requests now deliver to that chat with inline buttons.

## Polling vs. webhook — which should you pick?

| | Polling | Webhook |
|---|---|---|
| Works behind NAT / private DNS | ✅ | ❌ |
| Public URL needed | ❌ | ✅ HTTPS |
| Latency | 1–2s | instant |
| Outbound traffic | constant (1 req / 25s) | zero |
| Inbound traffic | zero | bursty |
| Setup friction | zero | requires public-reachable endpoint |

For home-labs behind a private MetalLB IP or residential ISP without port-forwarding, polling is the right answer. For publicly-hosted deployments behind Cloudflare or a real TLS cert, webhook is more efficient.

You can **switch between them** any time in Settings. The service tears down whichever side isn't wanted before standing up the new one (they're mutually exclusive at Telegram's end).

## Credentials — where they live

Bot token + webhook secret live **encrypted** in the `settings` table via the existing AES-256-GCM `secrets` module (same one the AI providers use). The `AGENTPULSE_SECRETS_KEY` env var is required for encrypted rotation.

The env vars `TELEGRAM_BOT_TOKEN` / `TELEGRAM_WEBHOOK_SECRET` are still honored as a bootstrap fallback for legacy 0.1.0-era deployments, but new setups should paste in the UI so they can rotate without a restart.

## What a message contains

Telegram is a third-party service. Each channel has a **detail** setting:

- **Minimal** (the default): the session name, the verdict or decision, and a generic reason.
- **Full**: adds the note and the suggested prompt, redacted of secrets and with home paths shortened. Never available for a group chat.

Every message the watcher sends is redacted and has home paths shortened. Rate limits keep a busy fleet from flooding the chat: one routine report per session per 10 minutes, at most three "stuck" or "waiting" reports per session per hour, and 30 messages an hour across everything. A message over a limit is skipped in Telegram and still appears in the inbox. If Telegram is down, approving from the dashboard or `/inbox` still works.

## Re-linking and ownership

A channel enrolled in a **group chat** can't be tied to one person, so since v0.9.0 it must be re-linked (from its row in Settings; the sessions that point at it are kept) before it can approve or ask. Channels enrolled in a private chat keep working. In team mode a channel belongs to the person who created it and only that person can re-link it; channels created before ownership was recorded belong to nobody, refuse approvals until an admin re-links them, and the admin who does becomes the owner.

## Per-channel Ask toggle

Settings → Telegram → each verified channel has an **Answer free-form DMs via the Ask assistant** checkbox. Default on (enrollment was the opt-in signal). Flip it off to keep the channel HITL-only — the bot will ignore plain messages from that chat while still delivering approve/decline buttons.

Requires Labs → Ask assistant to be on globally.

## HITL callback — security

When a user taps Approve / Decline in Telegram, the callback_query hits AgentPulse's webhook/poller and:

1. Checks the shared secret header (webhook mode, constant-time, before the body is read; a body over 1 MiB is refused) or trusts the authenticated `getUpdates` response (polling mode).
2. Accepts the update only from the enrolled private chat **and** the enrolled Telegram user, for taps, Ask messages and action buttons alike. An approval is also checked against the channel the request was delivered to.
3. Reads the prompt, its hash and the expiry from the server's own rows. The callback carries only the request id and the action, so a forged callback can't change the text.
4. Resolves the request through the same send path as the dashboard (sanitiser, kill switches, stale-turn check, audit) and emits `AiHitlResponse` and, if a prompt was queued, `AiContinueSent`, naming Telegram as the actor.

## Troubleshooting

**"no available server" on first send to Telegram**
- Usually the LLM backend (Qwen on Ollama), not Telegram. See [[AI Watcher]] → Known limitations.

**Webhook save fails with "Bad Request: bad webhook: IP address X is reserved"**
- Your AgentPulse's public hostname resolves to a private IP (LAN). Telegram can't reach it. Switch to polling mode.

**401 "Unauthorized" from Traefik on the webhook**
- The public webhook route must not be behind forwardauth. The deploy manifests route `/api/v1/channels/telegram/webhook` through a middleware-free ingress rule.

**Bot responds to HITL but ignores my chat messages**
- Check Labs → Ask assistant is on.
- Check the per-channel `askEnabled` toggle in Settings → Telegram.
- If the channel was enrolled in a group chat, re-link it from a private chat (see above).

## Where the code lives

- `src/server/services/channels/telegram.ts` — Telegram Bot API wrapper + adapter.
- `src/server/services/channels/telegram-credentials.ts` — encrypted token storage, DB-first/env-fallback reads, in-memory cache.
- `src/server/services/channels/telegram-poller.ts` — long-poll loop with crash-safe offset tracking.
- `src/server/services/channels/channels-service.ts` — channel enrollment + lifecycle.
- `src/server/routes/channels.ts` — webhook + admin REST.
- `src/web/components/settings/TelegramChannelPanel.tsx` — wizard + status panel.
