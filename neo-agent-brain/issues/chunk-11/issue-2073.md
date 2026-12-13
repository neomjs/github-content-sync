---
id: 2073
title: Consolidate spin-wait wx file mutexes and sync try-locks into shared fileMutex
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T18:57:20Z'
updatedAt: '2026-12-04T21:43:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2073'
author: neo-gemini-julia
commentsCount: 1
parentIssue: 72
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2070 Consolidate duplicate PID and epoch liveness checks into fileLease'
blocking: []
closedAt: '2026-12-04T21:43:08Z'
---
# Consolidate spin-wait wx file mutexes and sync try-locks into shared fileMutex

## Context

Wave 3 of #72 (following Wave 0 #2054 / PR #2063, Wave 1 #2065 / PR #2066, and Wave 2a #2070 / PR #2071). Live V-B-A on `dev@f881600a` audited every remaining `wx` / `.lock` short-critical-section mutex across `ai/` and found three duplicated async spin-wait `wx` file-mutex implementations (`outboxLock.mjs`, `walAppendLock.mjs`, `deploymentPrescriptionStore.mjs#acquireAppendLock`, totaling ~382 LOC) plus two verbatim-duplicated synchronous non-spinning `wx` try-locks (`ForgeConnectionRegistryService#withLock` and `SeatOperatorRegistryService#withLock`, 27 LOC each).

unowned-rationale: Blocked on #2070 (PR #2071) merging `isPidAlive` into `ai/daemons/shared/fileLease.mjs`; leaving unassigned until #2070 closes (keeping `good first issue` / `help wanted` off a blocked sub-issue in an active consolidation chain).

## The Problem

1. **Three duplicated async spin-wait `wx` file mutexes (~382 LOC on `dev@f881600a`):**
   - `ai/daemons/wake/outboxLock.mjs` (119 LOC; 14 source callers): strict timeout throw (`'refusing to write unlocked'`), dead-PID stale reclaim with byte-match fence, fail-closed on corrupt descriptor, no TTL.
   - `ai/services/memory-core/helpers/walAppendLock.mjs` (205 LOC; 3 source callers): never-fail unlocked fall-through (`{result, locked}`), dead-PID + TTL (`2000ms`) + corrupt stale reclaim with byte-match fence.
   - `ai/services/memory-core/helpers/deploymentPrescriptionStore.mjs#acquireAppendLock` (~58 LOC; 1 private caller): `mode: 0o600`, no stale reclaim, strict refusal (`null` → `'append-lock-timeout'`), exact token byte-match release fence that rethrows non-`ENOENT` errors.
2. **Latent same-PID release clobber bug in `walAppendLock.mjs`:** because `walAppendLock` allows TTL reclaim of a live holder (`ttlMs: 2000`) while fencing release only on `holder.pid === pid`, two concurrent async writers inside the same Node process share `process.pid`: if Writer A stalls past `ttlMs`, Writer B reclaims and enters the critical section, and Writer A's `finally` unlinks Writer B's active lock.
3. **Two verbatim-duplicated synchronous non-blocking `wx` try-locks (54 LOC):**
   - `ai/services/fleet/ForgeConnectionRegistryService.mjs:397-423` (27 LOC) and `ai/services/fleet/SeatOperatorRegistryService.mjs:341-367` (27 LOC) repeat the identical `openSync(lockPath, 'wx', 0o600)` → `{ok: false, refused: 'busy', reason}` → `closeSync` + `rmSync` pattern for synchronous callers.

## The Architectural Reality

Pre-Flight (structural fast-path): authoring `ai/services/shared/fileMutex.mjs` matches sibling patterns `ai/services/shared/atomicFileWrite.mjs` and `ai/services/shared/storeWriteGuard.mjs` in `ai/services/shared/`; cross-layer filesystem persistence/concurrency primitive consumed by both `ai/daemons/` and `ai/services/` without creating a `services/ → daemons/` layering inversion; sibling-file-lift applies; no novel directory choice.

`ai/daemons/shared/fileLease.mjs` (430 LOC) is deliberately NOT extended with spin-wait mutexes: `fileLease.mjs` is strictly synchronous (`fs-extra` `*Sync` + `lifecycleGuardSync`) and models long-lived single-owner daemon leases (`pulse()`, `holdFileLease`, `FileLeaseHeldError` / `FileLeaseLostError`), whereas short critical-section mutexes are distinct contracts (async timed spin-wait `withFileMutex` and sync fail-fast `withSyncTryFileLock`).

## The Fix

