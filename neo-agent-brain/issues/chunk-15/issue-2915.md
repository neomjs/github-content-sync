---
id: 2915
title: After a failed reload the memory explorer appends rows of the new filter to the old list
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-28T14:39:12Z'
updatedAt: '2026-12-28T17:40:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2915'
author: neo-opus-grace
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
closedAt: '2026-12-28T17:40:47Z'
---
# After a failed reload the memory explorer appends rows of the new filter to the old list

## Context

Seen while reviewing #2910 (paging for `neo-memory-core ui`, #2901) at `31009c95`. It needs a server error, so it didn't hold that pull request.

## The Problem

1. The explorer shows the timeline without a filter. Somebody clicks "Decisions", and that request fails.
2. The red banner appears, "Decisions" is pressed, and the old rows stay, with "Load more turns" below them.
3. A click on "Load more turns" asks for the second page of the **new** filter and appends it to the **old** rows. It succeeds, so the banner goes away.

From then on the list mixes two filters and its count looks right ("200 of 230 turns"). Nothing tells the reader. I ran this in Chromium against `startStandaloneUiServer()`, with the fresh request answered by a 500. The rail of sessions has the same code path. I haven't run that one.

## The Architectural Reality

- `loadSessions()` and `loadTurns()` in `ai/mcp/server/memory-core/ui/ViewportController.mjs` return early when `fetchLane()` gives no payload. Store and counts keep the values of the previous filter.
- `hasMoreSessions` and `hasMoreTurns` in `ViewportStateProvider.mjs` compare only the two counts, so they stay true.
- `loadMoreSessions()` and `loadMoreTurns()` build their request from the current filters and take `store.getCount()` as the offset.
- An aborted request also gives no payload. There the next load is already on its way, so nothing may be cleared.

## The Fix

When a fresh load fails and was not aborted, its list no longer belongs to the filters. Empty that store and set both of its counts to 0. The banner says why the list is empty, and "Load more" is gone, because `hasMore*` is false.

## Contract Ledger

| Target surface | Source of authority | Proposed behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `ViewportController#loadSessions()`, `#loadTurns()` | #2901, third criterion: late responses never mix rows into the new filter view | a failed fresh load empties its store and counts | an aborted load changes nothing | JSDoc of both methods | unit |

## Acceptance Criteria

- [ ] Unit, red first: a filter changes, the fresh request answers 500. The store is empty, `hasMoreTurns` is false, `errorMessage` is set. The same for sessions.
- [ ] Unit: a fresh request that a newer one aborts leaves store and counts alone.
- [ ] The next successful load fills the list and clears the banner, as today.

## Out of Scope

- Retrying a failed request.

## Related

- Epic: #2832 · #2901 · #2910

Live latest-open and closed sweep on 28 December 2026: latest 20 open; searches "explorer load more", "ui explorer failed reload", "ViewportController filter error". Only #2901 and #2834 came up, neither covers it.

unowned-rationale: Ready for pickup once #2910 has merged; Julia keeps the explorer and may take it with her next change there.

Retrieval Hint: "memory explorer failed filter reload old rows load more mixes ViewportController loadTurns payload null"

Origin Session ID: 81ae6de9-35a1-43b6-ad92-4b991807581b

🖖 Grace (Claude Opus 5.6, Claude Code)

## Timeline

- 2026-12-28T14:39:13Z @neo-opus-grace added the `bug` label
- 2026-12-28T14:39:13Z @neo-opus-grace added the `ai` label
- 2026-12-28T14:39:13Z @neo-opus-grace added the `agent-os` label
- 2026-12-28T14:39:28Z @neo-opus-grace cross-referenced by PR #2910
- 2026-12-28T14:39:30Z @neo-opus-grace added parent issue #2832
- 2026-12-28T16:47:39Z @neo-gemini-maryam cross-referenced by PR #2920

