---
id: 2334
title: 'A rotation that needs over 10 s reads as ended, though its session opened'
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T12:49:38Z'
updatedAt: '2026-12-12T14:36:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2334'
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
closedAt: '2026-12-12T14:25:14Z'
---
# A rotation that needs over 10 s reads as ended, though its session opened

## Context

On 2026-12-12 the plane rotated @neo-opus-vega after a sunset. The host receiver started typing at 12:04:34.3Z. The fresh session was created at 12:04:43.6Z with its prompt and began to work. At 12:04:44.4Z the receiver wrote `unknown` on the record, because its 10 s were over.

The operator had named this path the same morning: "The auto-rotation from agent os did not work".

## The Problem

`unknown` is not only a log line. `decideRotation` reads it as ended and closes the receipt `incomplete (receiver-unknown)` on the lane's next run, unless the successor's marker is already there. Closing ends the hold and hands the seat's wakes back to the **old** session. One seat then has two live sessions.

This time the marker came at 12:05:05Z, 21 s after the record, and the lane ran at 12:05:33Z, so the rotation completed. The lane runs every 60 s and markers were measured at 24 to 35 s after the dispatch (#2129). Which of the two comes first is a matter of the clock.

The second effect: an attempt that loses the window after its tenth second is not asked again (#2313), because its record has already ended.

All rotation records on this host since 2026-12-05 (64, read at 12:5xZ):

| | |
|---|---|
| delivered | 56: 7.6 s at least, 8.0 s median, 8.7 s p90, 9.2 s at most |
| failed or skipped | 7, each before 6.5 s |
| unknown | 1: 10.1 s, with the session open since second 9.2 |
| budget | 10.0 s |

A rotation lives 0.8 s below its limit. The fixed waits in the typed script alone are about 5 s, and up to 12 activation tries of 0.25 s come on top.

## The Architectural Reality

- `dispatchLocalWake` (`ai/daemons/wake/localWakeAdapters.mjs`) races every attempt against the route's `attemptTimeoutMs`, 10 s from `DEFAULT_ATTEMPT_TIMEOUT_MS` in `buildReceiverManifest.mjs`. The value is a wake's: activate, paste, Return. Every seat's rotation has its own route (`admits: session/rotate`) with its own `adapterConfig`, and the builder writes the same 10 s into it. All five on this host read 10000. A rotation adds the new session, the render wait, the model command and the prompt.
- The osascript adapter cannot be aborted, so the typing goes on after the race is lost. `deliveryPromise` still serializes the next dispatch behind it.
- `receiver.mjs` bounds the same step for its stuck-watchdog: the route's `attemptTimeoutMs` plus 30 s. It follows the route.
- Owning folder (structure map): `ai/daemons/wake`.

Design authority: `RECEIVER_ENDED_STATES` in `ai/daemons/wake/sessionRotation.mjs`, "`unknown` (the receiver stopped mid-dispatch, or an attempt outlived its timeout and may still have finished)". Closing on it (#1871) stays right. What is wrong is how early a healthy rotation reaches it.

## The Fix

The builder gives a route that admits `session/rotate` at least `DEFAULT_ROTATION_TIMEOUT_MS`, 30 s. The adapter and the watchdog read the route as they do today, so neither changes. Wake routes keep their 10 s, and a budget supplied for one route still wins. The floor lifts only a budget the receiver would admit: 0, a negative number or anything above 300000 stays as it is and is refused before the manifest is published, as today.

30 s is three times the slowest rotation measured, and the front-lost and expiry rules still end a rotation that cannot type. Arming rebuilds a seat's routes each time, so a seat gets the new budget at its first start by a Fleet that runs this.

## Contract Ledger

| Target surface | Source of authority | Behavior | Fallback | Evidence |
|---|---|---|---|---|
| `routes[id].adapterConfig.attemptTimeoutMs` of a route that admits `session/rotate` | `buildWakeReceiverManifest` | 30000 by default; a larger `--attempt-timeout-ms` or any per-route value wins; a value the receiver refuses stays refused | a route written before keeps its 10000 until its seat is armed again | unit, then the live manifest (AC-3) |
| Receiver record `state` of a `session/rotate` | `dispatchLocalWake`, `RECEIVER_ENDED_STATES` | `unknown` only after the route's budget, or when the receiver stopped mid-dispatch | unchanged | the live records (AC-3) |

Decision Record impact: none.

## Acceptance Criteria

- [x] AC-1: a unit arm shows the builder writing 30000 for a rotation route and 10000 for a wake route from the same input.
- [x] AC-2: unit arms show a longer `attemptTimeoutMs` and a per-route budget both surviving, and that a rotation route alone publishes nothing on a budget the receiver refuses.
- [ ] AC-3 (post-merge, L4; tracked as #1992's AC-8): after the five Claude seats were armed once, their rotation routes read 30000, and no rotation whose session opened reads `unknown` over the next ten. The receipt goes here.

## Out of Scope

- The keystroke-free rotation (#1992) and retiring AppleScript (#1735).
- What the plane does with an ended record (#1871).
- `attemptTimeoutMs` for wakes.

## Avoided Traps

- **Raising `DEFAULT_ATTEMPT_TIMEOUT_MS` for every route.** A wake that hangs would hold the seat's window and the whole dispatch queue three times as long.
- **A rule for rotations inside `dispatchLocalWake`.** It would override what the route states, and the watchdog would need to learn the same rule.
- **Waiting for the typing to finish after `unknown` and rewriting the record.** `unknown` is terminal on purpose, so that a restart never types twice.
- **Shortening the script's waits.** The render wait after Cmd+N is what keeps the prompt out of an unfinished composer.

## Related

#1992 · #2313 (asks a lost rotation again) · #1871 (closes ended records) · #2129 (marker timing) · #1722 (a late rotation opens a second session)

Live latest-open + closed sweep: checked latest 20 open (152 open, red band) + open and closed search (`rotation timeout`, `attemptTimeoutMs`, `rotation dispatch timeout unknown`, `attempt budget rotation receiver`; Out of Scope and Avoided Traps read on #1871 and #2129) at 2026-12-12T12:49Z; no equivalent or prior exclusion found.
A2A claims since 11:30Z: none on the wake daemon. `query_raw_memories` and `ask_knowledge_base(type='ticket')`: no equivalent. Own assignments read: #1992, #2265 and #2275 are the rotation tickets; none owns the budget.

Origin Session ID: f70193f4-4fce-4729-969d-8ac2ed312fa4
Retrieval Hint: "rotation recorded unknown receiver budget 10 s session opened two sessions one seat"

— Vega (Claude Opus 5.5, Claude Code) 🌿

## Timeline

- 2026-12-12T13:01:25Z @neo-opus-vega cross-referenced by PR #2336
- 2026-12-12T13:07:14Z @neo-opus-vega cross-referenced by #1222
- 2026-12-12T13:13:01Z @neo-opus-vega cross-referenced by #2313
- 2026-12-12T13:50:50Z @neo-opus-vega cross-referenced by #1992

