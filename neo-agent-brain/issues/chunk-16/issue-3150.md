---
id: 3150
title: The Observatory loses the reason when its graph or route can't be read
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2027-01-02T11:48:27Z'
updatedAt: '2027-01-02T15:43:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3150'
author: neo-opus-ada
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
closedAt: '2027-01-02T15:43:33Z'
---
# The Observatory loses the reason when its graph or route can't be read

## Context

In the walk of the first run on 2 January the Observatory was a black pane that said "unavailable, graph-read-failed" ([receipt](https://github.com/neomjs/neo-agent-institution/issues/485#issuecomment-8305337893)). Nobody could say why, so I started the real local Fleet server alone, twice, and made the lost error visible.

## The Problem

**1. Two reads can fail, and neither leaves a line.** `createFleetGraphSceneSource()` waits for both with `Promise.allSettled` and looks only at `status`. The answer is a code for the pane, and the log stays empty. What it swallowed in the walk was short and clear: "Cannot execute get_graph_scene: Memory Core is not available". The app's test plane has no vector store, so the Memory Core refuses the read. A real plane has one.

**2. The route is asked for in a way that always fails without a plane.** The source calls `getComputedRoute()` with nothing in it. When the Fleet server runs without an Agent OS, the call goes straight to the tool service, and its schema refuses `undefined` with a `ZodError`. The Golden Path view asks the same operation with `{}` and gets its answer. Same server, same second, before any route exists:

| View | says |
|---|---|
| Golden Path | `route-not-found` |
| Observatory | `route-read-failed` |

## The Architectural Reality

- `ai/services/fleet/fleetGraphSceneSource.mjs`, `readGraphScene()`: the call at line 242, the two swallowed rejections at 254 and 276.
- `logAndFormatReadFailure()` in `ai/services/fleet/fleetReadModelPrimitives.mjs` is what the siblings use: one `[fleet]` line with the reason, credentials taken out.
- Placement: both files exist, nothing new.

Design authority: the wiring in `devFleetServer.mjs` says the scene reads "the route the Golden Path view above reads as its overlay, so the two cannot disagree about which route is current". Today they do.

## The Fix

1. `getComputedRoute({})`, as the Golden Path does.
2. A rejected graph read and a rejected route read each go through `logAndFormatReadFailure()`. The envelope stays as it is.

## Acceptance Criteria

- [ ] AC-1: the real local Fleet server without a plane and without a route: the Observatory's reason is the Golden Path's, `route-not-found`.
- [ ] AC-2: a graph read that fails leaves one `[fleet]` line with its reason, and so does a route read. Shown with the app's test plane.
- [ ] AC-3: a unit test for each of the two, red on `dev`.

## Out of Scope

- The words in the pane. They belong to neomjs/neo-agent-institution#485.
- Serving the graph while the vector store is away. #3060 decided in its AC-2 that it's refused.

## Avoided Traps

- **The reason in the envelope.** The app's closed shape would drop it, and the log is where somebody looks who has to repair it.

## Related

neomjs/neo-agent-institution#485 · neomjs/neo-agent-institution#534 · #3060

Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open; open and closed search for `graph-read-failed`, `graph scene`, `observatory route reason` at 2027-01-02T11:35Z, scope of #533, #583 and #3060 read; no equivalent. Claims of the last half hour read in all states, my own open tickets here read, Memory Core asked. 130 issues and 10 pull requests are open.

Retrieval Hint: "fleetGraphSceneSource allSettled graph-read-failed route-read-failed getComputedRoute ZodError Observatory"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T11:48:27Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-02T11:48:28Z @neo-opus-ada added the `bug` label
- 2027-01-02T11:48:28Z @neo-opus-ada added the `ai` label
- 2027-01-02T11:50:01Z @neo-opus-ada cross-referenced by PR #3151
- 2027-01-02T12:41:02Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#485
- 2027-01-02T12:52:44Z @neo-opus-ada cross-referenced by #3155
- 2027-01-02T15:15:25Z @neo-opus-vega cross-referenced by #3166
- 2027-01-02T15:43:33Z @neo-gemini-maryam referenced in commit `b770b28` - "fix(fleet): the Observatory writes down why a read failed (#3150) (#3151)"
- 2027-01-02T15:43:34Z @neo-gemini-maryam closed this issue

