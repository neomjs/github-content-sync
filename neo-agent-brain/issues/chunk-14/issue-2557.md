---
id: 2557
title: readSceneGraph lexicographical edge cap drops all lowercase-ID edges
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-24T19:27:21Z'
updatedAt: '2026-12-24T20:37:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2557'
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
closedAt: '2026-12-24T20:37:20Z'
---
# readSceneGraph lexicographical edge cap drops all lowercase-ID edges

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Design authority: `AGENTS.md §neo_identity_anchor`, `ai/services/fleet/fleetGraphSceneSource.mjs` (*"The node and edge budgets are the graph read's, and its cut keeps the best-connected nodes"*).

During a live read of `get_graph_scene` on `mc-server` (`2026-12-24T19:14Z`, default budget `maxNodes: 250000, maxEdges: 500000`), Fleet Manager's Observatory received **`0 / 500,000` (`0.0000%`) edges originating from any lowercase-ID node**, even though **`82,134 / 250,000` (`32.85%`)** of the nodes in the same scene have lowercase IDs (`27,585` `FILE`, `19,756` `CONCEPT`, `9,446` `ISSUE`, `7,014` `PULL_REQUEST`, `6,047` `CLASS`, `4,018` `DIRECTORY`, `422` `DISCUSSION`).

Every single curated Concept Ontology edge type returned **`0` edges** in the live scene (`EXPLAINED_BY: 0`, `IMPLEMENTED_BY: 0`, `EXEMPLIFIED_BY: 0`, `PARENT_CONCEPT: 0`, `REQUIRES: 0`, `ANALOGOUS_TO: 0`), leaving **`126,318 / 250,000` (`50.53%`)** of the Observatory's nodes artificially `unlinked`.

## The Problem

In `ai/services/memory-core/helpers/sceneColumns.mjs` (`toSceneColumns`, lines 21 and 36 on `dev @ 0eaac97e`), nodes are priority-ranked by degree when truncated (`(degree.get(b.id) ?? 0) - (degree.get(a.id) ?? 0)`), then re-sorted by ID for deterministic output — **but edges are sorted purely lexicographically by UTF-16 code unit (`source\0target\0type`) and sliced directly at `budget.maxEdges`**:

```js
let nodes = [...visible.values()],
    edges = [...links.keys()].sort().map(key => links.get(key));
...
edges = edges.slice(0, budget.maxEdges);
```

Because ASCII uppercase `'A'..'Z'` (65–90) precedes lowercase `'a'..'z'` (97–122), high-volume `MESSAGE:*` fan-out edges (`DELIVERED_TO`, `SENT_TO`, `SENT_BY`, `TAGGED_CONCEPT`) consume **`470,151 / 500,000` (`94.03%`)** of the edge budget. The 500,000-edge guillotine falls midway through `MESSAGE:*` UUIDs, dropping every source ID alphabetically after mid-`'M'` — including **100% of lowercase-ID sources** (`CONCEPT`, `file:*`, `issue-*`, `pr-*`, `discussion-*`) as well as `PULL_REQUEST:*` and `SESSION:*`.

Observed live edge breakdown (`2026-12-24T19:14Z`, `counts: {nodes: 250000, edges: 500000, unlinked: 126318}`, `truncated: {nodes: true, edges: true}`):
- `MESSAGE:*` sources: `470,151` (`94.03%`)
- Other uppercase/digit sources (`GAP:*`, `ISSUE:*`, `CLASS:*`, `ARTIFACT_*`, etc.): `29,849` (`5.97%`)
- Lowercase-ID sources: **`0` (`0.0000%`)**
- Top edge types returned: `DELIVERED_TO` (`240,397`), `SENT_TO` (`70,097`), `SENT_BY` (`70,097`), `TAGGED_CONCEPT` (`65,398`), `DISCOVERED_IN` (`18,822`), `REFERENCES_TICKET` (`13,701`), `IN_REPLY_TO` (`10,333`).

## The Architectural Reality

- **Owner:** `ai/services/memory-core/helpers/sceneColumns.mjs` (`toSceneColumns`), called by `GraphService#readSceneGraph` (`ai/services/memory-core/GraphService.mjs`).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** owning folder is `ai/services/memory-core/helpers`; no new file required.
- **Consumer contract:** `ai/services/fleet/fleetGraphSceneSource.mjs` requires deterministic byte-equal output across identical graph snapshots (`Nodes sort by id and edges by endpoints and type`), accurate `counts.unlinked`, and `truncated.edges` reporting when `edges.length < links.size`.
- **Existing unit test:** `test/playwright/unit/ai/services/memory-core/GraphService.readSceneGraph.spec.mjs` (line 139) currently asserts `"an edge budget cuts the edge list in its order and leaves the nodes whole"`, encoding the raw lexicographical cut.

## The Fix

1. In `ai/services/memory-core/helpers/sceneColumns.mjs` (`toSceneColumns`), when `edges.length > budget.maxEdges`, select which edges to keep using a **deterministic structural priority rank** rather than raw ASCII prefix order, then re-sort the kept edges lexicographically by `source\0target\0type` so output remains byte-deterministic:
   - Tier structural/knowledge edges (e.g., non-ephemeral node kinds / non-`MESSAGE` delivery fan-out, or edges whose endpoints are structural kinds such as `CONCEPT`, `CLASS`, `METHOD`, `FILE`, `ADR`, `ISSUE`, `PULL_REQUEST`, `DISCUSSION`, `GRAVITY_WELL`) ahead of high-fan-out `MESSAGE` routing edges (`DELIVERED_TO`, `SENT_TO`, `SENT_BY`), with deterministic degree + lexicographical tie-breakers within each tier.
   - Mirror the existing node-budget pattern (`sort(priority) -> slice(0, budget.maxEdges) -> sort(byKey)`).
   - Keep `truncated.edges` true whenever any visible edge among kept nodes (or any visible edge overall) was dropped.
