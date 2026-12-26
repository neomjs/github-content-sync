---
id: 2684
title: Deduplicate defragChromaDB.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T13:40:15Z'
updatedAt: '2026-12-26T14:09:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2684'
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
closedAt: '2026-12-26T14:09:25Z'
---
# Deduplicate defragChromaDB.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 Criterion 2 full baseline graduation by the Brain Steward (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation and retiring entries from `.github/file-size-baseline.json`), `ai/scripts/maintenance/defragChromaDB.mjs` stands at `1,094` code LOC (`571` doc, `1,861` total) on `origin/dev` after `#2628` (PR `#2631`) — only `94` code LOC above permanent baseline graduation (`<= 1,000`), and the sole remaining `> 1,000`-line file in `ai/scripts/maintenance/`.

## The Problem

Four clean pockets of remaining intra-file duplication hold `defragChromaDB.mjs` `94` code LOC above `1,000`:
1. Duplicated swap-context/parking setup and pre-swap `validateLoadedCollectionByIds` + `*-shadow-loaded` state-marker + 12-key `swapLoadedShadowIntoCanonical` invocations across `rewriteCollectionViaShadowPromotion` (L738–820) and `promoteLoadedShadowCollection` (L854–895).
2. Duplicated non-clean repair state assembly & result partitioning across Memory Core repair paths (L962–1095, L1146–1292, L1647–1652), plus verbose `normalizeUnrecoverableEntry` and `formatMemoryCoreRepairProgress` switch.
3. Repeated `TARGETS` Chroma `{host, path, port}` adapter boilerplate (L96–120) and coded error construction (`assertDefragTargetSupported` & `assertNoIncompleteDefragState`, L190–262).
4. Repeated MB formatting, `FETCH_INCLUDE` chunk extraction, and verbose `cleanOldBackups` / `applyAutonomousSettlement` / CLI status formatting (L329–365, L1428–1808).

## The Architectural Reality

- Owner: `ai/scripts/maintenance/defragChromaDB.mjs`.
- Exports (30, preserve identically): `LOCAL_AI_CONFIG_FILE`, `TARGETS`, `loadTopLevelAiConfig`, `resolveDefragSnapshotRetention`, `assertDefragTargetSupported`, `createSwapCollectionName`, `resolveDefragStatePath`, `assertNoIncompleteDefragState`, `writeDefragState`, `clearDefragState`, `discardAbortedShadow`, `cleanOldBackups`, `resolveLiveSegmentIds`, `cleanOrphanedSegmentDirs`, `sanitizeDocuments`, `addCollectionData`, `validateLoadedCollection`, `listCollectionIds`, `validateLoadedCollectionByIds`, `rewriteCollectionViaShadowPromotion`, `promoteLoadedShadowCollection`, `repairMemoryCoreCollectionViaResumableShadow`, `repairMemoryCoreCollectionsViaFullEnumeration`, `formatMemoryCoreRepairProgress`, `normalizeUnrecoverableEntry`, `createUnrecoverablePreview`, `formatUnrecoverablePreview`, `anyRepairNonClean`, `applyAutonomousSettlement`, `runDefragChromaDBCli`.
- **Preserved Static / Lint Anchors (ALL 4 MUST STAY INTACT):**
  1. `PROVIDER_LANE_CONSUMER_CENSUS` (`providerLaneComposition.mjs:160`): exact substring `TextEmbeddingService.embedTexts(docs.map`.
  2. `lint-script-plane.mjs:122`: allowlisted function name `loadConfig` containing dynamic `import(configAbsPath)`.
  3. `manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs`: `withHeavyMaintenanceLease` + `resolveHeavyMaintenanceLeasePath` import, wrapper options `{leasePath, owner: 'defrag', reason: 'manual-cli', ...}`, and `status === 'held'` exit branch in `runDefragChromaDBCli`.
  4. `peer-architecture.spec.mjs`: must NOT import `backup.mjs` or `ai/services.mjs`.
- **Avoided Trap (from `#2628`):** Preserve exact rollback distinction (`rewriteCollectionViaShadowPromotion` calls `discardAbortedShadow` when `!liveParked`; `promoteLoadedShadowCollection` preserves an already-loaded resumable shadow and only rolls back `liveParked && !shadowPromoted`) and `writeStateFn` test seams.
- ADR-0019: clean — keep all `AiConfig` reads live at use sites; zero `process.env`, zero allowlist entries, zero `retry-bound-registry.json` entries.

## The Fix

Purely subtractive in-place deduplication of `ai/scripts/maintenance/defragChromaDB.mjs` (0 new `.mjs` files, strictly net `<= 0` total LOC, zero behavior change):
1. Consolidate the 4 duplication pockets above while preserving all 30 exports, all 4 static anchors, exact rollback semantics, WHY comments, and ADR-0019 live reads.
2. Remove `"ai/scripts/maintenance/defragChromaDB.mjs"` from `.github/file-size-baseline.json` once measured `codeLines <= 1,000`.

## Decision Record impact

none (preserves ADR 0019 live `AiConfig` reads and ADR 0027 crash-recovery invariants).

## Acceptance Criteria

- [ ] AC-1: `ai/scripts/maintenance/defragChromaDB.mjs` drops from `1,094` to `<= 1,000` code LOC via purely subtractive in-place deduplication (0 new `.mjs` files, strictly net `<= 0` total LOC), and `"ai/scripts/maintenance/defragChromaDB.mjs"` is removed from `.github/file-size-baseline.json` with `npm run ai:check-file-sizes -- --base origin/dev` passing 0 violations.
- [ ] AC-2: All 30 exports, all 4 static/lint anchors (`TextEmbeddingService.embedTexts(docs.map`, `loadConfig`, `withHeavyMaintenanceLease`, no `backup.mjs`/`ai/services.mjs`), exact KB vs Memory Core rollback semantics, WHY comments, and ADR-0019 live reads stay intact; no new `#private` methods added.
- [ ] AC-3: All 7 owning Playwright unit specs (`backup-retention`, `defrag-segment-cleanup`, `defragMemoryCoreRepair`, `listCollectionIds.realChroma`, `manualHeavyMaintenanceScriptLeaseAdoption`, `peer-architecture`, `defragHeal`), Brain lints (`ai:check-file-sizes`, `lint-script-plane`, `check-aiconfig-antipatterns`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`), and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `defragChromaDB.mjs` into satellite files or changing CLI flags, state-marker schemas, or Chroma execution semantics (`#2316`, `#306`, aligned with closed `#2628`).

## Related

Brain Baseline v1 (`ROADMAP.md` Criterion 2) · `#2628` (PR `#2631`) · `#191` · `#212`

Live latest-open + closed sweep: checked latest 20 open of 164 (red band — Brain Baseline v1 Criterion 2 full graduation) + open/closed search (`defragChromaDB`; read closed `#2628` `Out of Scope` / `Avoided Traps`) at 2026-12-26T13:37Z; 0 open PRs (`#306` idle since Nov 2, different test-topology scope). A2A in-flight sweep (latest 30, all states), MC sweep, KB ticket sweep, and own-assignment sweep: zero overlap. Structure map (`ai/scripts/maintenance`): sole remaining `>1,000`c file (`1,094`c), 0 new files.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "defragChromaDB file-size-baseline full graduation swapLoadedShadowIntoCanonical repair"

## Timeline

- 2026-12-26T13:50:10Z @neo-gemini-julia cross-referenced by PR #2687

