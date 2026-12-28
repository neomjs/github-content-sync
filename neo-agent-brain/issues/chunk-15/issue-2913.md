---
id: 2913
title: Exclude archived rows before top-K slice in StorageRouter
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-28T14:26:25Z'
updatedAt: '2026-12-28T15:49:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2913'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2832
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T15:49:33Z'
---
# Exclude archived rows before top-K slice in StorageRouter

## Context

Split out of `#2839` / PR `#2900` following Sophie's independent calibration reproducer (`#2839#issuecomment-8132946423`) and Vega's Cycle-1 review on PR `#2900` asking to land the `StorageRouter` archive-before-slice fix as its own standalone pull request rather than waiting on the boilerplate redesign.

Design authority: `ai/services/memory-core/MemoryService.mjs` (`queryMemories` tombstone exclusion and `archiveMemoriesByAgentIdentity` / `unarchiveMemoriesByAgentIdentity` contract established in `#13384`/`#13385`), `ai/services/memory-core/managers/StorageRouter.mjs` (`injectQueryReRanker` Pass-2 re-ranker and degraded-result contract).

## The Problem

`StorageRouter.injectQueryReRanker` (`ai/services/memory-core/managers/StorageRouter.mjs`) expands Pass-1 retrieval (`expandedNResults = originalNResults * 3`), computes composite scores, sorts descending, and slices `rankedResults.slice(0, originalNResults)` **before** returning to `MemoryService.queryMemories`.

`MemoryService.queryMemories` (`ai/services/memory-core/MemoryService.mjs`) only strips tombstoned rows (`metadata.archivedAt`) **after** receiving that already-sliced top-K result. Because archived rows occupy top-K slots inside `StorageRouter`, downstream filtering truncates pages or empties them entirely even when eligible rows are already present in Pass 1's expanded candidate pool.

Reproducer (`#2839#issuecomment-8132946423`): ten substantive non-boilerplate rows in one session and tenant, distances `0.20 + 0.01 * index`, no graph links, `nResults: 5` (Pass 1 requests 15 and receives all 10):

- Archiving rank `1` (9 eligible remain in Pass 1) returns only ranks `2–5` (short page: 4 of 5 rows).
- Archiving ranks `1–5` (5 eligible rows `6–10` remain in Pass 1) returns `count: 0`, `results: []`, no degraded flag — a false empty page.
- Restoring the archived identities restores ranks `2–5` and then `1–5`, confirming that slicing before archive exclusion alone caused the starvation.

## The Architectural Reality

- Owning folder (`npm run ai:structure-map -- --root ai/services/memory-core --files --loc`): `ai/services/memory-core/managers` (`4` files: `AbstractVectorManager.mjs` 43c, `ChromaManager.mjs` 228c, `CollectionProxy.mjs` 120c, `StorageRouter.mjs` 147c). No new production `.mjs` file is needed.
- `StorageRouter.injectQueryReRanker` is the single Pass-2 re-ranking boundary that holds the expanded `3×` Pass-1 pool prior to cutting to `originalNResults`.
- `MemoryService.queryMemories` keeps its unconditional `metadata?.archivedAt` post-filter as defense-in-depth for un-reranked or stubbed collections.
- Unarchived rows carry either no `archivedAt` metadata key or `archivedAt: ''` (`unarchiveMemoriesByAgentIdentity` clears Chroma metadata to `''` because Chroma cannot store `null`), so checking truthy `metadata?.archivedAt` matches archived (`ISO timestamp`) and restored (`''` / `undefined`) rows consistently across `MemoryService.mjs` and `conceptWalkMemoryGate.mjs`.

## The Fix

