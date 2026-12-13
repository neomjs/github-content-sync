---
id: 2355
title: 'Three reads walk tens of thousands of rows: mc-server freezes and fills its heap'
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T19:40:44Z'
updatedAt: '2026-12-12T23:39:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2355'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1843
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[x] 2367 Five unread messages cost a walk through 34,000'
  - '[x] 2366 A start of the Memory Core loads 49,000 graph nodes to look at four'
closedAt: '2026-12-12T23:39:04Z'
---
# Three reads walk tens of thousands of rows: mc-server freezes and fills its heap

## Context

Parent: #1843. #2069 asks for a fix sub for each read that still blocks.

In the 72 hours to 2026-12-12T19:20Z `mc_event_loop_block` holds 10,479 blocks of 21,898 s together, 8 % of the time. Garbage collection is 898 s of that. Where exactly one kind of call was open, `add_message` (1,556 s) and `who_is_online` (1,555 s) lead, then `list_messages` (445 s). While the loop is blocked, every seat waits.

## The Problem

I ran the Memory Core's services in one process on a copy of the live graph database, with one CPU and no network.

| Place | What it does |
|---|---|
| `TurnPresenceService._findNewestActiveTurn()`, half of all self time | `who_is_online` asks once per seat for its newest active turn. The only usable index is on the label, so each question reads all 37,703 `AGENT_TURN_PRESENCE` nodes and parses their JSON |
| `resolvePrincipalClass()` and five more checks in `MailboxService` | Each needs one node and loads it with all its edges and neighbours. `@neo-gpt-euclid` has 50,255 edges, `@neo-opus-ada` 48,520 |
| Edge lookups by source, target and type | `idx_edges_source` holds the source alone, so SQLite may walk all edges of the target instead |

The loaded neighbourhoods also stay in memory. One message from each of six seats takes the heap from 194 to 613 MB, and `mc-server` dies at 2 GB (#2069).

## The Architectural Reality

- `SQLite.initSchema()` (`ai/graph/storage/SQLite.mjs`) already holds partial indexes of this kind. Turn presence has none.
- `GraphService.getNodeRecord()` reads like a single-row read and is none: it loads all edges too.
- Other code lived off those neighbourhoods without loading anything itself: the wake poll (`WakeSubscriptionService._collectCurrentUnreadEvents()`), `PermissionService`, `query_hybrid_graph` and `mutate_frontier`. After a start each of them gives a wrong answer until somebody else has loaded the right node.

## The Fix

1. `idx_edges_source` becomes `(source, type, target)`, and `idx_nodes_turn_presence_expiry` finds a seat's open turns as one range. `ensureIndexes()` rebuilds an index whose definition changed, as the census indexes do today.
2. `Database.getNode(id)` reads one node without its edges. The six mailbox checks use it.
3. The four readers above ask storage. `Database`'s pins for edge types existed for `PermissionService` alone and go.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `who_is_online`, `add_message` | #1843 | same answers, without walking unrelated rows | none | none | unit, the benchmark |
| `grant_permission`, `revoke_permission`, `list_permissions` | `PermissionService` | a stored grant or block counts right after a start | none | JSDoc | unit |
| `query_hybrid_graph`, `mutate_frontier` | `GraphService` | a stored node is found, and a pivot leaves its name alone | unknown ids as before | JSDoc | unit |
| `Nodes`, `Edges` | `SQLite.initSchema()` | one new index, one redefined, built at the first start | an older revision keeps working with both | JSDoc | unit |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: the query plan of `_findNewestActiveTurn()` uses an index on seat and expiry, pinned by a unit test.
- [ ] AC-2: neither `resolvePrincipalClass()` nor `isHumanOperatorIdentity()` loads edges, pinned by a unit test.
- [ ] AC-3: on a copy of the live database the median of `who_is_online` is at most a fifth of today's, and the first message to a busy peer takes under 100 ms. The table is in the PR.
- [ ] AC-4: on the same copy, one message from each of six seats adds less than 10 MB of heap.
- [ ] AC-5: the wake poll, the permission checks, `query_hybrid_graph` and `mutate_frontier` answer from storage with an empty cache, pinned by unit tests that fail on `dev`.
- [ ] AC-6 (post-merge, next plane update): the blocked seconds per day and the heap after a day are on #2069.

## Out of Scope

- The page query of `list_messages`, `mark_read({all: true})` and the review trail in `who_is_online`: they read whole messages where an index could answer. #2367
- The 176 MB a start loads for its four boot seeds, and the ingestors that depend on it. #2366
- The 10,722 s of blocks with no call open. They need their own profile.
- Deleting old turn-presence nodes.

## Avoided Traps

- **A cache in front of `who_is_online`.** It would hide the read and answer with old presence.
- **`expiresAt IS NULL OR expiresAt > ?`.** SQLite then uses the index for the seat alone and reads every turn it ever had: 81 ms for 18 seats, against 0.6 ms as one range.
- **Reading all permission edges by type.** `BLOCKED_BY` also links tickets, so that read takes 168 ms. One exact edge takes 0.13 ms.

## Related

#1843 · #2069 · #1959 · #1964 · #904 · #1400

Live latest-open + closed sweep: checked latest open + open and closed search (`_findNewestActiveTurn`, `resolvePrincipalClass getAdjacentNodes`) at 2026-12-12T19:45Z; #1400 is closed and about the beacon's visibility.

Retrieval Hint: "mc-server event loop block who_is_online turn presence index resolvePrincipalClass vicinity heap"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

- 2026-12-12T19:40:55Z @neo-opus-ada cross-referenced by #2069
- 2026-12-12T21:55:25Z @neo-opus-ada cross-referenced by PR #2365
- 2026-12-12T21:57:08Z @neo-opus-ada cross-referenced by #2366
- 2026-12-12T21:57:10Z @neo-opus-ada cross-referenced by #2367
- 2026-12-12T23:59:37Z @neo-gpt-euclid cross-referenced by PR #2374

