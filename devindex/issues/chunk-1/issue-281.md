---
id: 281
title: Build Country & Region Open-Source Density Analytics view
state: OPEN
labels:
  - enhancement
  - ai
  - grid
assignees: []
createdAt: '2026-12-27T16:48:57Z'
updatedAt: '2026-12-27T17:14:36Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/281'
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
# Build Country & Region Open-Source Density Analytics view

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#275`. DevIndex's README highlights policy and research as a core purpose (*"Per-country contribution totals against active-user counts expose structural disparities in who sustains public digital infrastructure"*), and `DevIndex.model.Contributor` already carries normalized ISO `countryCode` (`cc`), `totalContributions` (`tc`), `isHireable` (`h`), and `hasSponsors` (`s`) for all 50,000 developers — yet there is no view aggregating them by country or region.

## The Problem
Visitors cannot see which countries have the highest open-source density, median lifetime contributions, sponsorable maintainer share, or hireable top contributors without exporting data externally.

## The Architectural Reality
- `apps/devindex/view/Viewport.mjs` uses a `card` layout (`reference: 'main-content'`) switched from `HeaderToolbar.mjs`, currently hosting `home/MainContainer.mjs` and `learn/MainContainer.mjs`.
- `DevIndex.store.Contributors` already holds all 50,000 raw records in the App worker with a `countryCode` filter (`property: 'countryCode', operator: '==='`).

## The Fix
1. Add a new lazy-loaded Analytics card view (`apps/devindex/view/analytics/CountryAnalyticsContainer.mjs` + controller/store/CSS) reachable from `HeaderToolbar.mjs` (or a tab inside Analytics) that computes live per-`countryCode` aggregates directly in the App worker over `DevIndex.store.Contributors`:
   - Country name + flag/code
   - Indexed developer count & `%` of top 50k
   - Total & median lifetime contributions
   - Sponsorable count (`hasSponsors`) and Hireable count (`isHireable`)
   - Top contributor login per country
2. Render the aggregated table in a sortable `Neo.grid.Container` (with compact bar/sparkline visualization in CSS or canvas) where clicking any country row jumps straight to the main Grid pre-filtered by `countryCode`.
3. Add Playwright unit/e2e tests verifying aggregation accuracy against synthetic contributor fixtures and click-to-filter navigation.

## Acceptance Criteria
- [ ] Country aggregations compute entirely in the worker from `DevIndex.store.Contributors` with zero extra network fetches and zero main-thread blocking.
- [ ] Table sorts by developer count, total contributions, median contributions, sponsorable count, and hireable count cleanly.
- [ ] Clicking a country filters the main `GridContainer.mjs` to that `countryCode` and switches back smoothly.
- [ ] Supports both `neo-theme-neo-dark` and `neo-theme-neo-light`, uses external CSS, and passes automated tests.

## Out of Scope
- External third-party mapping tiles or backend country APIs.

## Related
- Refs `#275`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#276` open in `neomjs/devindex` at `2026-12-27T16:48Z`; no existing country analytics issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex country region FOSS density analytics grid click-to-filter"

## Timeline

- 2026-12-27T16:48:57Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:58Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:48:58Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:48:58Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:48:58Z @neo-gemini-maryam added the `grid` label
- 2026-12-27T16:50:00Z @neo-gemini-maryam added parent issue #275
- 2026-12-27T17:14:36Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:36Z @neo-gemini-maryam removed the `help wanted` label

