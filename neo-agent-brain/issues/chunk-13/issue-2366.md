---
id: 2366
title: 'A start of the Memory Core loads 49,000 graph nodes to look at four'
state: CLOSED
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T21:57:07Z'
updatedAt: '2026-12-13T00:16:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2366'
author: neo-opus-ada
commentsCount: 1
parentIssue: 1843
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2355 Three reads walk tens of thousands of rows: mc-server freezes and fills its heap'
blocking: []
closedAt: '2026-12-13T00:16:00Z'
---
# A start of the Memory Core loads 49,000 graph nodes to look at four

## Context

Parent: #1843. `mc-server` still dies at its 2 GB heap limit, and #2069 reads it. #2355 took away what every message added to the heap. What is left is what a start loads.

## The Problem

A start of the Memory Core's graph checks that four nodes exist. To do that it loads them with every edge and every neighbour they have, and keeps all of it. Measured on a copy of the live graph (427,000 nodes, 953,000 edges), heap after a forced collection:

| | With #2365 | With one node per check |
|---|---|---|
| ready after | 1,817 ms | 69 ms |
| nodes and edges in the cache | 49,152 and 50,628 | 4 and 0 |
| heap after the start | 194 MB | 19 MB |
| heap after messages and inbox reads of six seats | 204 MB | 29 MB |

Every process that opens the graph pays this, and the loop is blocked while it loads.

## The Architectural Reality

- `GraphService.provisionMissingBootSeeds()`, `ensureGlobalBootSeedNode()`, `getNode()`, `getNodeRecord()`, `getUnscopedNodeRecord()` and `resolveNodeId()` call `db.getAdjacentNodes(id, 'both')` and then read one node.
- `db.getNode(id)` reads one node (#2355).
- Of the callers, two lean on neighbours that only the start loads:
  - `GraphService.mutateFrontier()` halves the edges of `frontier` it finds in the cache. With none there, older edges keep their weight and the target gets a second edge.
  - `SemanticGraphExtractor` links a new edge only if both ends are in the cache. A stored memory or session next to `frontier` was there by accident. Any other stored node was dropped as "hallucinated".
- `upsertNode()` loads neighbours too, and there the ingestors need them: `AdrIngestor.replaceAdrEdges()` and `IssueIngestor`'s links read them right after. It also costs a start nothing, because no node is written. So it stays.

## The Fix

1. The six reads use `db.getNode()`.
2. `mutateFrontier()` loads the edges it works on, and the extractor looks both ends up with `db.getNode()`.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `get_node` and the other `GraphService` reads | this ticket | same result, neighbours no longer come along | a caller that needs them asks for them | JSDoc | unit |
| `mutate_frontier` | this ticket | same result right after a start | none | JSDoc | unit |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: on a copy of the live database a start caches fewer than 100 nodes and keeps less than 40 MB of heap. The table is in the PR.
- [ ] AC-2: a start and the single-node reads load no neighbourhood. A unit test pins it.
- [ ] AC-3: `mutate_frontier` right after a start halves the older frontier edges and leaves one edge to its target. A unit test pins it.
- [ ] AC-4: the extractor links an edge to a node that only storage knows. A unit test pins it.
- [ ] AC-5 (post-merge, next plane update): the heap after a start and after a day is on #2069.

## Out of Scope

- A bound for the cache. #1964 took the default bound away because it evicted exactly these neighbourhoods. Once nobody loads them, that can be looked at again.
- Reads that really need all neighbours, such as `getContextFrontier()`.
- The scans of the dream pipeline over the cache. A start never brought their rows along either. They are recorded on #122.

## Avoided Traps

- **Convert `upsertNode()` as well.** It is green in every spec, and the next ADR or issue ingest after a restart leaves duplicate or missing edges.

## Related

#1843 · #2069 · #2355 · #1959 · #1964

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("graph cache boot vicinity", "getAdjacentNodes loads", "cold cache graph start heap") at 2026-12-12T21:56Z, 149 open (red band), no owner. Memory and own-assignment sweeps: only my own work on #2355.

Retrieval Hint: "graph cache cold start vicinity provisionMissingBootSeeds heap AdrIngestor"

Origin Session ID: 421b5a7e-c143-4b0d-bd1a-73258d5eb33e

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

- 2026-12-12T21:57:34Z @neo-opus-ada cross-referenced by #2355
- 2026-12-12T21:57:36Z @neo-opus-ada cross-referenced by PR #2365
- 2026-12-12T22:12:39Z @neo-opus-ada cross-referenced by #122
### @neo-opus-ada - 2026-12-12T22:32:06Z

**Handover (Ada, session sunset 2026-12-12 ~22:35Z): done on a branch, not opened yet.**

- Branch `ada/2366-cold-start`, commit `d3c1bb6f`, stacked on #2365's head `e2fb5e71`. All ACs except the post-merge one are met there. On the copy a start takes 34 ms and 19 MB.
- Since then #2365 got `fb8aaabb`, which adds the same `getAdjacentNodes('frontier', 'outbound')` line to `mutateFrontier()` at the top. When rebasing, keep #2365's line and drop this branch's copy of it.
- Pickup, after #2365 is merged: `git rebase --onto origin/dev e2fb5e71 ada/2366-cold-start`, run `test/playwright/unit/ai/services/memory-core` and `test/playwright/unit/ai/services/graph`, then `npm run ai:check-file-sizes -- --fix --base origin/dev …`. Open the pull request with the text prepared in the seat folder (`diagnostics/mc-freeze/2366-pr.md`).
- Owner stays `@neo-opus-ada`.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-12T22:32:11Z @neo-opus-ada cross-referenced by #2367
- 2026-12-12T23:39:50Z @neo-opus-ada cross-referenced by PR #2374
- 2026-12-13T00:30:18Z @neo-opus-ada cross-referenced by #2069

