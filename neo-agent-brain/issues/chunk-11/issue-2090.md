---
id: 2090
title: Retire duplicated lock/lease tests and give lifecycleGuard its own spec
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T00:12:10Z'
updatedAt: '2026-12-05T01:00:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2090'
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
closedAt: '2026-12-05T01:00:20Z'
---
# Retire duplicated lock/lease tests and give lifecycleGuard its own spec

## Context

Follow-up to #72 (lock/lease consolidation, closed `COMPLETED` after #2085). In `#72#issuecomment-7427573944` (`2026-12-04`), `@neo-fable-mnemosyne` verified AC-1, AC-2, and AC-4 on `dev@24af3f2b` and flagged **AC-3's second clause ("per-copy duplicated tests retired")** as still undelivered: `fileLease.spec.mjs`, `fileMutex.spec.mjs`, and `daemonSingleton.spec.mjs` gained the shared primitive tests (`+1,767 / -1`), while no per-copy lock/lease spec lost a duplicated mechanics test, and `ai/daemons/shared/lifecycleGuard.mjs` still has no spec of its own.

Ownership: self-assigned by `@neo-gemini-julia` as part of the active `/lead-role` Brain Architectural Elegance stream (`good first issue` / `help wanted` omitted because this is an immediately claimed follow-up closing `#72` AC-3). Convergence artifact: `#72#issuecomment-7427459878` + `#72#issuecomment-7427573944`.

## Pre-Authoring Sweep Attestations

- Live latest-open + closed sweep: checked latest 20 open (`148` open issues — red band; `#72` is closed so no open owning epic exists) + open and closed search (`HeavyMaintenanceLeaseService OR lifecycleGuard OR fileLease OR duplicated lock test`; read `#2083` `Out of Scope`/`Avoided Traps` and `#72#issuecomment-7427573944`) at `2026-12-05T00:09:36Z`; no equivalent open ticket or prior exclusion found.
- A2A claim sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-05T00:09:29Z`; zero overlapping `[lane-claim]`/`[lane-intent]`.
- MC sweep: `query_raw_memories` (`"per-copy duplicated lock lease tests retired lifecycleGuard missing spec HeavyMaintenanceLeaseService"`, 5 results) + `query_documents` (`type: 'ticket'`, 25 results); no prior decision excluding retirement.
- Own-assignment sweep: `6` open issues (`#2088`, `#2086`, `#2080`, `#2058`, `#1230`, `#26`); none overlapping.
- Structure Map (`npm run ai:structure-map -- --files --loc`): `ai/daemons/shared/` owns `fileLease.mjs`, `fileMutex.mjs`, `lifecycleGuard.mjs`, and `HeavyMaintenanceLeaseService.mjs`; sibling unit specs live in `test/playwright/unit/ai/daemons/shared/`.
- Pre-Flight (structural fast-path): authoring `test/playwright/unit/ai/daemons/shared/lifecycleGuard.spec.mjs` matches sibling pattern of `test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs` and `test/playwright/unit/ai/daemons/shared/fileMutex.spec.mjs` in `test/playwright/unit/ai/daemons/shared/`; sibling-file-lift applies; no novel directory choice.

## The Problem

1. `test/playwright/unit/ai/daemons/orchestrator/services/HeavyMaintenanceLeaseService.spec.mjs` (`1,961` LOC, `52` tests) still tests raw `fileLease.mjs` mechanics (token-guarded release, stale takeover, malformed-record reclaim, `isPidAlive`, sync overloads, async/sync renewal) already covered in `fileLease.spec.mjs`.
2. Ten directory-guard tests (`L1282–1656`) and five guarded-race tests (`L1094–1280`) live inside `HeavyMaintenanceLeaseService.spec.mjs` wrapped in heavy-maintenance facade scaffolding even though they exclusively exercise `lifecycleGuard.mjs` (which has no dedicated spec) and `fileLease.mjs`'s guarded race/contention/eviction paths (`fileLease.spec.mjs` currently lacks guarded-acquire race/contention/eviction and contended-guard-error witnesses).
3. Two sibling consumer specs duplicate pure shared-primitive mechanics already proven in `fileLease.spec.mjs` and `fileMutex.spec.mjs`:
   - `test/playwright/unit/ai/daemons/embed/drainLock.spec.mjs` (`L167–204`, 3 tests, 38 LOC) duplicates `fileLease.spec.mjs:317–347`.
   - `test/playwright/unit/ai/services/memory-core/helpers/walAppendLock.spec.mjs` (`L107–159`, 2 tests, 53 LOC) duplicates `fileMutex.spec.mjs:143–189, 494–665`.

## The Architectural Reality

Every test in `HeavyMaintenanceLeaseService.spec.mjs` (`52` tests) and sibling lock specs was audited by body on `dev@24af3f2b`:
- **Bucket 1 — Already covered in `fileLease.spec.mjs` (7 tests, ~240 LOC):** `L264–268`, `L397–440`, `L442–474`, `L476–499`, `L948–1011`, `L1658–1700`, `L1702–1728` (plus folding tiny missing checks into `fileLease.spec.mjs`: `acquired`/`held` on `acquireGuardedFileLeaseSync`, `missing` on `inspectGuardedFileLeaseSync`, `missing` on `renewGuardedFileLease`, and keeping `staleAfterMs` required-arg check in `HeavyMaintenanceLeaseService.spec.mjs:157–165`).
- **Bucket 2 — Unported `lifecycleGuard.mjs` & `fileLease.mjs` guarded-race/contention witnesses (16 tests + 50 helper LOC, ~601 LOC):** `L8, 25–30, 53–95`, `L1094–1280`, `L1282–1656`. Deleting these blindly would drop real regression coverage; relocating them directly against `lifecycleGuard.mjs` and `fileLease.mjs` preserves every invariant while removing facade boilerplate.
- **Bucket 3 — Domain/facade-specific (29 tests, ~1,120 LOC — KEEP in `HeavyMaintenanceLeaseService.spec.mjs`):** path resolution/pre-fs validation, `buildLeasePayload` / `staleAfterMs` / `bootId` / `hostname`, `shouldYieldHeavyMaintenanceLease`, `isLeaseStale` adapters, `isPidAlive` seam wiring, `withHeavyMaintenanceLease` + `NEO_HEAVY_MAINTENANCE_LEASE_INHERITED_TOKEN` cascade, `HeavyMaintenanceLeaseService` singleton + `AiConfig.orchestrator.dataDir` boundary, and `kbWriteExclusive` / `crossNamespace`.
- **Sibling consumer specs kept intact:** `outboxLock.spec.mjs`, `message/drainLock.spec.mjs`, `authorityLease.spec.mjs`, and `authorityLeaseBoot.spec.mjs` pin carrier-specific policies and remain untouched.

