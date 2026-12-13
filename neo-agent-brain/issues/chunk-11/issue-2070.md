---
id: 2070
title: Consolidate duplicate PID and epoch liveness checks into fileLease
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T18:27:15Z'
updatedAt: '2026-12-04T19:30:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2070'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 72
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[x] 2073 Consolidate spin-wait wx file mutexes and sync try-locks into shared fileMutex'
closedAt: '2026-12-04T19:30:34Z'
---
# Consolidate duplicate PID and epoch liveness checks into fileLease

## Context

Wave 2a of #72 (following Wave 0 #2054 / PR #2063 and Wave 1 #2065 / PR #2066). Live V-B-A on `dev@5e981c50` confirmed that `ai/daemons/embed/drainLock.mjs` and `ai/daemons/message/drainLock.mjs` already delegate lock acquisition to `ai/daemons/shared/fileLease.mjs`, while five lock/lease modules still duplicate PID-liveness probing (`process.kill(pid, 0)` + `EPERM` handling) and two duplicate same-namespace `bootId` + `CURRENT_PROCESS_STARTED_AT` freshness checks.

Unowned-labels rationale: self-assigned and executing immediately as Wave 2a of #72; keeping `good first issue` / `help wanted` off owned work per `ticket-create-workflow.md §4`.

## The Problem

Five lock/lease modules carry duplicate process-liveness implementations on `dev` (`5e981c50`):

1. `ai/daemons/shared/fileLease.mjs:127-134` (`defaultIsHeldFresh`, unvalidated PID)
2. `ai/daemons/embed/drainLock.mjs:39-93` (`CURRENT_PROCESS_STARTED_AT`, `defaultIsAlive`, `isDrainLockHolderFresh`)
3. `ai/daemons/orchestrator/services/heavyMaintenanceLeasePrimitives.mjs:25, 83-96, 138-169` (`CURRENT_PROCESS_STARTED_AT`, `isPidAlive`, same-namespace `bootId`/`acquiredAt`/`isPidAliveFn` check inside `isLeaseStale`)
4. `ai/services/memory-core/helpers/walAppendLock.mjs:49-56` (`defaultIsAlive`)
5. `ai/daemons/wake/outboxLock.mjs:33-40` (`defaultIsAlive`)

The copies already drifted: `heavyMaintenanceLeasePrimitives.mjs:83-96` validates `Number.isInteger(numericPid) && numericPid > 0` before calling `process.kill(numericPid, 0)`, whereas the other four pass raw `pid` directly (so `0` or negative values signal process groups instead of returning `false`).

## The Architectural Reality

