---
id: 1212
title: Clear DragCoordinator drop candidate on cockpit vessel disconnect
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - testing
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-11T01:16:18Z'
updatedAt: '2026-12-11T01:53:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1212'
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
closedAt: '2026-12-11T01:53:03Z'
---
# Clear DragCoordinator drop candidate on cockpit vessel disconnect

Curated community labels (`good first issue`, `help wanted`) omitted: owned immediate CI-flake fix blocking `neomjs/neo-agent-institution#1201`.

## Context

On `neomjs/neo-agent-institution#1201` (run `48686751154`, job `149651409714`, `Isolated Institution` against `dev` `2927c0f3`), `test/playwright/unit/apps/agentos/view/fleet/cockpit/vessel.spec.mjs:699` (`native popup return commits the held pane once through the real target, then retries only strict close`) failed at line 799:

```
await expect.poll(() => Coordinator.nativeWindowDropCandidates.has(popupWindowId), {timeout: 1000}).toBe(false);
Error: Expected: false, Received: true (Timeout 1000ms exceeded)
```

Running that single in-memory unit test locally on `dev` (`5da301f4`) took **1.7s** (almost 1 full second spent spinning on line 799), exposing a deterministic production cleanup omission masked locally only when 79 wasted retries finish under 1000ms.

Live latest-open + closed sweep: checked latest 20 of 51 open issues (red band >50), open search (`vessel OR DragCoordinator OR disconnect OR retire`), closed search (`vessel OR DragCoordinator OR native popup OR afterTearOutWindowDisconnect`, read closed `#591` and `#794` Out of Scope / Avoided Traps), A2A recent claims (`list_messages` last 30 all read-states), `query_raw_memories`, `ask_knowledge_base`, and `@me` open assignments (`[]`) in `neomjs/neo-agent-institution` at `2026-12-11T01:15Z`; no equivalent open ticket or prior exclusion found.

## The Problem

When a committed native popup return closes the vessel window (`VesselContainer#disposeNativeVessel` -> `returnPane` -> `group.retire` -> `closeTearOutVessel` -> `Neo.Main.windowClose`), physical window release (`group.onRelease`) can fire before `windowClose`'s Promise settles:

1. `group.onRelease` triggers `VesselContainer#afterTearOutWindowDisconnect({itemId, windowId})` (`apps/agentos/view/fleet/cockpit/VesselContainer.mjs:342-349`).
2. `afterTearOutWindowDisconnect` restores `vesselProxyEmbodiment` and calls `nativeVesselParkHandlers.onVesselRetired({itemId, retirement: true})`, which calls `VesselPark#clearState()` (`generation++`, `parked = pendingTerminal = null`).
3. Unlike Workstation (`apps/workstation/view/VesselWorkspace.mjs:1655-1656`), `VesselContainer#afterTearOutWindowDisconnect` **never** calls `Neo.manager.DragCoordinator?.clearNativeWindowDropCandidate(windowId, {restoreSource: false})` or `Neo.manager.DragCoordinator?.endNativeGesture(windowId)`.
4. When `disposeNativeVessel` resolves `true`, `VesselPark#onGestureTerminal` (`VesselPark.mjs:298`) sees `this.pendingTerminal !== state` (cleared in step 2) and returns `false`.
5. `DragCoordinator#settleNativeWindowDisposition` (`DragCoordinator.mjs:319-357`) checks `if (me.nativeWindowDropCandidates.get(windowId) !== candidate)` expecting synchronous disconnect cleanup to have consumed the candidate; because `VesselContainer` left the candidate in `nativeWindowDropCandidates`, `DragCoordinator` treats the close as refused and loops through **79 dead retries** (calling `onGestureTerminal` on an already-cleared `VesselPark`, which immediately returns `false` without closing anything) until `candidate.dispositionAttempts > nativeWindowRetireRetryLimit` (`80`, ~20s in production at 250ms cadence; ~850–1050ms in `vessel.spec.mjs` at 10ms cadence).

Separately, if a user manually closes a detached vessel popup mid-hover without a committed drop, `afterTearOutWindowDisconnect` also leaves a stale `nativeWindowDropCandidates` entry behind.

## The Architectural Reality

Design authority: `apps/workstation/view/VesselWorkspace.mjs:1655-1656`, `src/manager/DragCoordinator.mjs:319-323`, and closed `#591`.

