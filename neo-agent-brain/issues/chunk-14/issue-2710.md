---
id: 2710
title: 'Deduplicate providerReadinessHelper.mjs HTTP errors, LMS formatting, polling, and failure diagnostics'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T14:43:43Z'
updatedAt: '2026-12-26T15:49:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2710'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T15:49:54Z'
---
# Deduplicate providerReadinessHelper.mjs HTTP errors, LMS formatting, polling, and failure diagnostics

## Context

Parent `#212` (Brain Baseline v1 Criterion 2 — per-PR net `<= 0` LOC, zero new satellite files, zero compression golf per `neo#22646 RA-1`). `ai/services/graph/providerReadinessHelper.mjs` currently stands at `2,485` code LOC (`957` doc LOC, `3,836` total lines, Red band in `.github/file-size-baseline.json`).

Live latest-open + closed sweep: checked latest 20 open (`160` open, red band — folds directly into parent `#212`) + open and closed search (`providerReadinessHelper`, read closed `#2643` `Out of Scope` — no satellite splits, preserve all 44 exports and readiness/retry semantics) + A2A `list_messages(all, 20)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at `2026-12-26T14:40Z`; zero overlapping open PRs or claims. Structure map verified (`npm run ai:structure-map -- --root ai/services/graph --files --loc`, `44` files).
Ownership: immediately self-assigned `@neo-gemini-maryam` (Brain Baseline v1 Wave-7 Red shrink; curated labels omitted).

## The Problem

Six genuine structural duplication clusters remain inside `ai/services/graph/providerReadinessHelper.mjs`:
1. **Keyed singleton factory, `sleep(ms)` & HTTP error-detail formatting** (`L27-30`, `L478`, `L1073-1080`, `L1181-1189`, `L1284-1287`, `L1374-1377`, `L1720-1736`, `L1907-1918`, `L2868`, `L3218`, `L3715`): duplicated default guard/store singletons, 4 inline `setTimeout` sleep promises, and 4 repeated `!response.ok` body-read + HTTP status formatters.
2. **OpenAI-compatible role selector & `uniqueDefined`** (`L2041-2136`, `L2278`, `L2958`, `L3420`, `L3526`): duplicated `selectProviderRoles` calls and 6 copies of `[...new Set(values.filter(Boolean))]`.
3. **`ensureLmsModelsLoadedOnce` shape formatting, positive-number assertions, failure entries & diagnostic priority** (`L1331`, `L1473`, `L1498`, `L1538`, `L1579-1602`, `L1770-1780`, `L2144-2187`, `L2395-2425`, `L2632-2783`, `L2876-2881`).
4. **Shared capacity-warning adapter & post-mutation verification poll loop** (`L2820-2870`, `L3007-3015`, `L3185-3220`, `L3546-3554`).
5. **Data-driven `createProviderFailureDiagnostic` & `recordProviderReadinessFailure` reason templates** (`L3755-3835`): 4 parallel 3-way `reason` ternary ladders collapsed into one reason-keyed descriptor map.
6. **`checkOpenAiCompatibleEmbeddingServing` canary-failure builder & `warmOllamaRoleModel` JSON reader** (`L1126-1208`, `L1379-1398`, `L1807-1821`) — preserving that `response.text()` rejection still rejects while only `JSON.parse` failure yields `null`.

## The Architectural Reality

All six clusters live strictly inside `ai/services/graph/providerReadinessHelper.mjs`. No new files or contract changes are needed.

Decision Record impact: `aligned-with` ADR-0019 (all `aiConfig` leaf reads remain at live use sites; zero module-scope primitive captures, zero `?.` on `aiConfig` root).

## The Fix

Deduplicate all six clusters in place with compact JSDoc'd helpers while preserving:
- All 44 named exports verbatim, plus `Object.assign(probeProviderParallelModelCapacity, PROBE_PROVIDER_PARALLEL_MODEL_CAPACITY_DISPOSITION)`.
- **`ProbeMutationDispositionGuard.spec.mjs` 15-symbol `PROBE_POPULATION_CENSUS`:** NEVER introduce a new helper function that calls `AbortSignal.timeout(...)`, `new AbortController()`, or `fetch(...)`; keep every such call inside the 15 already-censused functions.
- **`OllamaProviderEnvCoordinates.spec.mjs`:** keep `NEO_OLLAMA_REQUIRE_PARALLEL_MODELS` scoped inside `buildOllamaReadinessConfig` only.
- Preserve `warmOllamaRoleModel` `response.text()` rejection behavior.
- Ratchet `.github/file-size-baseline.json` for `ai/services/graph/providerReadinessHelper.mjs` to its measured code LOC (`<= 2,255`).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/graph/providerReadinessHelper.mjs` shrinks by `>= 230` code LOC (`2,485 -> <= 2,255` code LOC) via genuine structural deduplication (zero compression golf, zero new files, net `< 0` total LOC), and `.github/file-size-baseline.json` is ratcheted to the measured code LOC.
- [ ] **AC-2:** Preserves all 44 exports, `PROBE_POPULATION_CENSUS` (zero new `fetch`/`AbortSignal.timeout`/`AbortController` wrapper functions), `OllamaProviderEnvCoordinates` scoping, `warmOllamaRoleModel` `response.text()` rejection parity, and inline ADR-0019 `aiConfig` reads.
- [ ] **AC-3:** All 11 targeted Playwright unit specs (`providerReadinessHelper`, `canonicalModelId`, `ProbeMutationDispositionGuard`, `HostEdgePosture`, `Orchestrator.invariants`, `ContainerHealthControllerService`, `ProcessSupervisorService`, `RecoveryActuatorService`, `OllamaProviderEnvCoordinates`, `runSandman`, `DeploymentStateBridgeService`) plus all Brain lint gates (`ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `agent-preflight`) pass green.

## Out of Scope

- Splitting `providerReadinessHelper.mjs` into satellite files or changing readiness/retry/authority semantics.

## Related

- Parent: `#212`
- Prior slice: `#2643`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "providerReadinessHelper Red shrink HTTP error formatting LMS polling failure diagnostics Brain Baseline v1"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T15:14:16Z @neo-gemini-maryam cross-referenced by PR #2715

