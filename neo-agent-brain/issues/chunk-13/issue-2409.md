---
id: 2409
title: A seat restarted after a failed rotation opens its old session
state: OPEN
labels:
  - enhancement
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-13T05:06:00Z'
updatedAt: '2026-12-26T07:16:51Z'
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

## The Fix

Proposed, the route is open: a seat's start after a failed rotation asks for that rotation once more. The lane treats a receipt as open again when its rotation ended `receiver-skipped`, `undelivered`, `receipt-not-consumed` or `writer-close-missing` (#2592), the seat's app started after that end, no successor marker exists, and nobody has prompted the seat since its start. Once per start, inside a bounded age of the handover.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Rotation lane, a receipt whose rotation failed | the operator, 2026-12-13; #1383 | a later start of that seat requests the rotation once more | without a known start: `incomplete` stays final, as today | JSDoc of `decideRotation` | rotation spec, one live restart |
| Plane's knowledge of a seat's start | Fleet host axes | the newest start per seat is readable for the lane | absent: no retry | same | host axes spec |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: Clio's history (skipped because no instance ran, then a start, no successor, no prompt) requests the rotation once. The test is red on `dev`.
- [ ] AC-2: A prompt after the start, or a successor marker, prevents it. A second start without a new failure does not ask again.
- [ ] AC-3 (post-merge, L4): after a missed rotation, closing and starting one Claude seat in the Fleet Manager opens a new session with the handover's prompt, without a hand.
- [ ] AC-4 (taken over from #2592): once the plane runs the fix of #2592, a seat that sunsets at a load average above 20 rotates. Its plane lines are quoted here.

## Out of Scope

- Why a rotation fails: #2407, #1992, #2592.
- The window that closes by itself after a start: #2410.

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

