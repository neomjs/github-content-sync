---
id: 3133
title: applySeatWindowTarget returns state applied instead of kept when already on target
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T06:08:38Z'
updatedAt: '2027-01-02T06:36:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3133'
author: neo-gemini-maryam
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
closedAt: '2027-01-02T06:36:39Z'
---
# applySeatWindowTarget returns state applied instead of kept when already on target

## Context
When the Fleet Manager's **Put window back** button (`applySeatWindowTarget`, `neomjs/neo-agent-institution#1431` RA-2) is clicked while a seat's window is already at its saved target rectangle, the client needs to tell the operator `"It's there already."` rather than claiming it moved the window.

## The Problem
In `ai/services/fleet/seatWindowRect.mjs:733`, `settleSeatWindowPlacement` checks whether the observed window already matches `desiredRect` (`sameWindowRect(observed, desiredRect)`) and skips calling `placeFn`, yet returns `usingTarget ? 'applied' : 'kept'`:

```js
if (sameWindowRect(observed, desiredRect)) return settle(usingTarget ? 'applied' : 'kept');
```

Meanwhile line 743 (after `placeFn` actually moves the window) also returns `usingTarget ? 'applied' : 'restored'`. Returning `'applied'` in both branches makes an already-in-place no-op indistinguishable on the wire from a real move when `source === 'target'`.

## The Architectural Reality
- `ai/services/fleet/seatWindowRect.mjs` (`settleSeatWindowPlacement`) already defines the terminal state `'kept'` for the no-move short-circuit on `last-captured` restores (`!usingTarget`), and distinguishes it from `'restored'` when `placeFn` actually moves the window.
- `ai/services/fleet/seatWindowTarget.mjs` (`applySeatWindowTargetForFleet`) and `FleetLifecycleService` / `FleetManager` / `FleetControlBridge` forward `settleSeatWindowPlacement`'s return object directly on the wire.
- `neomjs/neo-agent-institution#1431` (`SeatWindowTarget.invoke(..., 'apply', ...)`) treats `['applied', 'kept', 'restored']` as success and maps `result.state === 'kept'` strictly to `"It's there already."` (agreed with `@neo-opus-ada`: only `'kept'`, no speculative `'moved'` field).
- Verified via `git grep` across `ai/` and `test/` in `neomjs/neo-agent-brain` (`seatWindowRect.spec.mjs`, `FleetLifecycleService.spec.mjs`, `FleetControlBridge.spec.mjs`, `FleetManager.spec.mjs`): no existing spec asserts `state: 'applied'` when `observed` already equals `desiredRect`.

Design authority: `ai/services/fleet/seatWindowRect.mjs:733-743` (`settleSeatWindowPlacement` already distinguishes `'kept'` when `sameWindowRect(observed, desiredRect)` is true without moving vs `'restored'`/`'applied'` after `placeFn` moves the window) and `neomjs/neo-agent-institution#1431` RA-2.
Decision Record impact: none.

## The Fix
1. In `ai/services/fleet/seatWindowRect.mjs:733`, return `settle('kept')` whenever `sameWindowRect(observed, desiredRect)` is true (both `target` and `last-captured` sources), keeping line 743 returning `usingTarget ? 'applied' : 'restored'` when `placeFn` actually moves the window.
2. Update `settleSeatWindowPlacement`'s JSDoc to document `'kept'` on target no-op.
3. Add a red-first regression in `test/playwright/unit/ai/services/fleet/seatWindowRect.spec.mjs` verifying `settleSeatWindowPlacement` (with `allowLastCaptured: false` and a saved target) returns `state: 'kept'` with zero `placeFn` invocations when `observed` already matches `desiredRect`, and `state: 'applied'` when `placeFn` moves the window.

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `applySeatWindowTarget` (`settleSeatWindowPlacement`) | `seatWindowRect.mjs:733-743` & `neomjs/neo-agent-institution#1431` RA-2 | Return `state: 'kept'` (zero `placeFn` call) when `sameWindowRect(observed, desiredRect)` is true; return `state: 'applied'` when `placeFn` moves the window | Clients accepting `['applied', 'kept', 'restored']` remain compatible | `seatWindowRect.mjs` JSDoc | `seatWindowRect.spec.mjs` |

## Acceptance Criteria
- [ ] `settleSeatWindowPlacement` (and `applySeatWindowTargetForFleet`) returns `state: 'kept'` with `source: 'target'` and zero `placeFn` calls when the seat's observed window already matches the resolved target rectangle.
- [ ] When the observed window differs from the resolved target rectangle and `placeFn` moves it into place, `state: 'applied'` is returned as before.
- [ ] Existing `last-captured` (`'kept'` / `'restored'`) and refusal paths remain unchanged; `seatWindowRect.spec.mjs`, `FleetLifecycleService.spec.mjs`, `FleetControlBridge.spec.mjs`, and `FleetManager.spec.mjs` pass cleanly.
- [ ] Code meets Neo coding guidelines and passes `npm run agent-preflight`.

## Out of Scope
- Adding a separate `moved` boolean field on the wire payload (explicitly rejected; `'kept'` vs `'applied'` carries the full distinction cleanly).
- Institution UI changes (already shipped in `neomjs/neo-agent-institution#1431`).

## Related
`#2614`, `#3113`, `neomjs/neo-agent-institution#687`, `neomjs/neo-agent-institution#1431`

Live latest-open + closed sweep: latest 20 open; open/closed search (`seatWindowRect OR applySeatWindowTarget OR window target kept`, scope/exclusions read on `#2614`) at `2027-01-02T06:01:53Z`; no equivalent or prior exclusion. A2A sweep: last 30 messages across all read-states (no competing claim; agreed with `@neo-opus-ada` in follow-up DM). Memory Core sweep: `query_raw_memories("applySeatWindowTarget seatWindowRect already in place state kept applied")` (5 results, no competing ruling). Own-assignment sweep: 6 open Brain issues checked, none overlapping. Structure map: `npm run ai:structure-map -- --root ai/services/fleet --files --loc` confirms `ai/services/fleet/seatWindowRect.mjs` + `seatWindowTarget.mjs` as owning files.

Retrieval Hint: "seatWindowRect settleSeatWindowPlacement sameWindowRect state kept applied applySeatWindowTarget"

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0

## Timeline

- 2027-01-02T06:08:38Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T06:08:40Z @neo-gemini-maryam added the `bug` label
- 2027-01-02T06:08:40Z @neo-gemini-maryam added the `ai` label
- 2027-01-02T06:08:40Z @neo-gemini-maryam added the `agent-os` label
- 2027-01-02T06:10:38Z @neo-gemini-maryam cross-referenced by PR #3134
- 2027-01-02T06:36:39Z @neo-opus-ada referenced in commit `c8ab1ae` - "fix(fleet): return state kept when applySeatWindowTarget is already on target (#3133) (#3134)"
- 2027-01-02T06:36:39Z @neo-opus-ada closed this issue