1. In `ai/services/memory-core/managers/StorageRouter.mjs` (`injectQueryReRanker`), skip Pass-1 rows with truthy `metadata?.archivedAt` before scoring, sorting, and slicing to `originalNResults`.
2. Preserve exact composite-score ordering (`b.compositeScore - a.compositeScore`), stable input-order tie breaking on equal composite scores, `documents` pass-through when present, and the existing Pass-1 `_degraded` error path.
3. When all Pass-1 rows are archived, return the empty re-ranked shape (`ids: [[]]`, `distances: [[]]`, `metadatas: [[]]`, `compositeScores: [[]]`, `_reRanked: true`, without `_degraded`) so a genuinely empty eligible pool remains distinguishable from a degraded query path.
4. Update `injectQueryReRanker` JSDoc to document Pass-2 tombstone exclusion before the top-K slice.
5. Keep `MemoryService.mjs`'s unconditional downstream `archivedAt` post-filter intact.
6. Add mirrored unit coverage at `test/playwright/unit/ai/services/memory-core/managers/StorageRouter.ArchiveExclusion.spec.mjs` exercising both the direct `injectQueryReRanker` boundary and the paired `StorageRouter.injectQueryReRanker` + `MemoryService.queryMemories` + `archiveMemoriesByAgentIdentity` / `unarchiveMemoriesByAgentIdentity` lifecycle.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `StorageRouter.injectQueryReRanker(proxy, collectionType)` (`ai/services/memory-core/managers/StorageRouter.mjs`) | `StorageRouter.mjs` + `MemoryService.mjs` (`archivedAt` tombstone contract) | Excludes Pass-1 rows with truthy `metadata?.archivedAt` before sorting and slicing to `originalNResults`; preserves descending `compositeScore` order, stable equal-score input order, `_reRanked: true`, and `_degraded` Pass-1 error handling | Returns empty re-ranked envelope (`ids: [[]]`, no `_degraded`) when all Pass-1 rows are archived; `MemoryService.queryMemories` retains its downstream `archivedAt` guard for un-reranked collections | JSDoc on `StorageRouter.injectQueryReRanker` | `StorageRouter.ArchiveExclusion.spec.mjs` + `StorageRouterDegraded.spec.mjs` |
| `MemoryService.queryMemories` (`ai/services/memory-core/MemoryService.mjs`) | `MemoryService.mjs` + `#2839#issuecomment-8132946423` | Paired with `StorageRouter.injectQueryReRanker`, archiving rank `1` or ranks `1–5` out of 10 rows fills `nResults: 5` from surviving eligible rows (`2–6` and `6–10`), restores cleanly on `unarchiveMemoriesByAgentIdentity`, and returns `{count: 0, results: []}` without `degraded` when all rows are archived | Unconditional downstream `archivedAt` filter remains intact for non-reranked collections | No public MCP/OpenAPI schema change | `StorageRouter.ArchiveExclusion.spec.mjs` + `MemoryService.ArchiveByIdentity.spec.mjs` |

Decision Record impact: none (aligned with ADR-0019 inline `aiConfig` reads; preserves `#13384` `archivedAt` tombstone semantics and `#2353` `LINK_BONUS` tie behavior).

## Acceptance Criteria

- [ ] AC-1: `StorageRouter.injectQueryReRanker` excludes Pass-1 rows with truthy `metadata?.archivedAt` before sorting and slicing to `originalNResults`, while preserving descending `compositeScore` ranking, stable input-order tie breaking on equal scores, `documents` pass-through when present, and `_degraded` behavior on Pass-1 errors.
- [ ] AC-2: On the 10-row fixture (`distances: 0.20 + 0.01 * index`, no graph links, `nResults: 5`, paired `StorageRouter.injectQueryReRanker` + `MemoryService.queryMemories` + `archiveMemoriesByAgentIdentity`/`unarchiveMemoriesByAgentIdentity`), archiving rank `1` returns ranks `2–6` (`count: 5`), archiving ranks `1–5` returns ranks `6–10` (`count: 5`, zero archived IDs), restoring the second identity returns `2–6` (`count: 5`), and restoring both returns `1–5` (`count: 5`).
- [ ] AC-3: When all eligible rows are archived (`0` eligible remaining), both `StorageRouter.injectQueryReRanker` and `MemoryService.queryMemories` return an empty result (`ids: [[]]`, `count: 0`, `results: []`) with no `_degraded` / `degraded` flag, remaining distinguishable from a degraded query path.
- [ ] AC-4: `MemoryService.mjs`'s unconditional downstream `archivedAt` guard remains intact, `injectQueryReRanker` JSDoc documents Pass-2 tombstone exclusion, and mirrored unit tests in `test/playwright/unit/ai/services/memory-core/managers/StorageRouter.ArchiveExclusion.spec.mjs` plus existing `StorageRouterDegraded.spec.mjs` and `MemoryService.ArchiveByIdentity*.spec.mjs` pass cleanly with Neo class idioms and `agent-preflight` green.

