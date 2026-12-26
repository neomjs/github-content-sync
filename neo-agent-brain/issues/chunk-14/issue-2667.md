---
id: 2667
title: Deduplicate VectorService.mjs to exit Yellow band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T13:23:55Z'
updatedAt: '2026-12-26T14:24:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2667'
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
closedAt: '2026-12-26T14:24:38Z'
---
# Deduplicate VectorService.mjs to exit Yellow band

## Context
Parent `#212` (Brain Baseline v1 Criterion 1: net-negative repo footprint and per-file size-band burndown without satellite file splits). Live `origin/dev` measurement shows `ai/services/knowledge-base/VectorService.mjs` at `1,548` code LOC (`1,024` doc LOC, `yellow` band `>= 1,500`).

## The Problem
`VectorService.mjs` duplicates undeliverable-evidence reset loops (`4×`), KB `TextEmbeddingService.embedTexts` calls (`2×`), `writeGate.runWrite` collection upsert wrappers (`3×`), singleton retry/poison blocks and `persistIsolationEmbeddings + preEmbeddedIds.add` inside `isolateFirstFailedBatch` (`4×`), shadow-swap result envelopes (`3×`), and twin 6-field returns inside `measureEmbeddingInput`.

## The Architectural Reality
`VectorService.mjs` sits only `49` code LOC above the `1,500` Yellow-band floor (`ai/services/knowledge-base/` via `npm run ai:structure-map -- --root ai/services --files --loc`). In-place module/local deduplication drops it `~125` code LOC (`~1,423` code LOC), exiting the Yellow band cleanly with `~75` LOC margin and zero new files.

Critical invariants to preserve verbatim:
- Exports: `resolveTenantIsolationConfig` + `export default Neo.setupClass(VectorService)`.
- `retry-bound-registry.json`: preserve both `persistCarriedPrefix:a17aac7c` / `#1` retry backoff sleeps (`L1515`, `L1936`) and insert zero function/arrow declarations between `L1490` and `L1936`.
- AST-slicing tests (`coreRowRetirementPlan.spec.mjs`, `coreRowRetirementInputs.spec.mjs`): keep the 8 sliced methods (`expandOversizedEmbeddingChunks`, `splitOversizedEmbeddingChunk`, `createSplitChunkHash`, `splitTextByByteBudget`, `splitLongStringByByteBudget`, `measureEmbeddingInput`, `createTenantAwareChunkId`, `applyTenantStamp`) and `buildOwnedScopeFilter` 100% self-contained (zero calls to new helpers).
- Source-anchor tests (`DestructiveOperationGuard.spec.mjs`, `OllamaProviderEnvCoordinates.spec.mjs`) and ADR-0019 inline `aiConfig`/`mcConfig` reads (zero `process.env`, zero `?.`, zero config threading). Zero `#private` on stubbed seams.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix
In-place deduplication strictly inside `ai/services/knowledge-base/VectorService.mjs` (zero new files), ratcheting `.github/file-size-baseline.json` below `1,500` (`over-target`):
1. Extract module-scope `resetUndeliverableEvidence`, `embedKbTexts`, and `upsertChunkRows` above `class VectorService`, plus shared poison-persistence helper.
2. Inside `isolateFirstFailedBatch`, extract local `persistAndMark` and `retryOrPoisonSingleton`.
3. Extract `buildSwapResult` / `getShadowCollection` in shadow-swap path and collapse twin return literal inside `measureEmbeddingInput` (staying self-contained).

## Acceptance Criteria
- [ ] `ai/services/knowledge-base/VectorService.mjs` drops below `1,500` code LOC (exiting `yellow` band into `over-target`), `.github/file-size-baseline.json` ratchets cleanly, and per-PR total diff is net `<= 0` LOC with zero new files.
- [ ] All exports, `retry-bound-registry.json` hashes, AST-sliced self-contained methods, source-anchor checks, and ADR-0019 inline config reads remain intact.
- [ ] All targeted `VectorService` / KB / retirement / guard Playwright unit specs and all Brain lint gates (`ai:check-file-sizes -- --base origin/dev`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `ai:lint-openapi-service-parity`, `ai:lint-retry-bounds`) pass with zero violations.

## Out of Scope
- Extracting new sibling `.mjs` files or changing embedding/chunking behavior.

## Related
Parent: `#212`

Live latest-open + closed sweep: checked latest 20 open (`159` open, red band — folds directly into parent `#212`) + open and closed search (`VectorService`) + A2A `list_messages(all, 30)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at 2026-12-26T13:19Z; zero overlapping claims or prior exclusions. Structure map verified (`ai/services/knowledge-base/VectorService.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-maryam` (Brain Baseline v1 Wave-5; curated labels omitted).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "VectorService.mjs Yellow band exit file-size-baseline Brain Baseline v1 #212"

## Timeline

- 2026-12-26T13:36:39Z @neo-gemini-maryam cross-referenced by PR #2677

