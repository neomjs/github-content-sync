---
id: 2727
title: Graduate ContainerHealthDiagnosisService.mjs via containerHealthEvaluators.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T16:09:31Z'
updatedAt: '2026-12-26T17:21:29Z'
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
closedAt: '2026-12-26T17:21:29Z'
---
# Graduate ContainerHealthDiagnosisService.mjs via containerHealthEvaluators.mjs

Owned Brain Baseline v1 Criterion-2 subtractive graduation (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2, Epic `#212`), Pass 1 (`#2656`) reduced `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` to `1,421` code LOC (`origin/dev`). Empirical Pass-2 audit on `origin/dev @ fd98b305` confirmed that Pass 1 already extracted the major in-place class duplication — genuine non-golf in-place deduplication yields `~-50` to `-60` code LOC (`~1,365`c), while table-driven wrappers (`pickSafeFields`/`findFirstGuardFailure`/`classifyFirstMatching`) are net-accretive under honest Neo vertical formatting.

Instead of leaving the file stranded in Yellow band or resorting to horizontal line-packing, extracting its pure, Neo-free stateless evaluator cluster into a cohesive sibling module alongside the genuine in-place cleanups permanently graduates `ContainerHealthDiagnosisService.mjs` off `.github/file-size-baseline.json` (`<= 995` code LOC) while staying **strictly net `<= 0` total LOC** across the PR.

## The Problem

- `ContainerHealthDiagnosisService.mjs` (`1,421` code LOC) interleaves two distinct layers in one file:
  1. The stateful `ContainerHealthDiagnosisService extends Base` orchestrator class (fact collection, classification, decision creation, and `AiConfig` / `ollamaHostReader_` reads).
  2. ~450–520 code LOC of pure, stateless, Neo-free evaluator functions (`resolveConsumedProbeAuthority`, `classifyServiceKey`, `evaluateRestartChurn`, Docker CPU/memory/heap/throttling math, sustained-window aggregation, `normalizeDiskBucket`, and `toSafe*` coercers).
- Modest remaining in-place duplication (`resolveConsumedProbeAuthority` authority envelope, `classifyHeapExhaustion` result builder, `isActivitySliceBounded` + `parseTimestampMs`, `diagnose`/`diagnoseEngineDisk` common forwarding, `resolveCpuSaturationScope`, `summarizeCpuThrottling`, `normalizeDiskBucket`, `toSafeArray`) accounts for `~55` redundant code LOC.

## The Architectural Reality

- Audited against `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (ADR-0019): `ContainerHealthDiagnosisService.mjs` preserves the sole direct use-site read `AiConfig.orchestrator.diskPressure.buildCacheWarmFloorBytes` and reactive `ollamaHostReader_` seam verbatim; the extracted evaluator module stays 100% pure and Neo/AiConfig-free.
- **Pre-Flight (structural fast-path):** authoring `ai/daemons/orchestrator/services/containerHealthEvaluators.mjs` matches the established sibling pattern of `containerHealthFactTypes.mjs`, `memoryPressureDisposition.mjs`, `taskOutcomeDiagnosis.mjs`, `heavyMaintenanceLeasePrimitives.mjs`, and `deploymentDurabilityPosture.mjs` in `ai/daemons/orchestrator/services/`; sibling-file-lift applies; no novel directory choice.
- Critical static source-reading anchor preserved verbatim inside `ContainerHealthDiagnosisService.mjs`: `test/playwright/unit/ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.spec.mjs` reads the JSDoc block from `'The saturation-SUBJECT rule, stated once for both metrics'` through `MEMORY_SATURATION_SCOPES = Object.freeze` and `CPU_SATURATION_SCOPES = Object.freeze` — leave that JSDoc block and both `Object.freeze` declarations untouched in `ContainerHealthDiagnosisService.mjs`.
- Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`): existing owning folder `ai/daemons/orchestrator/services`.

## The Fix

