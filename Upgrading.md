# Upgrading

Most AgentPulse upgrades are pull-new-image, restart, done: migrations run automatically at boot and are additive. This page covers what needs operator attention beyond that, newest first. Check the [CHANGELOG](https://github.com/jstuart0/agentpulse/blob/main/CHANGELOG.md)'s "Upgrade notes" subsections when you cross a release boundary. The CHANGELOG is the exhaustive, canonical list; this page summarizes the operationally significant parts.

**General rules that hold across releases**

- Take a backup before a release with a one-way step (marked below).
- Upgrade the **server first, then the supervisors**. Mixed versions work, with the gaps listed per feature.
- After upgrading the server, **re-run the relay installer** on each machine to get the current relay and status line (`setup-relay.sh`; re-running is safe and keeps your key and port). Codex may ask you to re-approve its hooks (`/hooks` inside Codex).
- Migrations for both SQLite and Postgres are numbered in lockstep from `0011` on (SQLite `0010` is SQLite-only). On Postgres, a migration that adds an index or a foreign key takes a brief lock; on a large table use the out-of-band steps in `deploy/k8s/README.md`.

## v0.10.0 (2026-11-04): Codex approvals, offline outbox, mobile server side

**Migrations `0013` to `0020`** (both dialects) add: phone pairing codes, mobile devices and Live Activities (0013, 0014), HITL delivery records (0015), a launch idempotency key (0016), Ask thread owners and the turn-start column (0017), the supervisor offline outbox (0018, 0019) and Codex approvals (0020). All are additive. **Take a backup before 0020**: it is forward-only. On Postgres, `0018` takes a brief lock on `events` and `0020` on `sessions`, held until the whole batch commits; set `lock_timeout` for the migrating role during the deploy so it fails fast. Details: `deploy/k8s/README.md` → "Upgrading to migrations 0018 and 0019" and "Upgrading to migration 0020".

### Managed Codex approvals (migration 0020)

- Server first, then supervisors. A server without the feature doesn't tell supervisors it supports approvals, so a new supervisor declines every approval itself; an old supervisor never reports one, and the session page says to update it.
- **Managed Codex now runs over stdio.** Earlier supervisors started `codex app-server` with a local `--listen ws://` listener that any process on the machine could connect to, and which could have answered an approval. Upgrade your supervisors and kill any `codex app-server --listen` process left behind. A supervisor rolled back to an older build returns to the listener.
- The supervisor answers approvals only over https (or to a server on the same machine), and only for Codex 0.163 or newer whose approval protocol AgentPulse recognizes.
- See [[Architecture]] → "Managed Codex approvals" for what a person sees, the 20-minute default-deny, and what hasn't been measured (Linux, Windows, a phone, a screen reader).
- Rolling back leaves both tables in place and never reads them; leave `codex_approval_audit`, it is the record of who approved what. A session that was waiting on an approval at rollback can stay WAITING until its next prompt or stop.

### Supervisor offline outbox (migrations 0018, 0019)

- Server first. An older server ignores the delivery id, the replay header and `occurredAt`, so a new supervisor's replays are de-duplicated only against the newest 50 stored events, and events carry no occurrence times.
- Every non-empty managed events batch writes one receipt row (`managed_delivery_receipts`), deleted after 72 hours by the retention pass even when event retention is off. Watch `retention.lastRun.receiptsDeleted` on `/api/v1/health`.
- A terminal opened before the supervisor update keeps reporting directly until you close it. If its bridge script was updated without restarting the supervisor, it prints a warning (`bridge.json has no launchNonce`) and its reports are rejected: restart the supervisor and launch a new session.
- Rolling a supervisor back to a version without the outbox leaves the spool of a terminal launched under the new version unsent.
- Rolling the server back below `0018` leaves the receipts table in place and nothing prunes it; drop it by hand if you don't go forward again.

### Stop and prompt on an unreachable host

Stop and prompt on a managed session whose host's lease has run out are refused at once with `409 host_offline`, or `409 host_gone` if the host was removed or revoked, instead of failing about 90 seconds later. Retry is refused only for `host_gone`. Approving a watcher suggestion for a session whose host is offline is also refused (`prompt_not_deliverable`, reason `supervisor_offline`) and the request stays open; v0.9.0 queued it.

### Launch approval policy and sandbox mode are now enforced (breaking)

Until now the supervisor recorded `approvalPolicy` and `sandboxMode` and applied neither. Now it turns them into the agent's real settings, so a template that sets either changes how its agents run. Unsupported combinations are refused on save, preview and launch rather than run with defaults: approval `auto` and `on-failure` for both agents, and sandbox `read-only` and `workspace-write` for Claude Code (no sandbox flag). A launch with a policy or sandbox set is sent only to a supervisor that advertises `enforces_launch_privileges`, so update supervisors first. The host also re-checks every launch directory against its trusted roots and refuses env variables that change where the agent reads its settings (`HOME`, `PATH`, `NODE_OPTIONS`, `CLAUDE_*`, `CODEX_*`, `AGENTPULSE_*`, `GIT_*`, and similar). The template list flags templates that carry unsupported values.

### Team mode behavior changes for existing installs

- Ask threads now have an owner. Threads that already exist have none, so **in team mode they become admin-only**. Solo is unchanged.
- In team mode the inbox, snooze and watcher decisions follow session ownership: a member sees and decides only items for sessions they can read. Action requests are decided by admins only.
- `/sessions/:id/prompt`, `/stop`, `/retry` and the watcher PUT and DELETE are owner-or-admin in team mode.
- Approving a watcher request must carry the hash of the prompt shown (`prompt_hash_required`, `prompt_changed`).

### Mobile companion (server side) and lighter reads

Pairing, the `respond` key scope, device registration, push, and opt-in lighter session reads are new in this release. They are inactive until you use them: push needs `AGENTPULSE_PUSH_RELAY_URL` and `AGENTPULSE_SECRETS_KEY`. Responses are unchanged unless a client opts in, apart from `currentTurnStartedAt` on session rows (migration 0017). See [[Architecture]] → "Mobile companion".

### Installers

- `install-local.sh` and `setup-relay.sh` now list missing prerequisites (`curl`, `git`, `python3` when the supervisor or hooks are set up, and `unzip` plus `shasum` or `sha256sum` when they have to install Bun) with the install command, before changing anything. On a system without `unzip` the old script stopped silently at "Installing Bun…".
- If no usable Bun (1.3.12 or newer, owned by you or root, not writable by others) is found, they install the pinned Bun 1.3.12, checked against its SHA-256, into `~/.agentpulse/bun`. They no longer pipe bun.sh's script into bash or edit your shell rc files. Pass `BUN_INSTALL` again on each re-run to keep a Bun you chose.
- **A re-run of `install-local.sh` is an upgrade and restarts both services** (systemd, launchd). That ends the sessions the supervisor launched. Terminals it opened on macOS keep running. Finish or stop managed sessions first.
- It is stricter about arguments. `--dir` that is your home directory, `~/.agentpulse`, the data directory or the log directory is refused (re-run with the default `--dir`; data stays in `~/.agentpulse/data`). `--repo` must be an https URL without credentials, an `ssh://` URL, a `user@host:path` address or an absolute path. `--ref` may hold only letters, digits, `.`, `_`, `/` and `-`.
- The install commands the dashboard hands out are `curl -fsSL` (and `--proto '=https'` for an https server), so an HTTP error no longer pipes an error page into bash.
- The PowerShell exclude and approval paths have not been run on Windows. CI runs the first installer checks, then stops at a known failure before reaching them.

### Dashboard outage behavior

After a server outage the dashboard no longer reloads into the browser's error page. See [[FAQ]] → "The dashboard says it can't reach the server".

## v0.9.0 (2026-10-24): watcher modes

- **Migration 0012. Take a backup first.** On first start the watcher's old no-op run rows (trigger-less `manual` runs with no proposal) are deleted and that can't be undone. The log line `watcher_maintenance` reports what was removed.
- Existing watchers keep Continue on and Notify off. New ones start with Notify on and Continue off. Existing `auto` watchers became `ask_on_risk`, and requests waiting for an answer were superseded. To use `auto` again, confirm it from the dashboard and turn off "Pause automatic prompt sending".
- **Breaking: approving a watcher proposal now sends the prompt** for a session AgentPulse launched. For any other session Approve is replaced by Copy prompt and Dismiss.
- **Breaking: Telegram accepts taps and messages only from the enrolled account in a private chat.** Channels enrolled in a group must be re-linked; private-chat channels keep working. In team mode, channels created before this release belong to nobody and refuse approvals until an admin re-links them.
- With authentication disabled, the same-origin check for state-changing routes accepts a request only from a loopback or allowlisted host.
- The session-summary call limit rose from 120 to 360 seconds (`AGENTPULSE_SESSION_SUMMARY_TIMEOUT_SECONDS`). Set the same value on every replica.
- See [[AI Watcher]].

## v0.8.1 (2026-10-20): hosts that stopped heartbeating

- No schema change. On the first sweeps after upgrading, managed sessions whose host stopped heartbeating complete, so the Active tab can shrink at once. They reopen if the host comes back and posts a hook.
- Optional: `AGENTPULSE_MANAGED_SESSION_MAX_SILENCE_HOURS` (default 72) sets the ceiling after which a silent managed session completes even while its host heartbeats.
- The MCP package is published as `@craze0/agentpulse-mcp`. Nothing was ever published under `@agentpulse/mcp`, and that scope belongs to an unrelated project. See [[MCP Server]].

## v0.8.0 (2026-10-05): session summary

- Migration `0011` (both dialects) adds `ai_session_summaries`. Summaries are off until you turn on Labs → Session summary.
- Recorded AI spend for Anthropic providers reads higher than before: it was under-counted (cached tokens were subtracted twice and cache creation was never billed). This changes the figure recorded against the daily cap.
- When event retention is on, the pass also deletes expired summaries.
- After a restore or bulk load on Postgres run `VACUUM (ANALYZE) events;` (see `deploy/k8s/README.md`).

## v0.7.2 and v0.7.1 (2026-10-04, 2026-10-03)

- v0.7.2: Machine filter and Group by Machine; a bounded Ask vector scan. On SQLite, migration `0010` builds an index on `event_embeddings` at first boot, and the server doesn't serve until it finishes. New optional variables: `AGENTPULSE_VECTOR_SCAN_MAX_ROWS`, `_MAX_MS`, `_CPU_SHARE` and `AGENTPULSE_ASK_MAX_CONCURRENT`. To get the status-line fix, re-run the relay installer on each machine after upgrading the server.
- v0.7.1: migration adds one nullable column, `sessions.reported_host` (SQLite `0009`, Postgres `0010`). Re-run relay setup on each machine so the relay names its machine. Codex hooks are merged into an existing `~/.codex/hooks.json`, and the Codex observer follows resumed sessions (`AGENTPULSE_CODEX_RESUME_WINDOW_HOURS`, default 24).

## v0.7.0 (2026-10-03): team mode, exclude rule, operational state

- Migrations are additive: SQLite `0005` to `0008`, Postgres `0005` to `0009`. **Postgres `0007` builds `idx_sessions_owner_last_activity` without `CONCURRENTLY`**, which locks `sessions` while it builds; on a large table pre-create it first.
- **The instance stays in solo mode until you switch it** (Settings → Team, or `AGENTPULSE_MODE`). With `AGENTPULSE_MODE=team`, existing API keys with no owner and manage scope act as members until an admin keeps or assigns them, so automation using one for settings or key management gets `403 admin_required`. After switching, every existing host needs an owner (or its key kept as a service key), or hook events for dashboard-launched sessions from it are ignored. Offboarding means disabling the person in AgentPulse; removing them at the identity provider is not enough.
- **Exclude rule.** `~/.agentpulse/exclude` on each machine lists directories whose sessions are never reported. Re-run setup for Codex and re-approve the changed hook. An older relay or supervisor ignores the rules. PowerShell support is written but has never been executed on Windows.
- **Event retention is now enforced** but stays off until `eventsRetentionDays` is set to a positive number. Postgres connections are pinned to UTC; if your server's default time zone wasn't UTC, rows already written keep their local-time text (see `deploy/k8s/README.md` → "Event retention").
- The Idle tab is gone (idle sessions are under Active); sessions show WAITING, WORKING, IDLE or ERROR. Signup is stricter: once any user exists, `/auth/signup` needs a signed-in human admin.
- Installers write secret files with mode 0600, and API keys no longer land in installer command lines.

## v0.6.0 (2026-09-29): Copilot CLI, Codex hooks overhaul, dedup

The sections below (migrations 0004 and 0003, and the notes that follow) are from this release. They are unchanged.

## Migration 0004 — Copilot CLI + sessions index (AGEN-13)

Adds `idx_sessions_agent_type_last_activity` on `sessions (agent_type, last_activity_at)`. Idempotent (`IF NOT EXISTS`) on both SQLite and Postgres.

- **SQLite**: runs inline at boot, fast at realistic sizes.
- **Postgres**: building it takes a `SHARE` lock on `sessions` — milliseconds on a small-to-moderate table, safe inline. On a large table, pre-create it out-of-band before rolling out — see `deploy/k8s/README.md` → "Upgrading to migration 0004" for the exact `CONCURRENTLY` command and the `pg_index.indisvalid` verification steps (same shape as migration 0003 below).

**Re-run every installer after upgrading** — `setup-hooks.sh`, `setup-relay.sh`, `/setup.sh`, `install-local.*`:

- Codex's hooks are rewritten as `command`-type (the old `hooks.json` is backed up first as `hooks.json.agentpulse-bak.<timestamp>`) — run `/hooks` inside Codex once afterward to trust them. Codex 0.145+ silently skips untrusted hooks.
- A relay key now needs `Hook ingest` + `Observe` — the installer refuses a key missing `Observe` (`--allow-missing-observe` installs anyway, with name/CLAUDE.md sync off).
- An existing plaintext `export AGENTPULSE_API_KEY=...` line in your shell rc file is left in place with a removal warning, not edited automatically — new installs write the key to `~/.agentpulse/env` (mode `0600`) instead.
- **`PUBLIC_URL` becomes load-bearing for `/setup-relay.sh`.** Without it (or with a `localhost` value), the served relay installer 503s for anyone not on the server's own machine. The Kubernetes manifests already set it.

See [[Getting Started]] for the day-to-day installer walkthrough and [[Architecture]] for why Codex/Copilot use detached command hooks instead of AgentPulse's async HTTP hook type.

## Migration 0003 — event dedup (hook-delivery identity)

This migration adds a `dedup_key` column and two indexes (`idx_events_session_id_id`, `uq_events_session_dedup_key`) to the `events` table, part of the change that made hook-delivery dedup identity-based instead of content-comparison-based (so 20 identical `Bash` calls in a session are all stored, not collapsed to 2 rows the way they used to be).

**SQLite**

- **Back up `agentpulse.db` before upgrading.** See the backup runbook in `deploy/k8s/BACKUP-RESTORE.md` (the backup sidecar already does this daily; take a fresh manual backup immediately before the upgrade regardless).
- The migration itself is synchronous at boot and fast at realistic database sizes. A one-time full-text-search index rebuild runs in the same boot transaction (search deletes move from a full-table scan to a row-id lookup) — idempotent, proportional to indexed event count, seconds not minutes typically. `/health` returns `503` (`dbReady: false`) until boot finishes, so Kubernetes' `startupProbe` won't route traffic mid-migration.

**Postgres**

Building the unique index (`uq_events_session_dedup_key`) takes a `SHARE` lock on `events` for the build duration — milliseconds to low-hundreds-of-ms on a small-to-moderate table, safe to let run inline at boot. On a **large** table, build both indexes out-of-band first, in a maintenance window:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_events_session_id_id
  ON events (session_id, id);
CREATE UNIQUE INDEX CONCURRENTLY IF NOT EXISTS uq_events_session_dedup_key
  ON events (session_id, dedup_key);
```

`CONCURRENTLY` avoids the lock but can fail partway through and leave an **invalid** index behind — a plain `CREATE INDEX IF NOT EXISTS` afterwards silently skips a broken index instead of fixing it. Verify before considering the upgrade done:

```sql
SELECT indexrelid::regclass AS index_name, indisvalid
  FROM pg_index
  WHERE indexrelid IN ('idx_events_session_id_id'::regclass, 'uq_events_session_dedup_key'::regclass);
```

If either shows `indisvalid = false`, `DROP INDEX CONCURRENTLY` and re-run the matching `CREATE INDEX CONCURRENTLY`. Once both are valid out-of-band, the app's own migration runner sees them already present (`IF NOT EXISTS`) and does no further work at boot.

Full step-by-step lives in `deploy/k8s/README.md` → "Upgrading to migration 0003".

## Storage growth after the dedup release (v0.6.0)

Keeping every distinct tool call (instead of silently dropping most of them under the old content-window dedup) grows event storage. A 30-day replay of a real workload measured roughly **840 MB / 30 days on SQLite** (about 28 MB/day average, up to ~137 MB/day at peak) after the growth mitigations already shipped (raw `tool_response` capped at 4,096 chars, `tool_input` no longer duplicated into `rawPayload`). A storage class that **enforces** your PVC's size request fills in roughly 37 days at that rate; `local-path` (the base manifests' default) doesn't enforce the request, so it won't reject writes, but you'll still want to size deliberately. See `deploy/k8s/README.md` → "Data volume sizing." Event retention shipped in v0.7.0 and is off by default: set `eventsRetentionDays` to a positive number in Settings to delete older events. On SQLite the freed space is reclaimed automatically only for a database created with `auto_vacuum = INCREMENTAL`; an existing install needs a one-time manual `VACUUM` (see `deploy/k8s/README.md` → "Event retention").

## Supervisor crash loops from before this release

If any of your supervisors have been crash-looping with `403 insufficient_scope` (or `401 Unauthorized`) since the AGEN-9 API-key-scope backfill, **upgrading the server is enough** — no supervisor update or config change required, and registration now retries forever with backoff instead of exiting, so a supervisor that's still running reconnects on its own. See [[Supervisor Troubleshooting]] for the full recovery checklist (stale-launch inventory, revoking any stopgap key, the ownership audit/repair SQL).

## Forwardauth trust-secret env var rename

`FORWARDAUTH_TRUST_SECRET` replaced `AGENTPULSE_AUTHENTIK_TRUST_SECRET` as the primary env var name (the old name still works, bound to the same secret field, for one release). No action required unless you want to rename ahead of the alias's removal — see `deploy/k8s/FORWARDAUTH.md`.

## Related

- [CHANGELOG](https://github.com/jstuart0/agentpulse/blob/main/CHANGELOG.md) — every release's full "Upgrade notes" section
- [[Supervisor Troubleshooting]]
- [[Deployment]]
- `deploy/k8s/BACKUP-RESTORE.md`, `deploy/k8s/README.md`, `deploy/k8s/FORWARDAUTH.md`
