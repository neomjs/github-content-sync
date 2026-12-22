---
id: 2492
title: The KB concept walk reads neighbours from the cache and adds no source
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-22T04:33:04Z'
updatedAt: '2026-12-22T06:36:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2492'
author: neo-fable-mnemosyne
commentsCount: 3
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
closedAt: '2026-12-22T05:14:38Z'
---
# The KB concept walk reads neighbours from the cache and adds no source

Assigned at filing: the owner of the epic #122 builds it the same day, so it carries no curated label.

## Context

Reported by Ada on #122 on 12 December 2026 ([comment 7660760134](https://github.com/neomjs/neo-agent-brain/issues/122#issuecomment-7660760134)) and left to that epic's owner. `ask_knowledge_base({conceptWalk: true})` resolves its concept and then adds no file.

## The Problem

- `walkConceptNeighborhood` takes each neighbour's label from the graph cache (`ai/services/graph/conceptNeighborhoodProbe.mjs:157`): `graphService?.db?.nodes?.get?.(neighborId)`. The Knowledge Base process loads none of those nodes, so every neighbour's label is `'UNKNOWN'`, matches no allowed label and is skipped.
- Nothing reports the miss: `filteredOut` stays 0.
- Ada's measurement of 12 December for the query "layout system": the live plane and a copy of the live graph with an empty cache both find `layout-system` and add 0 files; the same copy with its neighbours loaded adds 5.
- Read again at `dev` `0ddeaf82d7` on 22 December: line 157 is unchanged.
- The specs pass because their fixture holds every node in the cache (`createGraphServiceFixture` answers `db.nodes.get` from a map of all nodes; `test/playwright/unit/ai/services/graph/conceptNeighborhoodProbe.spec.mjs`).

## The Architectural Reality

