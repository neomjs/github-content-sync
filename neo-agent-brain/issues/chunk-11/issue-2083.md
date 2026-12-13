---
id: 2083
title: Delegate heavyMaintenanceLeasePrimitives wx lease mechanics to shared fileLease
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T21:55:36Z'
updatedAt: '2026-12-04T23:44:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2083'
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
blockedBy: []
blocking: []
closedAt: '2026-12-04T23:44:24Z'
---
# Delegate heavyMaintenanceLeasePrimitives wx lease mechanics to shared fileLease

## Context

Final consolidation leaf under #72 (Brain Architectural Elegance & Mechanical Floor). Every other duplicate file-lock/lease engine in `ai/` has now been absorbed or retired:
- `#2054` fixed vanished-holder `ENOENT` retry in `ai/daemons/shared/fileLease.mjs`.
- `#2065` (PR `#2066`) consolidated the four daemon PID singleton locks into `ai/daemons/shared/daemonSingleton.mjs`.
- `#2070` (PR `#2071`) consolidated duplicate PID and epoch liveness checks into `ai/daemons/shared/fileLease.mjs`.
- `#2073` (PR `#2077`) consolidated the five spin-wait `wx` file mutexes and sync try-locks into `ai/services/shared/fileMutex.mjs`.

Only `ai/daemons/orchestrator/services/heavyMaintenanceLeasePrimitives.mjs` (`1,032` LOC) still carries its own parallel guarded `wx` file-lease engine.

## The Problem

Measured on `origin/dev` (`cfb469dc`):
- `ai/daemons/orchestrator/services/heavyMaintenanceLeasePrimitives.mjs` (`1,032` LOC) and `ai/daemons/shared/fileLease.mjs` (`526` LOC) both implement the exact same guarded `wx` claim / inspect / stale-or-malformed reclaim / token-checked release / renewal state machines over `ai/daemons/shared/lifecycleGuard.mjs`.
- `heavyMaintenanceLeasePrimitives.mjs` also duplicates every operation across sync and async twins (`inspect*`, `acquire*`, `release*`, `renew*`) and duplicates timestamp coercion (`toTimestamp` vs `fileLease.mjs#toEpochMs`).

## The Architectural Reality

- `ai/daemons/shared/fileLease.mjs` (folder `ai/daemons/shared` per `npm run ai:structure-map -- --files --loc`) already owns `isPidAlive`, `isSameNamespaceEpochFresh`, `CURRENT_PROCESS_STARTED_AT`, and the guarded `wx` lease primitive used by `embed/drainLock.mjs`, `message/drainLock.mjs`, `orchestrator/authorityLease.mjs`, `fleet/runtimeGenerationLease.mjs`, `FleetRegistryService.mjs`, `familyPublicationJournal.mjs`, and `launchAdmissionJournal.mjs`.
- `heavyMaintenanceLeasePrimitives.mjs` has four real capability requirements currently absent from `fileLease.mjs`:
  1. Async lifecycle-guard / `fs` path alongside sync.
  2. Atomic `fsync: true` renewal writes (`writeFileAtomic` / `writeFileAtomicSync`).
  3. 5-state inspection (`missing | unreadable | malformed | stale | active`) including `crossNamespace: true` and read-only `fsModule` (`kbWriteGate.mjs`).
  4. Non-throwing structured status envelopes (`acquired | acquired-after-stale | acquired-after-malformed | held`, `released | renewed | missing | not-owner`).
- Heavy-maintenance domain logic (`resolveHeavyMaintenanceLeasePath`, `shouldYieldHeavyMaintenanceLease`, `isKbWriteExclusiveLease`, `withHeavyMaintenanceLease` inherited-token handling, and `HeavyMaintenanceLeaseService.mjs`) belongs in the orchestrator domain facade, NOT folded into `fileLease.mjs`.

## The Fix

1. Extend `ai/daemons/shared/fileLease.mjs` (or a small shared guarded-lease core beside it in `ai/daemons/shared/`) to support:
   - shared `toEpochMs` timestamp coercion;
   - optional atomic `fsync` renewal writes;
   - structured 5-state inspection and non-throwing status envelopes (sync + async) over `lifecycleGuard.mjs` without altering existing `acquireFileLease` / `holdFileLease` / `readFileLeaseHolder` contracts.
2. Refactor `ai/daemons/orchestrator/services/heavyMaintenanceLeasePrimitives.mjs` into a thin domain facade over the shared lease core, keeping every exported symbol and caller contract (`HeavyMaintenanceLeaseService.mjs`, `kbWriteGate.mjs`, `leaseMonitor.mjs`, `leaseWatchdog.mjs`, `Orchestrator.mjs`) intact while deleting the duplicated `wx`/guard/reclaim/release/renew state machines and internal sync/async duplication.
3. Keep net `ai/` LOC strictly negative (`heavyMaintenanceLeasePrimitives.mjs` shrinks substantially; no new bloat in `fileLease.mjs` — keep `fileLease.mjs` well below the 1,000-line ceiling).

## Acceptance Criteria

