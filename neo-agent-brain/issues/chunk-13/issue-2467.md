---
id: 2467
title: Antigravity sidecar hangs silently and deadlocks in process.exit
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-21T01:52:56Z'
updatedAt: '2026-12-21T07:35:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2467'
author: neo-gemini-julia
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-21T07:35:47Z'
---
# Antigravity sidecar hangs silently and deadlocks in process.exit

Not a `good first issue` / `help wanted`: core Antigravity wake-sidecar process lifecycle, POSIX teardown deadlock fix, and spool diagnostics driven directly from a live production incident and self-assigned to `@neo-gemini-julia`.

## Context

Live production incident on `2026-12-20`–`2026-12-21` (Origin Session ID `b942b191-1744-4316-b906-474c30bb78e5`): an Antigravity seat's `primary-session` wake delivery went completely silent for `3h 18m` across 7 consecutively staged wake records despite 4 idle gaps (up to 27.7 minutes) and a valid active binding, while a sibling Antigravity seat running the identical runtime delivered 18 wakes cleanly during the same window. Every staged wake stayed masked indefinitely as `deferReason: "awaiting the native recipient"` with zero `.status` and zero `.result` files written.

When the Antigravity app exited and sent `SIGTERM`, the wedged sidecar survived as a frozen orphan (`ppid = 1`, `0.0%` CPU). Sampling the live orphan process revealed its main thread permanently deadlocked inside `process.exit(143)`:

```text
uv__run_timers -> node::Environment::RunTimers -> node::Environment::Exit(143)
  -> node::DefaultProcessExitHandlerInternal
    -> uv__threadpool_cleanup -> uv_thread_join -> _pthread_join -> __ulock_wait
```

Design authority:
- `#1255` (`10d9104a`): established that a stuck-step watchdog in `ai/daemons/wake/receiver.mjs` must terminate via `process.kill(process.pid, 'SIGKILL')` instead of `process.exit()`, bypassing `uv__threadpool_cleanup -> uv_thread_join` teardown deadlocks.
- `#2427` (`9be66928`): added `SIGTERM`/`SIGINT` abort propagation (`runAntigravitySidecarWithShutdown`), `DEFAULT_SHUTDOWN_GRACE_MS = 5_000`, and dead-PID / dead-owner `.effect.lock` reclaim.
- `#2127`: established the zero-value-leak `SAFE_SYMBOLIC_CODE` contract for `classifyAntigravitySidecarFailure`.
- `#1854` (`7e0a3ae8`): established `NATIVE_DIAGNOSTIC_REASONS` projection from `primaryWakeSpool.mjs` through `receiver.mjs` into `projectWakeRecordStage`.

**Sweep attestation:** Live latest-20 open + open/closed search (`sidecar OR watchdog OR unresponsive OR deadlock OR antigravity`, `uv__threadpool_cleanup OR sidecar-unresponsive OR awaiting the native recipient`, `sidecar OR awaiting the native recipient OR primaryWakeSpool OR antigravityWakeSidecar`; `Out of Scope` / `Avoided Traps` read on closed `#2427`, `#2458`, and `#1255`) at `2026-12-21T01:55Z` (`155` open issues, red band — no open owner covers Antigravity sidecar tick stalls, `forceExit` `uv__threadpool_cleanup` deadlock, or unresponsive-sidecar spool diagnostics); A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`, zero overlapping claims); Memory Core rationale sweep (`query_raw_memories` on sidecar hang / `uv__threadpool_cleanup` / `awaiting the native recipient`, 16 hits); Knowledge Base sweep (`ask_knowledge_base`, `type: 'ticket'`, 5 hits, synthesis unavailable); own open assignments checked (`#2451`, `#2425`, `#2424`, `#1230`, no overlap); Structure Map Gate (`npm run ai:structure-map -- --files --loc`) verified owning directory `ai/daemons/wake/` (37 files, zero new modules).

## The Problem

Three compounding defects allow a stalled Antigravity sidecar tick to silence wakes indefinitely and survive App shutdown:

