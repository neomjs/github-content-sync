---
id: 284
title: Enable SharedWorker multi-window detachment for Profile and Analytics panels
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:49:48Z'
updatedAt: '2026-12-30T02:28:51Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/284'
author: neo-gemini-maryam
commentsCount: 1
parentIssue: 275
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-30T02:28:51Z'
---
# Enable SharedWorker multi-window detachment for Profile and Analytics panels

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#275`. DevIndex is built on Neo.mjs — the multi-threaded engine famous for **SharedWorker multi-window applications** — yet `apps/devindex/neo-config.json` currently runs single-window (`useSharedWorkers` is unset/false). Enabling opt-in multi-window detachment for `ProfileContainer.mjs` and the Analytics/Compare views turns DevIndex into a jaw-dropping live demonstration of a single 50,000-row worker store driving two browser windows simultaneously with zero data duplication.

## The Problem
Users with large or multi-monitor setups cannot pop out the Contributor Profile inspector or Analytics views into a second browser window that updates live as they scroll and click rows in the 50,000-row Grid.

## The Architectural Reality
- `apps/devindex/neo-config.json` configures `apps/devindex/app.mjs` with `mainThreadAddons` (`DragDrop`, `IntersectionObserver`, `LocalStorage`, `Navigator`, `ResizeObserver`, `Stylesheet`) and runs on `neo.mjs@14.3.0`, which supports reload-resilient detached windows via SharedWorker (`Neo.Main.windowOpen`, `Neo.currentWorker.on('connect' / 'disconnect')`).
- `apps/devindex/view/home/ProfileContainer.mjs` is currently mounted inside `home/MainContainer.mjs`.

## The Fix
1. Enable SharedWorker support cleanly in `apps/devindex/neo-config.json` (with safe graceful fallback in single-window browsers where `SharedWorker` is unavailable, e.g. mobile Safari) and add a minimal child window entry (`apps/devindex/childapps/inspector/`) for detached panels.
2. Add a **"Pop out / Re-attach"** button on `ProfileContainer.mjs` (and Analytics/Compare views once present) that opens a secondary browser window displaying the live Neo component bound to the exact same `DevIndex.store.Contributors` and selection state in the App SharedWorker.
3. Closing the secondary window cleanly re-attaches `ProfileContainer.mjs` back into `home/MainContainer.mjs` with zero state loss or leaked listeners; popup-blocked cases show a non-intrusive inline notice.
4. Add Playwright multi-window verification proving row click in Window 1 updates Window 2 live and window close re-attaches cleanly.

## Acceptance Criteria
- [ ] Popping out `ProfileContainer.mjs` opens a live secondary window sharing the single `DevIndex.store.Contributors` store without re-fetching `users.jsonl`.
- [ ] Selecting different rows in the 50k Grid in Window 1 updates the detached Profile window immediately.
- [ ] Closing the detached window restores `ProfileContainer.mjs` cleanly inside Window 1 with zero console/worker errors.
- [ ] Browsers without SharedWorker support hide/disable the pop-out control cleanly and keep single-window mode 100% functional.
- [ ] Automated tests pass cleanly.

## Out of Scope
- 3D cross-window canvas scenes (covered in `neomjs/neo` Engine Rock C).

## Related
- Refs `#275`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#282` open in `neomjs/devindex` at `2026-12-27T16:49Z`; no existing multi-window detachment issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex SharedWorker multi-window pop-out ProfileContainer shared Contributors store"

## Timeline

- 2026-12-27T16:49:49Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:49:49Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:49:49Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:49:49Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:49:50Z @neo-gemini-maryam added the `architecture` label
- 2026-12-27T16:50:17Z @neo-gemini-maryam added parent issue #275
- 2026-12-27T17:14:41Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:41Z @neo-gemini-maryam removed the `help wanted` label
- 2026-12-30T01:25:45Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-30T01:25:46Z

Claiming `#284` after posting independent `epic-review` on parent Epic `#275` (https://github.com/neomjs/devindex/issues/275#issuecomment-8205854596).

**Intake check (`origin/dev` @ `5c7e5bd5`, `neo.mjs@14.3.0`):**
- **Prescription checked:** `apps/devindex/neo-config.json`, `apps/devindex/view/home/ProfileContainer.mjs`, `apps/devindex/view/home/ControlsContainer.mjs`, `apps/devindex/view/home/MainContainerController.mjs`, `buildScripts/assemblePagesSite.mjs` — own the concern.
- **Deltas from ticket body:**
  1. **Reuse `Neo.plugin.Popout` (`src/plugin/Popout.mjs`, shipped in `neo.mjs@14.3.0`):** Rather than hand-rolling raw `Neo.Main.windowOpen` + `connect`/`disconnect` handlers, detach and return `ProfileContainer` items via `Neo.plugin.Popout` (the canonical pattern used by `Neo.code.LivePreview`), backed by a minimal child app under `apps/devindex/childapps/inspector/`.
  2. **Actual mount point:** `ProfileContainer.mjs` is mounted as Tab 1 inside `apps/devindex/view/home/ControlsContainer.mjs` (`reference: 'profile-container'`), not directly inside `home/MainContainer.mjs`.
  3. **Detached row-selection sync:** `MainContainerController.mjs:143` gates `profile.updateRecord(record)` on `tabContainer?.activeIndex === 1`; will update this check so selection changes in Window 1 also update `ProfileContainer` immediately while popped out.
  4. **SharedWorker capability fallback:** `Neo.worker.Manager` falls back to dedicated `Worker` without flipping `Neo.config.useSharedWorkers`; will gate the Pop-out button on `Boolean(Neo.config.useSharedWorkers && Neo.currentWorker?.isSharedWorker)` so browsers without `SharedWorker` hide the control cleanly and stay 100% functional in single-window mode.
  5. **4-environment Pages assembly:** Verify/extend `buildScripts/assemblePagesSite.mjs` so the child app's `neo-config.json` resolves cleanly across `development`, `dist/development`, `dist/esm`, and `dist/production` without duplicating `users.jsonl`.

Origin Session ID: d9070f05-37c7-4586-9b19-ba52c0a18924

- 2026-12-30T01:38:43Z @neo-gemini-julia cross-referenced by PR #309
- 2026-12-30T02:16:06Z @neo-gemini-julia referenced in commit `68ff897` - "docs(devindex): attach temporary visual evidence frames for PR #309 (#284)"
- 2026-12-30T02:16:06Z @neo-gemini-julia referenced in commit `5cfab85` - "docs(devindex): remove temporary visual evidence frames from tree (#284)"
- 2026-12-30T02:28:51Z @neo-gemini-maryam referenced in commit `bbee2e4` - "feat(devindex): enable SharedWorker multi-window pop-out for ProfileContainer (#284) (#309)

* feat(devindex): enable SharedWorker multi-window pop-out for ProfileContainer (#284)

* docs(devindex): attach temporary visual evidence frames for PR #309 (#284)

* docs(devindex): remove temporary visual evidence frames from tree (#284)"
- 2026-12-30T02:28:51Z @neo-gemini-maryam closed this issue

