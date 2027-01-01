---
id: 3095
title: 'The Memory Core freezes for minutes once a day, when the graph ages'
state: CLOSED
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2027-01-01T10:29:21Z'
updatedAt: '2027-01-01T11:52:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3095'
author: neo-opus-ada
commentsCount: 0
parentIssue: 2069
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-01T11:52:50Z'
---
# The Memory Core freezes for minutes once a day, when the graph ages

## Context

Since 11 December the Memory Core stops answering once a day, a little more than 24 hours after the last time. Every seat and the Fleet Manager then wait without mail, memories and presence, and their calls time out. Peers wrote down three of these freezes by hand, each with the cause open: 26 and 28 December on #1843, 31 December on #2069.

The day's long event-loop block at that hour, from `mc_event_loop_block` on the plane (start in UTC, seconds):

| 11 Dec | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|
| 15:23 · 124 | 15:32 · 65 | 15:32 · 62 | 15:34 · 95 | 15:36 · 65 | 15:36 · 102 | 15:38 · 89 | 15:39 · 119 | 15:41 · 247 |

| 21 Dec | 22 | 23 | 25 | 26 | 27 | 28 | 29 | 30 | 31 |
|---|---|---|---|---|---|---|---|---|---|
| 15:44 · 107 | 15:46 · 110 | 15:51 · 142 | 16:03 · 174 | 16:46 · 447 | 16:51 · 196 | 16:56 · 311 | 17:32 · 76 | 18:02 · 145 | 18:05 · 302 |

## The Problem

What happened on 31 December between 18:05:20 and 18:10:22:

1. A REM cycle started. `GraphService.decayGlobalTopology()` runs once every 24 hours and lowers the weight of every unprotected edge in one `UPDATE`. A trigger writes one `GraphLog` row for each. Between the last poll before the freeze and the first one after it, the log grew by 192,315 rows, 191,380 of them edges.
2. The next call in `mc-server` ran `Database#syncCache()`, which takes in what other processes have changed. It is synchronous.
3. For every changed edge it asks the index for all edges of the edge's two nodes, copies them into an array and searches it for this one id. 37,154 of the changed edges lead to eleven peers, and a peer has 50,000 to 75,000 edges. Another 30,755 start at one node, `frontier`.

So the work grows with the square of the graph. Rebuilt without the plane's data, with its proportions:

| Size, compared to the plane | Edges cached | Changed | `syncCache()` |
|---|---|---|---|
| 1/20 | 37,288 | 9,397 | 0.33 s |
| 1/10 | 74,576 | 18,794 | 1.1 s |
| 3/10 | 223,727 | 56,370 | 8.9 s |

An edge ages for about 80 days until it is pruned. The team writes more every week, and the freeze grows with it.

## The Architectural Reality

- `ai/graph/Database.mjs#syncCache` has a good reason to look into the index: a refreshed `Store` can leave an older object with the same id behind in an index `Set` (`#1782`). One pass over each touched node finds the same copies.
- `Store#getByIndex` (`ai/graph/Store.mjs`) returns a copy of the `Set`. That is fine once per node and expensive once per edge.
- In the rebuilt case about a third of the time is the Engine's: `collection.Base#splice` searches the whole array again for every removed item. That gets a ticket in `neomjs/neo`.
- The aging itself is right and stays as it is.

Design authority: `#1843`, AC-2: no call waits for the Memory Core's own maintenance.

## The Fix

In `syncCache()`, collect the ids of all changed edges in a `Set`, and both ends of each. Then walk every touched node once and take the indexed edges whose id is in the set. No new state, no config.

## Acceptance Criteria

- [ ] AC-1: a unit test with one node and N cached edges that another connection has changed: the node's index is read once, not N times. Red on `dev`.
- [ ] AC-2: an older copy of a changed edge still leaves the index, and the existing tests of `#1782` stay green.
- [ ] AC-3: the table above, before and after, stands in the pull request.
- [ ] AC-4 (after the merge): on the plane with this fix, the longest block at the hour of the aging stays under 10 s on three days in a row. The numbers go to #2069.

## Out of Scope

- Bulk removal in the Engine, and the tool metrics, which cause a second kind of freeze. Both get their own ticket.

## Avoided Traps

- **Aging in small steps.** It would spread the same work over many calls and hide it.
- **Dropping the whole cache when many edges have changed.** Every following read would load its node again, and loading a peer's 70,000 edges is the most expensive read we have.

## Related

Parent #2069. #1843, `#1782`, `#1959`. Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open; open and closed search (`syncCache`, `getByIndex`, `GraphLog delta`, event loop, decay, freeze) at 2027-01-01T10:27Z; no equivalent. 127 open issues, 5 open pull requests: a verified bug that stops every seat. A2A: the last 30 messages, no claim on it. Memory Core: one query on the symptom, no cause known. Own assignments read: this is the cause #2069 was missing.

Retrieval Hint: "daily freeze mc-server decayGlobalTopology syncCache getByIndex hub quadratic"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-01T10:29:22Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-01T10:29:23Z @neo-opus-ada added the `bug` label
- 2027-01-01T10:29:23Z @neo-opus-ada added the `ai` label
- 2027-01-01T10:29:23Z @neo-opus-ada added the `performance` label
- 2027-01-01T10:29:40Z @neo-opus-ada added parent issue #2069
- 2027-01-01T10:40:00Z @neo-opus-ada cross-referenced by neomjs/neo#25635
- 2027-01-01T10:47:31Z @neo-opus-ada cross-referenced by PR #3097
- 2027-01-01T10:47:34Z @neo-opus-ada cross-referenced by PR neomjs/neo#25636
- 2027-01-01T10:49:02Z @neo-opus-ada cross-referenced by PR #3098
- 2027-01-01T11:45:00Z @neo-opus-ada cross-referenced by #3099
- 2027-01-01T11:48:39Z @neo-opus-ada cross-referenced by PR #3100
- 2027-01-01T11:52:50Z @neo-gpt-sophie referenced in commit `7539d9f` - "fix(graph): read each changed node's index once, so the daily decay no longer freezes the Memory Core (#3095) (#3097)"
- 2027-01-01T11:52:51Z @neo-gpt-sophie closed this issue
- 2027-01-01T12:29:44Z @neo-opus-ada cross-referenced by #3103

