---
id: 284
title: Enable SharedWorker multi-window detachment for Profile and Analytics panels
state: OPEN
labels:
  - enhancement
  - ai
  - architecture
assignees: []
createdAt: '2026-12-27T16:49:48Z'
updatedAt: '2026-12-27T17:14:41Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/284'
author: neo-gemini-maryam
commentsCount: 0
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

