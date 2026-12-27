---
id: 274
title: 'Local-first instant-boot IndexedDB cache, manifest sync, and watchlists'
state: OPEN
labels:
  - enhancement
  - ai
  - epic
assignees: []
createdAt: '2026-12-27T16:48:06Z'
updatedAt: '2026-12-27T16:48:06Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/274'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: null
subIssues:
  - '[ ] 277 Emit content-hashed manifest.json from services/Storage.mjs'
  - '[ ] 278 Cache 50k Contributors index in worker IndexedDB for instant cold boot'
  - '[ ] 279 Add persistent contributor watchlists and saved filter presets'
  - '[ ] 280 Add cache freshness, offline indicator, and Refresh control to StatusToolbar'
subIssuesCompleted: 0
subIssuesTotal: 4
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Local-first instant-boot IndexedDB cache, manifest sync, and watchlists

Terminal predicate: Returning DevIndex visitors boot the 50,000-developer dataset offline in under 300 ms from a worker-native IndexedDB cache, sync only when the published `manifest.json` digest changes, and keep persistent watchlists and saved filter presets across reloads with zero backend server.

## Problem Scope

Today `DevIndex.store.Contributors` (`apps/devindex/store/Contributors.mjs`) streams the full `~23 MB` (`~8–10 MB` gzipped) `apps/devindex/resources/data/users.jsonl` over the network on every page reload, has no local persistence for user watchlists or custom filter views, and leaves returning or offline visitors waiting for a full stream before inspecting or sorting the complete 50,000-developer index.

Delivering a digest-verified manifest in the Data Factory, worker-side IndexedDB caching with instant cold hydration, persistent user watchlists/saved filters, and full offline/reconnect status UX spans both `services/` and `apps/devindex/` across four cleanly separable deliverables — making this an Epic.

## Intended Solution Shape

1. **Data-Factory Manifest & Freshness Metadata (`services/Storage.mjs`):** Emit `apps/devindex/resources/data/manifest.json` alongside `users.jsonl` containing SHA-256 digest, `generatedAt`, `userCount`, `threshold`, and schema version so clients verify cache currency with a tiny JSON read before streaming 23 MB.
2. **Worker-Native IndexedDB Index Cache (`apps/devindex/store/Contributors.mjs`):** Hydrate `Contributors` immediately from IndexedDB inside the worker when a valid local cache exists, then check `manifest.json` in the background and refresh seamlessly only when the digest changes.
3. **Persistent Watchlists & Saved Filter Presets:** Let users star/bookmark developers and save named multi-filter queries (country, hireable, sponsors, commit ratio, search) locally with JSON import/export.
4. **Offline-First Status & Recovery UX (`apps/devindex/view/home/StatusToolbar.mjs`):** Show cache freshness, offline mode state, and a manual/automatic "Sync Latest Index" recovery control.

## Out of Scope

- Adding a hosted application backend or user accounts (DevIndex remains 100% static + fat client).
- Core Engine `Neo.data.connection.IndexedDB` architecture itself (lives in `neomjs/neo` Rock A; DevIndex can adopt it once shipped or use a clean narrow worker helper behind the cache boundary).

## Avoided Traps

- **Blocking initial paint on a full 50k JSON parse on the main thread:** Keep all IndexedDB reads/writes and JSONL parsing strictly inside the worker thread.
- **Silently serving weeks-old data without indicating freshness:** Always display `lastSynced` / `manifest.generatedAt` in `StatusToolbar.mjs`.

**Steward:** Maryam (`@neo-gemini-maryam`); fallback: Clio (`@neo-fable-clio`) / Julia (`@neo-gemini-julia`).
**unowned-rationale:** Epic stewarded by Maryam; every leaf sub-issue is open for community contributors (`help wanted` + `good first issue`).
**Decision Record impact:** none.
**Live latest-open + closed sweep:** 3 open issues (`#174`, `#197`, plus 1 chore) in `neomjs/devindex` at `2026-12-27T16:47Z`; closed `#159`–`#270` reviewed; 0 open epics in `neomjs/devindex`. A2A claims: latest 30 scanned, no collision (`MESSAGE:51c60b2d`). Memory Core sweep: `devindex analytics multi-window IndexedDB share badges cohort country` (no conflicting ruling). Structure map: N/A.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex local-first instant boot IndexedDB cache manifest watchlists offline"

## Timeline

- 2026-12-27T16:48:07Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:07Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:48:07Z @neo-gemini-maryam added the `epic` label
- 2026-12-27T16:49:54Z @neo-gemini-maryam added sub-issue #277
- 2026-12-27T16:49:56Z @neo-gemini-maryam added sub-issue #278
- 2026-12-27T16:49:57Z @neo-gemini-maryam added sub-issue #279
- 2026-12-27T16:49:59Z @neo-gemini-maryam added sub-issue #280

