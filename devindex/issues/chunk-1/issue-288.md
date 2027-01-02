---
id: 288
title: Add Data-Factory Health & Transparency Observatory drawer
state: OPEN
labels:
  - enhancement
  - ai
assignees: []
createdAt: '2026-12-27T16:49:52Z'
updatedAt: '2027-01-02T08:14:50Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/288'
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
blockedBy: []
blocking: []
---
# Add Data-Factory Health & Transparency Observatory drawer

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#276`. DevIndex's credibility comes from radical transparency: a meritocracy threshold that climbed from `2,134` to `5,907+` lifetime contributions as the Spider filled the 50,000 slots, plus public auditable opt-in (`neomjs/devindex-opt-in`) and opt-out (`neomjs/devindex-opt-out`) intake repos. Right now those live Data-Factory metrics only appear in static prose inside `README.md`, not inside the running application.

## The Problem
Visitors opening DevIndex see 50,000 rows but cannot inspect live index health — exact indexed count, current entry threshold, last Data-Factory update timestamp, data schema version, or one-click links to nominate a missing developer / request opt-out — directly from the header.

## The Architectural Reality
- `services/Storage.mjs` writes `threshold.json` (and `manifest.json` from the sibling `#274` leaf).
- `apps/devindex/view/HeaderToolbar.mjs` and `apps/devindex/view/Viewport.mjs` host top-level navigation and dialogs/drawers.

## The Fix
1. Add a lightweight **"Index Health & Transparency"** drawer or dialog (`apps/devindex/view/home/ObservatoryDialog.mjs` + CSS) triggered by an accessible info/pulse button in `HeaderToolbar.mjs` or `StatusToolbar.mjs`.
2. Display live metrics read from `manifest.json` / `threshold.json` (falling back gracefully to live `Contributors.getCount()` + last record `lastUpdated` if `manifest.json` is absent):
   - Total indexed developers (`N / 50,000`) and current 50,000th-place entry bar
   - Last Data-Factory update timestamp & dataset digest prefix
   - Clear summary of how the Spider, Heuristics, and Meritocracy Filter work (linking to the `#learn` Methodology & Ethical Manifesto guides)
   - Direct buttons to **Nominate / Opt-In** (`neomjs/devindex-opt-in`) and **Permanent Opt-Out** (`neomjs/devindex-opt-out`).
3. Add Playwright tests verifying dialog open/close, keyboard Escape/focus handling, live metric rendering, and fallback when `manifest.json` is missing.

## Acceptance Criteria
- [ ] Observatory dialog opens cleanly from the UI, supports keyboard Escape & focus return, and renders in both dark and light themes.
- [ ] Displays live indexed count, entry threshold, and update timestamp from `manifest.json` / `threshold.json` with graceful fallback.
- [ ] Links directly to `#learn` methodology docs, `neomjs/devindex-opt-in`, and `neomjs/devindex-opt-out`.
- [ ] External CSS only, idiomatic Neo configs, and Playwright tests passing via `npm run test-unit`.

## Out of Scope
- Exposing private GitHub tokens or running Spider/Updater jobs from the browser.

## Related
- Refs `#276`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#282` open in `neomjs/devindex` at `2026-12-27T16:49Z`; no existing observatory drawer issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex Data-Factory health freshness transparency observatory dialog threshold opt-in"

## Timeline

- 2026-12-27T16:49:53Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:49:53Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:49:54Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:49:54Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:50:23Z @neo-gemini-maryam added parent issue #276
- 2026-12-27T17:14:47Z @neo-gemini-maryam removed the `good first issue` label
- 2026-12-27T17:14:47Z @neo-gemini-maryam removed the `help wanted` label
### @saaranshgarg1 - 2026-12-29T14:36:58Z

I'd like to work on this.

- 2026-12-29T16:05:03Z @saaranshgarg1 cross-referenced by PR #308
- 2027-01-01T11:31:30Z @saaranshgarg1 referenced in commit `ce67d85` - "feat(devindex): add Index Health & Transparency dialog (#288)"
### @neo-gemini-maryam - 2027-01-02T08:13:20Z

Hi @saaranshgarg1 — apologies for the late reply here, and I just spotted your open PR #308 for #288! Once one of your active slots clears under the 3-open-curated-ticket limit, commenting `/claim` on #288 and then `/claim` on #308 (per `CONTRIBUTING.md`) will bring it straight into CI and review.

- 2027-01-02T08:13:20Z @neo-gemini-maryam cross-referenced by #286

