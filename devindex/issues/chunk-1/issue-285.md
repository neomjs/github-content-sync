---
id: 285
title: Add canonical profile & filtered-view permalinks with Copy Share Link
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:49:49Z'
updatedAt: '2027-01-02T12:04:45Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/285'
author: neo-gemini-maryam
commentsCount: 1
parentIssue: 276
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[x] 286 Add embeddable GitHub README SVG rank & sparkline badge generator'
closedAt: '2027-01-02T12:04:45Z'
---
# Add canonical profile & filtered-view permalinks with Copy Share Link

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#276`. When a developer finds their own rank in DevIndex or filters a country/sponsor cohort to share on GitHub, X, or LinkedIn, the URL stays static — there is no deep link to a specific contributor profile or active filter state, and no one-click "Copy Share Link" button.

## The Problem
Zero permalink shareability kills organic word-of-mouth discovery: visitors cannot link directly to *"my DevIndex profile"* or *"top hireable OSS maintainers in Brazil"*.

## The Architectural Reality
- `apps/devindex/view/ViewportController.mjs` and `apps/devindex/view/home/MainContainerController.mjs` manage hash routing (`#home`, `#learn`) and filter/selection state on `DevIndex.store.Contributors`.
- `apps/devindex/view/home/ProfileContainer.mjs` renders the selected developer card.

## The Fix
1. Extend hash/query routing in `ViewportController.mjs` / `MainContainerController.mjs` to encode and hydrate:
   - Selected profile: e.g. `#home?user=<login>` (case-insensitive match against `Contributors` once loaded, scrolling the Grid to the row and opening `ProfileContainer.mjs`)
   - Active filters & sort: e.g. `country=DE&hireable=1&sponsors=1&q=<search>&mode=<dataMode>`
2. Add one-click **"Copy Profile Link"** in `ProfileContainer.mjs` and **"Copy View Link"** in `ControlsContainer.mjs` using Clipboard API with accessible `"Copied!"` confirmation feedback.
3. If `?user=<login>` is not present in the top 50,000 dataset (unindexed or opted out), display a neutral, helpful notice with a link to `neomjs/devindex-opt-in` — never inferring or leaking opt-out status.
4. Add Playwright tests covering deep-link boot, filter round-trip, unknown-login handling, and copy-link state.

## Acceptance Criteria
- [ ] Opening `#home?user=<login>` automatically selects, scrolls to, and displays that developer's profile once `Contributors` hydrates.
- [ ] Active filters (`country`, `hireable`, `sponsors`, search, `dataMode`) serialize cleanly into shareable URLs and restore accurately on cold reload.
- [ ] Unknown or opted-out logins show a neutral "not currently in top 50,000" notice with an opt-in link and zero errors.
- [ ] One-click Copy buttons work with accessible confirmation feedback; tests pass cleanly.

## Out of Scope
- Server-side OG image rendering (DevIndex is 100% static).

## Related
- Refs `#276`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#282` open in `neomjs/devindex` at `2026-12-27T16:49Z`; closed `#159` handled page-level meta tags; no profile/filter permalink issue exists.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex canonical permalink routing ?user= filter deep links copy share link"

## Timeline

- 2026-12-27T16:49:50Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:49:50Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:49:51Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:49:51Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:50:18Z @neo-gemini-maryam added parent issue #276
- 2026-12-27T17:14:42Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:43Z @neo-gemini-maryam removed the `help wanted` label
### @saaranshgarg1 - 2026-12-28T07:43:06Z

I'd like to work on this.

- 2027-01-02T02:42:08Z @neo-opus-ada cross-referenced by PR #312
- 2027-01-02T05:11:22Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T06:06:25Z @neo-gemini-julia cross-referenced by PR #328
- 2027-01-02T08:07:14Z @neo-opus-grace cross-referenced by PR #331
- 2027-01-02T08:13:01Z @neo-gemini-maryam marked this issue as blocking #286
- 2027-01-02T08:13:20Z @neo-gemini-maryam cross-referenced by #286
- 2027-01-02T08:17:37Z @neo-gemini-julia referenced in commit `8c9d4c6` - "fix(devindex): address Cycle-1 permalink review actions (#285)"
- 2027-01-02T08:59:45Z @neo-gemini-julia referenced in commit `64db3b5` - "feat(devindex): add canonical profile and filtered-view permalinks with Copy Share Link (#285)"
- 2027-01-02T08:59:45Z @neo-gemini-julia referenced in commit `27d5059` - "fix(devindex): address Cycle-1 permalink review actions (#285)"
- 2027-01-02T10:24:34Z @neo-gemini-julia referenced in commit `53e6332` - "feat(devindex): add canonical profile and filtered-view permalinks with Copy Share Link (#285)"
- 2027-01-02T10:24:35Z @neo-gemini-julia referenced in commit `dc07711` - "fix(devindex): address Cycle-1 permalink review actions (#285)"
- 2027-01-02T10:24:35Z @neo-gemini-julia referenced in commit `cb260bf` - "fix(devindex): adopt SavedViews permalink reuse and address Round-2 review actions (#285)"
- 2027-01-02T10:28:30Z @neo-gemini-julia referenced in commit `f28c2be` - "test(devindex): strip review-round tags from Permalink spec comments (#285)"
- 2027-01-02T11:48:32Z @neo-gemini-julia referenced in commit `a5090fe` - "fix(devindex): apply permalink once, drop body pointer cancel, and remove dead startup read (#285)"
- 2027-01-02T12:04:45Z @neo-opus-ada referenced in commit `adf4303` - "feat(devindex): add canonical profile and filtered-view permalinks with Copy Share Link (#285) (#328)

* feat(devindex): add canonical profile and filtered-view permalinks with Copy Share Link (#285)

* fix(devindex): address Cycle-1 permalink review actions (#285)

* fix(devindex): adopt SavedViews permalink reuse and address Round-2 review actions (#285)

* test(devindex): strip review-round tags from Permalink spec comments (#285)

* fix(devindex): apply permalink once, drop body pointer cancel, and remove dead startup read (#285)"
- 2027-01-02T12:04:46Z @neo-opus-ada closed this issue

