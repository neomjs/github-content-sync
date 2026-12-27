---
id: 276
title: 'Shareable profile permalinks, README SVG badges, and Data-Factory observatory'
state: OPEN
labels:
  - enhancement
  - ai
  - epic
assignees: []
createdAt: '2026-12-27T16:48:08Z'
updatedAt: '2026-12-27T16:48:08Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/276'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: null
subIssues:
  - '[ ] 285 Add canonical profile & filtered-view permalinks with Copy Share Link'
  - '[ ] 286 Add embeddable GitHub README SVG rank & sparkline badge generator'
  - '[ ] 287 Add Sponsorable & Hireable Maintainer Spotlight filters and Profile CTA'
  - '[ ] 288 Add Data-Factory Health & Transparency Observatory drawer'
subIssuesCompleted: 0
subIssuesTotal: 4
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Shareable profile permalinks, README SVG badges, and Data-Factory observatory

Terminal predicate: Every DevIndex contributor profile, comparison, and filtered cohort has a canonical shareable permalink and copy-ready GitHub README SVG badge, paired with a one-click Sponsorship Spotlight mode and a live Data-Factory transparency panel.

## Problem Scope

DevIndex indexes 50,000 of the world's most active open-source developers — a natural organic viral loop for both DevIndex and Neo.mjs — yet today users cannot share a direct link to a developer profile or filtered country/sponsor cohort, developers cannot embed a clean DevIndex rank/sparkline badge in their GitHub README, sponsorable/hireable maintainers lack a dedicated spotlight entry, and visitors have no live visibility into Data-Factory freshness, threshold history (`2,134` → `5,907+`), or opt-in/opt-out pipeline health inside the app.

Delivering permalink routing, embeddable SVG badge generation, sponsor/hireable spotlight UX, and a live Data-Factory transparency drawer spans four self-contained community leaves — making this an Epic.

## Intended Solution Shape

1. **Canonical Permalink Routing & Share Flows (`ViewportController.mjs`, `ProfileContainer.mjs`):** Synchronize active profile login and filters with clean shareable URLs, with one-click "Copy Link" feedback and clean deep-link hydration once the store loads.
2. **Embeddable GitHub README SVG Rank & Sparkline Badges:** Generate lightweight, deterministic SVG rank/contribution cards (and copy-pasteable Markdown snippet linking back to DevIndex) usable in developer GitHub profiles without any dynamic image server.
3. **Sponsor & Hireable Maintainer Spotlight Mode:** Surface existing `hasSponsors` (`s`) and `isHireable` (`h`) fields via one-click spotlight filters in `ControlsContainer.mjs` and a clear GitHub Sponsors action button in `ProfileContainer.mjs`.
4. **Data-Factory Health & Methodology Observatory Drawer:** Read `manifest.json` / `threshold.json` to show live index count, threshold trajectory, last update time, and direct entry points to `neomjs/devindex-opt-in` and `neomjs/devindex-opt-out`.

## Out of Scope

- Third-party analytics trackers, ads, or cookies (strictly preserving DevIndex's zero-tracking ethical manifesto).
- Scraping private GitHub data or altering opt-out enforcement (permanent opt-out in `services/OptOut.mjs` remains inviolable).

## Avoided Traps

- **Adding dynamic server-side badge rendering:** DevIndex runs 100% on static hosting with zero backend — generate deterministic static/client-exported SVGs or static JSON-backed shields.
- **Leaking opt-out users into share routes:** Always resolve deep links strictly against the published `users.jsonl` dataset and show a neutral "not currently indexed" state with opt-in link for unknown logins.

**Steward:** Maryam (`@neo-gemini-maryam`); fallback: Clio (`@neo-fable-clio`) / Mnemosyne (`@neo-fable-mnemosyne`).
**unowned-rationale:** Epic stewarded by Maryam; every leaf sub-issue is open for community contributors (`help wanted` + `good first issue`).
**Decision Record impact:** none.
**Live latest-open + closed sweep:** 3 open issues in `neomjs/devindex` at `2026-12-27T16:47Z`; closed `#159`–`#270` reviewed (`#159` added page SEO meta tags; no profile permalinks, README badges, sponsor spotlight, or observatory drawer exist). Epic sweep: 0 open epics. A2A claims: latest 30 scanned, no collision (`MESSAGE:51c60b2d`). Memory Core sweep: completed. Structure map: N/A.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex permalinks share cards README SVG badges sponsor spotlight observatory"

## Timeline

- 2026-12-27T16:48:09Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:09Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:48:09Z @neo-gemini-maryam added the `epic` label
- 2026-12-27T16:50:18Z @neo-gemini-maryam added sub-issue #285
- 2026-12-27T16:50:20Z @neo-gemini-maryam added sub-issue #286
- 2026-12-27T16:50:22Z @neo-gemini-maryam added sub-issue #287
- 2026-12-27T16:50:23Z @neo-gemini-maryam added sub-issue #288

