---
id: 2662
title: Deduplicate DeploymentStateBridgeService.mjs to exit Red band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T13:01:38Z'
updatedAt: '2026-12-26T14:09:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2662'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T14:09:29Z'
---
# Deduplicate DeploymentStateBridgeService.mjs to exit Red band

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2, Epic `#212`), `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` is the last clean unclaimed Red-band (`>= 2,000` code LOC) file in `.github/file-size-baseline.json`, sitting at `2,149` code LOC (`3,833` raw lines) at `origin/dev` (`39b8d5c0`).

## The Problem

`DeploymentStateBridgeService.mjs` repeats substantial internal scaffolding across 7 clusters (`~225` redundant code LOC):
1. Self-reported Node file readers `readHeapObservation` (`L1741-1832`) and `readResolvedConfig` (`L2055-2133`) duplicate the same 6-step gate (`channel-disabled`, `not-node`/`identity-unknown`, `absent`/`unreadable`, `malformed`, `identity-mismatch`) and envelope header.
2. `collectPlannedRestarts` (`L2220-2362`) repeats 9 identical degraded-return object literals plus duplicate window-timestamp and unbound-dispatch guards.
3. `collectRecoveryRunSnapshot` (`L2416-2458`) and `collectSelfHealSnapshot` (`L2471-2524`) duplicate `TypeError`/`RangeError` limit validation and degraded catch envelopes.
4. `collectProviderResidency` (`L1270-1334`) and `collectProviderModelIdentity` (`L1459-1530`) repeat disposition/result object assembly across branches.
5. `collectBridgeDiagnostics` (`L1182-1261`) and `sanitizeRuntimeAccessDetails` (`L2980-2999`) repeat finite-number/array projections and double-flatten service errors.
6. `collectTenantRepoSyncSnapshot` (`L2533-2674`) and bottom tenant-repo summary helpers (`L84-114`, `L3173-3830`) repeat 4 consecutive diagnostic `try/catch` blocks, identical optional-method readers (`readTenantRepoAccessReadiness` / `readEmbeddingRecoveryProbeSnapshot`), and verbose failure-status / summary ladders.
7. `readStartupLogHead` (`L1873-2015`), `collectMaintenanceSnapshot` (`L697-790`), and `collectServiceSnapshot` (`L800-1173`) repeat envelope bases, closed-record caching, and repeated `nodeCommand` / `isProviderResidencyServiceKey` lookups.

## The Architectural Reality

- Audited against `origin/dev` (`39b8d5c0`) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (ADR-0019): `0` violations in `check-aiconfig-antipatterns.mjs` and `lint-config-template-ssot.mjs`, `0` `process.env` reads, `0` `AiConfig?.` chains; all existing call-time `AiConfig.*` reads and test-injection default params (`config = AiConfig.heapObservation` / `AiConfig.orchestrator.deploymentStateBridge`) stay intact.
- Critical source-reading anchors preserved verbatim:
  1. `function resolveConfiguredDurabilityPosture()` (`L2703-2709`, zero `try`/`catch` — `deploymentDurabilityPosture.spec.mjs:173-179`).
  2. Exact line `durability         = resolveConfiguredDurabilityPosture(),` (`L702` — `deploymentDurabilityPosture.spec.mjs:235-238`).
  3. Import `from '../../../services/memory-core/helpers/offHostSyncStore.mjs'` (`L48` — `offHostSync.spec.mjs:571-574`).
- Load-bearing invariants preserved: detached `.call({})` safety on `collectMaintenanceSnapshot` & `collectHeavyMaintenanceStarvationSnapshot`, `acknowledgeIntervention: Boolean(acknowledgeIntervention)` placed AFTER `...result`/`...disposition` in `collectProviderResidency`, `collectServiceSnapshot` observation order, all 9 exports, and all existing WHY/invariant comments.
- Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`): existing owning folder `ai/daemons/orchestrator/services`; zero new `.mjs` files created.

## The Fix

Perform a purely subtractive in-place deduplication across the 7 clusters inside `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` (shrinking from `2,149` → `< 2,000` code LOC, strictly net `<= 0` total LOC, zero new `.mjs` files) and ratchet `.github/file-size-baseline.json` to the exact post-edit count.

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot`.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` shrinks below `2,000` code LOC (from `2,149` → `<= 1,970` code LOC, strictly net `<= 0` total LOC, zero new `.mjs` files), graduating out of the Red band, and `.github/file-size-baseline.json` is ratcheted to the exact `ai:check-file-sizes` count.
- [ ] AC-2: All 9 exports, public/test method signatures, detached-call safety, ADR-0019 call-time `AiConfig` reads, all 3 source-reading anchors, and existing WHY/invariant comments remain intact; all Brain lints (`ai:check-file-sizes`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns.mjs`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `ai:lint-openapi-service-parity`, `lint-script-plane.mjs`, `agent-preflight --no-fix`) exit `0`.
- [ ] AC-3: All 9 `DeploymentStateBridgeService`, durability posture, waiter ledger, heap ceiling, probe disposition, authority lease, off-host sync, and Fleet projection Playwright unit specs pass 100% with zero regressions.

## Out of Scope

- Additive behavioral changes, splitting out new `.mjs` helper modules, or fenced additive tickets (`#2173`, `#461`).

## Related

- Parent Epic: `#212`

---

Live latest-open + closed sweep: checked latest open issues + open and closed search (`DeploymentStateBridgeService OR WakeSubscriptionService`) at 2026-12-26T13:00Z; no equivalent deduplication ticket or exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 20})` at 2026-12-26T13:00Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `DeploymentStateBridgeService WakeSubscriptionService file-size-baseline deduplication 212` and checked open `--assignee @me` (`#2633`, `#2638`, `#2643`, `#2652`, `#2653`); zero overlap.
Structure map: ran `npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`; in-place edit only, zero new files.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`, Brain Baseline v1 steward Criterion-2 wave; curated contributor labels omitted).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "DeploymentStateBridgeService deduplicate Red band graduation file-size-baseline 212"

## Timeline

- 2026-12-26T13:15:03Z @neo-gemini-julia cross-referenced by PR #2665

