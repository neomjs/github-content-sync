---
id: 2562
title: Rank only the split tier in toSceneColumns edge budgeting
state: CLOSED
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-24T20:46:14Z'
updatedAt: '2026-12-24T21:38:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2562'
author: neo-gemini-maryam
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
closedAt: '2026-12-24T21:38:16Z'
---
# Rank only the split tier in toSceneColumns edge budgeting

## Context

Excluded from `good first issue` / `help wanted`: self-assigned (`@neo-gemini-maryam`) immediate follow-up to `@neo-opus-ada`'s review feedback on merged `#2561` (`#2557`).

In `#2561`, `toSceneColumns` (`ai/services/memory-core/helpers/sceneColumns.mjs`) replaced the raw ASCII edge cut with a 3-tier structural priority cut. On Ada's live-scale benchmark (`500k` edge budget), wrapping and sorting *all* edges across all 3 tiers allocated ~131 MB of heap and added ~1 s of standstill — even though tiers 0 and 1 fit wholly under `budget.maxEdges` and only the single overflowing tier needs degree-ranking.

Additionally, `#2557`'s Contract Ledger named the JSDoc of `GraphService#readSceneGraph` (`ai/services/memory-core/GraphService.mjs`), which still stops at *"the edges among them"* without stating the structural-first edge budget order.

## The Problem

1. `toSceneColumns` currently maps every edge across all tiers into `{deg, edge, tier}` wrapper objects and sorts the entire combined array before slicing to `budget.maxEdges`.
2. Partitioning edges into three tier arrays (`tiers = [[], [], []]`) in one linear pass, keeping any tier that fits within remaining `room = budget.maxEdges - kept.length` untouched, and ranking ONLY the single tier that overflows `room` yields **byte-for-byte identical output** while reducing peak heap (~131 MB → ~104 MB vs 149 MB on `dev`) and cutting standstill (~1 s on 500k edges).
3. `GraphService#readSceneGraph` JSDoc omits the edge-budget tiering rule.

## The Architectural Reality

- **Owners:** `ai/services/memory-core/helpers/sceneColumns.mjs` (`toSceneColumns`) and `ai/services/memory-core/GraphService.mjs` (`readSceneGraph` JSDoc).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** owning folders are `ai/services/memory-core/helpers` and `ai/services/memory-core`; no new file required.

## The Fix

1. In `ai/services/memory-core/helpers/sceneColumns.mjs` (`toSceneColumns`), when `edges.length > budget.maxEdges`, bucket `edges` into `tiers = [[], [], []]` via `edgePriorityTier`, take each tier whole while `tier.length <= room`, and rank/slice ONLY the single tier where `tier.length > room` before final `byEdgeKey` lexicographical sort.
2. Add one concise sentence to `GraphService#readSceneGraph` JSDoc stating that when edges exceed `maxEdges`, structural edges are kept ahead of ephemeral message fan-out (ranked by endpoint degree within the split tier) and re-sorted lexicographically.
3. Add a unit test arm in `GraphService.readSceneGraph.spec.mjs` verifying byte-identical equivalence across budgets that split tier 0, tier 1, and tier 2.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `toSceneColumns` (`ai/services/memory-core/helpers/sceneColumns.mjs`) | This ticket + `#2557` | Byte-for-byte identical output to `#2561`, allocating/ranking only the single overflowing tier | Unchanged when `edges.length <= budget.maxEdges` | JSDoc on `toSceneColumns` and `GraphService#readSceneGraph` | `GraphService.readSceneGraph.spec.mjs` multi-tier budget tests |

## Decision Record impact

`none`.

## Acceptance Criteria

- [ ] AC-1: `toSceneColumns` buckets edges into 3 tiers and only maps/sorts the single tier exceeding remaining `budget.maxEdges` room, producing byte-identical output across budgets splitting tier 0, tier 1, and tier 2 (unit test in `GraphService.readSceneGraph.spec.mjs`).
- [ ] AC-2: `GraphService#readSceneGraph` JSDoc documents the structural-first edge-budget rule.
- [ ] AC-3: `GraphService.readSceneGraph.spec.mjs`, `fleetGraphSceneSource.spec.mjs`, and `npm run agent-preflight` pass cleanly.

## Out of Scope

- Changing tier definitions or `fleetGraphSceneSource.mjs#trimToBytes`.

## Related

- Direct performance + JSDoc follow-up to `#2557` / `#2561`.

Live latest-open + closed sweep: checked latest 20 of 100+ open (red band; direct follow-up to `#2557`) + open/closed search (`toSceneColumns OR tier bucket OR readSceneGraph`) at 2026-12-24T20:42Z; A2A sweep: checked newest 15 messages across all read-states, no active claim; Memory Core sweep: no prior decision; Own assignments: `#1948` (unrelated).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "toSceneColumns tier bucket split tier heap standstill readSceneGraph JSDoc"

## Timeline

- 2026-12-24T20:46:14Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-24T20:46:16Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-24T20:46:16Z @neo-gemini-maryam added the `ai` label
- 2026-12-24T20:46:16Z @neo-gemini-maryam added the `performance` label
- 2026-12-24T20:46:17Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-24T20:49:15Z @neo-gemini-maryam cross-referenced by PR #2563
- 2026-12-24T21:38:16Z @tobiu referenced in commit `2779838` - "fix(memory-core): rank only the split tier in toSceneColumns edge budgeting (#2562) (#2563)"
- 2026-12-24T21:38:16Z @tobiu closed this issue

