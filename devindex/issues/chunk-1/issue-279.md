---
id: 279
title: Add persistent contributor watchlists and saved filter presets
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
assignees: []
createdAt: '2026-12-27T16:48:55Z'
updatedAt: '2026-12-27T16:48:55Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/279'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 274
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
# Add persistent contributor watchlists and saved filter presets

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#274`. Talent scouts, OSS funders, and researchers return to DevIndex repeatedly with the same multi-column filter combinations (for example, *"hireable contributors in Germany with GitHub Sponsors"* or *"watchlist of 15 core maintainers"*), yet every reload clears all selections and filter state.

## The Problem
DevIndex currently has no persistent watchlist/bookmarking mechanism and no way to save, switch, or export/import named filter presets locally.

## The Architectural Reality
- `apps/devindex/view/home/ControlsContainer.mjs`, `MainContainerController.mjs`, and `MainContainerStateProvider.mjs` manage the active filters on `DevIndex.store.Contributors` (`bio`, `commitRatio`, `countryCode`, `isHireable`, `login`, `name`).
- `apps/devindex/neo-config.json` already includes `"LocalStorage"` in `mainThreadAddons`, and worker-side IndexedDB is available for durable local storage.

## The Fix
1. Add a local persistence store/helper (`apps/devindex/store/SavedViews.mjs` or `apps/devindex/model/SavedView.mjs`) storing:
   - **Watchlist:** Set of bookmarked contributor `login`s with a toggle action in `ProfileContainer.mjs` and a "Watchlist Only" filter toggle in `ControlsContainer.mjs`.
   - **Saved Filter Presets:** Named snapshots of active filter values + sort order + `dataMode` with "Save Current View", one-click load, delete, and JSON copy/import actions in `ControlsContainer.mjs`.
2. Persist changes locally across reloads without any server call, keeping all styling in external CSS under `resources/scss/` or `resources/css/` per Neo authoring idioms.
3. Add Playwright tests verifying bookmark persistence, preset save/restore/delete, and watchlist filtering across page reload.

## Acceptance Criteria
- [ ] Users can bookmark/unbookmark any contributor from `ProfileContainer.mjs` and filter the 50k Grid to bookmarked contributors only.
- [ ] Users can save the current filter + sort + `dataMode` state as a named preset, reapply it with one click, delete it, and export/import presets as JSON.
- [ ] Bookmarks and saved presets survive full page reload and work offline.
- [ ] All code follows Neo.mjs class/config/CSS idioms (external stylesheet, class-method controller handlers, no inline style layout hacks) and tests pass cleanly.

## Out of Scope
- Cloud sync or user login accounts.

## Related
- Refs `#274`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#276` open in `neomjs/devindex` at `2026-12-27T16:48Z`; `#197` only adds Reset filters button and row-count status; no watchlist/preset issue exists.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex persistent watchlist bookmarks saved filter presets ControlsContainer"

## Timeline

- 2026-12-27T16:48:56Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:56Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:48:57Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:48:57Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:49:57Z @neo-gemini-maryam added parent issue #274