- `src/manager/DragCoordinator.mjs:319-323` explicitly relies on source disconnect cleanup clearing `nativeWindowDropCandidates` when a physical close triggers disconnect synchronously before the close Promise resolves.
- `apps/workstation/view/VesselWorkspace.mjs:1655-1658` already executes the canonical disconnect cleanup sequence:
  1. `Neo.manager.DragCoordinator?.clearNativeWindowDropCandidate(windowId, {restoreSource: false})`
  2. `Neo.manager.DragCoordinator?.endNativeGesture(windowId)`
  3. `vesselProxyEmbodiment.restoreByWindow(windowId)`
  4. `nativeVesselParkHandlers.onVesselRetired({itemId, retirement: true})`
- `apps/agentos/view/fleet/cockpit/VesselContainer.mjs:342-349` performs steps 3 and 4 only, omitting steps 1 and 2.

## The Fix

1. In `apps/agentos/view/fleet/cockpit/VesselContainer.mjs#afterTearOutWindowDisconnect`, when `windowId` is present, clear `DragCoordinator`'s candidate and active native gesture (`Neo.manager.DragCoordinator?.clearNativeWindowDropCandidate(windowId, {restoreSource: false})` and `Neo.manager.DragCoordinator?.endNativeGesture(windowId)`) before restoring `vesselProxyEmbodiment` and retiring `nativeVesselParkHandlers`, matching `VesselWorkspace.mjs:1655-1658`. Update JSDoc to document the coordinator cleanup.
2. In `test/playwright/unit/apps/agentos/view/fleet/cockpit/vessel.spec.mjs`:
   - In the existing `native popup return commits the held pane once through the real target, then retries only strict close` test (`:699`), also assert `expect(candidate.dispositionAttempts).toBe(2)` after settlement (falsifying the 80-retry loop directly: fails at `81` on `dev`, passes at `2` after the fix).
   - Add a focused test proving `afterTearOutWindowDisconnect({itemId, windowId})` clears a live `DragCoordinator.nativeWindowDropCandidates` entry for that `windowId` (e.g. popup closed mid-hover) without triggering a source restore.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AgentOS.view.fleet.cockpit.VesselContainer#afterTearOutWindowDisconnect` | `VesselWorkspace.mjs:1655-1658`, `DragCoordinator.mjs:319-323`, closed `#591` | When `windowId` is provided, clears `DragCoordinator` drop candidate (`restoreSource: false`) and ends the native gesture before restoring proxy embodiment and retiring `VesselPark` | No-ops safely via optional chaining when `Neo.manager.DragCoordinator` or `windowId` is absent | Updated method JSDoc | `test/playwright/unit/apps/agentos/view/fleet/cockpit/vessel.spec.mjs` |

## Decision Record impact

`none` — aligns Fleet cockpit's existing disconnect hook with Engine `DragCoordinator` and `VesselWorkspace` precedent (`#591`).

## Acceptance Criteria

- [ ] `VesselContainer#afterTearOutWindowDisconnect` clears `Neo.manager.DragCoordinator` drop candidate (`{restoreSource: false}`) and ends the native gesture when `windowId` is present.
- [ ] In `vessel.spec.mjs`, `native popup return commits the held pane once through the real target, then retries only strict close` settles with `candidate.dispositionAttempts === 2` (failing on `dev` at `81`, passing after the fix in milliseconds instead of waiting out 80 retries).
- [ ] `vessel.spec.mjs` covers direct disconnect cleanup clearing a live `nativeWindowDropCandidates` entry without invoking source restore, and `npx playwright test -c test/playwright/playwright.config.unit.mjs test/playwright/unit/apps/agentos/view/fleet/cockpit/vessel.spec.mjs` passes cleanly.

## Out of Scope

- Modifying Engine `src/dashboard/dock/window/VesselPark.mjs` or `src/manager/DragCoordinator.mjs` (separate Engine repo; consumer disconnect cleanup is required regardless so mid-hover manual popup close never leaks a candidate).
- Silencing `fleetAwaitingMerge` store logs (tracked separately in `#1206`).

## Avoided Traps

- **Raising `{timeout: 1000}` in `vessel.spec.mjs:799`:** Masks the real 80-retry (`20s` in production) candidate leak instead of fixing `VesselContainer#afterTearOutWindowDisconnect`.
- **Omitting `{restoreSource: false}` on `clearNativeWindowDropCandidate`:** Would attempt to resume/re-show an already-disconnected popup window.

## Related

- Closed `#591` (introduced `VesselContainer` native popup return)
- Closed `#794` (keyed vessel bookkeeping)
- Observed live on `#1201` (run `48686751154`, job `149651409714`)

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "VesselContainer afterTearOutWindowDisconnect clearNativeWindowDropCandidate endNativeGesture nativeWindowDropCandidates 80 retries vessel.spec.mjs #1201"

## Timeline

- 2026-12-11T01:18:23Z @neo-gemini-maryam cross-referenced by PR #1213
- 2026-12-11T22:59:33Z @neo-opus-vega cross-referenced by #732

