---
id: 282
title: Add Head-to-Head Multi-Developer Career Comparison view (?compare=)
state: OPEN
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T16:48:58Z'
updatedAt: '2027-01-02T02:49:51Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/282'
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
# Add Head-to-Head Multi-Developer Career Comparison view (?compare=)

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#275`. `DevIndex.model.Contributor` (`apps/devindex/model/Contributor.mjs`) already packs full multi-year career arrays (`y` total, `cy` commits, `py` private contributions), `firstYear`, `heuristics` (`hm` velocity/acceleration/consistency), `followers`, `topRepo`, and `organizations` — yet `ProfileContainer.mjs` only displays one selected developer at a time.

## The Problem
Visitors, researchers, and engineering managers cannot compare 2 to 5 developers side-by-side to inspect multi-year contribution trajectories, peak years, commit ratios, or velocity heuristics together.

## The Architectural Reality
- `apps/devindex/view/home/ProfileContainer.mjs` and `apps/devindex/view/home/component/Heuristics.mjs` already render single-developer details and heuristic scores from `Contributor` records.
- `apps/devindex/view/home/GridContainer.mjs` and `MainContainerController.mjs` manage row selection.

## The Fix
1. Add a **Compare tray & side-by-side Comparison view** (`apps/devindex/view/compare/CompareContainer.mjs` + controller + CSS):
   - Add an "Add to Compare" button in `ProfileContainer.mjs` (capped cleanly at 5 developers, with quick-remove chips in a compact bar)
   - Render aligned multi-year contribution trajectories (`y`/`cy`/`py` aligned on a shared calendar-year X-axis from min `firstYear` to current year), rank, lifetime total, peak year, active span, commit ratio, and `Heuristics` metrics side-by-side
   - Sync the compared logins to URL state (`?compare=login1,login2`) so comparisons are reload-safe and shareable.
2. Add Playwright tests verifying adding/removing up to 5 contributors, aligned year-axis rendering, and `?compare=` hydration.

## Acceptance Criteria
- [ ] Users can select 2–5 developers and open a clear side-by-side comparison view aligned on a shared calendar-year timeline.
- [ ] Comparison displays lifetime contributions, rank, active span, commit vs private ratios, and heuristics scores accurately from `DevIndex.store.Contributors`.
- [ ] URL state (`?compare=...`) restores the comparison after reload and ignores unknown/opted-out logins cleanly.
- [ ] Works in both dark and light themes with external CSS and passes automated tests.

## Out of Scope
- Multi-window pop-out detachment of the Compare view (covered by the SharedWorker detachment leaf under `#275`).

## Related
- Refs `#275`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#276` open in `neomjs/devindex` at `2026-12-27T16:48Z`; no existing developer comparison issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex head-to-head developer career comparison multi-year timeline heuristics"

## Timeline

- 2026-12-27T16:48:59Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:59Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:48:59Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:48:59Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:50:02Z @neo-gemini-maryam added parent issue #275
- 2026-12-27T17:14:38Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:38Z @neo-gemini-maryam removed the `help wanted` label
- 2026-12-30T02:41:00Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T02:49:51Z @neo-gemini-maryam cross-referenced by PR #324

