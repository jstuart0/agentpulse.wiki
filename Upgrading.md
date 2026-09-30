# Upgrading

Most AgentPulse upgrades are pull-new-image, restart, done — migrations are idempotent and run automatically at boot. This page covers the upgrades that need operator attention beyond that, most recently the ones that added `events.dedup_key` (migration 0003) and Copilot CLI support + a sessions index (migration 0004, which also ships a Codex CLI hooks overhaul and about a dozen other breaking installer/relay changes). Check the [CHANGELOG](https://github.com/jstuart0/agentpulse/blob/main/CHANGELOG.md)'s "Upgrade notes" subsections — and its `[Unreleased]` → "Changed" list of `⚠ breaking` entries — when you upgrade across a release boundary; this page summarizes the operationally significant ones, but the CHANGELOG is the exhaustive, canonical list and isn't duplicated here.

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

## Storage growth after this release

Keeping every distinct tool call (instead of silently dropping most of them under the old content-window dedup) grows event storage. A 30-day replay of a real workload measured roughly **840 MB / 30 days on SQLite** (about 28 MB/day average, up to ~137 MB/day at peak) after the growth mitigations already shipped (raw `tool_response` capped at 4,096 chars, `tool_input` no longer duplicated into `rawPayload`). A storage class that **enforces** your PVC's size request fills in roughly 37 days at that rate; `local-path` (the base manifests' default) doesn't enforce the request, so it won't reject writes, but you'll still want to size deliberately. See `deploy/k8s/README.md` → "Data volume sizing." Retention/VACUUM automation is a tracked follow-up, not yet implemented.

## Supervisor crash loops from before this release

If any of your supervisors have been crash-looping with `403 insufficient_scope` (or `401 Unauthorized`) since the AGEN-9 API-key-scope backfill, **upgrading the server is enough** — no supervisor update or config change required, and registration now retries forever with backoff instead of exiting, so a supervisor that's still running reconnects on its own. See [[Supervisor Troubleshooting]] for the full recovery checklist (stale-launch inventory, revoking any stopgap key, the ownership audit/repair SQL).

## Forwardauth trust-secret env var rename

`FORWARDAUTH_TRUST_SECRET` replaced `AGENTPULSE_AUTHENTIK_TRUST_SECRET` as the primary env var name (the old name still works, bound to the same secret field, for one release). No action required unless you want to rename ahead of the alias's removal — see `deploy/k8s/FORWARDAUTH.md`.

## Related

- [CHANGELOG](https://github.com/jstuart0/agentpulse/blob/main/CHANGELOG.md) — every release's full "Upgrade notes" section
- [[Supervisor Troubleshooting]]
- [[Deployment]]
- `deploy/k8s/BACKUP-RESTORE.md`, `deploy/k8s/README.md`, `deploy/k8s/FORWARDAUTH.md`