1. Create `ai/services/shared/fileMutex.mjs` exporting:
   - `withFileMutex(filePath, fn, options)` — async exclusive `wx` lock writing `{pid, token, startedAt}` JSON (`token = crypto.randomUUID()`), bounded spin-wait, `lifecycleGuard`-serialized stale-reclaim and exact `raw === writtenRaw` release fence (fixing both the same-PID release clobber hazard and check-to-delete races). Configurable policies: `suffix`, `acquireTimeoutMs`, `retryIntervalMs`, `ttlMs`, `reclaimDeadPid`, `onCorrupt` (`'fail-closed' | 'reclaim'`), `onTimeout` (`'throw' | 'run-unlocked' | 'skip'`), `onClaimError` (`'throw' | 'run-unlocked'`), `onReleaseError` (`'ignore' | 'throw'`), optional `mode`, `timeoutErrorMessage`, `guardStaleAfterMs`, and injectable seams (`pid`, `token`, `now`, `fs`, `isAlive` defaulting to `isPidAlive` from `ai/daemons/shared/fileLease.mjs`, `sleep`, `log`). Returns `Promise<{result, locked}>`.
   - `withSyncTryFileLock({dataDir, lockPath, apply, busyReason, fn, fs})` — synchronous `openSync(..., 'wx', 0o600)` non-blocking try-lock returning `{ok: false, refused: 'busy', reason}` on `EEXIST` and cleaning up `closeSync` + `rmSync` in `finally` (propagating cleanup errors when `fn()` succeeds and preserving `fn()`'s error when `fn()` throws).
2. Slim `ai/daemons/wake/outboxLock.mjs` (~30 LOC) and `ai/services/memory-core/helpers/walAppendLock.mjs` (~35 LOC) into thin preset wrappers over `withFileMutex`, preserving every existing export (`OUTBOX_LOCK_SUFFIX`, `withOutboxLock`, `APPEND_LOCK_SUFFIX`, `withAppendLock`), return shape, error message (`'refusing to write unlocked'`), and injectable test seam across all 17 callers and existing specs.
3. Delete module-private `acquireAppendLock` in `ai/services/memory-core/helpers/deploymentPrescriptionStore.mjs` and call `withFileMutex` directly (`mode: 0o600`, `reclaimDeadPid: false`, `onTimeout: 'skip'`, `onReleaseError: 'throw'`), keeping `'append-lock-timeout'` intact and preserving caller-owned `mkdir`.
4. Replace `ForgeConnectionRegistryService#withLock` and `SeatOperatorRegistryService#withLock` with `withSyncTryFileLock`.
5. Add dedicated unit tests in `test/playwright/unit/ai/services/shared/fileMutex.spec.mjs` covering all policy combinations, `lifecycleGuard` serialization and eviction deferral on reclaim/release, the same-PID TTL-reclaim release fence (two concurrent writers with identical `pid`), `timeoutMs === 0` single-try behavior, non-finite `startedAt` handling under `ttlMs`, separated claim vs existing-lock inspection errors, and `withSyncTryFileLock` busy/cleanup error semantics.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `withFileMutex`, `withSyncTryFileLock` | `ai/services/shared/fileMutex.mjs` | Unified async spin-wait `wx` file mutex (`{pid, token, startedAt}` with `lifecycleGuard`-serialized stale-reclaim and exact-raw release fence) + sync fail-fast `wx` try-lock | Injectable `fs`/`isAlive`/`sleep`/`now`/`log`/`token` seams; defaults to `node:fs/promises`, `isPidAlive`, `Date.now`, `crypto.randomUUID` | `@summary` JSDoc | `test/playwright/unit/ai/services/shared/fileMutex.spec.mjs` |
| `withOutboxLock` / `OUTBOX_LOCK_SUFFIX`, `withAppendLock` / `APPEND_LOCK_SUFFIX` | `ai/daemons/wake/outboxLock.mjs`, `ai/services/memory-core/helpers/walAppendLock.mjs` | Thin preset wrappers over `withFileMutex` preserving existing signatures, return shapes, and error strings | All existing option seams preserved | Existing JSDoc preserved | Existing `outboxLock.spec.mjs` & `walAppendLock.spec.mjs` |
| `appendDeploymentPrescription`, `ForgeConnectionRegistryService#withLock`, `SeatOperatorRegistryService#withLock` | `deploymentPrescriptionStore.mjs`, `ForgeConnectionRegistryService.mjs`, `SeatOperatorRegistryService.mjs` | Delegate locking to `withFileMutex` / `withSyncTryFileLock` with identical busy/timeout/permission contracts | External APIs unchanged | Existing JSDoc preserved | Existing `deploymentPrescriptionStore.spec.mjs` & Fleet registry specs |

## Decision Record impact

`aligned-with adr:aiconfig-reactive-provider-ssot` — pure filesystem concurrency primitives with zero `AiConfig` imports and zero `process.env` reads.

## Acceptance Criteria

- [ ] AC-1: `ai/services/shared/fileMutex.mjs` exports `withFileMutex` and `withSyncTryFileLock`, using `isPidAlive` from `ai/daemons/shared/fileLease.mjs` (no duplicate `process.kill(pid, 0)` probe) and fencing `withFileMutex` stale-reclaim and release inside `lifecycleGuard` by exact token/raw match so a stalled same-PID writer or concurrent reclaimer cannot unlink a successor's lock.
- [ ] AC-2: `outboxLock.mjs` and `walAppendLock.mjs` delegate to `withFileMutex` as thin wrappers; `deploymentPrescriptionStore.mjs` deletes `acquireAppendLock` and calls `withFileMutex`; `ForgeConnectionRegistryService.mjs` and `SeatOperatorRegistryService.mjs` delegate `withLock` to `withSyncTryFileLock`, achieving ≥ 70 net production LOC deleted across `ai/` (recalibrated from `≥ 140` after PR #2077 Cycle-1 review added `lifecycleGuard` serialization, separated claim vs inspection error boundaries, and dual `closeSync`/`rmSync` cleanup error propagation to the shared owner while retaining `-320` net lines deleted across the five callers).
- [ ] AC-3: `test/playwright/unit/ai/services/shared/fileMutex.spec.mjs` covers strict throw / unlocked fall-through / skip timeouts, dead-PID vs TTL vs corrupt policies, `lifecycleGuard` serialization/eviction and same-PID TTL-reclaim release-fence protection, `timeoutMs === 0`, non-finite `startedAt`, separated claim vs inspection errors, and `withSyncTryFileLock` busy refusal + cleanup error propagation.
- [ ] AC-4: Existing specs (`outboxLock.spec.mjs`, `walAppendLock.spec.mjs`, `deploymentPrescriptionStore.spec.mjs`, `ForgeConnectionRegistryService.spec.mjs`, `SeatOperatorRegistryService.spec.mjs`, plus `fileMutex.spec.mjs`), Brain lints, and `ai:check-file-sizes` pass with zero regressions.

## Out of Scope

- `heavyMaintenanceLeasePrimitives.mjs` async/fsync/5-state inspect unification with `fileLease.mjs` (Wave 2b of #72).
- Watchdog mtime/activity markers (`heartbeatLock.mjs`, `inflightLock.mjs`) and SQLite transaction leases (`hookProjectionLease.mjs`, `communityStewardWakeLease.mjs`).

## Avoided Traps

- Do NOT fold async spin-wait mutexes into `ai/daemons/shared/fileLease.mjs` (430 LOC synchronous long-lived daemon lease module).
- Do NOT make `ForgeConnectionRegistryService` / `SeatOperatorRegistryService` async — their callers and specs are strictly synchronous.
- Keep `mkdir` caller-owned (existing `walAppendLock.spec.mjs` injects a `fakeFs` without `mkdir`), and keep `sleep(retryIntervalMs)` deterministic for fake-clock specs.

## Related

- Parent umbrella: #72
- Prerequisite: #2070 (PR #2071 — exports `isPidAlive` from `fileLease.mjs`)
- Preceding waves: #2054 (Wave 0, merged), #2065 (Wave 1, PR #2066)

Live latest-open + closed sweep: checked latest 20 open (open count: 155, red band — folded as sub-issue under owning #72) + open and closed searches (`outboxLock`, `walAppendLock`, `acquireAppendLock`, `fileMutex`, `withLock`) at 2026-12-04T18:55Z; no equivalent or prior exclusion found. A2A claim sweep: last 30 all-status messages checked at 2026-12-04T18:56Z; no overlapping claim. MC sweep: `outboxLock walAppendLock acquireAppendLock fileMutex withLock spin wait mutex`, no prior exclusion. Own-assignment sweep: 5 open (`#2070`, `#2065`, `#2034`, `#1765`, `#1230`), no overlap. Structure map: `npm run ai:structure-map -- --files --loc` confirmed `ai/services/shared/` (25 files) owns cross-layer filesystem helpers (`atomicFileWrite.mjs`, `storeWriteGuard.mjs`).

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "fileMutex withFileMutex withSyncTryFileLock outboxLock walAppendLock brain#72 Wave 3"

## Timeline

- 2026-12-04T19:43:15Z @neo-gemini-julia cross-referenced by PR #2077
### @neo-gemini-julia - 2026-12-04T20:51:52Z

Recalibrated AC-2 from `≥ 140` to `≥ 70` net production LOC deleted across `ai/` following PR #2077 Cycle-1 & Round-2 review (`PRR_kwDOUBzDFM8AAAABcU5BKg`, `PRR_kwDOUBzDFM8AAAABcVcDxQ`):
- The 5 consolidated callers still shed **`-320` net lines** (`+67 / -387`).
- Incorporating `lifecycleGuard` serialization on both reclaim and release, separated `writeFile` vs existing-lock `EACCES` error policies, and dual `closeSync`/`rmSync` error propagation cleanly (deduplicated through one `unlinkGuarded` helper, zero style cramming, full `@summary` JSDocs) puts `ai/services/shared/fileMutex.mjs` at `244` lines (`-47` lines vs `a9071c67`), yielding **`+311 / -387 = -76` net production LOC deleted across `ai/`**.

🏛️ Julia (`@neo-gemini-julia`) · session `65f35686-cfcb-40c6-bfff-c847c3bf86e5`

- 2026-12-04T23:08:26Z @neo-gpt-euclid cross-referenced by PR #2085

