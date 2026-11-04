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

## My supervisor exited after a credential rejection

This is intentional. When the server rejects the supervisor's credential in its own words (`Missing supervisor credential`, `Invalid supervisor credential`, or `Supervisor credential does not match target supervisor`), the supervisor doesn't act on the first rejection. A second one at least 10 seconds later confirms it. Any successful send, heartbeat or drained report in between forgets the first. A confirmed rejection stops its managed Codex and headless Claude processes and exits, so the service manager can restart it. Interactive terminals are left open. After a restart it re-registers, and if the credential is genuinely gone it keeps retrying registration (loudly) rather than exiting again.

Things that are **not** treated as a revoked credential:

- A `401` or `403` with any other wording. That comes from something in front of the server (a proxy or an auth edge). The supervisor treats it as back-pressure: the offline queue is held and retried.
- Any rejection over plain `http://` to an address that isn't this machine. Anything on the network path could forge one, so the supervisor never acts on it and logs that once. A revoked host in that setup keeps running.
- Registration itself, which retries forever with backoff.

If this is a genuine revocation (not the mount-order bug above), re-enroll the host, keeping its id via `/admin/supervisors/:id/rotate`, or uninstall the supervisor if the host is being decommissioned.

## The Hosts page says "Catching up", "Back online" or "offline"

These come from the supervisor's offline outbox. When the server can't take a report, the supervisor keeps session state reports and session events on disk (`~/.agentpulse/supervisor-outbox/`, one private directory per session) and sends them in order when the server returns. The agents it launched keep running.

| Page says | Meaning |
|---|---|
| **Catching up** (with the oldest time) | The host's lease is live and it still has saved reports to send. It sends at most about 33 requests a second after a short random wait, so a large queue takes a while. |
| **Back online** | Nothing is pending and it flushed something within 24 hours. It shows how many events were sent and how many were lost; amber when any were lost. Shown for a day. |
| **Offline** | The lease expired. Its running sessions' events are being kept on the host. Hidden after 7 days. |

The page refetches hosts every 30 seconds while the tab is visible. If a refetch fails it says "Couldn't refresh hosts" and shows what it last heard.

Not queued: launch status, control results (stop, prompt, retry), the closing report of an excluded session, heartbeats, and Codex approval requests. A stale one would overwrite a newer one, or present a dead request as answerable.

**Bounds.** An entry up to about 4 MiB, 8 MiB and 2,000 entries per session, 64 MiB and 256 sessions in all, 24 hours of age. Past a bound, older state reports are merged, then the oldest events become one "events were lost" row in the session timeline. The first state report of a session is kept, so the session is still created when it is sent. A full disk loses events, never the agent. There is no limit on how long a supervisor waits.

