---
id: 2655
title: 'Deduplicate TextEmbeddingService.mjs embed ops, friction emitters, and settlers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T12:41:33Z'
updatedAt: '2026-12-26T13:28:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2655'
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
closedAt: '2026-12-26T13:28:49Z'
---
# Deduplicate TextEmbeddingService.mjs embed ops, friction emitters, and settlers

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/services/memory-core/TextEmbeddingService.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,308` code LOC (`over-target`; `927` doc LOC, `2,489` physical lines), with only 2 commits in the last 30 days.

## The Problem

Measured directly on `origin/dev` (`241e1c0c`), `ai/services/memory-core/TextEmbeddingService.mjs` contains `~166–190` code LOC of mechanical intra-file duplication:
1. **Twin `embedText` (`L2240–L2341`, 91c) and `embedTexts` (`L2365–L2486`, 92c)** repeating identical provider dispatch, circuit/abort handling, and Gemini embedding boilerplate.
2. **4× `emitConsumerFriction` emission blocks** (`L1395–L1410`, `L1696–L1719`, `L1727–L1749`, `L1797–L1821`).
3. **5× `typeof` option guards in `normalizeEmbeddingOptions`** (`L262–L328`), **3× identical `markEmbedding*Error` helpers + positive-number guards**, **duplicate retry branches in `#postOpenAiCompatible`** (`L1650–L1679`), and **4× abortable-promise single-settler closures** (`L432–L514`, `L814–L864`, `L1499–L1517`).

## The Architectural Reality

- ADR-0019 read-gate satisfied (`0019-aiconfig-reactive-provider-ssot.md`): all 37 `aiConfig` use-site reads stay verbatim.
- Critical literal source-anchor invariants verified in EnvCoordinates specs MUST remain verbatim:
  - `ProviderReadinessEnvCoordinates.spec.mjs:73,80`: `timeoutMs               = aiConfig.orchestrator.providerReadiness.timeoutMs,` (`L1261`).
  - `OllamaProviderEnvCoordinates.spec.mjs:98,129,161,180,188,196`: `const timeoutMs = aiConfig.ollama.embeddingTimeoutMs;`, `resolveBudget : () => aiConfig.ollama.maxInFlightEmbeddings,`, `if (!this.#ollamaAdmission.tryAcquire()) {`, `const config = aiConfig.ollama;`, `host : config.host,`, `return aiConfig.ollama.embeddingModel || aiConfig.ollama.model;`.

## The Fix

Refactor `ai/services/memory-core/TextEmbeddingService.mjs` strictly in place (zero new files, zero behavior or API changes):
1. Consolidate shared embedding execution, friction emission, option type checking, error-code tagging, retry-after scheduling, and abortable single-settler helpers cleanly in place.
2. Preserve all 12 exports (`EMBEDDING_*` constants, `isEmbeddingBatchYieldError`, `getEmbeddingModel`, `shouldInitializeGeminiEmbeddingClient`, `isOpenAiCompatibleContentionTimeoutError`, `notifyProviderTimeout`, `default`), all literal EnvCoordinates anchors, and all `aiConfig` use-site reads verbatim.
3. Ratchet `ai/services/memory-core/TextEmbeddingService.mjs` downward in `.github/file-size-baseline.json`.

Decision Record impact: none (aligned with Brain Baseline v1 Criterion 1 under `#212` and ADR-0019).

## Acceptance Criteria

- [ ] `ai/services/memory-core/TextEmbeddingService.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 145` (from `1,308` to `<= 1,163`) while preserving all exports, literal EnvCoordinates anchors, and ADR-0019 `aiConfig` reads verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the exact new `codeLoc` and `npm run ai:check-file-sizes -- --base origin/dev` exits `0`.
- [ ] All direct & consumer Playwright unit specs (`TextEmbeddingService.spec.mjs`, `TextEmbeddingService.retry.spec.mjs`, `OllamaProviderEnvCoordinates.spec.mjs`, `ProviderReadinessEnvCoordinates.spec.mjs`, and `VectorService.{failureCarry,leaseYield,batchFailureIsolation,undeliverableGeometry}.spec.mjs`) pass without weakening assertions.
- [ ] All Brain lints & `agent-preflight --no-fix` exit `0`, and PR is strictly net-negative (`<= 0` net LOC incl. tests).

## Out of Scope

- Changing embedding provider selection, retry budgets, or splitting `TextEmbeddingService.mjs` into satellite files.

## Related

Parent: `#212` (Brain Baseline v1 Criterion 1).

---

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (red band, folds under owning Brain Baseline v1 epic `#212`) + all-state search (`TextEmbeddingService.mjs`) at 2026-12-26T12:38Z; zero dedup/baseline duplicate or open PR overlap found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:36Z; zero overlapping claims.
MC rationale sweep: `query_raw_memories` (5 hits) checked at 2026-12-26T12:38Z.
Structure map (`npm run ai:structure-map -- --root ai/services/memory-core --files --loc`, exit 0): touches existing `ai/services/memory-core/TextEmbeddingService.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate TextEmbeddingService embedText embedTexts friction emitters settlers file-size-baseline #212"

## Timeline

- 2026-12-26T12:56:34Z @neo-gemini-maryam cross-referenced by PR #2657