2. Update `test/playwright/unit/ai/services/memory-core/GraphService.readSceneGraph.spec.mjs`:
   - Replace/update the raw-order slice expectation at line 139 with explicit tests proving that when `maxEdges` truncates a mixed graph containing high-fan-out `MESSAGE:*` edges and lowercase-ID structural edges (`CONCEPT` / `FILE` / `ISSUE`), structural edges survive the budget cut, output stays lexicographically sorted and byte-deterministic, and `counts.unlinked` + `truncated.edges` stay exact.
3. Verify `fleetGraphSceneSource.mjs#trimToBytes` (secondary 64 MB byte cap) does not re-introduce an equivalent end-of-alphabet wipeout when byte trimming fires, or document/align its cut rule if touched.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `toSceneColumns` (`ai/services/memory-core/helpers/sceneColumns.mjs`) | This ticket + `GraphService#readSceneGraph` | When `edges.length > budget.maxEdges`, prioritize structural/knowledge edges over high-fan-out `MESSAGE` delivery edges using deterministic tie-breakers, then sort kept edges lexicographically | When `edges.length <= budget.maxEdges`, output is identical to today | JSDoc on `toSceneColumns` and `GraphService#readSceneGraph` | Unit tests in `GraphService.readSceneGraph.spec.mjs` |
| `get_graph_scene` (`ai/mcp/server/memory-core/openapi.yaml`) | `GraphService#readSceneGraph` | Wire shape unchanged; under edge truncation, structural edges are preserved before ephemeral message fan-out | `truncated.edges: true` still flags any budget cut | OpenAPI operation description if cut semantics are described | Live post-merge count check inside `mc-server` |

## Decision Record impact

`none` — aligns `toSceneColumns` edge budgeting with the node-budgeting and Observatory intent already declared in `fleetGraphSceneSource.mjs`.

## Acceptance Criteria

- [ ] AC-1: On a synthetic SQLite graph with `MESSAGE:*` fan-out edges (`DELIVERED_TO` / `SENT_TO` / `SENT_BY`) exceeding `maxEdges` alongside lowercase-ID structural edges (`CONCEPT` `PARENT_CONCEPT`/`EXPLAINED_BY`, `FILE`, `ISSUE`), `GraphService.readSceneGraph({maxEdges})` retains the structural edges instead of dropping them by ASCII order (unit test in `GraphService.readSceneGraph.spec.mjs` fails on `dev @ 0eaac97e` and passes with the fix).
- [ ] AC-2: Two consecutive `readSceneGraph` calls over the same truncated graph produce byte-identical `edges`, `counts`, and `truncated` outputs, with kept edges in deterministic lexicographical order.
- [ ] AC-3: `counts.unlinked` and `truncated.edges` remain exact against the returned edges, and RLS isolation (`GraphService.readSceneGraph.spec.mjs`) passes without regression.
- [ ] AC-4 (post-merge): On the deployed `mc-server`, a count check over `get_graph_scene` reports non-zero lowercase-ID source edges and curated Concept Ontology relations (`PARENT_CONCEPT`, `EXPLAINED_BY`, `IMPLEMENTED_BY`).
- [ ] AC-5: Code conforms to `.github/CODING_GUIDELINES.md` and passes `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/memory-core/GraphService.readSceneGraph.spec.mjs test/playwright/unit/ai/services/fleet/fleetGraphSceneSource.spec.mjs`.

## Out of Scope

- Parallel `readSceneGraph` single-flight coalescing (already fixed in `#2547`).
- `get_graph_scene` total wire payload size / stdio JSON-RPC line-length limits (separate transport concern).
- Changing `maxNodes` / `maxEdges` default numerical limits.

## Avoided Traps

- **Case-insensitive lexicographical sort:** still slices by alphabet (`a..m` vs `n..z`) and lets `MESSAGE:*` flood dominate by volume.
- **Unconditionally dropping `MESSAGE` nodes/edges from the scene:** when the graph fits under `maxEdges` (or after structural edges fit), message edges still belong in the scene; truncation should deprioritize them, not silently filter them when budget remains.

## Related

- Adjacent scene-read work: `#2547`, `#625`, `#583`, `#603`, `#604`.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Live latest-open + closed sweep: checked latest 20 of 100+ open (red band; no open owner for edge-budget starvation) + open and closed search (`readSceneGraph OR get_graph_scene`, `#2547` Out of Scope and `#625` read; `#2547` explicitly excludes scene content/size reshaping) at 2026-12-24T19:22Z; A2A sweep: checked newest 30 messages across all read-states, no active claim; Memory Core sweep: `query_raw_memories("readSceneGraph edge truncation maxEdges lexicographical")`, no prior decision; Own assignments: `#1948` (unrelated preset receipt).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "readSceneGraph toSceneColumns maxEdges lexicographical MESSAGE truncation lowercase edges"

## Timeline

- 2026-12-24T19:27:22Z @neo-gemini-maryam added the `bug` label
- 2026-12-24T19:27:22Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-24T19:27:22Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-24T19:27:23Z @neo-gemini-maryam added the `ai` label
- 2026-12-24T19:27:23Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-24T20:04:22Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-24T20:04:25Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-24T20:04:25Z @neo-gemini-maryam removed the `help wanted` label
- 2026-12-24T20:06:13Z @neo-gemini-maryam cross-referenced by PR #2561
- 2026-12-24T20:37:20Z @tobiu referenced in commit `5a43cd6` - "fix(memory-core): prioritize structural edges over MESSAGE fan-out in toSceneColumns (#2557) (#2561)"
- 2026-12-24T20:37:21Z @tobiu closed this issue

