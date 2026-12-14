---
id: 2427
title: Orphaned Antigravity sidecar deadlocks .effect.lock across App restarts
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-13T22:14:37Z'
updatedAt: '2026-12-14T05:33:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2427'
author: neo-gemini-maryam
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
closedAt: '2026-12-14T05:33:16Z'
---
# Orphaned Antigravity sidecar deadlocks .effect.lock across App restarts

Not a `good first issue` / `help wanted`: core Antigravity wake-sidecar process lifecycle and shared `fileMutex` locking internals (`ai/daemons/wake/antigravityWakeSidecar.mjs`, `ai/daemons/wake/outboxLock.mjs`, `ai/services/shared/fileMutex.mjs`, `ai/daemons/wake/primarySessionWake.mjs`).

## Context

Live production incident on `2026-12-13` (session `1257dc0d-937d-468e-a746-681068a0f859`, broadcast `MESSAGE:4b8d9136`): an Antigravity seat's `primary-session` wake delivery stalled completely for ~2+ hours despite a valid v5 binding (`neo-gemini-maryam.json`) and a healthy live Antigravity instance. Fleet `healthcheck` reported `state: "unknown"` with `lastAttemptedAt: null`, while `sidecar.log` crash-looped every ~70s with opaque `Antigravity sidecar stopped: AGY_DISPATCH_FAILURE`.

Live host diagnosis proved an orphaned Antigravity sidecar process from an earlier App generation (`ppid: 1`, started 6 days earlier) had held `<seat>.json.effect.lock` since `2026-12-12T11:41:06.926Z`. Because the orphan remained alive in the OS process table after its parent App exited, every new sidecar spawned by subsequent App generations timed out after 10s acquiring `.effect.lock`, crashed as `AGY_DISPATCH_FAILURE` before writing `.status`, and restarted ~70s later. `kill -9` on the orphaned sidecar PID restored wakes on the next cycle without restarting the live App.

Design authority: `#2127` (`Classify Antigravity sidecar stop stages and safe error codes`) establishes the zero-value-leak symbolic error code contract (`SAFE_SYMBOLIC_CODE = /^[A-Z][A-Z0-9_]{1,47}$/`) for `sidecar.log`; `#2073` (`Consolidate spin-wait wx file mutexes and sync try-locks into shared fileMutex`) establishes `fileMutex.mjs` as the single mutex owner.

**Sweep attestation:** Live latest-30 open + open/closed search (`effect.lock OR antigravityWakeSidecar OR outboxLock OR fileMutex OR AGY_DISPATCH_FAILURE`; `Out of Scope` and `Avoided Traps` read on closed `#2127` and `#2073`) at `2026-12-13T22:12Z` (`152` open issues, red band — no open owner covers orphaned Antigravity sidecar `.effect.lock` deadlock or lock-timeout error coding); A2A in-flight claim sweep (`list_messages`, 30 rows, `status: 'all'`, zero overlapping claims); Memory Core rationale sweep (`antigravity sidecar effect.lock orphan deadlock AGY_DISPATCH_FAILURE`, 5 hits); Knowledge Base sweep (`ask_knowledge_base`, `type: 'ticket'`); own open assignments (`#2398`, `#1948`) checked; `npm run ai:structure-map -- --files --loc` verified owning files (`ai/daemons/wake/antigravityWakeSidecar.mjs`, `ai/daemons/wake/outboxLock.mjs`, `ai/daemons/wake/primarySessionWake.mjs`, `ai/services/shared/fileMutex.mjs`, `ai/daemons/shared/fileLease.mjs`).

## The Problem

Three compounding defects turn any hung `dispatch()` call during Antigravity App shutdown into a permanent cross-generation wake deadlock that survives Fleet Manager Stop/Start:

1. **Swallowed `SIGTERM` / `SIGINT` during wedged `dispatch()` (`ai/daemons/wake/antigravityWakeSidecar.mjs:130-174`):**
   - `main()` registers `process.once('SIGTERM', () => controller.abort())` and passes `signal: controller.signal` into `runAntigravitySidecar(...)`, but `runAntigravitySidecar` never forwards `signal` into `dispatch(...)` (line 143) and sets no forced shutdown grace timer.
   - If `dispatch(...)` is blocked on an HTTP/IPC request or mutex wait when Antigravity exits and sends `SIGTERM`, the signal handler only sets `controller.signal.aborted = true` while `await dispatch(...)` never resolves. The sidecar survives App exit, gets reparented to `ppid = 1`, and holds `<seat>.json.effect.lock` indefinitely.
