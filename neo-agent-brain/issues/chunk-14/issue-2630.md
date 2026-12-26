---
id: 2630
title: Deduplicate DeploymentRuntimeAccessService.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T11:42:10Z'
updatedAt: '2026-12-26T12:15:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2630'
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
closedAt: '2026-12-26T12:15:11Z'
---
# Deduplicate DeploymentRuntimeAccessService.mjs and graduate from file-size-baseline

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive reductions and shrinking `.github/file-size-baseline.json`), `ai/daemons/orchestrator/services/DeploymentRuntimeAccessService.mjs` is currently grandfathered at `1,130` code LOC (`1,831` total lines, `512` doc lines) — `130` code LOC above the `1,000`-line file-size threshold.

No contributor labels: internal Brain Baseline v1 domain-slice consolidation under `#212` owned and executed directly by the Brain Steward.

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`DeploymentRuntimeAccessService`, read `#1430` `Out of Scope` / `Avoided Traps`) at 2026-12-26T11:40Z (Brain open count: 158, red band — folded under `#212`, 7 subs); no equivalent or prior exclusion found. A2A in-flight claim sweep: last 30 messages across all read states show no claim on `DeploymentRuntimeAccessService.mjs` (`#2626` owns `sourceTreeIndex.mjs`, `#2628` owns `defragChromaDB.mjs`). Memory Core rationale sweep (`query_raw_memories`): no prior refactor or exclusion. Own-assignment sweep: 4 open (`#2622` merging, `#2621`, `#2508`, `#1358`), none on this file. Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`): `42` files in owning folder `ai/daemons/orchestrator/services`, `DeploymentRuntimeAccessService.mjs` at `1,130` code LOC.

## The Problem

Six concrete pockets of intra-file duplication account for ~`160–190` redundant code LOC inside `DeploymentRuntimeAccessService.mjs`, keeping it above `1,000` code LOC and pinned in `.github/file-size-baseline.json`:

1. **`normalizeDockerSystemDf` (L1755–1830, 72 code LOC):** Three copy-pasted category blocks (`images`, `volumes`, `buildCache`) repeating `Usage && typeof Usage === 'object'` ternaries and `Math.max(0, Number(...) || 0)` coercions.
2. **4× copy-pasted `isAuthorityHeld` / `isEffectStillAdmitted` guard pairs (L387–413, L1004–1017, L1029–1042, L1334–1348; 56 code LOC):** Identical authority and admission oracle checks throwing `createRuntimeAccessError` across `applyLifecycle`, `restartTarget` (pre- and post-`onBeforeRestartDispatch`), and `pruneEngineBuildCache`.
3. **2× literally identical keyed promise-chain mutexes (L1249–1263 `withMemoryLimitExclusion` & L1397–1411 `withEnginePruneExclusion`; 26 code LOC):** Line-for-line identical except the `Map` field (`memoryLimitLocksByService` vs `buildCachePruneLocksByEngine`).
4. **2× overlapping proof-metadata builders (L1513–1536 `createEngineProofMetadata` & L1577–1605 `createProofMetadata`; 51 code LOC):** Identical 10-field envelope differing only in `serviceKey`, `targetIdentity`, and `target`.
5. **Repeated multi-line `throw createRuntimeAccessError({...})` boilerplate (35 calls across L438–715, L1115–1215, L1320–1488):** ~24 multi-line throws repeating `details: {...this.createEffectiveConfigSummary(), ...}` or `this.createLookupDetails(...)`.
6. **2× identical container JSON GET wrappers (`inspectTarget` L793–805 & `readTargetStats` L938–950; 22 code LOC)** plus `readObserve` dispatch boilerplate (L309–337).

## The Architectural Reality

- **Owner:** `ai/daemons/orchestrator/services/DeploymentRuntimeAccessService.mjs` (6 callers in `ai/daemons/orchestrator/`: `Orchestrator.mjs`, `RecoveryActuatorService.mjs`, `DeploymentStateBridgeService.mjs`, `ContainerHealthDiagnosisService.mjs`, `kbDeadElementGatherer.mjs`, `control-plane/restartActuator.mjs`).
- **Preserved external seams:**
  - Named exports (`DEPLOYMENT_RUNTIME_*`, `dockerSocketRequest`, `DeploymentRuntimeAccessService`) and default export (`Neo.setupClass(DeploymentRuntimeAccessService)`).
  - `writeLog_: null` in `static config` (`Orchestrator.mjs:426` passes `writeLog`).
  - Public/feature-detected methods and getters: `readObserve`, `applyLifecycle`, `readEngineSystemDf` (`DeploymentStateBridgeService.mjs:486`), `supportsRestartDispatchInterlock` (`RecoveryActuatorService.mjs:490`), `configValues` (`kbDeadElementGatherer.mjs:143`), `withMemoryLimitExclusion`, `withEnginePruneExclusion`, `createEngineProofMetadata`, `createProofMetadata`, `inspectTarget`, `readTargetStats`.
  - Existing `AiConfig.plane.dataRoot` read at L1444 remains untouched (ADR-0019 compliant).
- **Existing unit test coverage (4 suites):** `DeploymentRuntimeAccessService.spec.mjs`, `DeploymentStateBridgeService.spec.mjs`, `RecoveryActuatorService.spec.mjs`, `ContainerHealthControllerService.spec.mjs`.

## The Fix

Purely subtractive in-place deduplication inside `ai/daemons/orchestrator/services/DeploymentRuntimeAccessService.mjs` (zero new files, zero behavior changes):

1. Collapse `normalizeDockerSystemDf` via concise `nonNeg` and category-summarization helper (`~40+` code LOC saved).
2. Unify the 4 `isAuthorityHeld` / `isEffectStillAdmitted` guard pairs into one `assertLifecycleGuards(...)` method preserving exact error `reason`, `message`, and `details` (`~35` code LOC saved).
3. Share `withKeyedExclusion(lockMap, key, criticalSection)` behind 1-line `withMemoryLimitExclusion` and `withEnginePruneExclusion` delegates (`~10` code LOC saved).
4. Share proof-envelope assembly behind `createProofMetadata` and `createEngineProofMetadata` (`~20` code LOC saved).
5. Introduce a concise internal error-throw helper (e.g., `throwAccessError` / config-summary merge) to collapse repeated multi-line `createRuntimeAccessError` throws without altering any error `reason`, `message`, `code`, `Type`, or `details` (`~60+` code LOC saved).
6. Share container JSON GET plumbing between `inspectTarget` and `readTargetStats` (`~8` code LOC saved).
7. Remove `"ai/daemons/orchestrator/services/DeploymentRuntimeAccessService.mjs"` from `.github/file-size-baseline.json` once `codeLines <= 1000`.

## Decision Record impact

none (preserves ADR 0019 `AiConfig` read, ADR 0025/0026 runtime-access contracts, and all public error/proof envelopes).

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/services/DeploymentRuntimeAccessService.mjs` measures `<= 1000` code LOC under `npm run ai:check-file-sizes -- --base origin/dev`, and its grandfathered entry is removed from `.github/file-size-baseline.json`.
- [ ] AC-2: Total PR net LOC (including any test updates) is strictly `<= 0` (Brain Baseline v1 Criterion 2), with zero new `.mjs` files created.
- [ ] AC-3: All public/protected exports, config keys (`writeLog_`), error `reason`/`code`/`Type`/`message`/`details`, and proof metadata fields remain 100% behavior-compatible; no `#private` methods blocking subclass/`Neo.overwrites` seams; ADR-0019 `AiConfig` rules remain clean.
- [ ] AC-4: Existing Playwright unit suites (`DeploymentRuntimeAccessService.spec.mjs`, `DeploymentStateBridgeService.spec.mjs`, `RecoveryActuatorService.spec.mjs`, `ContainerHealthControllerService.spec.mjs`), Brain lints (`ai:check-file-sizes`, `ai:lint-config-template-ssot`, `ai:check-aiconfig-antipatterns`, `ai:check-coding-guidelines`), and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `DeploymentRuntimeAccessService.mjs` into additional files or changing runtime-access behavior, Docker API paths, or lock semantics.
- Refactoring other orchestrator services (`DeploymentStateBridgeService.mjs`, `ContainerHealthDiagnosisService.mjs`, `RecoveryActuatorService.mjs`).
- Changes to `AiConfig` leaves or ADR 0019/0025/0026 contracts.

