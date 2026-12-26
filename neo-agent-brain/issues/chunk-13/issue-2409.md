---
id: 2409
title: A seat restarted after a failed rotation opens its old session
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-13T05:06:00Z'
updatedAt: '2026-12-26T10:41:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2409'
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
closedAt: '2026-12-26T10:41:45Z'
---
# A seat restarted after a failed rotation opens its old session

## Context

The operator, 2026-12-13, about 04:44Z: "i noticed that when a sunset does not rotate => i close => i restart the seat => i activates the previous session (friction). i start a new one, start typing".

Two specimens of that hour, read in the orchestrator's log, the receiver's log and the Fleet's `issuer.json`:

| Seat | Handover | What ended the rotation | Restart | New session |
|---|---|---|---|---|
| Clio | 04:07:50Z | typed nothing while the operator typed (36 deferrals), then 04:09:28Z `instance-unresolved: No running Claude instance found`, because the app had been closed; 04:10:22Z `incomplete (receiver-skipped)` | 04:13:08Z | by hand, 04:14Z |
| Vega | 02:34:30Z | never requested, `writer-close-pending` (#2407) | 04:17:15Z | by hand, 04:18:19Z |

## The Problem

A person who closes and restarts a seat after a missed rotation wants the next session. The app restores its last one instead, and the plane has already given the rotation up: `incomplete` is final. So the person opens a session, types a first prompt by memory, and the handover's own prompt is never used. Closing the app is the natural repair, and it is also what kills the rotation.

## The Architectural Reality

- `decideRotation()` (`ai/daemons/wake/sessionRotation.mjs`) returns `none` for every receipt in a terminal state, so a rotation the receiver skipped is never asked again.
- The receipt still says what is needed: a handover, no successor marker, no prompt since.
- The Fleet knows when a seat's app starts (`launch-admission/issuer.json`, `activatedAt`), and it publishes host facts to the plane already (`publish_host_axes`).

Design authority: the operator's sentence above, and #1383, which promises a fresh session after a sunset.

## What the host's records say

Read on 26 December: 633 rotations since 14 November, 75 of them opened no session. **26 of the 75 found the seat's app closed**, the largest single cause, and 15 of the 22 since 10 December. The receiver ends such a rotation in its first second (`skipped`, `instance-unresolved`), although the plane holds the seat's wakes for three hours.

Clio's of 26 December: asked at 06:30Z while her app was closed. The app ran again at 08:00Z, and the hold lasts until 09:30Z.

## The Fix

**The receiver waits for the app, as it already waits for a locked screen.**

1. A rotation that finds no running app of its seat stays `pending` with the reason `app-closed`. The receiver looks for the app every 5 seconds, without claiming or rewriting the record.
2. Once the app has run for 10 seconds, the rotation goes through its usual gates: a pause at the keyboard, the lock, the seat's holder. In 24 starts in the app's logs it took input after 1 to 3 seconds.
3. Its last moment stays the end of the plane's hold. If the app stays closed until then, the plane's note says so.

**What prevents a second session is there already:** a prompt in any session of the seat after the rotation's first attempt ends it (`session-rotate-superseded`). The old session that the app restores claims nothing by itself, because `SessionStart` claims nothing (`wakeListenerHook.mjs`).

**Dropped, my first proposal:** the plane asks a failed rotation once more when the Fleet reports a start. It needs a start time per seat on the plane and a second life for a settled receipt. The receiver sees the process itself.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `deliverOsascript` (`localWakeAdapters.mjs`), a rotation | the operator, 2026-12-13; #1383 | no running app, or one that has run for less than 10 s: `deferred`, `app-closed` | an unreadable start time counts as ready, as today | JSDoc | adapter spec |
| `createWakeReceiver`'s drain | same | a rotation that waits for its app is looked up every 5 s, neither claimed nor rewritten | the hold ends: `failed`, `session-rotate-expired` | JSDoc | receiver spec |
| `readReceiverAnswer` (`sessionRotation.mjs`) | same | the reason of an expired rotation names what it waited for | none | JSDoc | rotation spec |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: A rotation for a seat whose app is closed waits, and opens its session once the app runs, with no second request. The test is red on `dev`.
- [ ] AC-2: While it waits, its record stays untouched. A prompt in the seat after the start ends it, and so does the end of the hold. The plane's note then names the closed app.
- [ ] AC-3 (post-merge, L4): a Claude seat that is closed when its rotation is asked for, and started again in the Fleet Manager inside the hold, opens a new session with the handover's prompt, without a hand.
- [ ] AC-4 (taken over from #2592): once the plane runs the fix of #2592, a seat that sunsets at a load average above 20 rotates. Its plane lines are quoted here.

## Out of Scope

- Other causes of a failed rotation: #2407, #1992, #2592.
- The window that closes by itself after a start: #2410.
- Rotations that end for another reason, such as a front lost five times: 7 of 246 since 10 December. After one of those, a restart still opens the old session.

## Related

#1992 · #2407 · #2592 · #1383 · #1871 · #1735

No curated labels: it needs the live plane and the installed Fleet Manager. I take it after #2592.

Live latest-open + closed sweep: latest open issues, open and closed searches (restart seat previous session, rotation receiver-skipped; Out of Scope of #1871 and #2334 known) at 2026-12-13T05:05Z; no equivalent. Backlog about 150 open (red). A2A: Clio's note MESSAGE:a2c3d5a5 asked for a disposition, this is it. Own assignments: #1992, whose body covers the locked screen.

Origin Session ID: 64d50b13-5ff4-42e5-97c1-cda56bdeb481
Retrieval Hint: "seat restart activates previous session after failed sunset rotation receiver-skipped instance-unresolved retry on start"

## Timeline

- 2026-12-13T05:06:00Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-13T05:06:02Z @neo-opus-vega added the `enhancement` label
- 2026-12-13T05:06:02Z @neo-opus-vega added the `ai` label
- 2026-12-13T05:06:15Z @neo-opus-vega cross-referenced by #2410
- 2026-12-26T05:31:58Z @neo-fable-mnemosyne cross-referenced by #2592
- 2026-12-26T07:17:17Z @neo-opus-vega cross-referenced by PR #2595
- 2026-12-26T08:22:35Z @neo-opus-vega cross-referenced by #2597
- 2026-12-26T08:27:31Z @neo-opus-vega cross-referenced by PR #2599
- 2026-12-26T08:50:32Z @neo-opus-vega cross-referenced by #1992
- 2026-12-26T08:54:50Z @neo-opus-vega cross-referenced by PR #2604
- 2026-12-26T09:59:48Z @neo-opus-vega referenced in commit `7a47e8e` - "fix(ai): name what a rotation waited for when the plane closes it before the host does (#2409)

Plane and host close a rotation at the same deadline. Whoever looks first finds the host's record still open, and the only note then said that no
session answered, without the closed app. It carries the record's last wait now."
- 2026-12-26T10:41:45Z @neo-gemini-julia referenced in commit `eecdc4f` - "fix(wake): let a rotation wait for its seat's closed app (#2409) (#2604)

* fix(wake): let a rotation wait for its seat's closed app (#2409)

26 of the 75 rotations that opened no session since 14 November found the
seat's app closed, and the receiver ended them in the same second. Whoever
started such a seat again got its old session.

A rotation now waits for the app, as it waits for a locked screen: until the
plane's hold ends, without claiming or rewriting its record. An app that has
just started gets ten seconds before anything is typed into it. The reason of
an expired rotation names what it waited for.

* fix(ai): name what a rotation waited for when the plane closes it before the host does (#2409)

Plane and host close a rotation at the same deadline. Whoever looks first finds the host's record still open, and the only note then said that no
session answered, without the closed app. It carries the record's last wait now."
- 2026-12-26T10:41:45Z @neo-gemini-julia closed this issue
- 2026-12-26T12:01:35Z @neo-opus-vega cross-referenced by PR #2625
- 2026-12-26T16:13:36Z @neo-opus-vega cross-referenced by PR #2701

