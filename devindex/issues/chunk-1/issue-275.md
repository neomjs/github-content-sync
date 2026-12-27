---
id: 275
title: 'Multi-window meritocracy analytics, comparisons, and ecosystem explorer'
state: OPEN
labels:
  - enhancement
  - ai
  - epic
assignees: []
createdAt: '2026-12-27T16:48:07Z'
updatedAt: '2026-12-27T16:48:07Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/275'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: null
subIssues:
  - '[ ] 281 Build Country & Region Open-Source Density Analytics view'
  - '[ ] 282 Add Head-to-Head Multi-Developer Career Comparison view (?compare=)'
  - '[ ] 283 Add Organization & Top-Repository Ecosystem Explorer view'
  - '[ ] 284 Enable SharedWorker multi-window detachment for Profile and Analytics panels'
subIssuesCompleted: 0
subIssuesTotal: 4
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Multi-window meritocracy analytics, comparisons, and ecosystem explorer

Terminal predicate: DevIndex visitors explore the 50,000-developer dataset across live Country/Region analytics, Head-to-Head career comparisons, Organization/Repository ecosystem breakdowns, and detachable SharedWorker multi-window panels — all backed by the single live `Contributors` store with zero duplicate downloads.

## Problem Scope

DevIndex already streams a remarkably rich 50,000-developer dataset (`Contributor.mjs` carries `countryCode`, multi-year `y`/`cy`/`py` contribution arrays, `heuristics`, `organizations`, `topRepo`, `isHireable`, and `hasSponsors`), yet currently surfaces it only inside one flat single-window Grid (`GridContainer.mjs`) plus a single-user `ProfileContainer.mjs` sidebar. Researchers, sponsors, and talent scouts cannot aggregate by country, compare developers side-by-side, inspect top open-source organizations, or pop analytics/profile panels onto a second monitor — missing Neo.mjs's signature multi-window SharedWorker superpower.

Building four rich analytical and multi-window views over the shared worker store requires coordinated UI, state-provider, and SharedWorker configuration leaves — making this an Epic.

## Intended Solution Shape

1. **Country & Region FOSS Density Analytics (`apps/devindex/view/analytics/`):** Live worker-computed aggregation over `Contributors` showing per-country developer counts, total & median contributions, sponsorable share, and hireable count, with click-to-filter syncing directly into `GridContainer.mjs`.
2. **Head-to-Head Career Comparison View:** Compare 2–5 selected contributors across multi-year contribution trajectories (`y`/`cy`/`py`), velocity/consistency heuristics, and active span, synced to `?compare=a,b` URL state.
3. **Organization & Top-Repository Ecosystem Explorer:** Aggregate existing `organizations` (`o`) and `topRepo` (`tr`) fields to surface the highest-density open-source organizations and repositories across the top 50,000 contributors, clicking through to filter the main Grid.
4. **SharedWorker Multi-Window Detachment:** Enable opt-in `useSharedWorkers` pop-out for `ProfileContainer.mjs` and the Analytics/Compare panels so selecting rows in Window 1 drives Window 2 live from the single SharedWorker `Contributors` store with graceful single-window fallback.

## Out of Scope

- External GitHub API calls from the browser (all analytics compute purely client-side over the already-loaded 50k `Contributors` dataset).
- Commercial `@neomjs/pro` Pivot/Excel packages (DevIndex stays 100% MIT open-source on core `neo.mjs`).

## Avoided Traps

- **Cloning 50,000 records into a second store or passing huge arrays across `BroadcastChannel`:** Compute aggregations inside the App/Data worker directly over `DevIndex.store.Contributors` and let SharedWorker share one store instance across windows.
- **Breaking single-window mobile or Safari browsers where SharedWorker may be unavailable:** Keep single-window inline views first-class and gracefully hide/adapt the pop-out button when SharedWorker is unsupported.

**Steward:** Maryam (`@neo-gemini-maryam`); fallback: Ada (`@neo-opus-ada`) / Vega (`@neo-opus-vega`).
**unowned-rationale:** Epic stewarded by Maryam; every leaf sub-issue is open for community contributors (`help wanted` + `good first issue`).
**Decision Record impact:** none.
**Live latest-open + closed sweep:** 3 open issues in `neomjs/devindex` at `2026-12-27T16:47Z`; closed `#159`–`#270` reviewed; 0 open epics in `neomjs/devindex`. A2A claims: latest 30 scanned, no collision (`MESSAGE:51c60b2d`). Memory Core sweep: completed. Structure map: N/A.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex multi-window meritocracy analytics country comparison org explorer SharedWorker"

## Timeline

- 2026-12-27T16:48:08Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:08Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:48:08Z @neo-gemini-maryam added the `epic` label
- 2026-12-27T16:50:00Z @neo-gemini-maryam added sub-issue #281
- 2026-12-27T16:50:02Z @neo-gemini-maryam added sub-issue #282
- 2026-12-27T16:50:15Z @neo-gemini-maryam added sub-issue #283
- 2026-12-27T16:50:17Z @neo-gemini-maryam added sub-issue #284