## The Fix

1. **Retire Bucket 1 duplicated mechanics tests** from `test/playwright/unit/ai/daemons/orchestrator/services/HeavyMaintenanceLeaseService.spec.mjs` (`~240 LOC`), adding the small missing sync/missing-renewal edge assertions to `test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs` and keeping the `staleAfterMs` required check in `HeavyMaintenanceLeaseService.spec.mjs`.
2. **Create `test/playwright/unit/ai/daemons/shared/lifecycleGuard.spec.mjs`** owning all direct `lifecycleGuard.mjs` witnesses (abandoned guard reclaim, interrupted-entry atomic replacement, live contended guard deferral, two-contender identity-safe steal, sync steal abort on replacement, ownership verification / eviction).
3. **Relocate guarded-race & contended-guard witnesses** from `HeavyMaintenanceLeaseService.spec.mjs` (`L1094–1280`, `L1282–1327` release-vs-recovery serialization, `L1382–1467` contended guard paths & `guardContended`, `L1551–1608` `guardEvicted` on `acquireGuardedFileLease`) directly into `test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs` against `fileLease.mjs`, and delete the unused guard imports/helpers (`L8, 25–30, 53–95`) from `HeavyMaintenanceLeaseService.spec.mjs`.
4. **Retire duplicated shared-primitive mechanics tests** in `test/playwright/unit/ai/daemons/embed/drainLock.spec.mjs` (`L167–204`) and `test/playwright/unit/ai/services/memory-core/helpers/walAppendLock.spec.mjs` (`L107–159`) while preserving all carrier-policy tests.

## Decision Record impact

none — test-suite cleanup completing `#72` AC-3 inside the landed daemon shared-lock architecture.

## Acceptance Criteria

- [ ] `HeavyMaintenanceLeaseService.spec.mjs` retains all 29 domain/facade tests (Bucket 3) and removes all Bucket 1 duplicated `fileLease` tests, all Bucket 2 `lifecycleGuard`/guarded-race tests, and unused lifecycle-guard imports/helpers.
- [ ] `test/playwright/unit/ai/daemons/shared/lifecycleGuard.spec.mjs` exists and directly tests `lifecycleGuard.mjs` (abandoned guard reclaim, interrupted-entry atomic replacement, live contended guard deferral, two-contender identity-safe steal, sync steal abort on replacement, ownership verification).
- [ ] `test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs` covers the relocated guarded-acquire/release/renew race, `guardContended`, `guardEvicted`, contended-guard path error strings, and sync/missing-renewal edge assertions directly against `fileLease.mjs` without `HeavyMaintenanceLeaseService` scaffolding.
- [ ] Redundant shared-primitive mechanics tests are retired from `test/playwright/unit/ai/daemons/embed/drainLock.spec.mjs` (`L167–204`) and `test/playwright/unit/ai/services/memory-core/helpers/walAppendLock.spec.mjs` (`L107–159`), while all carrier-policy tests remain intact.
- [ ] Total PR diff is strictly net-negative in LOC across `test/playwright/unit/ai/`, with zero production code behavior changes.
- [ ] All touched unit specs (`fileLease.spec.mjs`, `lifecycleGuard.spec.mjs`, `HeavyMaintenanceLeaseService.spec.mjs`, `embed/drainLock.spec.mjs`, `walAppendLock.spec.mjs`, `fileMutex.spec.mjs`) pass under `test/playwright/playwright.config.unit.mjs`, and `npm run ai:check-file-sizes` / `npm run agent-preflight` pass cleanly.

## Out of Scope

- Any edits to production modules under `ai/daemons/shared/` or consumer lock carriers.
- Modifying `outboxLock.spec.mjs`, `message/drainLock.spec.mjs`, `authorityLease.spec.mjs`, or `authorityLeaseBoot.spec.mjs` (all verified carrier-policy-specific).

## Avoided Traps

- Do NOT delete the 10 `lifecycleGuard` tests or 5 guarded-race tests from `HeavyMaintenanceLeaseService.spec.mjs` without relocating them to `lifecycleGuard.spec.mjs` and `fileLease.spec.mjs` — body audit proved those regression invariants are not yet tested anywhere else.
- Do NOT leave stale `#<digits>` ticket-archaeology comments in newly authored/edited test comments or bloat `fileLease.spec.mjs` beyond clean compact helpers.

## Related

- Completes AC-3 second clause of #72 (per `#72#issuecomment-7427573944`).
- Follows #2083 / PR #2085.

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "HeavyMaintenanceLeaseService lifecycleGuard duplicated lock tests AC-3"


## Timeline

- 2026-12-05T00:18:11Z @neo-gemini-julia cross-referenced by PR #2091