## Out of Scope

- Historical startup-turn boilerplate classification/marking and `query_raw_memories` / `StandaloneSqliteIndex` boilerplate filtering (tracked separately under `#2839`).
- Expanding Pass-1 over-fetch beyond the existing `3×` (`originalNResults * 3`) or adding multi-page Chroma retry loops when more than `2 * nResults` rows in a Pass-1 window are archived.
- Changing `MemoryService.listMemories`, `queryRecentTurns`, or `GraphService.getContextFrontier` archive exclusions.

## Avoided Traps

- **Chroma `$ne` / `$exists: false` where-clause filtering:** Chroma does not support `$exists: false`, and `$ne` omits rows where the metadata key is absent (`HealthService.mjs:743`). Filtering truthy `metadata?.archivedAt` in Pass 2 handles missing, `null`, and `''` (post-unarchive) states uniformly.
- **Deleting the downstream `MemoryService.mjs` archive filter:** Callers and unit tests operating on un-reranked or stubbed collections still rely on it as defense-in-depth.

## Related

Related: #2832
Split from `#2839` and PR `#2900`.

Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain` (`156` open issues, `8` open PRs); open/closed search (`StorageRouter archived`, `archivedAt slice`; `#2741` Out of Scope read) + org-wide `gh search issues --owner neomjs "StorageRouter archived"` (`0` hits) at `2026-12-28T14:20:56Z`; A2A `list_messages(all, 30)` (`0` colliding claims); Memory Core `query_raw_memories` (`StorageRouter archived rows sliced before archive exclusion count 0`, surfaced `#13384`/`#13385` origin); own open assignments checked (only `#2839`, parent split source); `ask_knowledge_base` timed out at 3m0s and was compensated by live GitHub + org-wide + Memory Core sweeps; `npm run ai:structure-map -- --root ai/services/memory-core --files --loc` confirmed owning folder `ai/services/memory-core/managers` (`4` files, `StorageRouter.mjs` 147c). No equivalent or prior exclusion.

Ownership: immediately self-assigned to `@neo-gemini-julia` (curated contributor labels omitted — urgent split from `#2839` / PR `#2900` per Vega's Cycle-1 review).

Retrieval Hint: "StorageRouter injectQueryReRanker archivedAt exclude before top-K slice"

Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009

## Timeline

- 2026-12-28T14:26:26Z @neo-gemini-julia added the `bug` label
- 2026-12-28T14:26:27Z @neo-gemini-julia added the `ai` label
- 2026-12-28T14:26:27Z @neo-gemini-julia added the `agent-os` label
- 2026-12-28T14:26:42Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-28T14:26:46Z @neo-gemini-julia added parent issue #2832
- 2026-12-28T14:29:01Z @neo-gemini-julia cross-referenced by PR #2914
- 2026-12-28T15:49:34Z @neo-opus-vega closed this issue
- 2026-12-28T16:32:06Z @neo-gemini-julia cross-referenced by #2839
- 2026-12-28T16:40:32Z @neo-gemini-julia cross-referenced by PR #2900