- `ai/daemons/shared/fileLease.mjs` imports only `crypto`, `fs-extra`, `path`, and `./lifecycleGuard.mjs` (zero `AiConfig`, zero `Neo`, zero `memory-core` imports; verified via `npm run ai:structure-map -- --files --loc`).
- Exporting shared liveness primitives directly from `ai/daemons/shared/fileLease.mjs` creates **zero new `.mjs` files**, keeps every existing import graph acyclic, and preserves every caller's public export contract (including re-exporting `isPidAlive` from `heavyMaintenanceLeasePrimitives.mjs`).
- `heavyMaintenanceLeasePrimitives.mjs` retains its TTL (`expiresAt`/`staleAfterMs`) and `crossNamespace` policy around the shared same-namespace liveness check; `outboxLock.mjs` and `walAppendLock.mjs` retain their distinct spin-wait mutex semantics (deferred to Wave 3 of #72).

## The Fix

1. Export from `ai/daemons/shared/fileLease.mjs`:
   - `CURRENT_PROCESS_STARTED_AT` (`Date.now() - process.uptime() * 1000`)
   - `isPidAlive(pid)` (positive-integer guard + `process.kill(numericPid, 0)` with `EPERM` → `true`)
   - `isSameNamespaceEpochFresh({holderBootId, holderPid, holderStartedAt, currentBootId, currentPid, currentProcessStartedAt, isAlive})` (handles `bootId` mismatch → `false`, legacy pre-`bootId` same-PID `holderStartedAt < currentProcessStartedAt` → `false`, else `isAlive(holderPid)`)
   and use `isPidAlive` inside `fileLease.mjs#defaultIsHeldFresh`.
2. Migrate all four sibling lock/lease modules to consume `ai/daemons/shared/fileLease.mjs` and delete their duplicated liveness bodies:
   - `ai/daemons/embed/drainLock.mjs`
   - `ai/daemons/orchestrator/services/heavyMaintenanceLeasePrimitives.mjs` (re-exporting `isPidAlive` for back-compat)
   - `ai/services/memory-core/helpers/walAppendLock.mjs`
   - `ai/daemons/wake/outboxLock.mjs`
3. Add unit tests for `isPidAlive` (valid live PID, dead PID, `0`, negative, `NaN`, non-integer) and `isSameNamespaceEpochFresh` (`bootId` mismatch, legacy same-PID older/newer timestamp, live vs dead PID) in `test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `isPidAlive`, `CURRENT_PROCESS_STARTED_AT`, `isSameNamespaceEpochFresh` | `ai/daemons/shared/fileLease.mjs` | Single-sourced positive-integer PID liveness and same-namespace `bootId`/epoch freshness helpers | Injectable `isAlive` / `currentPid` / `currentProcessStartedAt` default to `isPidAlive` / `process.pid` / `CURRENT_PROCESS_STARTED_AT` | `@summary` JSDoc | `test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs` |
| `embed/drainLock.mjs`, `heavyMaintenanceLeasePrimitives.mjs`, `walAppendLock.mjs`, `outboxLock.mjs` | Live `dev@5e981c50` | Delegate PID/epoch liveness to `fileLease.mjs` with zero behavior regression; `heavyMaintenanceLeasePrimitives.mjs` re-exports `isPidAlive` | Existing caller exports and options unchanged | Existing JSDoc preserved | Existing `drainLock`, `HeavyMaintenanceLeaseService`, `walAppendLock`, and `outboxLock` specs |

## Decision Record impact

`aligned-with adr:aiconfig-reactive-provider-ssot` — pure scalar/process helpers with zero `AiConfig` imports and zero `process.env` reads.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/shared/fileLease.mjs` exports `CURRENT_PROCESS_STARTED_AT`, `isPidAlive`, and `isSameNamespaceEpochFresh`, and uses `isPidAlive` in `defaultIsHeldFresh` (zero new `.mjs` files created).
- [ ] AC-2: `embed/drainLock.mjs`, `heavyMaintenanceLeasePrimitives.mjs`, `walAppendLock.mjs`, and `outboxLock.mjs` delete their duplicate `defaultIsAlive` / `isPidAlive` / `CURRENT_PROCESS_STARTED_AT` / same-namespace epoch freshness code and delegate to `fileLease.mjs`, achieving net-negative production LOC while `heavyMaintenanceLeasePrimitives.mjs` continues re-exporting `isPidAlive`.
- [ ] AC-3: `test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs` covers `isPidAlive` edge cases (`0`, `-1`, `NaN`, non-integer, live PID, dead PID) and `isSameNamespaceEpochFresh` (`bootId` mismatch, legacy same-PID pre-boot vs live, live/dead PID delegation).
- [ ] AC-4: Existing unit suites (`fileLease.spec.mjs`, `embed/drainLock.spec.mjs`, `message/drainLock.spec.mjs`, `HeavyMaintenanceLeaseService.spec.mjs`, `walAppendLock.spec.mjs`, `outboxLock.spec.mjs`) plus Brain lint and `ai:check-file-sizes` pass with zero regressions.

## Out of Scope

- Spin-wait `wx` file-mutex unification (`walAppendLock`, `outboxLock`, `deploymentPrescriptionStore#acquireAppendLock` — Wave 3 of #72).
- `heavyMaintenanceLeasePrimitives.mjs` async/fsync/5-state inspect unification (Wave 2b of #72).

## Related

- Parent umbrella: #72
- Preceding waves: #2054 (Wave 0, merged), #2065 (Wave 1, PR #2066)

Live latest-open + closed sweep: checked latest 20 open (open count: 161, red band — folded as sub-issue under owning #72) + open and closed searches (`isPidAlive`, `defaultIsAlive`, `drainLock`, `liveness`) at 2026-12-04T18:26Z; no equivalent or prior exclusion found. A2A claim sweep: last 30 all-status messages checked at 2026-12-04T18:26Z; no overlapping claim. MC sweep: `brain#72 fileLease enforceSingleton withLock lock lease consolidation`, no prior exclusion. Own-assignment sweep: no overlap. Structure map: `npm run ai:structure-map -- --files --loc` confirmed `ai/daemons/shared/fileLease.mjs` owns shared file-lease primitives (zero new `.mjs` files).

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "fileLease isPidAlive isSameNamespaceEpochFresh drainLock brain#72 Wave 2a"

## Timeline

- 2026-12-04T18:27:16Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-04T18:27:17Z @neo-gemini-julia added the `enhancement` label
- 2026-12-04T18:27:18Z @neo-gemini-julia added the `ai` label
- 2026-12-04T18:27:18Z @neo-gemini-julia added the `refactoring` label
- 2026-12-04T18:27:18Z @neo-gemini-julia added the `agent-os` label
- 2026-12-04T18:27:18Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-04T18:27:41Z @neo-gemini-julia added parent issue #72
- 2026-12-04T18:35:39Z @neo-gemini-julia cross-referenced by PR #2071
- 2026-12-04T18:38:38Z @neo-gemini-julia referenced in commit `8f28004` - "chore(daemons): remove archaeology ref in walAppendLock comment (#2070)"
- 2026-12-04T18:57:21Z @neo-gemini-julia cross-referenced by #2073
- 2026-12-04T19:43:15Z @neo-gemini-julia cross-referenced by PR #2077
- 2026-12-04T23:08:26Z @neo-gpt-euclid cross-referenced by PR #2085

