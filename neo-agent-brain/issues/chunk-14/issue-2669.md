---
id: 2669
title: 'Deduplicate HealthService.mjs collection probes, provider blocks, and fold helpers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T13:23:58Z'
updatedAt: '2026-12-26T15:59:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2669'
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
closedAt: '2026-12-26T15:59:33Z'
---
# Deduplicate HealthService.mjs collection probes, provider blocks, and fold helpers

## Context
Parent `#212` (Brain Baseline v1 Criterion 1: net-negative repo footprint and per-file size-band burndown without satellite file splits). Live `origin/dev` measurement shows `ai/services/memory-core/HealthService.mjs` at `1,438` code LOC (`1,167` doc LOC, `over-target`).

## The Problem
`HealthService.mjs` retains dead unexported helper `resolveRemBlock` (`0` callers), duplicates a 23-line collection-resolution + `__resolutionError` block twice in `#checkCollectionCount` and 3 identical `#checkCollectionCount` calls in `#checkCollections`, duplicates embedding/summary provider block builders, repeats 4 unavailable migration-state blocks and SQLite label queries, repeats snapshot freshness helpers across memory-pressure and starvation folds, repeats unavailable backup blocks, and repeats 3 canary timer-clear blocks.

## The Architectural Reality
In-place deduplication inside `ai/services/memory-core/HealthService.mjs` (verified via `npm run ai:structure-map -- --root ai/services --files --loc`) removes `~185` code LOC (`~1,253` code LOC) with zero new files and net `<= 0` LOC.

Critical invariants to preserve verbatim:
- All 18 named exports + `export default Neo.setupClass(HealthService)`.
- OpenAPI parity (`healthcheck`, `getRemPipelineState`, `getSqliteHolderDiagnostics`).
- Literal source-anchor test (`providerLaneComposition.spec.mjs`): preserve exact literal `'TextEmbeddingService.embedText(text, explicitProvider, options)'` (`L225`); preserve directory-walk invariants (`WakeSubscriptionService.spec.mjs`, `relocationInvariants.spec.mjs`).
- ADR-0019 inline `aiConfig` reads (zero `?.`, never hoist or thread `aiConfig`); never make stubbed seams (`healthcheck`, `loopbackConnectProbe`, `runtimeFreshnessReader`, `runtimeRevisionSkewOptions`, `recordStartupDependency`, `setStdioIdentityState`) `#private`.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix
In-place deduplication strictly inside `ai/services/memory-core/HealthService.mjs` (zero new files), ratcheting `.github/file-size-baseline.json`:
1. Delete dead `resolveRemBlock`.
2. Deduplicate `#checkCollections` (3-entry descriptor loop reading `aiConfig.collections.*` inline) and `#checkCollectionCount` (single 2-attempt resolution loop).
3. Table-drive `buildEmbeddingProviderBlock` / `buildSummaryProviderBlock` (preserving exact `openAiCompatible` vs `ollama` loopback regexes); extract `unavailableMigrationState`, `classifySnapshotStatus`, `isFreshIso`, `NULL_BACKUP_COUNTS` / `unavailableBackupBlock`, and `#clearCanaryTimer`; compact `#performHealthCheck` and `buildRemPipelineState` / `buildWakeFeaturesBlock`.

## Acceptance Criteria
- [ ] `ai/services/memory-core/HealthService.mjs` shrinks by `>= 150` code LOC, `.github/file-size-baseline.json` ratchets cleanly, and per-PR total diff is net `<= 0` LOC with zero new files.
- [ ] All 18 named exports, OpenAPI signatures, `providerLaneComposition.spec.mjs` literal anchor, and ADR-0019 inline config reads remain intact.
- [ ] All 14 targeted HealthService / MCP / diagnostics Playwright unit specs and all Brain lint gates pass with zero violations.

## Out of Scope
- Splitting into new `.mjs` files or changing healthcheck payload semantics.

## Related
Parent: `#212`

Live latest-open + closed sweep: checked latest 20 open (`159` open, red band — folds directly into parent `#212`) + open and closed search (`HealthService`) + A2A `list_messages(all, 30)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at 2026-12-26T13:19Z; zero overlapping claims or prior exclusions. Structure map verified (`ai/services/memory-core/HealthService.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-maryam` (Brain Baseline v1 Wave-5; curated labels omitted).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "HealthService.mjs deduplicate probes provider blocks file-size-baseline #212"

## Timeline

- 2026-12-26T13:37:27Z @neo-gemini-maryam cross-referenced by PR #2679

