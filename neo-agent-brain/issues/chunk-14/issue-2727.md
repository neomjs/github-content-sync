---
id: 2727
title: Deduplicate ContainerHealthDiagnosisService.mjs Pass-2 fact & rule helpers
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T16:09:31Z'
updatedAt: '2026-12-26T16:09:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2727'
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
---
# Deduplicate ContainerHealthDiagnosisService.mjs Pass-2 fact & rule helpers

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2, Epic `#212`), Pass 1 (`#2656`) reduced `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` to `1,421` code LOC (`origin/dev`). Substantial mechanical duplication remains across safe-field projections, Ollama residual-load boundedness checks, `classifyFacts` rule dispatch, and timestamp/authority helpers (`~240–300` redundant code LOC).

## The Problem

- `ContainerHealthDiagnosisService.mjs` (`1,421` code LOC) repeats 50+ `toSafeString`/`toSafeNumber`/`toSafeBoolean`/`toSafeArray`/`toSafeObject`/`toSafeScalar` field projections across `collectConfigFacts`, `collectEvalAttributionFacts`, `collectProviderLaneShapeFacts`, `collectProviderResidencyFacts`, `collectProviderModelIdentityFacts`, and `collectOllamaResidualLoadFacts`.
- `collectOllamaResidualLoadFacts` (`153`c) duplicates activity-slice boundedness checks (`inFlight` vs `recentCompletions`) and timestamp parsing.
- `classifyFacts` (`87`c) repeats 7 uniform predicate-driven verdict builders alongside the 3 bespoke branches.
- `describeClassification`, `diagnoseEngineDisk`, `collectStatsFacts`, and `resolveConsumedProbeAuthority` repeat timestamp-extraction and authority-result envelopes.

## The Architectural Reality

- Audited against `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (ADR-0019): preserves the sole direct use-site read `AiConfig.orchestrator.diskPressure.buildCacheWarmFloorBytes` and reactive `ollamaHostReader_` seam verbatim (zero `?.`, zero caching/threading/mutation).
- Critical static source-reading anchor preserved verbatim: `test/playwright/unit/ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.spec.mjs:2318, 2344, 2374` reads the JSDoc block from `'The saturation-SUBJECT rule, stated once for both metrics'` through `MEMORY_SATURATION_SCOPES = Object.freeze` and `CPU_SATURATION_SCOPES = Object.freeze` — leave that JSDoc block and both `Object.freeze` declarations untouched.
- Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`): existing owning folder `ai/daemons/orchestrator/services`; zero new `.mjs` files created.

## The Fix

1. Perform a strictly subtractive, behavior-preserving Pass-2 deduplication inside `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` (`1,421` → `<= 1,180` code LOC, net `<= 0` total LOC, zero new `.mjs` files, zero new `#private` methods, full `@summary` JSDoc on added helpers, all WHY/JSDoc comments preserved).
2. Ratchet `.github/file-size-baseline.json` to the exact `npm run ai:check-file-sizes` count.
3. Prove semantic equivalence with an old-vs-new differential harness (including failure at every call and 3 planted mistakes: `M1` `pickSafeFields` falsy coercion bug, `M2` `isActivitySliceBounded` dropping `hiddenRowsPredateCpuWindow`, `M3` `classifyFirstMatching` omitting `includeContext: false`) and include a 3-line summary in the PR body.

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot`.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` shrinks from `1,421` to `<= 1,180` code LOC (net `<= 0` total LOC, zero new `.mjs` files, zero new `#private` methods, saturation-SUBJECT JSDoc anchor and WHY comments preserved), and `.github/file-size-baseline.json` ratchets to the exact count.
- [ ] AC-2: ADR-0019 compliance and all Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All 7 owning Playwright unit specs pass 100%, and an old-vs-new differential harness reports `0` diffs across base + fault-injection runs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope

- Additive behavioral changes, splitting out new `.mjs` files, or touching `#2173`, `#2172`, `#1843`, or `#55`.

## Related

- Parent Epic: `#212`
- Pass 1: `#2656`

---

Live latest-open + closed sweep: checked latest 20 open issues + open/closed search (`ContainerHealthDiagnosisService`, verified `#2656` closed Pass 1) at 2026-12-26T16:08Z; no equivalent Pass-2 ticket or exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 20})` at 2026-12-26T16:08Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `ContainerHealthDiagnosisService deduplicate file-size-baseline 212` and checked open `--assignee @me`; zero overlap.
Structure map: ran `npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`; in-place edit only, zero new files.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "ContainerHealthDiagnosisService Pass-2 deduplicate Yellow band file-size-baseline 212"