## Avoided Traps

- Splitting logic into a sibling helper file just to drop one file below 1,000 LOC while adding net positive repo LOC (violates Brain Baseline v1 Criterion 2 and Accretion Defense).
- Dropping `writeLog_: null` from `static config` (unused internally but passed by `Orchestrator.mjs:426`).
- Altering exact error `reason`, `message`, `code`, `Type`, or `details` keys asserted by `DeploymentRuntimeAccessService.spec.mjs` or `RecoveryActuatorService.spec.mjs`.

## Related

Parent: #212 · Sibling Brain Baseline v1 graduations: `#2626`, `#2628`, `#2622`, `#2616` · Historical context: `#1430`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

Retrieval Hint: "DeploymentRuntimeAccessService file-size-baseline subtractive graduation normalizeDockerSystemDf assertLifecycleGuards"

## Timeline

- 2026-12-26T11:42:11Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T11:42:12Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T11:42:12Z @neo-gemini-julia added the `ai` label
- 2026-12-26T11:42:12Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T11:42:12Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T11:42:13Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-26T11:42:29Z @neo-gemini-julia added parent issue #212
- 2026-12-26T11:51:31Z @neo-gemini-julia cross-referenced by PR #2632
- 2026-12-26T12:15:11Z @neo-gemini-julia referenced in commit `b58a5e0` - "chore(orchestrator): deduplicate DeploymentRuntimeAccessService and graduate baseline (#2630) (#2632)"
- 2026-12-26T12:15:12Z @neo-gemini-julia closed this issue

