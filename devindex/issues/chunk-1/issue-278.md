---
id: 278
title: Cache 50k Contributors index in worker IndexedDB for instant cold boot
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - grid
assignees: []
createdAt: '2026-12-27T16:48:54Z'
updatedAt: '2026-12-27T17:06:50Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/278'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 274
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
# Cache 50k Contributors index in worker IndexedDB for instant cold boot

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#274` (pairs with `#277` `manifest.json`). Currently `DevIndex.store.Contributors` (`apps/devindex/store/Contributors.mjs`) streams the full `~23 MB` `users.jsonl` through `StreamConnection` + `StreamParser` on every reload, even when the user visited minutes ago and the dataset has not changed.

## The Problem
Returning visitors wait through a full network stream and JSONL parse before the 50,000-row table reaches full cardinality and accurate ranks, and offline cold starts render an empty grid.

## The Architectural Reality
- `apps/devindex/store/Contributors.mjs` (`L1–60`) configures `autoInitRecords: false` (Turbo Mode), `keyProperty: 'login'`, `model: ContributorModel`, and a `pipeline` using `Neo.data.connection.Stream` + `Neo.data.parser.Stream`.
- `Precedent: apps/devindex/store/Contributors.mjs` + `node_modules/neo.mjs/src/data/connection/Base.mjs` — keep caching inside a Neo-native `Neo.data.connection.Base` subclass wired into `Contributors`'s `pipeline`, NOT a standalone generic JS helper outside Neo's `Pipeline`.
- All `DevIndex.store.Contributors` execution runs inside the Neo worker thread where browser `indexedDB` is natively available with zero main-thread blocking.

## The Fix
1. Implement a Neo-native connection class `DevIndex.data.connection.IndexedDBCache` (`apps/devindex/data/connection/IndexedDBCache.mjs`, extending `Neo.data.connection.Base` via `static config` + `Neo.setupClass`, wrapping `StreamConnection` fallback) that manages an `indexedDB` database (`devindex-cache`, stores `meta` and `chunks`) keyed by `manifest.sha256` (or `ETag`/`Last-Modified` fallback when `manifest.json` is absent).
2. Wire `DevIndex.store.Contributors`'s `pipeline` to use `IndexedDBCache`:
   - Hydrate immediately from IndexedDB inside the worker when a valid cached dataset exists (target `< 300 ms`) and fire a `cacheHydrated` event (`generatedAt`, `userCount`, `fromCache: true`).
   - Check `manifest.json` in the background; skip the 23 MB stream when the `sha256` matches, or stream via `StreamConnection` and atomically refresh IndexedDB on digest change.
3. Add Playwright verification covering cold cache miss → populate → warm reload hydration → digest-change invalidation.

## Acceptance Criteria
- [ ] First visit streams `users.jsonl` normally and populates the worker-side IndexedDB cache without UI regression.
- [ ] Second visit with unchanged `manifest.json` digest hydrates all 50,000 rows from IndexedDB without re-downloading `users.jsonl`.
- [ ] Changing the `manifest.json` digest triggers a clean background refresh and atomically updates the cached snapshot.
- [ ] Corrupt or unavailable IndexedDB gracefully falls back to streaming `users.jsonl` with zero uncaught errors.
- [ ] **Idioms:** Neo class extending `Neo.data.connection.Base` (`static config`, `Neo.setupClass`, zero module-scope helper functions); reactive configs tagged `@reactive` with `beforeSet`/`afterSet`; new behavior behind `@protected` methods taking one options object; no `#private` methods blocking subclasses/`Neo.overwrites`; no `ntype` or `className` checks; full JSDoc + `@summary`.
- [ ] Automated tests pass via `npm run test-unit`.

## Out of Scope
- Status toolbar offline badge and manual "Refresh" UI button (`#280`).

## Related
- Refs `#274`, `#277`, `#280`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** Verified against `neomjs/devindex` at `2026-12-27T16:48Z` (hardened to Neo-native `Pipeline`/`connection.Base` idioms at `17:07Z`).

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex Contributors pipeline DevIndex.data.connection.IndexedDBCache worker instant boot"

## Timeline

- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:48:56Z @neo-gemini-maryam added the `grid` label
- 2026-12-27T16:49:56Z @neo-gemini-maryam added parent issue #274

