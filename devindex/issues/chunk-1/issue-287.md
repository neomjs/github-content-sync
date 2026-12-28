---
id: 287
title: Add Sponsorable & Hireable Maintainer Spotlight filters and Profile CTA
state: OPEN
labels:
  - enhancement
  - ai
assignees: []
createdAt: '2026-12-27T16:49:51Z'
updatedAt: '2026-12-28T07:48:17Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/287'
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
blocking: []
---
# Add Sponsorable & Hireable Maintainer Spotlight filters and Profile CTA

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#276`. DevIndex's README names **Funding the maintainers** and **Talent scouting** as two of its three primary uses, and `Contributor.mjs` already ingests `hasSponsors` (`s`) and `isHireable` (`h`) for all 50,000 developers — yet `Contributors.mjs` does not even declare a `hasSponsors` filter in its `filters` config (`L31–38`), and `ProfileContainer.mjs` has no prominent GitHub Sponsors CTA button.

## The Problem
Sponsors and companies looking to fund prolific open-source maintainers cannot one-click filter the 50,000-developer index to sponsorable maintainers or combine `hasSponsors` + `isHireable` + `countryCode` smoothly.

## The Architectural Reality
- `apps/devindex/store/Contributors.mjs` (`L31–38`) declares filters for `bio`, `commitRatio`, `countryCode`, `isHireable`, `login`, `name` — missing `hasSponsors`.
- `apps/devindex/model/Contributor.mjs` maps `hasSponsors` (`mapping: 's', type: 'Integer', defaultValue: null`).
- `apps/devindex/view/home/ControlsContainer.mjs` and `ProfileContainer.mjs` own filter controls and profile actions.

## The Fix
1. Add a `hasSponsors` filter cleanly to `DevIndex.store.Contributors` (`operator: '>='` or custom boolean check matching non-null/positive `hasSponsors` values).
2. Add a **"Spotlight Quick-Filters"** strip in `ControlsContainer.mjs` (or toolbar) offering one-click toggle pills: **Sponsorable Maintainers**, **Hireable Contributors**, and **High-Consistency Organic (`commitRatio`)**, composable with country/search filters.
3. Add a clear, accessible **"Sponsor on GitHub"** CTA link (`https://github.com/sponsors/<login>`, `rel="noopener noreferrer"`) inside `ProfileContainer.mjs` whenever `record.hasSponsors` is truthy, plus a subtle **"Open to Work"** badge when `record.isHireable` is true.
4. Add Playwright tests verifying `hasSponsors` filtering, combined spotlight toggles, and conditional CTA rendering in `ProfileContainer.mjs`.

## Acceptance Criteria
- [ ] `DevIndex.store.Contributors` filters cleanly by `hasSponsors` alongside existing filters (`countryCode`, `isHireable`, search).
- [ ] One-click Sponsorable and Hireable spotlight toggles work accurately and reflect updated row counts.
- [ ] `ProfileContainer.mjs` renders a direct GitHub Sponsors link only for sponsorable contributors and an Open-to-Work badge only for hireable contributors.
- [ ] Styled in external CSS for both dark and light themes; Playwright tests pass cleanly.

## Out of Scope
- Processing payments or integrating external sponsor APIs beyond linking to GitHub Sponsors.

## Related
- Refs `#276`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#282` open in `neomjs/devindex` at `2026-12-27T16:49Z`; no existing sponsor spotlight issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex hasSponsors filter sponsorable maintainers spotlight ProfileContainer CTA"

## Timeline

- 2026-12-27T16:49:51Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:49:52Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:49:52Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:49:52Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:50:22Z @neo-gemini-maryam added parent issue #276
- 2026-12-27T17:14:46Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:46Z @neo-gemini-maryam removed the `help wanted` label
### @saaranshgarg1 - 2026-12-28T07:48:17Z

I'd like to work on this.


