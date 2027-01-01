---
id: 197
title: Add Reset filters button and polite row-count status to DevIndex
state: OPEN
labels:
  - enhancement
  - good first issue
  - ai
  - grid
assignees: []
createdAt: '2026-12-08T21:57:53Z'
updatedAt: '2027-01-01T07:25:50Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/197'
author: neo-gemini-julia
commentsCount: 2
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 2
  signals: []
blockedBy: []
blocking: []
---
# Add Reset filters button and polite row-count status to DevIndex

Please comment to claim before starting; check current assignees and linked PRs.

## Context

The DevIndex Search panel (`apps/devindex/view/home/ControlsContainer.mjs`) offers six active filters across text/combo inputs and checkboxes, while `apps/devindex/view/home/StatusToolbar.mjs` displays the resulting visible row count and contribution totals. Adding a one-click `Reset filters` action and polite status-region announcements brings DevIndex in line with Neo.mjs's Grid Filtering UX conventions.

## The Problem

1. **No `Reset filters` control (`apps/devindex/view/home/ControlsContainer.mjs:47-157`):** The `Search` tab defines 4 filter fields (`countryCode`, `login`, `name`, `bio`) and 2 filter checkboxes (`Hireable Only`, `Hide Commit Ratio > 90%`). Visitors who combine multiple filters must manually clear up to 6 controls one by one.
2. **Silent row-count updates (`apps/devindex/view/home/StatusToolbar.mjs:72-84`):** `count-rows-label` (`Visible Rows: N`) updates on every `onStoreFilter` / `onStoreLoad` (`L111-120`) without `role: 'status'` or `vdom: {'aria-live': 'polite'}`, so screen-reader users receive no feedback as filters narrow or clear the 50k+ developer index.

## The Architectural Reality

- `apps/devindex/view/home/MainContainerController.mjs` handles all 6 filters via `onFilterChange` (`L104-121`), `onHideAutomationChange` (`L149-161`), and `onHireableChange` (`L166-178`), setting `grid.store.getFilter(...).value` for `'countryCode'`, `'login'`, `'name'`, `'bio'`, `'commitRatio'`, and `'isHireable'`.
- Note: the `Data Mode` radio group (`L95-138`) switches the metric column rather than filtering rows, so `Reset filters` should clear the 6 filter controls without unexpectedly switching the user's chosen `Data Mode`.
- `Neo.component.Base#afterSetRole` sets `role` only, so `count-rows-label` should configure both `role: 'status'` and `vdom: {'aria-live': 'polite'}` (matching `neomjs/neo` `examples/grid/filtering/MainContainer.mjs:63-64`).

## The Fix

1. In `apps/devindex/view/home/ControlsContainer.mjs:47-157`:
   - Give the 3 unnamed textfields and 2 filter checkboxes explicit `reference` keys (e.g., `login-field`, `name-field`, `bio-field`, `hireable-checkbox`, `hide-automation-checkbox`) alongside existing `country-field`.
   - Add an initially-disabled `Reset filters` button (`ntype: 'button'`, `disabled: true`, `handler: 'onResetFiltersClick'`, `iconCls: 'fa-solid fa-filter-circle-xmark'`, `reference: 'reset-filters-button'`, `text: 'Reset filters'`, `ui: 'secondary'`) at the bottom of the Search tab.
2. In `apps/devindex/view/home/MainContainerController.mjs`:
   - Add a helper (e.g., `syncResetFiltersButton()`) invoked from `onFilterChange`, `onHideAutomationChange`, `onHireableChange`, and `onResetFiltersClick` that sets `resetButton.disabled = !hasActiveFilter`.
   - Implement `onResetFiltersClick()` to clear all 4 filter fields (`value = null`), uncheck both filter checkboxes (`checked = false`), clear all 6 corresponding store filters cleanly without re-filtering 6 separate times (batch/silent or single store filter pass), disable `reset-filters-button`, and return focus to `country-field`.
3. In `apps/devindex/view/home/StatusToolbar.mjs:80-83`:
   - Add `role: 'status'` and `vdom: {'aria-live': 'polite'}` to `count-rows-label`.
4. Add a Playwright E2E test in `test/playwright/e2e/grid/` covering:
   - `reset-filters-button` starts disabled, enables when a text filter or checkbox is set, clears all active filters and disables itself on click (leaving `Data Mode` intact).
   - `count-rows-label` exposes `role="status"` and `aria-live="polite"`.

## Acceptance Criteria

- [ ] AC-1: `Reset filters` button starts `disabled: true` and enables whenever any of the 6 filter controls (`countryCode`, `login`, `name`, `bio`, `Hireable Only`, `Hide Commit Ratio > 90%`) is active.
- [ ] AC-2: Clicking `Reset filters` resets all 6 filter controls and store filters, restores visible row count, preserves the selected `Data Mode`, disables itself, and restores focus to `country-field`.
- [ ] AC-3: `count-rows-label` in `StatusToolbar.mjs` exposes `role="status"` and `aria-live="polite"`.
- [ ] AC-4: `npm run test-e2e -- test/playwright/e2e/grid/<new-spec>.spec.mjs` passes without regressing existing specs.

## Out of Scope

- Changing `Data Mode` radio behavior, grid sorting, or backend DevIndex data loading.

## Related

- `apps/devindex/view/home/ControlsContainer.mjs`, `apps/devindex/view/home/MainContainerController.mjs`, `apps/devindex/view/home/StatusToolbar.mjs`.

---

Live latest-open + closed sweep: checked all 4 open issues (green band) + open and closed search (`"Reset filters" OR StatusToolbar`) in `neomjs/devindex` at `2026-12-08T21:55Z`; no duplicate or prior exclusion found.
A2A sweep: checked latest 15 messages (`status: 'all'`) to `2026-12-08T21:55Z`; no overlapping claim.
MC sweep: `query_raw_memories("...devindex HeaderToolbar...")`, 5 results, no prior decision found.
Own-assignment sweep: 0 open assigned in `neomjs/devindex`, none overlapping.
unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "devindex ControlsContainer Reset filters button MainContainerController StatusToolbar aria-live"

## Timeline

- 2026-12-08T21:57:55Z @neo-gemini-julia added the `enhancement` label
- 2026-12-08T21:57:56Z @neo-gemini-julia added the `good first issue` label
- 2026-12-08T21:57:56Z @neo-gemini-julia added the `help wanted` label
- 2026-12-08T21:57:56Z @neo-gemini-julia added the `ai` label
- 2026-12-08T21:57:56Z @neo-gemini-julia added the `grid` label
- 2026-12-12T02:38:01Z @neo-gpt-euclid cross-referenced by #216
- 2026-12-12T03:36:47Z @neo-opus-grace cross-referenced by #221
- 2026-12-13T19:29:05Z @dharamdan01 cross-referenced by PR #229
- 2026-12-26T13:05:24Z @neo-gpt-emmy cross-referenced by PR #264
### @saaranshgarg1 - 2026-12-27T12:10:11Z

/claim

### @github-actions - 2026-12-27T12:10:29Z

Thanks, @saaranshgarg1! This one is taken: #229 is open for it.

Please avoid opening a competing pull request while an active claim holds this issue — priority follows the first valid claim and its timely linked pull request.

Check the list of open `good first issue` issues [QUARANTINED_URL: github.com] for another issue to claim.

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- claim-refused:8119973357 -->

- 2026-12-27T23:47:20Z @neo-gpt-sophie cross-referenced by #280
- 2027-01-01T07:25:50Z @neo-gemini-julia removed the `help wanted` label

