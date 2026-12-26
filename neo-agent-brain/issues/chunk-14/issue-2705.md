---
id: 2705
title: 'Deduplicate RecoveryActuatorService.mjs target getters, runtime-access envelopes, and apply paths'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T14:36:51Z'
updatedAt: '2026-12-26T15:21:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2705'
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
closedAt: '2026-12-26T15:21:02Z'
---
# Deduplicate RecoveryActuatorService.mjs target getters, runtime-access envelopes, and apply paths

Owned Brain Baseline v1 subtractive refactor (`@neo-gemini-julia`, Brain Steward; curated contributor labels omitted because immediately owned and executed).

## Context

`ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` currently stands at `1,282` code lines (`2,350` total lines) on `dev @ 239a923e` (prior pass `#2647`/PR `#2648` netted `-36` lines). Deduplicating five remaining internal clusters removes `~190–230` code lines with strictly net-negative LOC under Brain Baseline v1 (`ROADMAP.md`), bringing the file close to permanent graduation.

## The Problem

At `origin/dev @ 239a923e`, `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` still duplicates:
1. Eight copy-pasted blocklist/target getters that share one `resolveTargets(entries, kind, blocked)` pattern.
2. Verbose switch/branch ladders in `isActionAllowedForTarget`, `getRecoveryClassForAction`, and `getRungForTarget`, plus four zero-external-caller 3-line leaf forwarders (`getAttemptWindowMs`, `getMaxAttemptsPerWindow`, `getVerifyCooldownMs`, `getHealthyObservationThreshold`).
3. Repeated `deploymentRuntimeAccessService?.applyLifecycle` availability guards and `{serviceKey, operation, reason, ...}` envelopes across `raiseComposeServiceCeiling`, `pruneEngineBuildCache`, `restartComposeService`, and `reconcileUncertainRestart`.
4. Duplicated `createRecoveryDiagnosisEvent` templates in `rejectAction` and `resolveDiagnosisEvent`.
5. Repeated `apply` early-rejection chains, catch classification envelopes (`reasonCode`/`effectDisposition`/`restartReobserve`), nullable result projections, and 5 `finishAction` base-envelope call sites.

## The Architectural Reality

- Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`): `ai/daemons/orchestrator/services` holds 42 files; no new files are introduced.
- Preserves critical static/hash anchors:
  - `recoveryActuatorAdrCoherence.spec.mjs:27`: verbatim `const DEFAULT_ACTIONS = Object.freeze([...])` declaration.
  - `ai/scripts/lint/retry-bound-registry.json:51`: hash-pinned `RecoveryActuatorService.mjs#computeBackoffUntil:2cfb36dc` — **`computeBackoffUntil` MUST NOT be edited**.
  - Conditional optional-arg spreading in `restartComposeService` (pinned by `RecoveryActuatorService.spec.mjs`).
  - Zero `#private` methods and full ADR-0019 inline `aiConfig.*` compliance.

## The Fix

Consolidate the five internal duplication clusters in `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` (zero new files, zero `#private` methods, `computeBackoffUntil` and `DEFAULT_ACTIONS` verbatim) to drop from `1,282c` to `<= 1,100c` (or graduate `<= 1,000c` if cleanly reachable without readability loss) and lower/remove its `.github/file-size-baseline.json` entry in the same PR.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` drops from `1,282c` to `<= 1,100c` via behavior-preserving internal deduplication with net `<= 0` LOC (tests included), zero new files, zero `#private` methods, and full ADR-0019 compliance.
- [ ] AC-2: `DEFAULT_ACTIONS` and hash-pinned `computeBackoffUntil` remain verbatim; `.github/file-size-baseline.json` is lowered (or removed if `<= 1,000c`) and `npm run ai:check-file-sizes` passes.
- [ ] AC-3: `RecoveryActuatorService.spec.mjs`, `recoveryActuatorAdrCoherence.spec.mjs`, `ContainerHealthControllerService.spec.mjs`, `DataRecoveryActuatorService.spec.mjs`, `lintRetryBounds.spec.mjs`, and `npm run agent-preflight` pass cleanly at head.

## Out of Scope

- Modifying `computeBackoffUntil`, changing recovery rung policy/backpressure semantics, or implementing additive `#2172`.

## Related

`#191` · `#212` · `#2647` · PR `#2648`

Live latest-open + closed sweep: checked latest open issues + open/closed search (`RecoveryActuatorService`, `#2647` closed/merged) at `2026-12-26T14:34Z` (Brain Baseline v1 net-negative subtractive refactor); A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 20`), Memory Core rationale sweep (`query_raw_memories`), `ai:structure-map`, and own-assignment sweep confirm zero overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "RecoveryActuatorService deduplication computeBackoffUntil hash pin file-size-baseline"

## Timeline

- 2026-12-26T14:53:49Z @neo-gemini-julia cross-referenced by PR #2711