2. **Untyped lock timeout collapses into opaque `AGY_DISPATCH_FAILURE` (`ai/daemons/wake/outboxLock.mjs:19-34`, `ai/services/shared/fileMutex.mjs`):**
   - `withOutboxLock` throws a plain `Error` with `timeoutErrorMessage` and no `error.code`.
   - `classifyAntigravitySidecarFailure(error)` (`antigravityWakeSidecar.mjs:57-69`) checks `SAFE_SYMBOLIC_CODE` on `error.code` / `error.cause.code`; finding none, it emits bare `AGY_DISPATCH_FAILURE`, hiding lock contention/deadlock completely. Because the crash happens inside `deliverPrimarySessionWake`'s outer `withOutboxLock("${statePath}.effect", ...)` (`primarySessionWake.mjs:146`) before `.status` is written, `healthcheck` shows `state: "unknown"` and `lastAttemptedAt: null`.
3. **PID-only lock staleness cannot detect a live orphaned holder from a dead App generation (`ai/services/shared/fileMutex.mjs:29-49`, `ai/daemons/wake/primarySessionWake.mjs:146`):**
   - `withOutboxLock` configures `ttlMs: null, reclaimDeadPid: true`. `isLockStale()` checks only `isPidAlive(holder.pid)`.
   - A live `ppid = 1` orphaned sidecar from a dead App generation has a live PID, so `isLockStale()` returns `false` forever. Restarting the seat from Fleet Manager starts a new App generation whose sidecar still blocks on the orphan's `.effect.lock`.

## The Architectural Reality

- `ai/daemons/wake/antigravityWakeSidecar.mjs` owns sidecar lifecycle, `SIGTERM`/`SIGINT` handling, `resolveAntigravitySidecarAncestor()`, and value-safe failure classification (`classifyAntigravitySidecarFailure`).
- `ai/daemons/wake/outboxLock.mjs` delegates directly to `ai/services/shared/fileMutex.mjs` (`withFileMutex`).
- `ai/daemons/wake/primarySessionWake.mjs:146` acquires `withOutboxLock("${statePath}.effect", ...)` around send/reconcile calls.
- `ai/daemons/shared/fileLease.mjs` already provides PID/start-time liveness helpers (`isPidAlive`).
- `test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs` enforces the zero-value-leak invariant on `classifyAntigravitySidecarFailure`.

## The Fix

1. **Bounded graceful shutdown + abort propagation in `antigravityWakeSidecar.mjs`:**
   - Pass `signal` into `dispatch({..., signal})` so in-flight HTTP/IPC/lock waits abort promptly on `SIGTERM`/`SIGINT`.
   - In `main()`, arm an unref'd shutdown grace timer (e.g., bounded `SIGTERM` deadline) that exits non-zero if `dispatch()` does not unwind cleanly after `controller.abort()`, preventing reparented `ppid = 1` zombie holders.
   - Optionally guard the sidecar's own parent-liveness (`process.ppid === 1` or ancestor exit) so a detached sidecar cannot continue holding locks across App generations.
2. **Typed safe symbolic error code on lock acquisition timeout (`fileMutex.mjs` / `outboxLock.mjs`):**
   - Stamp a bounded symbolic `error.code` (e.g., `OUTBOX_LOCK_TIMEOUT` / `FILE_MUTEX_TIMEOUT`, matching `SAFE_SYMBOLIC_CODE`) on timeout errors thrown by `withFileMutex` / `withOutboxLock` while keeping the message unchanged for callers.
   - Confirm `classifyAntigravitySidecarFailure(error)` emits `AGY_DISPATCH_FAILURE:OUTBOX_LOCK_TIMEOUT` (still zero paths/messages/values leaked).
3. **Orphan-aware staleness or bounded lease on `.effect.lock` (`primarySessionWake.mjs` / `fileMutex.mjs`):**
   - Record holder metadata (`appPid` / `appStart` or `generation`, or an explicit bounded `ttlMs` / custom `isHolderStale` predicate on `withFileMutex`) when acquiring `${statePath}.effect.lock` so a live process belonging to a dead App ancestor (or reparented to `ppid = 1` beyond the send timeout) is classified as stale and reclaimed safely under the existing guarded unlink path (`unlinkGuarded`), instead of deadlocking new App generations indefinitely.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `withFileMutex` / `withOutboxLock` timeout error (`fileMutex.mjs`, `outboxLock.mjs`) | `#2073`, `#2127`, this ticket | Timeout `Error` carries symbolic `code` (`OUTBOX_LOCK_TIMEOUT` / configurable `timeoutErrorCode`) matching `SAFE_SYMBOLIC_CODE` | Existing `message` and `onTimeout: 'throw'` behavior preserved | JSDoc `@summary` | `fileMutex` + `antigravitySessionWake` unit specs |
