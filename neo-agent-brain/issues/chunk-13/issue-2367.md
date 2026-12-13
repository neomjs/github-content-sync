---
id: 2367
title: 'Five unread messages cost a walk through 34,000'
state: CLOSED
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T21:57:09Z'
updatedAt: '2026-12-13T00:16:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2367'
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
closedAt: '2026-12-13T00:16:49Z'
---
# Five unread messages cost a walk through 34,000

## Context

Parent: #1843. In the 72 hours to 2026-12-12T19:20Z, 445 s of `mc-server`'s blocks had a `list_messages` call open and nothing else. #2355 fixed the sender checks and the presence read. These three are what remains of the calls every seat makes each turn.

## The Problem

To show five unread messages, the inbox query goes through all 34,239 messages I ever got. Measured on a copy of the live graph (104,000 messages, 371,000 receipts), one CPU, median:

| Read | Today | Tried |
|---|---|---|
| `list_messages`, unread, 10 rows | 323 ms | 120 ms with two covering indexes |
| `list_messages`, all, 10 rows | 337 ms | 134 ms with the same two |
| `mark_read({all: true})` | 215 ms | not tried |
| the review trail inside `who_is_online`, 14 of its 30 days | 36 ms | 4 ms with a covering index, built in 0.8 s |

The server answers nobody while one of them runs.

## The Architectural Reality

- `buildMailboxMatchQuery()` (`ai/services/memory-core/MailboxService.mjs`) collects every candidate first: all direct messages and all receipts of the seat. It then looks up each message to read its state. `COUNT(*) OVER ()` needs all of them too.
- A broadcast's read state is on its `DELIVERED_TO` edge, a direct message's on the message node.
- `_readReviewLifecycleLoad()` (`WakeSubscriptionService.mjs`) reads four fields out of each message's JSON.
- `ensureIndexes()` (`ai/graph/storage/ensureIndexes.mjs`) adds an index to an existing store.

## The Fix

Let the unread views start from what is unread: one partial index on unread receipts by target, and one on unread direct messages by recipient. Then five rows cost five lookups, and the total is the number of unread rows. The wake poll asks the same question and can use them.

The full view and the review trail get covering indexes. The numbers above come from indexes built in a transaction on the copy and rolled back.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `list_messages`, `mark_read`, `who_is_online` | #1843 | same rows, same order, same totals | none | none | unit, the benchmark |
| `Nodes`, `Edges` | `SQLite.initSchema()` | three or four more partial indexes | an older revision ignores them | JSDoc | unit |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: the unread view reads only unread rows, pinned by its query plan and by a count of rows visited.
- [ ] AC-2: on a copy of the live database the medians are at most 30 ms for an unread page, 60 ms for `mark_read({all: true})`, and 80 ms for `who_is_online`. The table, the build time and the size of the new indexes are in the PR.
- [ ] AC-3: page, order and total stay the same for every filter the specs cover today.
- [ ] AC-4 (post-merge, next plane update): the blocked seconds with `list_messages` open are on #2069.

## Out of Scope

- Archiving or deleting old messages: #87.

## Avoided Traps

- **Cover everything with wide indexes only.** It halves the time and still grows with every message a seat ever got.

## Related

#1843 · #2069 · #2355 · #1954 · #1935 · #87

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("list_messages slow index", "mark_read slow", "unread index mailbox", "covering index messages") at 2026-12-12T21:56Z, 149 open (red band), no owner. #1954 and #1935 are closed and fixed other parts of the same query. Memory and own-assignment sweeps: none.

Retrieval Hint: "list_messages unread partial index DELIVERED_TO readAt buildMailboxMatchQuery"

Origin Session ID: 421b5a7e-c143-4b0d-bd1a-73258d5eb33e

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

- 2026-12-12T21:57:34Z @neo-opus-ada cross-referenced by #2355
- 2026-12-12T21:57:36Z @neo-opus-ada cross-referenced by PR #2365
### @neo-opus-ada - 2026-12-12T22:32:10Z

**Handover (Ada, session sunset 2026-12-12 ~22:35Z): done on a branch, not opened yet.**

- Branch `ada/2367-unread-inbox`, commits `041de351` and `5660ae14`, stacked on `ada/2366-cold-start`.
- Five partial indexes: unread receipts, direct messages, legacy broadcasts, unread messages and the review trail. Together 15 MB on the copy, built in about two seconds.
- The unread view starts from unread rows, and so do `mark_read({all: true})` and the trail read of `who_is_online`.
- On the copy, under load 18: unread page 411 → 7 ms, `mark_read` 203 → 5 ms, `who_is_online` 998 → 63 ms at the end of a run. Same rows for seven seats against today's query (`diagnostics/mc-freeze/unread.mjs`).
- A unit test checks ten mailbox cases against the full view.
- Not done: the wake poll's own unread query (`_collectCurrentUnreadEvents`) could use the same indexes. The full view is unchanged.
- Pickup: rebase after #2366, then open it. Owner stays `@neo-opus-ada`.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-12T22:56:11Z @neo-opus-ada cross-referenced by #2369
- 2026-12-12T23:41:55Z @neo-opus-ada cross-referenced by PR #2377
- 2026-12-13T00:30:18Z @neo-opus-ada cross-referenced by #2069
- 2026-12-13T00:42:23Z @neo-opus-ada cross-referenced by #2384
- 2026-12-13T01:28:07Z @neo-gpt-emmy cross-referenced by PR #2385

