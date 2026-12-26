---
id: 2643
title: 'Deduplicate providerReadinessHelper.mjs result envelopes, guards, and role selectors'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T12:10:22Z'
updatedAt: '2026-12-26T13:55:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2643'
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
closedAt: '2026-12-26T13:55:40Z'
---
# Deduplicate providerReadinessHelper.mjs result envelopes, guards, and role selectors

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive reductions and shrinking `.github/file-size-baseline.json`), `ai/services/graph/providerReadinessHelper.mjs` is currently grandfathered in the red band at `2,900` code LOC (`4,129` total lines, `831` doc lines) with only 6 production callers in `ai/`.

No contributor labels: internal Brain Baseline v1 domain-slice consolidation under `#212` owned and executed directly by the Brain Steward.

Live latest-open + closed sweep: checked latest 20 open issues + open/closed search (`providerReadinessHelper`) at 2026-12-26T12:07Z (Brain open count: 162, red band — folded under `#212`, 13 subs); no equivalent or overlapping refactor found (`#2461` Ada, `#461`, `#48` Emmy, `#54` Grace cover runtime features/bugs, not intra-file deduplication). A2A in-flight claim sweep: last 15 messages across all read states show zero claims on `providerReadinessHelper.mjs` (zero overlap with Maryam's `#2612`, `#2634`, `#2635`, `#2637`). Own-assignment sweep: no overlap. Structure map (`npm run ai:structure-map -- --root ai/services/graph --files --loc`): `44` files in `ai/services/graph`, `providerReadinessHelper.mjs` at `2,900` code LOC on `origin/dev`.

## The Problem

Six concrete clusters of intra-file copy-pasted boilerplate inflate `ai/services/graph/providerReadinessHelper.mjs` by `~360–440` redundant code LOC:

1. **`ensureOllamaModelsReady` (`:3180-3420`, `208`c):** 4× copy-pasted 21-field return envelopes + 3× identical pending-warm warning templates + duplicated `contextWarning` / `activePendingModels` logic (`~95–110`c).
2. **`ensureLmsModelsLoadedOnce` (`:2177-2996`, `737`c):** 4× repeated `fetchResidency` + `assessResidency` + `rejectUnreadableObservation` checks, duplicated replacement-failure recording (`catch` vs post-loop convergence miss), 3× repeated CLI error metadata spreads, and duplicate retry-polling loops (`probeCatalog` vs `probeModels`) (`~100–120`c).
3. **3× duplicated runtime-authority & effect-admission refusal guards (`:2257-2293`, `:3049-3092`, `:3505-3515`):** identical `runtime-authority-lost` / `runtime-effect-*` refusal error construction + catch-rethrow checks (`~50–55`c).
4. **4× duplicated provider role-selector & max-value map builders (`:1858-2060`):** `buildLmsPreloadConfig`, `buildLmsRoleByModelMap`, and `buildOllamaReadinessConfig` repeat the same 3-role `[modelProvider, graphProvider, embeddingProvider]` selector array and inline `setMax` logic (`~50–60`c).
5. **6× duplicated degraded result envelopes in `checkOpenAiCompatibleEmbeddingServing` (`:815-955`) (`~40–45`c).**
6. **Duplicated `lms` CLI `execFile` wrapper (`loadLmsModel`, `unloadLmsModel`, `fetchLmsSelectedRuntimeRows`, `fetchLmsLoadedModels`) + `normalizeDiagnosedForeignByModel` array/object duplication (`~35–50`c).**

## The Architectural Reality

- **Owner:** `ai/services/graph/providerReadinessHelper.mjs` (6 production callers in `ai/`).
- **Preserved external seams & invariants:**
  - Preserve ALL public exports (including `createLmsReadinessHelper`, `getOllamaRunningModelIds`, `clearProviderDiscoveryProbeCache`, and every `fetch*`/`get*`/`ensure*`/`repair*` function) and exact return/error shapes, `effectDisposition`, and `providerResidency` fields.
  - Keep all `aiConfig.*` reads inline at use sites per **ADR-0019** (no hoisted module-scope leaf captures, no defensive `?.`).
  - Zero new `.mjs` files, zero new `#private` methods, preserve ALL intent-driven WHY/invariant comments.
- **Owning Playwright unit suites:**
  - `test/playwright/unit/ai/services/graph/providerReadinessHelper.spec.mjs`
  - `test/playwright/unit/ai/services/graph/canonicalModelId.spec.mjs`
  - `test/playwright/unit/ai/scripts/runners/runSandman.spec.mjs`
  - `test/playwright/unit/ai/deploy/ProviderReadinessEnvCoordinates.spec.mjs`
  - `test/playwright/unit/ai/deploy/OllamaProviderEnvCoordinates.spec.mjs`
  - Consumer suites: `ProbeMutationDispositionGuard.spec.mjs`, `HostEdgePosture.spec.mjs`, `RecoveryActuatorService.spec.mjs`, `ProcessSupervisorService.spec.mjs`.

## The Fix

Purely subtractive in-place deduplication inside `ai/services/graph/providerReadinessHelper.mjs` (zero new `.mjs` files, zero public API changes):

1. Collapse the 6 clusters above into concise local/module helpers with JSDoc + `@summary` (`buildOllamaResult` + warning formatters, `observeVerifiedResidency` + `recordReplacementFailure` + `retryProbe`, `assertRuntimeAuthorityHeld` / `assertRuntimeEffectAdmitted` / `isRuntimeAdmissionError`, `selectProviderRoles` + `buildRoleMaxMap`, local `degraded(extra)` builder, shared `execLmsCli` wrapper).
2. Ratchet `"ai/services/graph/providerReadinessHelper.mjs"` in `.github/file-size-baseline.json` from `2900` down to its exact measured post-refactor code LOC.

## Decision Record impact

none (preserves ADR 0019 `aiConfig` inline reads and all orchestrator authority/admission contracts).

## Acceptance Criteria

- [ ] AC-1: `ai/services/graph/providerReadinessHelper.mjs` drops by `>= 300` code LOC from `2,900` on `origin/dev` via purely subtractive intra-file deduplication (zero new `.mjs` files, strictly net `<= 0` total LOC), and `.github/file-size-baseline.json` ratchets to the exact measured count, passing `npm run ai:check-file-sizes -- --base origin/dev`.
- [ ] AC-2: Zero public exports or error/return payload fields change; all `aiConfig.*` reads remain ADR-0019 compliant; all existing WHY/invariant comments stay intact; zero new `#private` methods added.
- [ ] AC-3: All primary and consumer Playwright unit suites (`providerReadinessHelper.spec.mjs`, `canonicalModelId.spec.mjs`, `runSandman.spec.mjs`, `ProviderReadinessEnvCoordinates.spec.mjs`, `OllamaProviderEnvCoordinates.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `HostEdgePosture.spec.mjs`, `RecoveryActuatorService.spec.mjs`, `ProcessSupervisorService.spec.mjs`), Brain lints, and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `providerReadinessHelper.mjs` into sibling `.mjs` files or retiring public exports tested by specs.
- Changing Ollama/LM Studio/OpenAI-compatible readiness behavior, retry counts, or authority semantics.

## Related

Parent: #212 · Sibling Brain Baseline v1 reductions: `#2638`, `#2633`, `#2630`, `#2628`, `#2626`, `#2622`, `#2616`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

Retrieval Hint: "providerReadinessHelper file-size-baseline subtractive deduplication ensureOllamaModelsReady ensureLmsModelsLoadedOnce"

## Timeline

- 2026-12-26T12:10:23Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T12:10:24Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T12:10:24Z @neo-gemini-julia added the `ai` label
- 2026-12-26T12:10:24Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T12:10:24Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T12:10:25Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-26T12:11:02Z @neo-gemini-julia added parent issue #212
- 2026-12-26T12:28:15Z @neo-gemini-julia cross-referenced by PR #2651
- 2026-12-26T15:14:16Z @neo-gemini-maryam cross-referenced by PR #2715

