# Supervisor Troubleshooting

The local supervisor is the process that gives AgentPulse launch/control (prompt, stop, retry) over sessions on a given machine. This page covers the failure modes worth knowing the shape of before you hit them. For the underlying SQL and the full operator runbook, see `deploy/k8s/FORWARDAUTH.md` in the repo — this page is the orientation; that file is the reference.

## "insufficient_scope" / "Unauthorized" crash loop

**Symptom**: `~/.agentpulse/logs/supervisor.err.log` fills with `403 { "error": "insufficient_scope" }` or `401 Unauthorized` on every `register`/`heartbeat` attempt, and the supervisor never reaches "Registered."

**Cause**: a server-side mount-order bug (fixed; tracked as AGEN-17), not a client misconfiguration. A supervisor's machine-agent routes (`register`, `heartbeat`, `launches/claim`, control-action calls) were briefly reachable only with a `manage`-scoped operator API key — something a remote supervisor process never carries, since it authenticates with its own supervisor credential instead.

**Fix**: upgrade the server. No supervisor update or config change is required — the client already sends the correct credential; the server just needs to answer it correctly again.

**Recovery is automatic** on any supervisor built after this fix: registration retries forever with exponential backoff (starting ~5s, capped at 5 minutes) instead of exiting, so once you upgrade the server a still-running (even mid-retry) supervisor reconnects on its own. The steps below are only for a supervisor whose *process* actually stopped — an older client that crash-looped until its service manager gave up, or a platform with no restart-on-failure policy:

- **macOS**: `launchctl kickstart -k gui/$(id -u)/dev.agentpulse.supervisor`
- **Linux**: `systemctl --user restart agentpulse-supervisor` (if it shows `start-limit-hit`, run `systemctl --user reset-failed` first)
- **Windows**: the scheduled task only triggers `-AtLogOn` with no restart-on-failure policy — run `Start-ScheduledTask AgentPulseSupervisor` or log back in

**Before and right after deploying the fix**, walk this checklist (full SQL in `deploy/k8s/FORWARDAUTH.md`):

1. **Inventory and cancel stale `validated` launches** — one could dispatch to the first supervisor that claims it after recovery.
2. **Revoke any stopgap `manage`-scoped API key** you put in a supervisor's `supervisor.json` as a workaround. That file is world-readable (`0644`) by default — treat a `manage` key placed there as compromised the moment it's written.
3. **Re-key via `/admin/supervisors/:id/rotate`, never a fresh enrollment** — rotate keeps the supervisor's id, so every session it already owns stays owned. A brand-new enrollment mints a new id that owns none of the host's prior sessions.
4. **Optionally run the ownership audit** (below) to find any session left with a stale recorded owner.
5. **Archive the local log** if it grew large during the outage — the upgrade doesn't truncate it.

## "session_not_owned" (403)

**Symptom**: a supervisor gets `403 { "error": "session_not_owned" }` trying to post state or events for a session.

**Cause**: this is a fix, not a bug you're hitting by accident — it closes a real gap (tracked as AGEN-15) where any enrolled supervisor could previously post `managed-session-state` or events for *any* session id, including one it never launched, silently rebinding it (and then receiving that session's future prompts, including injected `launch.env`). Every supervisor write now resolves an **owner of record** — the launch claimant, or failing that the session's managed row — and rejects a non-owner.

**What to do**: this self-heals for any session with a claimed launch the moment its rightful owner's launch is claimed — no migration needed. For the rarer launch-less legacy rows, run the audit/repair SQL in `deploy/k8s/FORWARDAUTH.md`. If you're deliberately moving a session to a different host, use the **reassign-host** procedure there (there's no dashboard flow for this) — stop the old supervisor first, or the two writes race.

## A credential-rejection `401` killed my supervisor mid-session

This is intentional for an **in-session report** (the supervisor telling AgentPulse what a currently-running managed session is doing): a `401` there means the credential was revoked or rotated, so the supervisor logs the rejection, terminates every child process it's holding for that provider, and exits, rather than silently continuing to run with a dead credential. The service manager then respawns it on the usual restart policy; it re-registers, and if the credential is genuinely gone it stays running and retries registration forever (loud — every retry is logged) rather than exiting again. **Registration itself, heartbeat, launch-claim, and provider-sync are not made fatal by a `401`** — those keep retrying on their normal interval, for the same mixed-version-rollout reason described in the crash-loop section above.

If this is a genuine revocation (not the AGEN-17 bug above), re-enroll the host — keeping its id via `/admin/supervisors/:id/rotate` — or uninstall the supervisor if the host is being decommissioned.

## Ownership audit / repair SQL

The exact, tested SQL (audit, repair, reassign-host, stale-launch inventory) lives between marker comments in `deploy/k8s/FORWARDAUTH.md` and is exercised by a test in the repo, so it's guaranteed to stay in sync with the schema — copy it from there rather than from this page.

## Related

- `deploy/k8s/FORWARDAUTH.md` — full runbook, SQL, and the fatal-vs-log-and-retry behavior matrix
- [[Upgrading]] — what to check before/after pulling a build past these fixes
- [[Architecture]] — how the supervisor agent router is mounted and why that mattered here
- Tickets: AGEN-17, AGEN-15