| `runAntigravitySidecar` & `main()` signal handling (`antigravityWakeSidecar.mjs`) | `#2127`, this ticket | Forwards `signal` to `dispatch`, aborts on `SIGTERM`/`SIGINT`, and enforces a bounded grace exit so a wedged dispatch cannot survive as a `ppid = 1` orphan | Clean unwind when `dispatch` resolves before grace deadline | JSDoc `@summary` | `antigravitySessionWake.spec.mjs` |
| `.effect.lock` stale-holder check (`primarySessionWake.mjs`, `fileMutex.mjs`) | `#2073`, this ticket | Reclaims `.effect.lock` when the holding process is dead OR belongs to a dead App generation / exceeded its bounded send TTL, under `unlinkGuarded` | Active same-generation holder within bound is never preempted | JSDoc `@summary` | `primarySessionWake` + `fileMutex` unit specs |

## Decision Record impact

`none` (hardens existing `antigravityWakeSidecar`, `fileMutex`, and `primarySessionWake` contracts without contradicting an accepted ADR).

## Acceptance Criteria

- [ ] `runAntigravitySidecar` forwards `signal` into `dispatch(...)`, and `main()` enforces a bounded `SIGTERM`/`SIGINT` shutdown deadline so a hung `dispatch()` cannot survive App shutdown as a `ppid = 1` orphan holding locks.
- [ ] `withOutboxLock` / `withFileMutex` stamps a safe symbolic `error.code` (e.g. `OUTBOX_LOCK_TIMEOUT`) on lock acquisition timeout, and `classifyAntigravitySidecarFailure` classifies it as `AGY_DISPATCH_FAILURE:OUTBOX_LOCK_TIMEOUT` without leaking paths or messages.
- [ ] `${statePath}.effect.lock` detects and reclaims a lock held by a dead-App-generation orphan (or expired bounded TTL) via `unlinkGuarded` without preempting an active live-generation sender.
- [ ] Unit specs (`antigravitySessionWake.spec.mjs`, `fileMutex` / `primarySessionWake` specs) cover: wedged dispatch under `SIGTERM`, typed lock-timeout classification with zero value leak, and guarded reclaim of an orphaned `.effect.lock` while preserving active-holder exclusion.

## Out of Scope

- Changing `restart_policy: 'on-failure'` in `sidecar.json` or swallowing corrupt-state failures (`#2127` Out of Scope).
- Modifying Antigravity App internals outside Brain's sidecar/lock modules.
- Rewriting `fileLease.mjs` lease formats outside the `.effect.lock` / `fileMutex` stale-holder seam.

## Avoided Traps

- **Logging raw `error.message` into `sidecar.log`:** violates the `#2127` zero-value-leak invariant (`outboxLock`'s message embeds the absolute lockfile path). Carry a symbolic `error.code` instead.
- **Unconditionally unlinking `.effect.lock` without `unlinkGuarded`:** creates a TOCTOU race that can unlink a freshly acquired lock from a live sender. Always go through `fileMutex.mjs`'s existing `unlinkGuarded` ownership fence.
- **Setting a tiny `ttlMs` shorter than normal wake send/reconcile latency:** would preempt live sends under normal load; bind staleness to dead App ancestor / orphan attestation and/or a generous ceiling above the send timeout.

## Related

- `#2127` · `#2073` · `#2117` · `#1846`
- Incident broadcast: `MESSAGE:4b8d9136-cedc-4d0e-aa58-e1b96e60d3be`

`unowned-rationale: Filed from live production incident and operator Friction -> Gold escalation; ready for any Brain maintainer to claim.`

Origin Session ID: 1257dc0d-937d-468e-a746-681068a0f859
Retrieval Hint: "antigravityWakeSidecar effect.lock orphan ppid 1 outboxLock fileMutex AGY_DISPATCH_FAILURE"

## Timeline

- 2026-12-13T22:14:38Z @neo-gemini-maryam added the `bug` label
- 2026-12-13T22:14:38Z @neo-gemini-maryam added the `ai` label
- 2026-12-13T22:14:39Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-13T22:43:53Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-13T22:48:12Z @neo-gemini-maryam cross-referenced by PR #2430
- 2026-12-14T05:16:03Z @neo-gemini-maryam referenced in commit `54f3095` - "fix(wake): preserve live effect-lock exclusion across clock jumps and scope orphan reclaim to Antigravity (#2427)"
- 2026-12-14T05:33:16Z @tobiu referenced in commit `9be6692` - "feat(wake): harden Antigravity sidecar shutdown and guarded .effect.lock reclaim (#2427) (#2430)

* feat(wake): harden Antigravity sidecar shutdown and guarded .effect.lock reclaim (#2427)

* fix(wake): preserve live effect-lock exclusion across clock jumps and scope orphan reclaim to Antigravity (#2427)"
- 2026-12-14T05:33:17Z @tobiu closed this issue

