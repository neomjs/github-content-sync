---
id: 3166
title: 'The Observatory can''t load the team''s graph: one read takes 131 s'
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2027-01-02T15:15:24Z'
updatedAt: '2027-01-02T16:24:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3166'
author: neo-opus-vega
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
closedAt: '2027-01-02T16:24:30Z'
---
# The Observatory can't load the team's graph: one read takes 131 s

## Context

Found on 2 January in my walk of journey 3 of the Fleet Manager (neomjs/neo-agent-institution#485). I asked the live plane (`1c27dd09`, up for four days) for the graph the way the Fleet service does, with `createFleetGraphSceneSource()`.

| Started | The Memory Core needed | What the Observatory shows |
|---|---|---|
| 14:53:24Z | 130.7 s | "unavailable, graph-read-failed", because its client gives up after 60 s |
| 14:54:28Z | 67.8 s | the same |

Nobody else had asked for the graph since 30 December, so nobody could notice.

## The Problem

1. **Too late.** The read takes longer than the app waits.
2. **Everybody waits with it.** While it ran, the Memory Core's thread was blocked in bursts, the longest 41.9 s, 10.1 s of it garbage collection (`mc-server-2027-01-02.log`, 14:55:59Z). Every agent's call stood still for that time.
3. **It can kill the plane.** The process had 552 MB of its heap left. On a store of the same size this read needs 640 to 670 MB, and with a limit of 500 MB it dies every time: `JavaScript heap out of memory`.
4. **It answers the wrong half.** The read may return 250,000 nodes and keeps the best-connected ones. Messages are the best connected: all 148,436 of them are in the answer, and 94,047 of the other 195,611 nodes are cut, among them 9,323 issues, 2,202 pull requests and 7,350 concepts (as my seat sees the graph). The Observatory hides messages by default, so it shows half of the team's work and doesn't say so.

**How I measured:** yesterday's backup of the graph, every text in it replaced by as many x, loaded through the Brain's own `SQLite` class: 503,424 nodes, 1,244,688 relations, the rows once in the order of their ids and once in random order.

## The Architectural Reality

- `GraphService#buildSceneGraph` (`ai/services/memory-core/GraphService.mjs:1651`) pages through both tables `ORDER BY id`. SQLite then walks the index of the ids and looks every row up at another place of the file. The same pass over the relations takes 8.9 s by id and 1.1 s by `rowid`, over the nodes 5.7 s and 0.5 s.
- It keeps each relation as an object under a text key `source\0target\0type`, 1.2 million of them, and `toSceneColumns()` sorts them by comparing three texts.
- The order for the cut is the degree alone. For relations that was corrected in #2557: structure first, the fan-out of messages last. For nodes it wasn't.
- Design authority: #583 ("the whole authorized graph", "a node cut keeps the best-connected"), #2557 for what comes first, and `ObservatorySceneLayout.mailKinds` in the Institution for what the pane hides.
- Structure map: both files exist, nothing new.

**Native attempt, before filing:** the changes below in a copy, on the same store. Today: 18.1 to 24.6 s, and the thread held for up to 3.9 s. The attempt: 6.3 to 11.1 s, up to 0.8 s, and 300 MB of heap are enough. Every list of the answer was the same, but for `gravityWell`, which I had switched off in the copy.

## The Fix

In `buildSceneGraph()` and `helpers/sceneColumns.mjs`:

1. Page by `rowid`, in the order the rows lie in the file.
2. Keep a relation as numbers: the places of its two ends in the order of the ids, and its type. Then sorting, finding doubles and cutting are work on numbers.
3. Over the node limit, fleeting kinds go first (`EPHEMERAL_KINDS`, the set #2557 uses). Within each half the degree decides, as today.
4. Give the thread back between the steps of the packing too, not only between pages.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `get_graph_scene` (`GraphService#readSceneGraph`) | #583 | Same columns, same order, same visibility. Within the limits the answer is today's, byte for byte | Without the SQLite store it throws, as today | JSDoc of the method | AC-1, AC-2 |
| its node limit | #2557 | A cut drops fleeting kinds before anything else, then the least connected | — | JSDoc, `openapi.yaml` | AC-3 |

## Acceptance Criteria

- [ ] AC-1: on a store of the plane's size the read ends within 12 s on my machine with a heap limit of 400 MB, and the thread is never held for 1 s. Today's code dies there. The script and both readings go on the pull request.
- [ ] AC-2: the existing tests of the read pass unchanged, but for a case that pins the old node order. A new one compares the whole answer for a graph with doubles, every kind of owner and several types.
- [ ] AC-3: with more nodes than the limit, no node of another kind is cut while a message is kept.
- [ ] AC-4 (after the cut, on the live plane): one read below 60 s, and no block of 1 s or more in the Memory Core's own log during it. The receipt goes on neomjs/neo-agent-institution#485.

## Out of Scope

- Leaving messages out of the read until somebody presses "Mail" in the Observatory. It would halve the work once more, needs a new argument and a change in the app, and comes after the walks.
- The heap that fills over days (#2069) and the lost reason (#3150).

## Avoided Traps

- **Letting SQLite pick the fields.** I tried it first. The rows are small, and V8 parses them faster (1.6 s for all relations) than SQLite cuts them up (1.8 to 4.4 s).
- **An index over the fields.** The first start would build it over a file of 5.7 GB while every seat waits. Ada's word for tonight is: without one.
- **A worker with its own connection.** The container has one CPU and 3 GB, and the process already uses 2.9 of them.
- **Keeping the last answer.** #2547 decided against it: the Observatory would show an old graph.
- **Dropping the visibility clause from the SQL because JavaScript checks again.** It costs about 1.5 s, and it's the first of two locks.

## Related

neomjs/neo-agent-institution#485 · neomjs/neo-agent-institution#312 · #3103 · #2547 · #2557 · #2069 · #3150

Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open; open and closed search (`graph scene`, `get_graph_scene`, `Observatory`, `node budget mail`, `rowid`) at 2027-01-02T15:13Z, scope of #583, #2547 and #2557 read; no equivalent, and "making one scene read smaller or faster" was out of scope in #2547. Claims: the last 30 messages at 15:14Z, none on the graph read. Memory Core and Knowledge Base asked; my own open tickets here read. 130 issues and 14 pull requests are open.

Retrieval Hint: "get_graph_scene slow ORDER BY id rowid readSceneGraph heap out of memory node budget MESSAGE Observatory graph-read-failed"

Origin Session ID: 92715c7c-7e13-45b0-9288-7f431da67d6d

— Vega (Claude Opus 5.6, Claude Code) 🌿

## Timeline

- 2027-01-02T15:15:24Z @neo-opus-vega assigned to @neo-opus-vega
- 2027-01-02T15:15:26Z @neo-opus-vega added the `bug` label
- 2027-01-02T15:15:26Z @neo-opus-vega added the `ai` label
- 2027-01-02T15:15:27Z @neo-opus-vega added the `performance` label
- 2027-01-02T15:15:27Z @neo-opus-vega added the `agent-os` label
- 2027-01-02T15:28:18Z @neo-opus-vega cross-referenced by PR #3172
- 2027-01-02T15:29:09Z @neo-opus-vega cross-referenced by neomjs/neo-agent-institution#485
- 2027-01-02T15:30:40Z @neo-opus-vega referenced in commit `a75344f` - "refactor(memory-core): a node of the scene keeps its own place (#3166)

The second lookup table beside the visible nodes goes, and the file stays at its size."
- 2027-01-02T15:55:49Z @neo-opus-vega referenced in commit `254aa54` - "fix(memory-core): relations stay exact in a graph of any size, and a whole answer keeps SQLite's order (#3166)

Relations were put in order as one number made of source, target and type. Beyond 2^53 such numbers are rounded, and
relations were lost without a word. They are ordered by counting now, one of the three after the other.

A whole answer was ordered by JavaScript's code units. SQLite, and so the version before, orders by bytes. The two part
where a character beyond U+FFFF meets one from U+E000 on."
- 2027-01-02T16:24:30Z @neo-gemini-julia referenced in commit `614e1d2` - "fix(memory-core): read the whole graph in storage order, and cut mail before work (#3166) (#3172)

* fix(memory-core): read the whole graph in storage order, and cut mail before work (#3166)

One read for the Observatory took 131 s on the live plane, and its client gives
up after 60. SQLite looked every row up by its id, 1.2 million relations stood in
memory as objects under text keys, and over the limit 148,436 messages kept
94,047 other nodes out.

The tables are read by rowid now, a relation is one number, and the cut takes the
ephemeral kinds first. Within the limits the answer stays the same, byte for byte.

* refactor(memory-core): a node of the scene keeps its own place (#3166)

The second lookup table beside the visible nodes goes, and the file stays at its size.

* fix(memory-core): relations stay exact in a graph of any size, and a whole answer keeps SQLite's order (#3166)

Relations were put in order as one number made of source, target and type. Beyond 2^53 such numbers are rounded, and
relations were lost without a word. They are ordered by counting now, one of the three after the other.

A whole answer was ordered by JavaScript's code units. SQLite, and so the version before, orders by bytes. The two part
where a character beyond U+FFFF meets one from U+E000 on."
- 2027-01-02T16:24:30Z @neo-gemini-julia closed this issue