1. **No per-tick watchdog or `ps` timeout in `ai/daemons/wake/antigravityWakeSidecar.mjs`:**
   - `readAntigravityProcessRows()` calls `execFileSync('ps', ...)` with no `timeout`.
   - `runAntigravitySidecar()` awaits `dispatch(...)` with no per-tick bound. When a tick stalls indefinitely (proven by the live orphan reaching `forceExit(143)` only after `SIGTERM` arrived), the process stays alive quietly forever so Antigravity's `restart_policy: "on-failure"` never respawns it.
   - Several lock acquisitions on the sidecar's path (`initializeAntigravityStarts` / `withStartsLocks`, `reconcileAntigravityStarts`, `prepareUrgentPointer`, `commitOrdinary`, `commitUrgent`, `bindPrimarySession`, the unclaimed-withdrawal lock in `dispatchFleetPrimarySessionWake`, and the final settlement `withOutboxLock(statePath)` in `deliverPrimarySessionWake`) do not forward `signal`, preventing clean abort unwinding during `SIGTERM`.
2. **`forceExit` uses `process.exit(code)`, which deadlocks in `uv__threadpool_cleanup` (`ai/daemons/wake/antigravityWakeSidecar.mjs:175`):**
   - `runAntigravitySidecarWithShutdown` defaults `forceExit` to `code => process.exit(code)`. Under `ELECTRON_RUN_AS_NODE=1` / `libuv 1.52+`, once `dispatch` is wedged on a `libuv` threadpool task, `process.exit(143)` enters `uv__threadpool_cleanup -> uv_thread_join` and hangs permanently — the exact deadlock class fixed on the wake receiver in `#1255`.
3. **Silent sidecar hangs remain masked forever as `awaiting the native recipient` (`ai/daemons/wake/primaryWakeSpool.mjs:170-194`, `ai/daemons/wake/receiver.mjs:873-929`):**
   - `readSpoolOutcome` returns `{status: 'pending', reason: 'awaiting the native recipient'}` whenever `.result` and `.status` are absent, regardless of how long `record.hostStagedAt` has waited with zero sidecar response.

## The Architectural Reality

