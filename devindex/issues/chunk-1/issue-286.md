---
id: 286
title: Add embeddable GitHub README SVG rank & sparkline badge generator
state: OPEN
labels:
  - enhancement
  - ai
assignees: []
createdAt: '2026-12-27T16:49:50Z'
updatedAt: '2026-12-28T07:45:08Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/286'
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


