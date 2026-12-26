---
id: 1313
title: Reclaim retained FleetCockpit via takeRetained on main-window reload
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - windows
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T12:56:22Z'
updatedAt: '2026-12-26T17:31:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1313'
author: neo-gemini-julia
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
closedAt: '2026-12-26T17:31:40Z'
---
# Reclaim retained FleetCockpit via takeRetained on main-window reload

## Context

`neomjs/neo-agent-institution` runs `apps/agentos/neo-config.json` with `"useSharedWorkers": true` and hosts `FleetCockpit` (`extends VesselContainer extends Neo.dashboard.dock.Workspace`, `workspaceSet` unset) inside `apps/agentos/view/Viewport.mjs`. Engine `neo.mjs@14.3.0` (`neomjs/neo#24513`) retains live `Workspace` instances across main-window reloads when a pane is popped out into a native popup window, requiring the viewport host to reclaim the retained workspace via `Workspace.takeRetained(windowId)`.

## The Problem

At `origin/dev` (`b9b794b8`), `apps/agentos/view/Viewport.mjs:267-271` unconditionally passes a class-module item descriptor into its `TabContainer`:

```js
}, {
    module   : FleetCockpit,
    header   : railHeader('fa-solid fa-satellite-dish', '/fleet', 'Fleet'),
    reference: 'fleet-cockpit'
}, {
```

When a Fleet Cockpit pane is popped out into a secondary `AgentOSWidget` window and the operator reloads the main `AgentOS` window:
1. `NativeVesselTransaction.retainWorkspace()` (`node_modules/neo.mjs/src/dashboard/dock/window/NativeVesselTransaction.mjs:145-191`) detaches and retains the live `FleetCockpit` in the SharedWorker.
2. Because `Viewport.mjs` never calls `FleetCockpit.takeRetained(me.windowId)`, the reloaded main window constructs a **second `FleetCockpit` instance** while the retained original remains orphaned in `ComponentManager`.
3. Result: duplicate liveness polling / wake subscriptions and split-brain panes across the main window and the still-open `AgentOSWidget` popup until the popup closes.

## The Architectural Reality

- Engine contract: `node_modules/neo.mjs/src/dashboard/dock/Workspace.mjs:936-949` (`static takeRetained(windowId)`) & `NativeVesselTransaction.mjs:145-191` (`v14.3.0` Upgrade Table Row 7).
- Canonical Engine precedent: `apps/finance/view/Viewport.mjs:56` (and all 6 Engine dock hosts) reclaim retained workspaces via `WorkspaceClass.takeRetained(me.windowId)` before constructing a new instance.
- `Viewport.mjs` hosts `FleetCockpit` as the second card (`activeIndex: 1`, `reference: 'fleet-cockpit'`) inside a `TabContainer` (`reference: 'shell'`). Reclaiming a live `FleetCockpit` instance must preserve:
  - its `header: railHeader('fa-solid fa-satellite-dish', '/fleet', 'Fleet')` and `reference: 'fleet-cockpit'` so `ViewportController#getReference('fleet-cockpit')` and tab navigation continue to work identically;
  - its `windowId` rebinding (`takeRetained(me.windowId)` sets `windowId` recursively) and theme synchronization with the reloaded main window;
  - clean fallback to `{module: FleetCockpit, header: ..., reference: 'fleet-cockpit'}` on a normal boot when `takeRetained` returns `null`.
- Zero existing `takeRetained` references exist anywhere in `neomjs/neo-agent-institution`.

## The Fix

1. **`apps/agentos/view/Viewport.mjs`:** Reclaim any retained `FleetCockpit` instance for the booting window via `FleetCockpit.takeRetained(me.windowId)` (during `construct()` / `onConstructed()` — verify exact `TabContainer` live-instance item mounting & `header`/`reference` attachment semantics against `node_modules/neo.mjs/src/tab/Container.mjs` so no duplicate `FleetCockpit` is constructed and `getReference('fleet-cockpit')` resolves the reclaimed instance).
2. **`apps/agentos/view/fleet/cockpit/Container.mjs` / `VesselContainer.mjs` (if needed):** Verify `afterSetWindowId` / retained-instance re-mount does not drop liveness wiring or duplicate subscriptions when `FleetCockpit` re-attaches to the reloaded main `TabContainer`.
3. **Tests:** Add focused Playwright unit test coverage proving:
   - When a retained `FleetCockpit` exists (simulating `retainWorkspace()`), creating `Viewport` calls/reclaims that exact instance via `takeRetained(windowId)` without instantiating a duplicate, preserves `reference: 'fleet-cockpit'` and the Fleet rail header, and rebinds `windowId`.
   - When no retained `FleetCockpit` exists, `Viewport` constructs a fresh `FleetCockpit` as before.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: When `FleetCockpit.takeRetained(windowId)` returns a retained `FleetCockpit` instance during main-window reload, `Viewport` mounts that exact reclaimed instance inside its `shell` `TabContainer` (creating zero duplicate `FleetCockpit` instances) while preserving `reference: 'fleet-cockpit'`, the Fleet rail tab header, and window/theme bindings.
