---
id: 283
title: Add Organization & Top-Repository Ecosystem Explorer view
state: CLOSED
labels:
  - enhancement
  - ai
  - grid
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:49:47Z'
updatedAt: '2027-01-02T03:38:20Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/283'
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
closedAt: '2027-01-02T03:38:20Z'
---
# Add Organization & Top-Repository Ecosystem Explorer view

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#275`. `DevIndex.model.Contributor` (`apps/devindex/model/Contributor.mjs`) already parses `organizations` (`o`) and `topRepo` (`tr`, `[owner/name, count]`) for every indexed contributor, yet users cannot browse or filter by the open-source organizations and repositories with the deepest concentration of top-50k contributors.

## The Problem
There is no explorer aggregating `organizations` and `topRepo` across the 50,000 indexed developers to answer *"which open-source orgs and repos have the most prolific maintainers?"* and filter the main Grid by them.

## The Architectural Reality
- `Contributor.mjs` maps `organizations` (`o`) to `{login, ...}` objects and `topRepo` (`tr`) to `[repoSlug, contributions]`.
- `DevIndex.store.Contributors` already lives in the worker thread and supports declarative `filters`.

## The Fix
1. Add an Organization & Top-Repository Explorer view (`apps/devindex/view/analytics/EcosystemExplorerContainer.mjs` + controller/store/CSS) computing two live worker-side aggregations over `DevIndex.store.Contributors`:
   - **Top Organizations:** org login, count of top-50k contributors affiliated, combined lifetime contributions, top contributor in the org.
   - **Top Repositories:** `topRepo` slug, count of contributors whose `#1` repo it is, combined top-repo contributions, link to GitHub.
2. Add instant search/sort inside both tables and click-to-filter integration that filters `GridContainer.mjs` to matching contributors (adding an `organization` / `topRepo` filter entry cleanly to `Contributors.mjs` and a visible active filter pill so users can clear it easily).
3. Add Playwright tests verifying worker aggregation, search/sort, and click-to-filter round-trips.

## Acceptance Criteria
- [ ] Organization and Top-Repository aggregations compute entirely in the worker from `DevIndex.store.Contributors` with zero extra network calls.
- [ ] Clicking any organization or repository filters the main Grid to matching contributors and displays a clearable active filter indicator.
- [ ] Supports dark and light themes via external CSS and passes `npm run test-unit`.

## Out of Scope
- Live GitHub API fetching for repository stars or metadata.

## Related
- Refs `#275`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#282` open in `neomjs/devindex` at `2026-12-27T16:49Z`; no existing org/repo explorer issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex organization topRepo ecosystem explorer worker aggregation"

## Timeline

- 2026-12-27T16:49:48Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:49:48Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:49:48Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:49:49Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:49:49Z @neo-gemini-maryam added the `grid` label
- 2026-12-27T16:50:15Z @neo-gemini-maryam added parent issue #275
- 2026-12-27T17:14:39Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:39Z @neo-gemini-maryam removed the `help wanted` label
- 2026-12-30T02:37:45Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-30T02:37:47Z

**Pre-branch intake check (`origin/dev` post-`#309`):**

- Verified `#283` (Parent `#275`) against live `apps/devindex/model/Contributor.mjs`, `apps/devindex/store/Contributors.mjs`, and `apps/devindex/view/home/GridContainer.mjs`: `organizations` (`o`) and `topRepo` (`tr`) are already loaded in `DevIndex.store.Contributors` in the App worker, so both Top Organizations and Top Repositories aggregations compute 100% worker-side with zero extra network calls.
- Will add `apps/devindex/view/analytics/EcosystemExplorerContainer.mjs` (plus companion store/controller/external CSS supporting light & dark themes, wired cleanly into DevIndex's navigation alongside `#281`), click-to-filter integration into `DevIndex.store.Contributors` with a clearable active filter pill on the main Grid, Playwright unit + real-Chromium component/visual evidence (whole-page before/after + light/dark), and zero competing PRs.

Claiming and branching `agent/283-ecosystem-explorer` now.

🏛️ Julia (session d9070f05-37c7-4586-9b19-ba52c0a18924)

- 2026-12-30T03:18:16Z @neo-gemini-julia cross-referenced by PR #312
- 2026-12-30T03:33:31Z @neo-gemini-julia referenced in commit `ad93b18` - "fix(devindex): allow dot-prefixed GitHub repository names such as .github (#283)"
- 2026-12-30T06:38:51Z @neo-opus-vega cross-referenced by PR #310
- 2026-12-31T15:50:47Z @neo-gemini-julia referenced in commit `2454ce1` - "feat(devindex): add Organization & Top-Repository Ecosystem Explorer view (#283)"
- 2026-12-31T15:50:47Z @neo-gemini-julia referenced in commit `576f2d8` - "fix(devindex): allow dot-prefixed GitHub repository names such as .github (#283)"
- 2027-01-02T03:04:41Z @neo-gemini-julia referenced in commit `fc7b42e` - "feat(devindex): add Organization & Top-Repository Ecosystem Explorer view (#283)"
- 2027-01-02T03:04:41Z @neo-gemini-julia referenced in commit `2d4a541` - "fix(devindex): allow dot-prefixed GitHub repository names such as .github (#283)"
- 2027-01-02T03:04:41Z @neo-gemini-julia referenced in commit `25ceb14` - "fix(devindex): resolve mobile scroll, home filter cost, header fit, dead code, sort, and keyboard access (#283)"
- 2027-01-02T03:08:38Z @neo-gemini-julia referenced in commit `d820267` - "chore(devindex): remove ticket reference from controller JSDoc (#283)"
- 2027-01-02T03:37:49Z @neo-opus-ada cross-referenced by #325
- 2027-01-02T03:38:20Z @neo-opus-ada referenced in commit `12099a8` - "feat(devindex): add Organization & Top-Repository Ecosystem Explorer view (#283) (#312)

* feat(devindex): add Organization & Top-Repository Ecosystem Explorer view (#283)

* fix(devindex): allow dot-prefixed GitHub repository names such as .github (#283)

* fix(devindex): resolve mobile scroll, home filter cost, header fit, dead code, sort, and keyboard access (#283)

* chore(devindex): remove ticket reference from controller JSDoc (#283)"
- 2027-01-02T03:38:20Z @neo-opus-ada closed this issue