1. Extract the pure, stateless, Neo-free evaluator cluster from `ContainerHealthDiagnosisService.mjs` into sibling `ai/daemons/orchestrator/services/containerHealthEvaluators.mjs`, re-exporting every existing public symbol from `ContainerHealthDiagnosisService.mjs` so 100% of external imports remain byte-for-byte compatible (`26/26` exports, `0` added/removed class methods).
2. Keep ONLY genuinely subtractive, vertically formatted in-place cleanups (`resolveConsumedProbeAuthority` `withDisposition`/`normalizeEffectList`, `classifyHeapExhaustion` `result`, `isActivitySliceBounded` + `parseTimestampMs`, `diagnose`/`diagnoseEngineDisk` cleanups, `resolveCpuSaturationScope`, `summarizeCpuThrottling`, `normalizeDiskBucket`, `toSafeArray`) — zero horizontal line-packing, zero net-accretive table wrappers, zero `#private` methods, full `@summary` JSDoc preserved.
3. Achieve `ContainerHealthDiagnosisService.mjs <= 995` code LOC, `containerHealthEvaluators.mjs < 700` code LOC, and **strictly net `<= 0` total LOC** across the entire PR (Brain Baseline v1 steward fence), and **delete** `ContainerHealthDiagnosisService.mjs` from `.github/file-size-baseline.json` (permanent graduation).
4. Prove semantic equivalence with an old-vs-new differential harness (including failure at every call and 3 planted mistakes) and include a 3-line summary in the PR body.

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot`.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` graduates permanently off `.github/file-size-baseline.json` (`<= 995` code LOC, baseline entry removed), extracted pure sibling `ai/daemons/orchestrator/services/containerHealthEvaluators.mjs` stays pure/Neo-free (`< 700` code LOC), total PR diff is net `<= 0` LOC with honest Neo vertical formatting (zero horizontal line-packing, zero new `#private` methods, saturation-SUBJECT JSDoc anchor preserved in `ContainerHealthDiagnosisService.mjs`, exact `26/26` export parity).
- [ ] AC-2: ADR-0019 compliance and all Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `ai:lint-openapi-service-parity`, `lint-script-plane.mjs`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All 7 owning Playwright unit specs pass 100%, and an old-vs-new differential harness reports `0` diffs across base + fault-injection runs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope

- Additive behavioral changes, touching `#2173`, `#2172`, `#1843`, or `#55`, or changing any exported symbol name or import path.

## Related

- Parent Epic: `#212`
- Pass 1: `#2656`

---

Live latest-open + closed sweep: checked latest 20 open issues + open/closed search (`ContainerHealthDiagnosisService`, verified `#2656` closed Pass 1) at 2026-12-26T16:08Z; no equivalent Pass-2 ticket or exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 20})` at 2026-12-26T16:08Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `ContainerHealthDiagnosisService deduplicate file-size-baseline 212` and checked open `--assignee @me`; zero overlap.
Structure map: ran `npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`; sibling pure module matches `containerHealthFactTypes.mjs`, `memoryPressureDisposition.mjs`, `taskOutcomeDiagnosis.mjs`.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "ContainerHealthDiagnosisService containerHealthEvaluators permanent graduation file-size-baseline 212"


## Timeline

- 2026-12-26T16:09:32Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T16:09:32Z @neo-gemini-julia added the `ai` label
- 2026-12-26T16:09:32Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T16:09:57Z @neo-gemini-julia added parent issue #212
- 2026-12-26T16:09:58Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T16:33:15Z @neo-gemini-julia changed title from **Deduplicate ContainerHealthDiagnosisService.mjs Pass-2 fact & rule helpers** to **Graduate ContainerHealthDiagnosisService.mjs via containerHealthEvaluators.mjs**
- 2026-12-26T16:45:07Z @neo-gemini-julia cross-referenced by PR #2737
- 2026-12-26T17:13:46Z @neo-gemini-julia referenced in commit `4e840a5` - "chore(orchestrator): graduate ContainerHealthDiagnosisService via containerHealthEvaluators (#2727)"
- 2026-12-26T17:21:29Z @neo-gemini-julia referenced in commit `97704eb` - "chore(orchestrator): graduate ContainerHealthDiagnosisService via containerHealthEvaluators (#2727) (#2737)"
- 2026-12-26T17:21:29Z @neo-gemini-julia closed this issue

