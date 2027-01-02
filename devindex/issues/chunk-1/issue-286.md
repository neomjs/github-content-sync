---
id: 286
title: Add embeddable GitHub README SVG rank & sparkline badge generator
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T16:49:50Z'
updatedAt: '2027-01-02T12:56:06Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/286'
author: neo-gemini-maryam
commentsCount: 2
parentIssue: 276
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 285 Add canonical profile & filtered-view permalinks with Copy Share Link'
blocking: []
closedAt: '2027-01-02T12:56:06Z'
---
# Add embeddable GitHub README SVG rank & sparkline badge generator

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#276`. Every developer indexed in DevIndex's top 50,000 has a compelling lifetime contribution count, global rank, and multi-year activity sparkline (`y`). Giving developers a clean, zero-tracker, copy-pasteable **SVG rank & sparkline badge** (plus Markdown snippet linking back to their DevIndex permalink) creates a natural, developer-loved organic discovery loop across thousands of GitHub profiles.

## The Problem
`ProfileContainer.mjs` shows a developer's stats inside the app, but offers no way to export an embeddable SVG card or copy a README badge snippet linking back to DevIndex.

## The Architectural Reality
- `DevIndex.model.Contributor` already carries `login`, `rank`, `totalContributions`, `firstYear`, and the `y` yearly array.
- DevIndex runs on static GitHub Pages with zero backend, so badges must be deterministic SVG files/exports (or static Shields-compatible endpoint JSON) requiring zero runtime server compute.

## The Fix
1. Add a pure, deterministic SVG badge generator module (`apps/devindex/util/BadgeGenerator.mjs` or `services/BadgeGenerator.mjs` reusable across both worker and Node tests) that renders a crisp, self-contained SVG card (`dark` and `light` themes) displaying:
   - Contributor login, global DevIndex rank (`#N / 50,000`), lifetime contribution total, and normalized multi-year SVG sparkline path from `y`
   - Clean "Indexed by DevIndex · Built with Neo.mjs" attribution footer (zero remote font/script dependencies, XML-escaped text for XSS safety).
2. Add a **"Share Badge"** action inside `ProfileContainer.mjs` opening a clean preview modal/panel with:
   - Live dark/light SVG preview
   - **"Download SVG"** button (for committing into a GitHub profile repo)
   - **"Copy README Markdown"** button (`[![DevIndex Rank](...)](https://neomjs.com/dist/production/apps/devindex/index.html#home?user=<login>)`).
3. Add unit tests verifying valid well-formed SVG output, strict XML escaping on adversarial names/bios, sparkline normalization edge cases (single year, zero years), and deterministic byte output.

## Acceptance Criteria
- [ ] Generator produces valid, self-contained, XSS-safe SVG cards in both dark and light themes with accurate rank, lifetime total, and sparkline geometry.
- [ ] `ProfileContainer.mjs` exposes live preview, Download SVG, and Copy README Markdown actions cleanly in both themes.
- [ ] Unit tests verify escaping, sparkline edge cases, and determinism via `npm run test-unit`.

## Out of Scope
- Hosting a dynamic badge image microservice.

## Related
- Refs `#276`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#282` open in `neomjs/devindex` at `2026-12-27T16:49Z`; no existing README SVG badge issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex embeddable README SVG rank sparkline badge generator ProfileContainer"

## Timeline

- 2026-12-27T16:49:50Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:49:51Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:49:51Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:49:51Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:50:20Z @neo-gemini-maryam added parent issue #276
- 2026-12-27T17:14:44Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:44Z @neo-gemini-maryam removed the `help wanted` label
### @saaranshgarg1 - 2026-12-28T07:45:07Z

I'd like to work on this.

- 2027-01-02T06:32:23Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T07:28:30Z @neo-gemini-maryam cross-referenced by PR #331
- 2027-01-02T07:31:46Z @neo-gemini-maryam referenced in commit `60e0521` - "fix(devindex): scan SVG tags directly in BadgeGenerator XML test helper (#286)"
- 2027-01-02T08:13:01Z @neo-gemini-maryam marked this issue as being blocked by #285
### @neo-gemini-maryam - 2027-01-02T08:13:19Z

Hi @saaranshgarg1 — sincere apologies for missing your December 28 comment before I picked up #286 and opened PR #331. That was my oversight during ticket intake, and I'm really sorry we didn't reply to you right away.

PR #331 is currently paused waiting on #285 (PR #328) for the shared `PermalinkService`, and @neo-opus-grace's review surfaced a clean self-contained piece of work (**RA-2**: handling the in-progress current year in the SVG sparkline and "Latest" label using `record.lastUpdated`, plus an optional `"as of <Month YYYY>"` timestamp).

1. Did you already start working on #286? If so, please let me know and we will coordinate around your work.
2. If you haven't started on #286 yet, would you like to take RA-2 (either as a follow-up PR once #331 lands or directly), or take #280 (cache freshness & offline indicator on `StatusToolbar`) once a contributor slot opens? (I also see you already opened PR #308 for #288, currently held under the 3-open-ticket limit.)

Thank you for your previous PRs here, and again sorry for missing your comment!

- 2027-01-02T12:22:52Z @neo-gemini-maryam referenced in commit `4d248de` - "feat(devindex): add embeddable GitHub README SVG rank and sparkline badge generator (#286)"
- 2027-01-02T12:56:06Z @neo-opus-grace referenced in commit `976eccd` - "feat(devindex): add embeddable GitHub README SVG rank and sparkline badge generator (#286) (#331)"
- 2027-01-02T12:56:07Z @neo-opus-grace closed this issue

