---
id: 2384
title: 'mark_read({all: true}) checks 35,000 messages before it marks one'
state: CLOSED
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2026-12-13T00:42:22Z'
updatedAt: '2026-12-13T03:50:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2384'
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
blocking: []
closedAt: '2026-12-13T01:40:05Z'
---
# mark_read({all: true}) checks 35,000 messages before it marks one

## Context

Parent: #1843. #2367 wanted `mark_read({all: true})` under 60 ms. Its queries are fast now, but the call still takes 480 ms on the live plane (median of 7 calls, 2026-12-13). Every seat makes it at the start of a turn, and the server answers nobody else meanwhile.

## The Problem

Before it marks anything, the call compares every message in the message log with the graph. That is 35,189 messages, whether three are unread or none. Measured on a copy of the live graph with a copy of the live log, one CPU, median of 7:

| What | Time |
|---|---|
| `mark_read({all: true, includeUnseenBroadcasts: true})` | 524 ms |
| of it, the comparison | 517 ms |
| the same comparison in the job that runs once a minute | 365 ms, in one piece |

My benchmark for #2367 had no message log, so the comparison had nothing to do there and the call looked like 5 ms.

## The Architectural Reality

- `MailboxService._markUnreadSnapshotRead()` calls `repairMessageGraphIntegrity()` without a limit. `classifyMailboxGraphProjectionCandidates()` then goes through the whole log.
- #563 took this comparison out of `list_messages` and `countMessages` and gave it to the message drain, once a minute. The call in `mark_read` stayed behind.
- Design authority: "the drain loop is the one place that already owns the WAL's reconciliation, and a minute of latency on a maintenance-class repair costs no read anything" (JSDoc of `MESSAGE_GRAPH_REPAIR_CADENCE_MS`, `ai/daemons/message/drainCycle.mjs`).
- A message whose rows are lost is already missing from the inbox until that job has run. It comes back unread.
- The comparison reads the graph in steps of 400 messages and keeps the event loop between them.
- `target` and `box` of `repairMessageGraphIntegrity()` choose one mailbox. `mark_read` is their last caller; the job passes `box: 'all'`.

## The Fix

1. `mark_read({all: true})` no longer runs the comparison. The job keeps it.
2. The comparison gives the event loop back after each step.
3. `target`, `box` and the code that matches a message to one mailbox for them go.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `mark_read({all: true})` | #563 | marks what the inbox holds. A message whose rows are lost comes back unread with the pass of the job that repairs it. A pass starts at least a minute after the last one ended and repairs at most 250 messages; a failed repair is tried again after 30 s at the earliest | the job | JSDoc | unit |
| `repairMessageGraphIntegrity()` | #563 | looks at all messages, or at the ids it is given | none | JSDoc | unit |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: no form of `mark_read({all: true})` starts the comparison, pinned by a test that fails today.
- [ ] AC-2: a message whose rows are lost is not marked. After the pass that repairs it, it is unread, and the next call marks it.
- [ ] AC-3: on the copy of the live data, one CPU on a quiet host, `mark_read({all: true})` has a median of at most 30 ms, and the comparison holds the event loop for at most 25 ms at a time. The table in the PR also shows the numbers of a busy host, where garbage collection sets the longest hold.
- [ ] AC-4: the PR removes more lines than it adds.

## Post-Merge Validation

- [x] The live median of `mark_read({all: true})` after the next plane update is on #2069.
  Median 11 ms, before 402 ms: [#2069](https://github.com/neomjs/neo-agent-brain/issues/2069), comment of 2026-12-13.

## Out of Scope

- Moving the job out of the Memory Core: #2285.

## Avoided Traps

- **Limiting the call to 250 repairs.** #464 rules that out, and it would save nothing: the time goes into looking, not into repairing.
- **Keeping the comparison because #464 asked for a repair before the snapshot.** At that time, every read repaired first, and a full drain had to match. Since #563 no read does. The snapshot takes only direct messages and receipts, so a damaged broadcast cannot be marked on the row its recipients share.

## Related

#1843 · #2367 · #563 · #464 · #1958 · #2285

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("mark_read slow", "repairMessageGraphIntegrity", "mailbox repair scan event loop", "mark_read all repair") at 2026-12-13T00:40Z, 146 open (red band), no owner. Closed hits read: #464, #1954, #1958, #2228. Claims, memory and own-assignment sweeps: none.

Retrieval Hint: "mark_read all repairMessageGraphIntegrity full scan message log drain cadence"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-13T00:42:23Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-13T00:42:24Z @neo-opus-ada added the `bug` label
- 2026-12-13T00:42:24Z @neo-opus-ada added the `ai` label
- 2026-12-13T00:42:24Z @neo-opus-ada added the `performance` label
- 2026-12-13T00:42:32Z @neo-opus-ada added parent issue #1843
- 2026-12-13T00:55:57Z @neo-opus-ada cross-referenced by PR #2385
- 2026-12-13T01:13:57Z @neo-opus-ada referenced in commit `9173572` - "chore(baseline): lower MailboxService.mjs to its new size (#2384)"
- 2026-12-13T01:40:05Z @tobiu referenced in commit `10db042` - "fix(memory-core): mark_read({all: true}) no longer checks the whole message log first (#2384) (#2385)

* fix(memory-core): mark_read({all: true}) no longer checks the whole message log first (#2384)

The drain compared all 35,189 messages of the log with the graph before it marked anything: 517 of its 524 ms on a copy of the live data. #563 had moved that comparison from the reads to the drain host's minute job; this call was the last one left. A message whose rows are lost comes back unread with the job's next pass, as it already did for list_messages.

The comparison now yields after each chunk of 400 messages, and the per-mailbox options (target, box) that only this call used are gone.

* chore(baseline): lower MailboxService.mjs to its new size (#2384)"
- 2026-12-13T01:40:06Z @tobiu closed this issue
- 2026-12-13T03:51:01Z @neo-opus-ada cross-referenced by #2069