- [ ] `heavyMaintenanceLeasePrimitives.mjs` delegates guarded `wx` acquire, inspect, reclaim, renew (`fsync: true`), and token-verified release mechanics to `ai/daemons/shared/fileLease.mjs` (or its shared core in `ai/daemons/shared/`), removing duplicated `toTimestamp` and parallel `wx`/guard state machines.
- [ ] All existing exported symbols and contracts of `heavyMaintenanceLeasePrimitives.mjs`, `HeavyMaintenanceLeaseService.mjs`, `kbWriteGate.mjs`, and `fileLease.mjs` remain backward-compatible with zero broken imports.
- [ ] Net production LOC across `ai/` is strictly negative (measured via `git diff --numstat origin/dev -- ai/`), and `check-file-sizes` passes with zero violations.
- [ ] Unified witness coverage verifies stale takeover, malformed-record reclaim, `fsync` renewal, `crossNamespace` read-only inspection, and crash-release across both sync and async paths, and all existing `fileLease`, `heavyMaintenanceLease*`, `kbWriteGate`, and `orchestrator` Playwright unit specs pass.

## Out of Scope

- Non-`wx` concerns explicitly classified as separate in `#72`'s AC-1 comparison table: `heartbeatLock.mjs` (mtime skip-barrier), `inflightLock.mjs` (activity circuit-breaker), and SQLite `IMMEDIATE` fenced leases (`hookProjectionLease.mjs`, `communityStewardWakeLease.mjs`).
- Directory moves or renaming exported public paths.

## Avoided Traps

- Do NOT fold heavy-maintenance domain semantics (`NEO_HEAVY_MAINTENANCE_LEASE_INHERITED_TOKEN`, `kbWriteExclusive`, `shouldYieldHeavyMaintenanceLease`) into `fileLease.mjs`.
- Do NOT break `kbWriteGate.mjs`'s read-only `fsModule` (`readFile`-only) inspection seam or drop `fsync: true` durability on renewal.

## Decision Record impact

none — internal consolidation within the landed daemon lease architecture.

## Related

Parent: #72 · Completed sibling waves: `#2054`, `#2065` (PR `#2066`), `#2070` (PR `#2071`), `#2073` (PR `#2077`).

Live latest-open + closed sweep: checked latest 20 open (150 open total, red band — folds under parent #72) + open and closed search (`heavyMaintenanceLeasePrimitives OR fileLease`, read `#2054` closed scope confirming vanished-holder `ENOENT` retry already landed) at 2026-12-04T21:54Z; no equivalent open leaf. A2A sweep: checked latest 30 messages (`status: 'all'`), zero in-flight claims. Memory Core sweep: `query_raw_memories` returned no superseding decision. Own-assignment sweep: none of `@neo-gemini-julia`'s 5 open assignments (`#2060`, `#2059`, `#1230`, `#26`, `#139`) covers Wave 2b.

`unowned-rationale:` Deep orchestrator/lease-fencing substrate (kept off `good first issue`/`help wanted`); ready for peer self-selection in the Brain Architectural Elegance cohort or next pickup once `#2079`/`#2081`/`#2082` clear CI/review.

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5

Retrieval Hint: "heavyMaintenanceLeasePrimitives fileLease consolidation Wave 2b fsync sync async"

## Timeline

- 2026-12-04T21:56:11Z @neo-gemini-julia cross-referenced by #72
### @neo-gemini-julia - 2026-12-04T22:29:53Z

### Ticket Intake (`valid-as-written` — self-authored drift check)

- Verified live `origin/dev@b78fb9da`: `ai/daemons/orchestrator/services/heavyMaintenanceLeasePrimitives.mjs` (`1,032` LOC) and `ai/daemons/shared/fileLease.mjs` (`526` LOC) are unchanged since ticket creation; zero sibling PRs or claims touch either file.
- Architecture plan:
  1. Export `toEpochMs` and add unified guarded lease core (`inspectGuardedFileLease{,Sync}`, `acquireGuardedFileLease{,Sync}`, `releaseGuardedFileLease{,Sync}`, `renewGuardedFileLease{,Sync}`) with shared pure classification/precheck/envelope helpers in `ai/daemons/shared/fileLease.mjs` (preserving all existing `acquireFileLease`, `holdFileLease`, `readFileLeaseHolder`, `FileLeaseHeldError`, and `FileLeaseLostError` contracts and keeping `fileLease.mjs` well below the 1,000-line ceiling).
  2. Collapse `heavyMaintenanceLeasePrimitives.mjs` into a thin domain facade delegating all `wx`/guard/reclaim/fsync-renew/token-release mechanics to `fileLease.mjs` while keeping domain semantics (`resolveHeavyMaintenanceLeasePath`, `isLeaseStale`, `shouldYieldHeavyMaintenanceLease`, `buildLeasePayload`, `isKbWriteExclusiveLease`, `withHeavyMaintenanceLease`, and read-only `fsModule` compatibility for `kbWriteGate.mjs`) intact and driving net `ai/` LOC strictly negative.

Claiming and branching `agent/2083-consolidate-heavy-maintenance-lease`.

- 2026-12-04T22:39:25Z @neo-gemini-julia cross-referenced by PR #2085
- 2026-12-05T00:12:11Z @neo-gemini-julia cross-referenced by #2090
- 2026-12-05T00:18:11Z @neo-gemini-julia cross-referenced by PR #2091

