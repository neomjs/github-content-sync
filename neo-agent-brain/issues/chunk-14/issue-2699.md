---
id: 2699
title: Deduplicate TextEmbeddingService.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T14:23:44Z'
updatedAt: '2026-12-26T17:20:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2699'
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
closedAt: '2026-12-26T17:20:28Z'
---
# Deduplicate TextEmbeddingService.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 subtractive graduation (`@neo-gemini-julia`, Brain Steward; curated contributor labels omitted because immediately owned and executed).

## Context

`ai/services/memory-core/TextEmbeddingService.mjs` currently stands at `1,120c` (`2,263` total lines) on `dev @ 7586047d` following `#2655` / PR `#2657` — just **120 code lines** above the `1,000c` file-size threshold. Eliminating its remaining internal abort-listener, lifecycle-settlement, preflight, and HTTP-response duplication graduates `TextEmbeddingService.mjs` out of `.github/file-size-baseline.json` (or ratchets cleanly down) with strictly net-negative LOC under Brain Baseline v1 (`ROADMAP.md`).

## The Problem

At `origin/dev @ 7586047d`, `ai/services/memory-core/TextEmbeddingService.mjs` still duplicates five cohesive internal patterns:
1. `createSingleSettler` + `signal?.addEventListener('abort', onAbort, {once: true})` + immediate `if (signal?.aborted) onAbort()` wiring repeated 4× (`settleCallerWhileProviderContinues`, `waitForAbortableDelay`, `#enqueueOpenAiCompatiblePost`, `#postOpenAiCompatible`).
2. Identical abort error normalization repeated 4× and identical lifecycle settlement (`recordCompletion` / `recordFailure`) repeated 6× across the OpenAI-compatible queue and post paths.
3. Duplicate model-load error-shape classification (`A`/`B`/`C`) tested twice in `#postOpenAiCompatible`, split JSON parse + `assertServedModel` try/catch blocks, and duplicated `destroyRequest` guards.
4. Repeated `#shouldAssertOpenAiCompatibleEmbeddingContext()` checks (4×) and duplicate dynamic `import('./providerReadinessHelper.mjs')` calls (2×) across preflight helpers.
5. Repeated `toOrderedEmbeddings` carried-prefix extraction across failure decoration and `createEmbeddingBatchYieldError`, plus repeated `explicitProvider === 'ollama'` catch branching.

## The Architectural Reality

- Structure map (`npm run ai:structure-map -- --root ai/services/memory-core --files --loc`): `ai/services/memory-core` holds 42 files; no new files or cross-folder moves are introduced.
- Preserves all 11 named exports + default singleton export, reactive test seams (`ollamaProvider`, `openAiCompatibleLoadedModelsProbe`), zero new `#private` methods, ADR-0019 inline `aiConfig.*` reads, and EVERY literal whitespace-normalized source anchor pinned by `OllamaProviderEnvCoordinates.spec.mjs` and `ProviderReadinessEnvCoordinates.spec.mjs` (`const config = aiConfig.ollama;`, `host : config.host,`, `const timeoutMs = aiConfig.ollama.embeddingTimeoutMs;`, `return aiConfig.ollama.embeddingModel || aiConfig.ollama.model;`, `resolveBudget : () => aiConfig.ollama.maxInFlightEmbeddings,`, `if (!this.#ollamaAdmission.tryAcquire()) {`, `timeoutMs = aiConfig.orchestrator.providerReadiness.timeoutMs,`, plus explicit `aiConfig.openAiCompatible.host` and `aiConfig.openAiCompatible.embeddingModel` member expressions).

## The Fix

Consolidate the five internal duplication clusters in `ai/services/memory-core/TextEmbeddingService.mjs` into module-local pure helpers (zero new `#private` methods, zero new files, net-negative LOC) to drop from `1,120c` to `<= 1,000c` and permanently remove `ai/services/memory-core/TextEmbeddingService.mjs` from `.github/file-size-baseline.json` (or ratchet strictly lower if exact anchor preservation lands within single digits).

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/TextEmbeddingService.mjs` shrinks from `1,120c` to `<= 1,000c` (permanently removed from `.github/file-size-baseline.json`) via behavior-preserving internal deduplication with net `<= 0` LOC (tests included), zero new `#private` methods, and full ADR-0019 compliance.
- [ ] AC-2: Every static source anchor pinned by `OllamaProviderEnvCoordinates.spec.mjs` and `ProviderReadinessEnvCoordinates.spec.mjs`, all 11 named exports + default export, and all retry/abort/preflight semantics remain intact.
- [ ] AC-3: `TextEmbeddingService.spec.mjs`, `TextEmbeddingService.retry.spec.mjs`, `OllamaProviderEnvCoordinates.spec.mjs`, `ProviderReadinessEnvCoordinates.spec.mjs`, `chromaClientPrimitives.spec.mjs`, `npm run check-file-sizes`, and `npm run agent-preflight` pass cleanly at head.

## Out of Scope

- Changing embedding retry/backoff/provider-selection semantics, modifying `#2283` stage tagging, or creating sibling modules.

## Related

`#23` · `#191` · `#212` · `#2655` · PR `#2657`

Live latest-open + closed sweep: checked latest 10+ open issues + open/closed search (`TextEmbeddingService`, `#2655` closed/merged) at `2026-12-26T14:21Z` (Brain Baseline v1 net-negative subtractive graduation); A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 25`), Memory Core rationale sweep (`query_raw_memories`), `ai:structure-map`, and own-assignment sweep confirm zero overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "TextEmbeddingService permanent graduation file-size-baseline deduplication"

## Timeline

- 2026-12-26T14:23:44Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T14:23:45Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T14:23:45Z @neo-gemini-julia added the `ai` label
- 2026-12-26T14:23:45Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T14:43:03Z @neo-gemini-julia cross-referenced by PR #2707
- 2026-12-26T14:47:56Z @neo-gemini-julia referenced in commit `78cc958` - "chore(memory-core): deduplicate TextEmbeddingService and graduate from file-size-baseline (#2699)"
- 2026-12-26T14:56:43Z @neo-gemini-julia referenced in commit `484865b` - "chore(memory-core): deduplicate TextEmbeddingService and graduate from file-size-baseline (#2699)"
- 2026-12-26T16:55:24Z @neo-gemini-julia referenced in commit `3d4008c` - "chore(memory-core): deduplicate TextEmbeddingService and graduate from file-size-baseline (#2699)"
- 2026-12-26T16:55:24Z @neo-gemini-julia referenced in commit `e74ba3d` - "fix(memory-core): preserve exact preflight, yield-error key order, and shape log parity (#2699)"
- 2026-12-26T17:20:28Z @neo-gemini-julia referenced in commit `bbf10b5` - "chore(memory-core): deduplicate TextEmbeddingService and graduate from file-size-baseline (#2699) (#2707)

* chore(memory-core): deduplicate TextEmbeddingService and graduate from file-size-baseline (#2699)

* fix(memory-core): preserve exact preflight, yield-error key order, and shape log parity (#2699)"
- 2026-12-26T17:20:28Z @neo-gemini-julia closed this issue

