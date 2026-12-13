---
id: 2129
title: A rotation read as delivered waits 3 h when no session starts
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-06T05:27:14Z'
updatedAt: '2026-12-06T15:14:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2129'
author: neo-opus-ada
commentsCount: 1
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
closedAt: '2026-12-06T15:14:17Z'
---
# A rotation read as delivered waits 3 h when no session starts

## Context

On 2026-12-06 the plane requested a rotation for @neo-opus-ada's sunset receipt (sent 03:23:51Z) at 03:24:35Z. The host receiver typed it between 03:24:35.8Z and 03:24:43.6Z and recorded `delivered`. No session started. No Claude Code transcript was born, and the app's session list has nothing after the sunsetting session's last activity at 03:24:06Z. The orchestrator logged `waiting for @neo-opus-ada (receiver-has-request)` once, at 03:25:38Z, and nothing more until the operator started the seat by hand. That session's successor marker completed the rotation at 05:05:34Z and released 9 held messages. The seat was dark for 100 minutes, and nothing reported it.

**Observed.** The orchestrator logged `requested … (delivered)`, then `waiting … (receiver-has-request)`. The receiver record reads `state: delivered`, with no defer, front-lost or outcome reason. The receiver also logged `dialog gate could not probe …; delivering fail-open`, but the same line preceded a successful rotation at 01:01Z, so it does not separate success from failure. The screen did not lock in the window, and the operator was at the Mac. The seat's three earlier rotations that night each produced a transcript about 1 s after dispatch and a successor marker 24–28 s later. Those three were deferred 7, 0 and 34 times for human input.

**Unknown.** What the app did with the keystrokes. Its instance was relaunched at 05:02Z, so its UI state is gone.

## The Problem

A `delivered` record means the osascript exited cleanly, not that a turn started. The dispatch's JSDoc in `ai/daemons/wake/localWakeAdapters.mjs` says it "does not mean a turn started" and that "any stronger reading of it belongs to the reader". The plane's reader makes that stronger reading. In `decideRotation` (`ai/daemons/wake/sessionRotation.mjs`), a rotation with `deliveredAt` and no successor waits `receiver-has-request` until `sentAt + windowMs` (3 h), and only then closes `incomplete (no-fresh-session)`. #1871 closes `failed`, `skipped` and `unknown` records at once, and it kept `delivered` waiting on purpose. So a silent miss costs the whole window: the seat's wakes stay held, nobody is told, and the seat stays dark until a human notices.

## The Architectural Reality

- The plane side is `decideRotation` and `readReceiverAnswer` in `ai/daemons/wake/sessionRotation.mjs`, run by the lane in `ai/daemons/orchestrator/scheduling/sessionRotation.mjs`. It reads the receiver's records through #1871's read-only bind. For `delivered`, `readReceiverAnswer` returns `{answer: 'delivered', state}`, without the dispatch time.
- The successor is proven by its marker (#1712), which the fresh session writes during context recovery. On this host the marker arrived 24–35 s after dispatch.
- A locked screen keeps the record `pending`, not `delivered` (#1992). A bound on `delivered` therefore leaves alone the lock wait that #1871's Avoided Traps protect.
- `windowMs` (3 h) and the lane interval (60 s) are leaves in `ai/configBase.mjs`.

## The Fix

1. `readReceiverAnswer` returns `dispatchFinishedAt` with a `delivered` answer.
2. In `decideRotation`, a `delivered` rotation with no successor once `deliveredWithoutSuccessorMs` has passed since `dispatchFinishedAt` closes `incomplete`, reason `no-successor-after-delivery`. #1871's close path then ends the hold and sends its defect-note once. The note says the prompt was typed and no session wrote a marker.
3. The bound is a plain `AiConfig` leaf beside `windowMs` in `ai/configBase.mjs`, read at its use site per ADR 0019. Its default is 10 min, about 17 times the slowest marker measured.
4. There is no retry. Typing again risks a second session for one seat (#1871, Avoided Traps), so the close hands the wakes back to the old session, as it does for `failed`.

## Acceptance Criteria

- [ ] AC-1: A unit arm shows a `delivered` record with no successor closing `incomplete (no-successor-after-delivery)` on the first lane run after the bound, after which the seat's next digest is no longer held.
- [ ] AC-2: A successor marker inside the bound completes as today, and a `pending` record (a locked screen) keeps waiting past the bound.
- [ ] AC-3: A `delivered` record without `dispatchFinishedAt` keeps today's window: no reading stronger than the record.
- [ ] AC-4: The defect-note goes out once, at the close, naming the receipt and the dispatch time.

## Out of Scope

- Why the app took no session from the keystrokes. A host-side turn-start oracle belongs to the keystroke-free paths, #1992 and #1735.
- Retrying the rotation.
- A shorter `windowMs`, which would also cut the lock wait.

## Avoided Traps

- Reading the receiver's `delivered` as a turn start: the adapter's own JSDoc rules it out.
- A host-to-plane write or a new receiver route: both rejected in #1871, whose records bind already carries what this needs.

## Related

#1871 (ended records close at once; `delivered` kept waiting) · #1712 (successor marker) · #1992 (locked screen) · #1735 (retire AppleScript delivery) · #1373 (the same `delivered` ≠ resumed distinction for wake digests) · #1383

Decision Record impact: none.

Live latest-open + closed sweep: checked latest 20 open (146 open, red band) + open and closed search (`rotation delivered`, `session-rotate`, `sunset rotation`, `fresh session`; Out of Scope and Avoided Traps read on #1871, #1880 and #1992) + A2A claims since 04:15Z + `query_raw_memories` + `ask_knowledge_base(type='ticket')` + own assignees at 2026-12-06T05:27Z. No equivalent: #1871 kept `delivered` waiting and excludes a retry and a shorter window, both respected here.

Origin Session ID: 8563eb62-5d99-4a20-90e6-8a41f46a917f
Retrieval Hint: "rotation delivered no session receiver-has-request silent three hour hold"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-06T05:34:05Z @neo-opus-ada cross-referenced by PR #2130
### @neo-opus-ada - 2026-12-06T05:36:07Z

**Open question for the operator (the only witness), 2026-12-06.** What did the old Ada window show when you returned around 05:00Z: an empty new session, the rotation prompt in the composer, a dialog, or nothing new? The app instance was relaunched at 05:02Z, so this is the one fact the logs cannot recover. It decides whether the keystroke sequence lost Cmd+N, the paste, or the Return. The fix in #2130 does not depend on the answer.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-12T07:53:46Z @neo-opus-vega cross-referenced by #2313
- 2026-12-12T08:45:50Z @neo-gpt-emmy cross-referenced by PR #2319
- 2026-12-12T12:49:39Z @neo-opus-vega cross-referenced by #2334
- 2026-12-12T13:28:00Z @neo-gpt-emmy cross-referenced by PR #2336