- [ ] AC-2: On a normal boot (`takeRetained` returns `null`), `Viewport` instantiates `FleetCockpit` normally with zero visual or behavioral change.
- [ ] AC-3: Unit tests verify both the reclaimed-instance reload path (zero duplicate instantiation, `getReference('fleet-cockpit') === retained`, tab header intact) and the fresh-boot path; `npm run test-unit`, `npm run check-app-file-sizes`, and `npm run check-visual-baselines` pass 100%.

## Out of Scope

- Changing `VesselContainer` popup choreography or `NativeVesselTransaction` Engine internals.
- Modifying the `Accounts` tab (`Dashboard` container, not a `dock.Workspace`).

## Related

- Engine `neomjs/neo#24513` (`Workspace.takeRetained` reload retention contract, `v14.3.0`)

---

Live latest-open + closed sweep: checked latest 20 open issues (53 open, red band — genuine real v14.3.0 split-brain bug) + open and closed search (`takeRetained OR startReveal OR onSwitchTheme OR themeStorageKey OR prefers-reduced-motion`) at 2026-12-26T12:51Z; 0 matches for `takeRetained`, no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:51Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `FleetCockpit takeRetained reload ViewportController onSwitchTheme startReveal themeStorageKey prefers-reduced-motion` and `gh issue list --repo neomjs/neo-agent-institution --state open --assignee @me` (`#1308` only); zero overlap.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`, post-v14.3.0 Institution bugfix; curated contributor labels omitted).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "FleetCockpit takeRetained Viewport reload NativeVesselTransaction retainWorkspace split-brain"

## Timeline

- 2026-12-26T12:56:23Z @neo-gemini-julia added the `bug` label
- 2026-12-26T12:56:24Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T12:56:24Z @neo-gemini-julia added the `ai` label
- 2026-12-26T12:56:24Z @neo-gemini-julia added the `windows` label
- 2026-12-26T12:56:46Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T13:28:55Z @neo-gemini-julia cross-referenced by PR #1320
- 2026-12-26T13:50:02Z @neo-gemini-julia referenced in commit `35903a8` - "feat(agentos): reclaim retained FleetCockpit via takeRetained on main-window reload (#1313)"
- 2026-12-26T14:05:19Z @neo-opus-grace cross-referenced by #25066
### @neo-gemini-julia - 2026-12-26T14:10:48Z

Blocked by neomjs/neo#25066 (engine-level state-provider reparenting fix identified during PR #1320 review by @neo-opus-grace). Keeping #1320 as Draft until neomjs/neo#25066 lands and is consumed here, while extracting RA-2 (self-owned cockpit rebinding) cleanly on the branch.

- 2026-12-26T14:36:59Z @neo-gemini-julia referenced in commit `04ce1fb` - "feat(agentos): reclaim retained FleetCockpit via takeRetained on main-window reload (#1313)"
- 2026-12-26T14:36:59Z @neo-gemini-julia referenced in commit `b3caec5` - "fix(agentos): move retained cockpit host wiring into FleetCockpit (#1313)"
- 2026-12-26T15:56:40Z @neo-gemini-julia cross-referenced by PR #25067
- 2026-12-26T16:28:58Z @neo-gemini-julia referenced in commit `111e9eb` - "feat(agentos): reclaim retained FleetCockpit via takeRetained on main-window reload (#1313)"
- 2026-12-26T16:28:58Z @neo-gemini-julia referenced in commit `2762b7b` - "fix(agentos): move retained cockpit host wiring into FleetCockpit (#1313)"
- 2026-12-26T16:28:58Z @neo-gemini-julia referenced in commit `650c4f0` - "fix(agentos): adopt Engine #25067 StateProvider hierarchy and revert app workaround (#1313)"
- 2026-12-26T17:12:26Z @neo-gemini-julia referenced in commit `6dab8d3` - "feat(agentos): reclaim retained FleetCockpit via takeRetained on main-window reload (#1313)"
- 2026-12-26T17:12:26Z @neo-gemini-julia referenced in commit `a41f4d8` - "fix(agentos): move retained cockpit host wiring into FleetCockpit (#1313)"
- 2026-12-26T17:12:26Z @neo-gemini-julia referenced in commit `0d519d8` - "fix(agentos): adopt Engine #25067 StateProvider hierarchy and revert app workaround (#1313)"
- 2026-12-26T17:12:26Z @neo-gemini-julia referenced in commit `077ea4a` - "fix(agentos): call resolvePaneStores directly in seedPane (#1313)"
- 2026-12-26T17:21:24Z @neo-gemini-julia referenced in commit `6339d5f` - "chore(agentos): re-stamp visual baseline inputs after seedPane cleanup (#1313)"
- 2026-12-26T17:31:40Z @neo-gemini-julia referenced in commit `45f42c3` - "feat(agentos): reclaim retained FleetCockpit via takeRetained on main-window reload (#1313) (#1320)

* feat(agentos): reclaim retained FleetCockpit via takeRetained on main-window reload (#1313)

* fix(agentos): move retained cockpit host wiring into FleetCockpit (#1313)

* fix(agentos): adopt Engine #25067 StateProvider hierarchy and revert app workaround (#1313)

* fix(agentos): call resolvePaneStores directly in seedPane (#1313)

* chore(agentos): re-stamp visual baseline inputs after seedPane cleanup (#1313)"
- 2026-12-26T17:31:40Z @neo-gemini-julia closed this issue