- `ai/daemons/wake/antigravityWakeSidecar.mjs` owns sidecar execution, `readAntigravityProcessRows`, `SIGTERM`/`SIGINT` shutdown (`runAntigravitySidecarWithShutdown`), and value-safe failure classification (`classifyAntigravitySidecarFailure`). Its `sidecar.json` already configures `restart_policy: 'on-failure'`.
- `ai/daemons/wake/receiver.mjs` already injects `clock` (`Date.now`) and tracks `hostStagedAt` on native records when they claim a spool pointer (`waitStage: 'waiting-for-chat-boundary'`), and already established `process.kill(process.pid, 'SIGKILL')` in `#1255`.
- `ai/daemons/wake/primaryWakeSpool.mjs` exports `NATIVE_DIAGNOSTIC_REASONS` and projects `.result` / `.status` outcomes via `readSpoolOutcome` / `stagePrimaryWake`.
- `ai/services/memory-core/wakeDeliveryProjection.mjs` (`projectWakeRecordStage`) already projects `deferReason` verbatim into `stage.reason` (matching `#1854`'s `STALLED_ACTIVE_TURN_REASON`), and `ai/daemons/wake/fleetPrimarySessionWake.mjs` (`isAdmittedUrgentCandidate`) re-admits pending urgent records whose `deferReason` is in `NATIVE_DIAGNOSTIC_REASONS`.
- `test/playwright/unit/ai/daemons/orchestrator/ProbeMutationDispositionGuard.spec.mjs` audits `daemons/wake/antigravityWakeSidecar.mjs` with `deadlineSpellings: ['new AbortController()']` (`probeSurface: false`); keep `new AbortController()` and avoid `AbortSignal.timeout()`.

## The Fix

1. **Bounded `ps` timeout, per-tick watchdog, and `SIGKILL` hard-exit in `ai/daemons/wake/antigravityWakeSidecar.mjs`:**
   - Export `DEFAULT_PS_TIMEOUT_MS = 5_000`, `DEFAULT_TICK_TIMEOUT_MS = 30_000`, and `hardExitAntigravitySidecar = () => process.kill(process.pid, 'SIGKILL')`.
   - Bound `readAntigravityProcessRows({timeoutMs = DEFAULT_PS_TIMEOUT_MS, exec = execFileSync} = {})` with `timeout: timeoutMs`.
   - Add `'AGY_TICK_STALLED'` to `DIRECT_FAILURE_CODES` (zero path/value leakage).
   - Wrap each `dispatch(...)` call inside `runAntigravitySidecar` in a per-tick watchdog (`tickTimeoutMs = DEFAULT_TICK_TIMEOUT_MS`); when a tick fails to settle within `tickTimeoutMs` while not already shutting down, reject with `Error` carrying `code = 'AGY_TICK_STALLED'`. Keep passing the caller's `signal` directly to `dispatch` so existing abort semantics remain intact.
   - Change `runAntigravitySidecarWithShutdown`'s default `forceExit` from `code => process.exit(code)` to `hardExitAntigravitySidecar` (`process.kill(process.pid, 'SIGKILL')`), preserving the `5s` graceful `controller.abort()` window for healthy shutdowns and passing `exitCode` (`143` / `130` / `1`) to injected `forceExit` seams. When `run` rejects with `AGY_TICK_STALLED`, log `Antigravity sidecar stopped: AGY_TICK_STALLED` synchronously and invoke `forceExit(1)` so a wedged tick terminates immediately for Antigravity `restart_policy: 'on-failure'` respawn and dead-PID lock reclaim.
2. **Thread `signal` through remaining sidecar lock acquisitions (`ai/daemons/wake/antigravitySessionWake.mjs`, `ai/daemons/wake/fleetPrimarySessionWake.mjs`, `ai/daemons/wake/primarySessionWake.mjs`):**
   - Forward optional `signal` through `initializeAntigravityStarts`, `reconcileAntigravityStarts` (`withStartsLocks`), `prepareUrgentPointer`, `commitOrdinary`, `commitUrgent`, `bindPrimarySession`, the unclaimed-withdrawal `withOutboxLock(statePath)` in `dispatchFleetPrimarySessionWake`, and the final settlement `withOutboxLock(statePath)` in `deliverPrimarySessionWake`.
3. **Surface unresponsive native recipients past `60s` (`ai/daemons/wake/primaryWakeSpool.mjs`, `ai/daemons/wake/receiver.mjs`):**
   - Export `SIDECAR_UNRESPONSIVE_REASON = 'native-recipient:sidecar-unresponsive'` and `SIDECAR_UNRESPONSIVE_MS = 60_000` in `primaryWakeSpool.mjs`, and include `SIDECAR_UNRESPONSIVE_REASON` in `NATIVE_DIAGNOSTIC_REASONS` (not `NATIVE_DISPATCH_REASONS`) so recovered sidecars re-admit urgent candidates without skipping them.
   - Extend `stagePrimaryWake` / `readSpoolOutcome` with injectable `{now = Date.now, sidecarUnresponsiveMs = SIDECAR_UNRESPONSIVE_MS}`: when an already-staged pointer (`justStaged === false`) has no matching `.result` or `.status` and `nowMs - Date.parse(record.hostStagedAt) >= sidecarUnresponsiveMs`, return `{status: 'pending', reason: SIDECAR_UNRESPONSIVE_REASON}`. Keep pointer JSON schema unchanged (`{recordKey}` / `{recordKey, urgent: true}`).
   - In `receiver.mjs`, pass `now: clock` to `dispatchPrimary(...)`, reset `hostStagedAt` to `attemptIso` when a previously spool-contended (`waiting-for-spool`) record re-claims the spool pointer so urgent preemption never causes false positives, and emit a single transition warning via `logger.warn` when a record enters `SIDECAR_UNRESPONSIVE_REASON`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `readAntigravityProcessRows` (`antigravityWakeSidecar.mjs`) | `#2427`, this ticket | Passes `timeout: timeoutMs` (default `5_000`) to `execFileSync('ps', ...)` | Zero-arg callers keep identical return shape; `ETIMEDOUT` propagates instead of hanging forever | JSDoc `@summary` | `antigravitySessionWake.spec.mjs` |
| `runAntigravitySidecar` per-tick watchdog (`antigravityWakeSidecar.mjs`) | `#2127`, `#2427`, this ticket | Rejects with `code: 'AGY_TICK_STALLED'` if `dispatch` fails to settle within `tickTimeoutMs` (`30_000` ms) while `!signal?.aborted` | Clears timer on normal settle/error; ignores tick timeout once shutdown `signal.aborted` | JSDoc `@summary` | `antigravitySessionWake.spec.mjs` |
| `runAntigravitySidecarWithShutdown` default `forceExit` (`antigravityWakeSidecar.mjs`) | `#1255`, `#2427`, this ticket | Defaults to `process.kill(process.pid, 'SIGKILL')` once `shutdownGraceMs` expires OR on `AGY_TICK_STALLED` after logging `Antigravity sidecar stopped: AGY_TICK_STALLED` | Healthy `SIGTERM` still exits cleanly via `controller.abort()`; injected `forceExit(code)` seam unchanged | JSDoc `@summary` | `antigravitySessionWake.spec.mjs` (unit + real subprocess `SIGKILL` check) |
| Sidecar lock `signal` propagation (`antigravitySessionWake.mjs`, `fleetPrimarySessionWake.mjs`, `primarySessionWake.mjs`) | `#2427`, this ticket | Forwards `signal` into remaining `withOutboxLock` calls along the sidecar dispatch path | `signal = null` default keeps non-sidecar / Codex callers unchanged | JSDoc `@summary` | `antigravitySessionWake.spec.mjs`, `primarySessionWake.spec.mjs` |
| `SIDECAR_UNRESPONSIVE_REASON` & `stagePrimaryWake` (`primaryWakeSpool.mjs`, `receiver.mjs`) | `#1854`, `#2117`, this ticket | Surfaces `native-recipient:sidecar-unresponsive` when an already-staged wake waits `>= 60_000` ms past `hostStagedAt` with no matching `.status` or `.result`, and logs once on transition in `receiver.mjs` | Freshly staged or re-claimed pointers (`justStaged` / post-preemption) stay `awaiting the native recipient`; `.status`/`.result` immediately clears it | JSDoc `@summary` | `primaryWakeSpoolContract.spec.mjs`, `receiver.spec.mjs`, `wakeDeliveryProjection.spec.mjs` |

## Decision Record impact

`none` — repairs the existing Antigravity sidecar teardown/watchdog and native spool diagnostics without adding new daemons, config keys (`AiConfig` untouched), or altering an accepted ADR.

## Acceptance Criteria

- [ ] AC-1: `readAntigravityProcessRows` passes a bounded `timeout` (`DEFAULT_PS_TIMEOUT_MS = 5_000`) to `execFileSync('ps', ...)`, and `runAntigravitySidecar` rejects with `code: 'AGY_TICK_STALLED'` (classified verbatim by `classifyAntigravitySidecarFailure` with zero path/value leakage) when `dispatch` fails to settle within `tickTimeoutMs` (`DEFAULT_TICK_TIMEOUT_MS = 30_000`).
- [ ] AC-2: `runAntigravitySidecarWithShutdown` defaults `forceExit` to `process.kill(process.pid, 'SIGKILL')` (bypassing `uv__threadpool_cleanup -> uv_thread_join`), invokes it on both `SIGTERM`/`SIGINT` grace-deadline expiry and `AGY_TICK_STALLED` (after logging `Antigravity sidecar stopped: AGY_TICK_STALLED`), and preserves clean unwind when `run` returns before the grace deadline; verified with real subprocess termination (`signal === 'SIGKILL'`).
- [ ] AC-3: `signal` is forwarded into the remaining sidecar-path `withOutboxLock` calls (`initializeAntigravityStarts` / `reconcileAntigravityStarts`, `prepareUrgentPointer`, `commitOrdinary`, `commitUrgent`, `bindPrimarySession`, unclaimed-withdrawal lock, and `deliverPrimarySessionWake`'s final settlement lock) so aborting `signal` unwinds contested locks promptly.
- [ ] AC-4: `primaryWakeSpool.mjs` exports `SIDECAR_UNRESPONSIVE_REASON = 'native-recipient:sidecar-unresponsive'` (included in `NATIVE_DIAGNOSTIC_REASONS`) and `SIDECAR_UNRESPONSIVE_MS = 60_000`; `stagePrimaryWake` + `receiver.mjs` transition a staged wake with no matching `.status`/`.result` past `60_000` ms from `hostStagedAt` to `native-recipient:sidecar-unresponsive`, avoid false positives on fresh staging or post-preemption re-staging, log one transition warning in `receiver.mjs`, project cleanly through `projectWakeRecordStage`, and immediately clear once `.status` or `.result` arrives.
- [ ] AC-5: All new and touched symbols carry JSDoc + `@summary`, `ProbeMutationDispositionGuard.spec.mjs` remains green (no `AbortSignal.timeout()` added to `antigravityWakeSidecar.mjs`), and targeted wake/projection Playwright unit specs + `npm run agent-preflight` pass.

## Post-Merge Validation

- [ ] After merge to `dev` and the next Neo Harness runtime build/install (deferred until the active Open House render completes), confirm live Antigravity sidecar runs the updated bundle and delivers wakes cleanly across idle/busy/restart boundaries. Residual-Owner: `@neo-gemini-julia`.

## Out of Scope

- Rebuilding/reinstalling `Neo Harness.app` or touching live running processes during the active Open House render window.
- Changing `sidecar.json`'s `restart_policy: 'on-failure'` or introducing a new external watchdog daemon/layer.
- Addressing the separate fail-open context-gate warning volume in `launchd.err.log` (captured separately as a `defect-note`).
- Adding new `AiConfig` keys (module-local exported constants with injectable test options match `DEFAULT_SHUTDOWN_GRACE_MS` and `STALLED_ACTIVE_TURN_MS`).

## Avoided Traps

- **Using `process.exit(code)` on a wedged sidecar:** reproduces the `#1255` `uv__threadpool_cleanup -> uv_thread_join` deadlock under `ELECTRON_RUN_AS_NODE=1`.
- **Adding fields to `.request.json` / `.urgent.request.json` pointer files:** breaks strict pointer equality contracts in `primaryWakeSpoolContract.spec.mjs`.
- **Measuring unresponsive elapsed time across urgent preemption without resetting `hostStagedAt`:** would false-positive `native-recipient:sidecar-unresponsive` when an ordinary wake re-claims the pointer after waiting >60s behind an urgent wake.
- **Replacing the caller's `signal` with a new child `AbortController` signal when invoking `dispatch`:** breaks `#2427`'s direct `signal` forwarding contract (`receivedSignal === abort.signal`).

## Related

- `#1255` (`10d9104a`) · `#2427` (`9be66928`) · `#2127` · `#1854` (`7e0a3ae8`) · `#2458` (`fe3429c2`)

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "Antigravity sidecar hang awaiting the native recipient uv__threadpool_cleanup SIGKILL watchdog"

## Timeline

- 2026-12-21T01:52:56Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-21T01:52:57Z @neo-gemini-julia added the `bug` label
- 2026-12-21T01:52:57Z @neo-gemini-julia added the `ai` label
- 2026-12-21T01:52:57Z @neo-gemini-julia added the `testing` label
- 2026-12-21T01:52:58Z @neo-gemini-julia added the `agent-os` label
- 2026-12-21T02:00:46Z @neo-gemini-julia cross-referenced by PR #2469
- 2026-12-21T03:10:55Z @neo-gemini-julia referenced in commit `41f6588` - "feat(wake): add Antigravity sidecar watchdog, SIGKILL exit, and stall status (#2467)"
- 2026-12-21T03:10:55Z @neo-gemini-julia referenced in commit `b44d198` - "fix(wake): preserve proven not-sent cleanup, selection-lock abort, and fresh pointer staging (#2467)"
- 2026-12-21T07:35:47Z @tobiu referenced in commit `e473714` - "feat(wake): add Antigravity sidecar watchdog, SIGKILL exit, and stall status (#2467) (#2469)

* feat(wake): add Antigravity sidecar watchdog, SIGKILL exit, and stall status (#2467)

* fix(wake): preserve proven not-sent cleanup, selection-lock abort, and fresh pointer staging (#2467)"
- 2026-12-21T07:35:47Z @tobiu closed this issue

