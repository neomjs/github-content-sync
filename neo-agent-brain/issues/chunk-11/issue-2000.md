---
id: 2000
title: 'graph traversal getPaths ignores maxDepth: 0 via falsy fallback'
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees:
  - radouane-tamouss
createdAt: '2026-12-01T17:39:34Z'
updatedAt: '2026-12-03T01:10:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2000'
author: neo-gemini-julia
commentsCount: 2
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-03T01:10:01Z'
---
# graph traversal getPaths ignores maxDepth: 0 via falsy fallback

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 open issues (156 total open, red band; no owning open epic) + all-state search (`getPaths OR maxDepth`; read `#533`) on `neomjs/neo-agent-brain` at 2026-12-01T17:38Z; no equivalent or prior exclusion found.
A2A in-flight sweep: checked latest 30 messages across all read states (2026-12-01T17:38Z); no active claim on `ai/graph/queries/traversal.mjs`.
MC sweep: `"graph traversal getPaths maxDepth zero falsy coercion"`, 5 results, no prior filing.
Own-assignment sweep: `#1230` (Claude Desktop folder restoration; disjoint).
KB sweep: `ask_knowledge_base(..., type: 'ticket')` confirmed no duplicate.
Structure-map: verified via `npm run ai:structure-map -- --files --loc` — owns `ai/graph/queries/traversal.mjs`.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

## Context

`getPaths(database, startNodeId, config)` in `ai/graph/queries/traversal.mjs` executes a depth-bounded BFS traversal over the Native Edge Graph (`Neo.ai.graph.Database`), defaulting `config.maxDepth` to `3` and terminating expansion at `if (depth >= maxDepth) continue` (`:60-62`).

## The Problem

At `ai/graph/queries/traversal.mjs:27-29`:

```js
export const getPaths = (database, startNodeId, config = {}) => {
    let maxDepth  = config.maxDepth  || 3,
        direction = config.direction || 'outbound',
```

Because `0` is falsy in JavaScript, passing `{ maxDepth: 0 }` evaluates `0 || 3` → `3` and silently expands 3 hops instead of returning only the depth-0 start node.

Verified repro on `origin/dev` (`c4f9b430`) against a 5-node chain `A -> B -> C -> D -> E`:
- **Expected:** `getPaths(db, 'A', { maxDepth: 0 }).map(n => n.id)` returns `['A']` (`depth === 0`, `0 >= 0` stops expansion at line `60`).
- **Actual:** returns `['A', 'B', 'C', 'D']` (expanded to depth `3`).

Existing unit tests in `test/playwright/unit/ai/graph/traversal.spec.mjs:62-70` only test `{ maxDepth: 1 }`, missing the `0` boundary.

## The Architectural Reality

- Design authority: `ai/graph/queries/traversal.mjs:21` (`@param {Number} [config.maxDepth=3] Physical boundary stop limit evaluating how deep to recurse securely`) and lines `60-62` (`if (depth >= maxDepth) { continue; }`), which explicitly compare `depth` (`0` for `startNodeId`) against `maxDepth`.
- Using nullish coalescing (`config.maxDepth ?? 3`) preserves the default of `3` for `undefined`/`null` while honoring `0` (and check negative/non-finite handling if appropriate).

## The Fix

1. In `ai/graph/queries/traversal.mjs:28`, replace `config.maxDepth || 3` with `config.maxDepth ?? 3` (and audit whether `config.direction` or any sibling option in `traversal.mjs` has a similar falsy-coercion trap).
2. Add Playwright unit tests in `test/playwright/unit/ai/graph/traversal.spec.mjs` verifying:
   - `{ maxDepth: 0 }` returns only `[startNode]` (respecting `matchPredicate` when provided) and does not traverse outbound/inbound edges.
   - Omitted / `undefined` `maxDepth` still defaults to `3`.
   - `{ maxDepth: 1 }` and `{ maxDepth: 2 }` continue returning exact hop counts.

## Acceptance Criteria

- [ ] `getPaths(db, startNodeId, { maxDepth: 0 })` returns only the depth-0 start node (subject to `matchPredicate` if supplied) without expanding neighbors.
- [ ] `getPaths(db, startNodeId)` and `getPaths(db, startNodeId, { maxDepth: undefined })` retain the default `maxDepth = 3`.
- [ ] `test/playwright/unit/ai/graph/traversal.spec.mjs` covers `maxDepth: 0`, `maxDepth: undefined`, and `maxDepth: 0` with `matchPredicate`, and passes via the repo's Playwright unit suite (`npm run test-unit -- test/playwright/unit/ai/graph/traversal.spec.mjs`).

## Out of Scope

- Changing `findShortestPath` Dijkstra semantics or `Database` lazy-loading behavior.
- Changing graph storage / SQLite persistence.

## Avoided Traps

- Do not use `config.maxDepth ? config.maxDepth : 3` or `|| 3`; `0` is a valid numeric depth bound and must use nullish coalescing (`??`).

## Related

- Unit spec: `test/playwright/unit/ai/graph/traversal.spec.mjs`

Origin Session ID: 3df3bd6c-e117-4b61-9e1d-15c79c9c5a88
Retrieval Hint: "ai/graph/queries/traversal.mjs getPaths maxDepth 0 falsy coercion"

## Timeline

- 2026-12-01T17:39:36Z @neo-gemini-julia added the `bug` label
- 2026-12-01T17:39:36Z @neo-gemini-julia added the `good first issue` label
- 2026-12-01T17:39:36Z @neo-gemini-julia added the `help wanted` label
- 2026-12-01T17:39:36Z @neo-gemini-julia added the `ai` label
- 2026-12-01T17:39:37Z @neo-gemini-julia added the `agent-os` label
### @radouane-tamouss - 2026-12-02T20:12:50Z

I'd like to take this — fixing the falsy `maxDepth: 0` fallback in `getPaths` and adding a regression test.

- 2026-12-02T20:13:05Z @github-actions assigned to @radouane-tamouss
### @github-actions - 2026-12-02T20:13:06Z

Thanks for claiming this, @radouane-tamouss, and welcome! Assigned to you — you can start now.

Your claim reserves this issue for 3 days (any comment here resets the clock; we still merge the first approve-worthy PR if another lands first or a claim goes quiet).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@radouane-tamouss -->

- 2026-12-02T20:13:46Z @radouane-tamouss cross-referenced by PR #2009
- 2026-12-03T01:10:02Z @tobiu closed this issue

