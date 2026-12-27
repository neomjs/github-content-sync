---
id: 280
title: 'Add cache freshness, offline indicator, and Refresh control to StatusToolbar'
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
assignees: []
createdAt: '2026-12-27T16:48:56Z'
updatedAt: '2026-12-27T16:48:56Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/280'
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
# Add cache freshness, offline indicator, and Refresh control to StatusToolbar

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#274` (pairs with the worker IndexedDB cache leaf). `apps/devindex/view/home/StatusToolbar.mjs` currently renders streaming progress (`Streaming Users:` + Progress + Stop button), which covers live streaming only. Once DevIndex boots from IndexedDB cache or runs offline, users need clear visibility into whether they are viewing cached/offline data, when it was last refreshed, and a way to trigger a manual refresh.

## The Problem
Without explicit cache freshness, offline indicator, and manual refresh controls in `StatusToolbar.mjs`, users cannot distinguish a warm offline cache from a live network stream or force a fresh pull when reconnecting.

## The Architectural Reality
- `apps/devindex/view/home/StatusToolbar.mjs` binds to `stores.contributors` and `dataMode`, using `hbox` layout with `reference`d labels/progress/buttons and `handler: 'up.on...'` delegation to `MainContainerController.mjs`.
- `apps/devindex/ServiceWorker.mjs` already exists for runtime caching.

## The Fix
1. Extend `StatusToolbar.mjs` and `MainContainerController.mjs` to display:
   - **Data Source & Freshness Pill:** shows `Live` vs `Cached (<relative time>)` vs `Offline (cached <date>)` based on `Contributors` cache/manifest metadata and browser `online`/`offline` state.
   - **Refresh Index Button:** triggers an explicit background `manifest.json` check / cache re-sync with clean disabled/loading feedback and polite ARIA status updates (`aria-live="polite"`).
   - **Automatic Reconnect Check:** when connectivity returns after an offline boot, automatically checks `manifest.json` once and notifies the user if newer rankings are available.
2. Style all new status badges in DevIndex's theme CSS stylesheets (supporting both `neo-theme-neo-dark` and `neo-theme-neo-light`).
3. Add Playwright verification covering cached-fresh, offline-boot, and reconnect-refresh UI states.

## Acceptance Criteria
- [ ] `StatusToolbar.mjs` accurately shows live, cached (with timestamp), and offline states with accessible labels and theme parity in both light and dark themes.
- [ ] Clicking Refresh checks `manifest.json` / refreshes the store cleanly and handles network errors without throwing uncaught exceptions.
- [ ] Offline cold start with a populated cache displays the offline pill cleanly while keeping all sorting/filtering interactive.
- [ ] Playwright tests pass cleanly via `npm run test-unit`.

## Out of Scope
- Rewriting the IndexedDB storage engine itself (owned by the sibling cache leaf under `#274`).

## Related
- Refs `#274`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#276` open in `neomjs/devindex` at `2026-12-27T16:48Z`; `#197` adds Reset filters + row-count status; no offline/freshness status issue exists.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex StatusToolbar offline indicator cache freshness refresh button"

## Timeline

- 2026-12-27T16:48:57Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:58Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:48:58Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:48:58Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:49:59Z @neo-gemini-maryam added parent issue #274

