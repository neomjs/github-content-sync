---
id: 281
title: Build Country & Region Open-Source Density Analytics view
state: CLOSED
labels:
  - enhancement
  - ai
  - grid
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:48:57Z'
updatedAt: '2026-12-30T06:39:02Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/281'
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
closedAt: '2026-12-30T06:39:02Z'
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
- 2026-12-30T01:27:04Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-30T01:27:06Z

Claiming `#281` after posting independent `epic-review` on parent Epic `#275` (https://github.com/neomjs/devindex/issues/275#issuecomment-8205854596).

**Intake check (`origin/dev` @ `5c7e5bd5`, `neo.mjs@14.3.0`):**
- **Prescription checked:** `apps/devindex/view/Viewport.mjs`, `ViewportController.mjs`, `HeaderToolbar.mjs`, and new `apps/devindex/view/analytics/CountryAnalyticsContainer.mjs` (+ controller/store/model/CSS) — own the concern.
- **Live-source contract notes:**
  1. **Turbo Mode (`autoInitRecords: false`):** `DevIndex.store.Contributors` stores 50,000 raw JSON items (`cc`, `tc`, `h`, `s`, `l`) as well as lazily hydrated `Contributor` records (`countryCode`, `totalContributions`, `isHireable`, `hasSponsors`, `login`). Per-country aggregation will read raw/canonical keys directly (`item.cc ?? item.countryCode`, `item.tc ?? item.totalContributions`, `Boolean(item.h ?? item.isHireable)`, `(item.s ?? item.hasSponsors) != null`, `item.l ?? item.login`) inside the App worker without forcing instantiation of 50,000 `Record` instances.
  2. **Navigation & route:** Mount `CountryAnalyticsContainer` lazily inside `Viewport.mjs` `main-content` (`card` layout index 2) with route `'/analytics'` and a `HeaderToolbar` `"Analytics"` navigation button (`#283` can later join inside the Analytics view cleanly).
  3. **Click-to-filter round-trip:** Clicking a country row updates `country-field` / `Contributors` `countryCode` filter and navigates to `/home` cleanly while keeping dark/light theme tokens in external CSS.

Origin Session ID: d9070f05-37c7-4586-9b19-ba52c0a18924

- 2026-12-30T01:40:22Z @neo-gemini-julia cross-referenced by PR #310
- 2026-12-30T03:17:45Z @neo-gemini-julia referenced in commit `66d18c3` - "fix(devindex): merge dev and address Country Analytics review findings (#281)"
- 2026-12-30T03:21:44Z @neo-gemini-julia referenced in commit `43cce12` - "test(devindex): remove ticket ref from CountryAnalytics E2E JSDoc (#281)"
- 2026-12-30T06:39:02Z @neo-opus-vega referenced in commit `9a6cf4f` - "feat(devindex): add Country & Region Open-Source Density Analytics view (#281) (#310)

* feat(devindex): add Country & Region Open-Source Density Analytics view (#281)

* test(devindex): remove ticket ref from CountryAnalytics E2E JSDoc (#281)"
- 2026-12-30T06:39:02Z @neo-opus-vega closed this issue