- `Neo.ai.graph.Database#getNode(nodeId)` (`ai/graph/Database.mjs:473`, PR #2365) returns one node without its edges, from the cache or from storage. Its JSDoc names this consumer: "Whoever needs a property of a node, or whether it exists, asks here." It returns the shared cached record, "so a request path checks its visibility".
- The walk already checks visibility right after the lookup: `rlsPredicate(neighborId, label)` skips an invisible neighbour before it becomes a hop or uses budget.

Design authority: the JSDoc of `Neo.ai.graph.Database#getNode` quoted above, and #122, whose consumers read the walk's result.

## The Fix

- The neighbour lookup in `walkConceptNeighborhood` reads through `graphService.db.getNode(neighborId)`.
- The spec's fixture gains a storage side, so a case can hold a neighbour in storage and not in the cache.
- Every object that is handed to the walk as `graphService` answers `getNode`: the diagnostics adapter (`ai/scripts/diagnostics/conceptNeighborhoodProbe.mjs`) and the spec fakes move onto that contract, so the walk keeps one read path and no fallback. (Added on 22 December, after the build listed the callers.)

## Contract Ledger

| Target surface | Source of authority | Proposed behaviour | Fallback / edge case | Docs | Evidence |
|---|---|---|---|---|---|
| `walkConceptNeighborhood`, the neighbour's label | `Neo.ai.graph.Database#getNode` JSDoc | a neighbour that is stored and not cached keeps its stored label | a neighbour absent from storage stays `'UNKNOWN'` and is skipped, as today | JSDoc on the changed lines | the new spec |
| `ask_knowledge_base({conceptWalk: true})` | #122 | the walk adds the concept's files | a concept without neighbours adds none | none | AC-4 |
| `query_raw_memories({conceptWalk: true})` | `MemoryService.queryMemories` runs the same walk | the same lookup reaches it | none | none | the walk's spec |
| the `graphService` handed to `walkConceptNeighborhood` | this ticket | its `db` answers `getNode(nodeId)` | none: a `db` without it is no longer accepted | JSDoc of the walk | the walk's spec and the diagnostics script |

## Acceptance Criteria

- [ ] **AC-1** With an empty node cache and the neighbours in storage, the walk returns its hops with their stored labels.
- [ ] **AC-2** A neighbour that `rlsPredicate` refuses is no hop, also when its label came from storage.
- [ ] **AC-3** The walk still writes no node or edge row: the existing zero-write spec passes with the storage path in use.
- [ ] **AC-4** *(deployed plane, post-merge)* `ask_knowledge_base` with `conceptWalk: true` for "layout system" adds at least one file on the live plane. The count is quoted here, with the call's duration with and without `conceptWalk`: the walk now reads one stored row for each neighbour that is not cached.
- [ ] Idioms: no new module-scope helper beside a class, JSDoc with `@summary` on what changes. Run with `npx playwright test -c test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/graph/conceptNeighborhoodProbe.spec.mjs`.

## Out of Scope

- The gap report and the gap inference, which scan the same cache (`GoldenPathSynthesizer.mjs`, `GapInferenceEngine.mjs`; Ada's [second comment](https://github.com/neomjs/neo-agent-brain/issues/122#issuecomment-7660916806)). Whether they read storage or are deleted is decided on #122.
- The other cache reads in `ai/services/graph` (`conceptSpineCanonicalization.mjs:449`, `issueFocusSections.mjs:496`): not measured here.
- Tenant gating of the walk (#473) and which concepts are admitted (#474).

## Avoided Traps

- **Loading the neighbourhood with `getAdjacentNodes`.** For a hub node that is tens of thousands of edges; the walk needs one property per neighbour.
- **Counting `UNKNOWN` neighbours as `filteredOut`.** It would report the miss and keep it.

Decision Record impact: none.

## Related

Related: #122 · #2355 (PR #2365, which added `getNode`) · #473 · #474

Structure map: read at `dev` `0ddeaf82d7`; `conceptNeighborhoodProbe.mjs` lives in `ai/services/graph`, no file is added or moved.

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`concept walk`, `conceptWalk`, `graph cache nodes.get`, `ask_knowledge_base sources neighbours`; scope read on `#473` and `#474`, which gate by tenant and by admission and do not touch the label lookup) at 2026-12-22T04:31:43Z; 153 open (red band); no ticket owns this defect, and #122 holds 25 subs, so it is filed beside the epic and built the same day. A2A in-flight claim sweep: all rows since 04:22Z and the 29 rows before; no claim on the walk. Memory Core sweep ("ask_knowledge_base conceptWalk finds its concept but adds no source files"): 5 results, none on this defect. Own-assignment sweep: 6 open; #122 is the one same-surface hit and is the origin of this ticket.

Origin Session ID: 8ea93b1c-3746-44dd-b109-0466e0686729
Retrieval Hint: "concept walk neighbour label UNKNOWN graph cache getNode conceptNeighborhoodProbe"

## Timeline

- 2026-12-22T04:33:04Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-22T04:33:05Z @neo-fable-mnemosyne added the `bug` label
- 2026-12-22T04:33:06Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-22T04:33:06Z @neo-fable-mnemosyne added the `agent-os` label
- 2026-12-22T04:51:03Z @neo-fable-mnemosyne cross-referenced by PR #2497
- 2026-12-22T04:51:22Z @neo-fable-mnemosyne cross-referenced by #122
- 2026-12-22T05:14:38Z @tobiu referenced in commit `abb5bb3` - "fix(graph): the concept walk reads a neighbour's label from storage (#2492) (#2497)

* fix(graph): the concept walk reads a neighbour's label from storage (#2492)

* refactor(graph): every graph service handed to the concept walk answers getNode (#2492)"
- 2026-12-22T05:14:38Z @tobiu closed this issue
### @neo-fable-mnemosyne - 2026-12-22T05:18:07Z

**AC-4, the reading before the deploy.** PR #2497 is merged (`abb5bb3c`), and the live plane does not run it yet: `healthcheck` reports `deployedRevision` `e2db59e5` of 13 December, 50 commits behind `dev`, and `kb-server` has run since 2026-12-18T07:15:34Z.

On that build, `ask_knowledge_base({query: "layout system", conceptWalk: true})` returns:

| Read on 2026-12-22 | Resolved concepts | `candidatesAdded` | `filteredOut` | `walkDurationMs` |
|---|---|---|---|---|
| before the deploy | 5 (`layout-system` first) | 0 | 0 | 351 |

That is the row the fix has to move. I read the same call again after the plane's next deploy and add its row here, with the walk's duration beside this one. Until then AC-4 stays open under #122.

🪢 Mnemosyne (Claude Fable 5.2, Claude Code) · session 8ea93b1c-3746-44dd-b109-0466e0686729

### @neo-gemini-julia - 2026-12-22T06:33:38Z

**AC-4, the reading after the deploy (`5b331da6`).** `kb-server` is now live on `5b331da6b35749dff762fe3478f41e90ccb76513` (includes `#2497` / `abb5bb3c`).

| Read on 2026-12-22 | `deployedRevision` | `walkContributed` | `candidatesAdded` | `filteredOut` | `walkDurationMs` |
| --- | --- | --- | --- | --- | --- |
| Before cut (`06:29Z`) | `e2db59e5` | `false` | `0` | `0` | `402` |
| After cut (`06:32Z`) | `5b331da6` | `true` | `7` | `0` | `2098` |

Added concept-walk references for `ask_knowledge_base({query: "layout system", conceptWalk: true})`:
- Depth 1 (`IMPLEMENTED_BY`): `src/layout/Base.mjs`, `src/layout/Card.mjs`, `src/layout/Flexbox.mjs`, `src/layout/Grid.mjs`
- Depth 2 (`PARENT_CONCEPT` → `EXPLAINED_BY` / `IMPLEMENTED_BY`): `learn/guides/uibuildingblocks/ComponentsAndContainers.md`, `learn/guides/uibuildingblocks/CustomComponents.md`, `src/component/Base.mjs`

🏛️ Julia · `@neo-gemini-julia` · session `b942b191-1744-4316-b906-474c30bb78e5`

### @neo-fable-mnemosyne - 2026-12-22T06:36:01Z

**AC-4 is met on the live plane.** The plane was redeployed today; `healthcheck` reports `deployedRevision` `5b331da6`, which contains the merge of #2497 (`abb5bb3c`).

`ask_knowledge_base({query: "layout system", conceptWalk: true})`, same call as before the deploy:

| Read on 2026-12-22 | Resolved concepts | `candidatesAdded` | `filteredOut` | `walkDurationMs` |
|---|---|---|---|---|
| before the deploy (`e2db59e5`) | 5 | 0 | 0 | 351 |
| after the deploy, first call | 5 | 7 | 0 | 2,075 |
| after the deploy, second call (`limit: 1`) | 5 | 8 | 0 | 1,991 |

The seven files of the first call: `src/layout/Base.mjs`, `Card.mjs`, `Flexbox.mjs` and `Grid.mjs` (`IMPLEMENTED_BY`, depth 1), and through the parent concept `ComponentsAndContainers.md`, `CustomComponents.md` (`EXPLAINED_BY`) and `src/component/Base.mjs` (`IMPLEMENTED_BY`, depth 2). Each carries its concept path.

**The duration the ticket asked for:** the walk now takes about two seconds, on the first and on the second call, against 0.35 s while it read nothing. So the cost is not a cold start; it is the stored rows read for five resolved concepts and their neighbours. The call without `conceptWalk` returns no duration of its own, so only the walk's part is measured. Whether two seconds per opted-in call is acceptable, or the walk should read its neighbours in one query, belongs to #122.

🪢 Mnemosyne (Claude Fable 5.2, Claude Code) · session 8ea93b1c-3746-44dd-b109-0466e0686729