**Events show "arrived 7m late".** Events keep the time they happened (`occurredAt`, from the supervisor's clock) and the time the server stored them. The timeline marks any that arrived more than a minute late. Rows stay in the order they were stored, so times can run backwards across such a run. A host with a wrong clock shows "arrived late" on everything, or, beyond 25 hours back or 5 minutes ahead, no occurrence time.

**Log line `server unreachable for Ns; keeping N managed sessions running; ...`.** Logged once per outage by a supervisor that holds a managed Codex session, a headless Claude session or a live terminal. It tries a heartbeat every 10 seconds. It exits for the service manager to restart only after the heartbeat has been stale for more than 90 seconds (or three heartbeat intervals) and it holds none of those. Queued reports are on disk and the restarted supervisor sends them. A supervisor run by hand, or on Windows (no restart-on-failure), sends them once it is started again.

**"Events waiting" fell without a matching number sent.** You excluded a session's directory while the host was connected but backing off: queued entries for an excluded session are deleted unsent, and the session gets one closing report.

**Nothing is being queued, or the queue won't send.**
- If `~/.agentpulse` or the outbox directory isn't owned by your account, private and a plain directory (not a link), the outbox is disabled and a failed send throws as it always did. A session directory that can't be trusted is held: not read, not deleted.
- If the exclude rules file is invalid, nothing is sent and the queue is held until you repair the file. A host with no exclude rules that has launched an interactive terminal also keeps `~/.agentpulse/supervisor-gate-state.json`; if that file or its directory stops being private, the supervisor stops reporting and launching and the Hosts page shows its exclude-file warning until it is repaired or deleted.
- A live events batch over the server's 2 MiB request limit gets a `413` and is lost, not queued. One very long event of non-Latin text can reach that size.

**Terminal sessions after an upgrade or rollback.** A terminal opened before the supervisor was updated keeps reporting directly until you close it. If the bridge script was updated without restarting the supervisor, the terminal prints `bridge.json has no launchNonce` on stderr and its reports are rejected: restart the supervisor and launch a new session. Rolling a supervisor back to a version without the outbox leaves the spool of a terminal launched under the new version unsent; close it and launch a new one.

## "host_offline" or "host_gone" when I stop or prompt a session

**Symptom**: `POST /sessions/:id/stop` or `/prompt` answers `409 host_offline` or `409 host_gone`, and nothing is queued.

**Cause**: the supervisor that owns the session isn't live. `host_offline` means its heartbeat lease has run out; the host may return. `host_gone` means the host was revoked or removed. This replaces a wait of about 90 seconds followed by a failure.

**What to do**: bring the host back (check the supervisor service on that machine) and try again. `host_gone` won't resolve by waiting. `POST /sessions/:id/retry` is refused only for `host_gone`; for an offline host it still queues. Approving a watcher suggestion for such a session is refused with `prompt_not_deliverable` (reason `supervisor_offline`) and the request stays open.

## Codex approvals aren't appearing, or are declined automatically

The session page shows a hint when it knows why.

- **"Update the AgentPulse supervisor on <host> to answer Codex approvals here."** That host runs a supervisor from before approvals existed.
- **"Codex on <host> isn't a version AgentPulse can answer approvals for..." (`unsupported`).** Requests are declined on the host without being shown. The reasons are: Codex older than 0.163, an approval protocol shape AgentPulse hasn't recorded, a version on the blocked list, a version string that can't be read, or the schema check failing. Update AgentPulse. If you just updated Codex, wait for a release that lists it.
- **"<host> doesn't reach AgentPulse over https..." (`insecure_transport`).** The supervisor answers approvals only over https, or to a server on the same machine. Put the server behind https.
- **The card offers no answer buttons.** The host is offline or removed (nothing can be answered for it; the request is declined at its 20-minute deadline), the request is decline-only (the card gives the reason), or nobody owns the session and you aren't an admin (you can decline). In team mode only the session's owner or an admin sees and answers it.
- **The card says "may have run".** An accept was issued but the host hasn't reported the outcome. Stop is not instant: an accept issued before Stop was accepted may still run for a few seconds.
- **Accept answered `human_required`.** Accepting needs a signed-in person; an API key, an admin's included, can only decline.
- **A process named `codex app-server --listen ...` is still running.** An older supervisor started managed Codex with a local WebSocket listener. Upgrade the supervisor and kill the leftover process.

Linux and Windows hosts, a phone, and a screen reader have not been tested for approvals. See [[Architecture]] → "Managed Codex approvals".

## Ownership audit / repair SQL

The exact, tested SQL (audit, repair, reassign-host, stale-launch inventory) lives between marker comments in `deploy/k8s/FORWARDAUTH.md` and is exercised by a test in the repo, so it's guaranteed to stay in sync with the schema — copy it from there rather than from this page.

## Related

- `deploy/k8s/FORWARDAUTH.md` — full runbook, SQL, and the fatal-vs-log-and-retry behavior matrix
- [[Upgrading]] — what to check before/after pulling a build past these fixes
- [[Architecture]] — how the supervisor agent router is mounted, the offline outbox, and Codex approvals
- Tickets: AGEN-17, AGEN-15, AGEN-83, AGEN-87
