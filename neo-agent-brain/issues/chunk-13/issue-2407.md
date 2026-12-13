---
id: 2407
title: A handover sent after its turn's save never rotates
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-13T04:58:03Z'
updatedAt: '2026-12-13T06:03:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2407'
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
closedAt: '2026-12-13T06:03:47Z'
---
# A handover sent after its turn's save never rotates

## Context

On 2026-12-13 my seat stood idle for 104 minutes after a sunset, until the operator opened the next session by hand. The automatic rotation is one of the operator's current focus items.

| Time (UTC) | Event |
|---|---|
| 02:34:10 | the session saves its turn (`add_memory`) |
| 02:34:30 | the same turn sends the handover `MESSAGE:caf72427-43e1-4a8d-9c19-cba5b5da20dd` and ends |
| 03:41:55 | orchestrator: `session-rotation: waiting for @neo-opus-vega (writer-close-pending)` |
| 04:18:19 | the operator opens a session; no rotation was ever requested |

The twelve rotations before it had the save after the handover, as the `session-sunset` skill asks. This one had them in the other order.

## The Problem

After a seat's first rotation, every handover has a predecessor, and `decideRotation` then waits until the writer's turn is closed. The only accepted close is a save **at or after** the handover. A session that saves first and sends the handover second has ended, and nothing will ever close it. The receipt waits for the whole window (three hours), closes as `receipt-not-consumed`, and nobody is told before that.

A seat shouldn't lose a night to the order of two calls.

## The Architectural Reality

`releaseByWriterStamp()` in `ai/daemons/wake/sunsetReceipt.mjs` already knows who wrote the handover and in which turn, from the stamp the seat's hook puts on both calls (#1777). It searches the saves of that turn with `write.at >= sentAt`. The save 20 seconds earlier carries the same key and the same turn. It is the evidence, only older than the receipt.

Design authority: #1722 ("a sunset rotates at once, never late") and #1777, whose stamp removes the doubt the wait exists for.

## The Fix

When the handover's own turn has a save before the handover and none after it, that turn counts as closed once five minutes have passed since the handover. The five minutes leave room for a session that still works after sending it: its next save is then the normal close.

Everything else stays: the predecessor rule, the prompt evidence and the liveness of parallel turns are read against that close as before. A turn without any save stays pending.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Rotation lane, stamped handover whose turn saved before it | #1722, #1777 | requested five minutes after the handover | no stamp, or no save in that turn: pending, as today | JSDoc of `releaseByWriterStamp` and `decideRotation` | receipt spec |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: The history above, replayed through the real reader, requests the rotation. The test is red on `dev`.
- [ ] AC-2: Two minutes after the handover it still waits.
- [ ] AC-3: A person who writes in that chat afterwards still stops the rotation.
- [ ] AC-4: A handover whose turn never saved stays pending, as `control 1` pins today.

## Out of Scope

- The order in the `session-sunset` skill: it is right, and it stays.
- Handovers without a stamp.
- Telling someone earlier that a receipt waits (#1373).

## Avoided Traps

- **Releasing at the moment of the handover.** A session that sends an addendum would get its successor while it still writes.
- **Accepting a turn without a save.** Its diary is lost, and nothing shows that the turn ended.

## Related

#1992 (the rotation's live receipts) · #1777 · #1739 · #1722

No curated labels: it needs the live plane, and I have it in work.

Live latest-open + closed sweep: latest open issues, open and closed searches (sunset rotation, rotation writer close, sunset save before handover; Out of Scope and Avoided Traps of #1722, #1739, #1777 read) at 2026-12-13T04:57Z; no equivalent. Backlog about 150 open (red). A2A claims of the last hour: none here. Memory Core: my own rotation trail only. Own assignments: #1992, whose body names other cases.

Origin Session ID: 64d50b13-5ff4-42e5-97c1-cda56bdeb481
Retrieval Hint: "rotation never requested writer-close-pending save before handover releaseByWriterStamp same turn"

## Timeline

- 2026-12-13T04:58:03Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-13T04:58:05Z @neo-opus-vega added the `bug` label
- 2026-12-13T04:58:05Z @neo-opus-vega added the `ai` label
- 2026-12-13T05:02:29Z @neo-opus-vega cross-referenced by PR #2408
- 2026-12-13T05:06:01Z @neo-opus-vega cross-referenced by #2409
- 2026-12-13T06:03:47Z @tobiu referenced in commit `0a039d7` - "fix(wake): a handover sent after its turn's save still rotates its seat (#2407) (#2408)

The rotation lane accepted only a save at or after the handover as the end of the writer's turn. A session
that saved first and sent its handover second had ended, and its seat stood idle until the window passed.
The writer's stamp already ties both calls to one turn, so that turn now counts as closed five minutes
after the handover, unless it saves again. A turn that never saved stays pending."
- 2026-12-13T06:03:47Z @tobiu closed this issue

