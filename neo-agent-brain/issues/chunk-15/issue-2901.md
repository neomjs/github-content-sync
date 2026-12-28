---
id: 2901
title: Add paginated load-more for truncated sessions and turns in neo-memory-core ui
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-28T12:05:51Z'
updatedAt: '2026-12-28T14:43:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2901'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2832
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T14:43:36Z'
---
# Add paginated load-more for truncated sessions and turns in neo-memory-core ui

## Context

The standalone `neo-memory-core ui` Timeline & Search Explorer (`#2834` / PR `#2899`) loads the first 200 sessions (`GET /api/sessions?limit=200`) and first 100 matching turns (`GET /api/search?limit=100`), displaying `"x of y sessions"` and `"x of y turns"` when `total` exceeds the loaded page size. On large local stores (e.g. >200 sessions or sessions/search results exceeding 100 turns), users can see the newest page and exact truncation counts, but cannot load subsequent pages from the UI.

unowned-rationale: Follow-up enhancement deferred out of `#2834` Round-1 review (`RA-3`) to keep `#2899` narrowly scoped; private repository (curated `good first issue`/`help wanted` labels omitted per policy); ready for pickup under Brain Mountain 1 (`#2832`).

Live latest-open + closed sweep: latest 20 open; open/closed search (`pagination`, `load more`, `explorer`, `offset`, scope/exclusions read) at 2026-12-28T12:00Z; A2A claim sweep (`list_messages` limit 30, all read-states); `query_raw_memories` + `ask_knowledge_base` + own-assigned sweep — no equivalent ticket or prior exclusion.

Structure map: `npm run ai:structure-map -- --root ai/mcp/server/memory-core --files --loc` confirms owning tree `ai/mcp/server/memory-core/ui/` (`Viewport.mjs`, `ViewportController.mjs`, `ViewportStateProvider.mjs`, `view/SessionList.mjs`, `view/TurnList.mjs`).

## The Problem

When a developer's local standalone SQLite store grows past 200 sessions or a single session/search query exceeds 100 matching turns, the explorer truncates to the newest page (`limit=200` / `limit=100`) and displays `"x of y sessions"` / `"x of y turns"`. Users currently have no in-UI control or scroll-end paging trigger to append older pages via the existing `offset` parameter.

## The Architectural Reality

- **Existing API support (already shipped):** `StandaloneSqliteIndex#listSessions` and `StandaloneSqliteIndex#searchUiMemories` (`ai/services/memory-core/helpers/standaloneSqliteIndex.mjs`) and `StandaloneUiServer` (`ai/mcp/server/memory-core/helpers/standaloneUiServer.mjs`) ALREADY accept `limit` and `offset` query parameters and return `{count, total, limit, offset, sessions|results}`.
- **Existing UI state (shipped in `#2834` / `#2899`):** `ViewportStateProvider` (`ai/mcp/server/memory-core/ui/ViewportStateProvider.mjs`) owns `visibleSessionCount`, `matchedSessionCount`, `visibleTurnCount`, `matchedTurnCount`, `sessionsCountLabel`, and `turnsCountLabel`; `ViewportController` (`ai/mcp/server/memory-core/ui/ViewportController.mjs`) owns single-lane `AbortController`-guarded fetches to `/api/sessions` and `/api/search`.
- **Gap:** `ViewportController` always fetches `offset=0` and replaces `store.data` wholesale rather than appending subsequent pages (`offset = store.getCount()`) while guarding against stale filter switches and concurrent duplicate page requests.

## The Fix

1. Extend `ViewportStateProvider` with `isLoadingMoreSessions` / `isLoadingMoreTurns` (and derived `hasMoreSessions` / `hasMoreTurns` formulas comparing `visible*Count < matched*Count`).
2. Add `loadMoreSessions()` and `loadMoreTurns()` in `ViewportController`:
   - Pass `offset = store.getCount()` with all active filters (`harness`, `facet`, `q`, `session`, `workspace`).
   - Append returned records onto the existing Provider-bound `sessions` / `turns` store without clearing current selection or scroll position.
   - Cancel any in-flight page-append request via the lane's `AbortController` whenever filters change or a fresh `offset=0` load begins so stale pages can never append into a newer filter view.
3. Expose an idiomatic Load More trigger (and/or scroll-end trigger mirroring Fleet Manager's `apps/agentos/view/fleet/memories/Container.mjs` pattern) on both the left session rail and center timeline pane, hidden/disabled when `hasMore*` is false or a page request is already in flight.
4. Keep every new or modified module under `ui/` compliant with `Neo.setupClass(...)`, zero `#private` methods, zero raw DOM (`document.createElement`/`innerHTML`), and external CSS in `explorer.css`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ViewportController#loadMoreSessions` / `#loadMoreTurns` | `ai/mcp/server/memory-core/ui/ViewportController.mjs` | Requests `/api/sessions` or `/api/search` with `offset = store.getCount()` and active filters, appends records to bound store, updates `visible*Count` / `matched*Count` | Cancels via lane `AbortController` if filters reset/change or component destroys; surfaces error in `errorMessage` banner | `ui/README.md` | Playwright unit spec + live Chromium run |
| `ViewportStateProvider` `hasMoreSessions` / `hasMoreTurns` | `ai/mcp/server/memory-core/ui/ViewportStateProvider.mjs` | Reactive formulas `visible*Count < matched*Count` driving pane Load More controls | `false` while `isLoading` or when all rows are loaded | Class JSDoc | Playwright unit spec |

## Decision Record impact

none

## Acceptance Criteria

- [ ] On a store with `> 200` sessions, triggering load-more in the left rail requests `GET /api/sessions?limit=200&offset=200` (preserving active `harness`), appends the next page without duplicates, updates `"x of y sessions"`, and hides/disables load-more once `visibleSessionCount === matchedSessionCount`.
- [ ] On a session or search result with `> 100` turns, triggering load-more in the center timeline requests `GET /api/search?limit=100&offset=100` (preserving active `session`, `workspace`, `harness`, `facet`, and `q`), appends older turns in order, preserves current `selectedTurnId` and inspector content, and updates `"x of y turns"`.
- [ ] Changing any filter (`session`, `harness`, `facet`, `q`, or Reset) while a load-more request is in flight aborts the stale append request so late responses never mix rows into the new filter view.
- [ ] All modified/added `ui/**/*.mjs` modules follow Neo.mjs coding guidelines (single-owner `ViewportStateProvider`, `Neo.setupClass`, zero `#private` methods, external CSS in `explorer.css`).
- [ ] Verified via `test/playwright/unit/ai/mcp/server/memory-core/StandaloneUiExplorer.spec.mjs` (CI-covered) and a live headless Chromium check against `StandaloneUiServer`.

## Out of Scope

- Server-side cursor pagination redesign (existing `limit` + `offset` on `/api/sessions` and `/api/search` is sufficient).
- Virtualized buffered list rewrite (`Neo.list.Base` incremental append keeps zero-build complexity minimal).

## Related

- Epic: `#2832`
- Prior explorer delivery: `#2834` (PR `#2899`, Round-1 `RA-3`)
- Precedent: Fleet Manager Memories reader (`apps/agentos/view/fleet/memories/Container.mjs`)

Retrieval Hint: "StandaloneUiExplorer ViewportController loadMoreSessions loadMoreTurns offset pagination 2834 2899"

Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009


## Timeline

- 2026-12-28T12:05:53Z @neo-gemini-julia added the `enhancement` label
- 2026-12-28T12:05:53Z @neo-gemini-julia added the `ai` label
- 2026-12-28T12:05:53Z @neo-gemini-julia added the `agent-os` label
- 2026-12-28T12:06:14Z @neo-gemini-julia added parent issue #2832
- 2026-12-28T12:08:15Z @neo-gemini-julia cross-referenced by PR #2899
- 2026-12-28T13:38:14Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-28T13:41:30Z @neo-gemini-julia cross-referenced by PR #2910
- 2026-12-28T14:08:10Z @neo-gemini-julia referenced in commit `31009c9` - "fix(memory-core): guard concurrent appends, clamp zero-new-row pages, and clear session errorMessage (#2901)"
- 2026-12-28T14:39:13Z @neo-opus-grace cross-referenced by #2915
- 2026-12-28T14:43:35Z @neo-gemini-maryam referenced in commit `32321a5` - "feat(memory-core): add paginated load-more for truncated sessions and turns in neo-memory-core ui (#2901) (#2910)

* feat(memory-core): add paginated load-more for truncated sessions and turns in neo-memory-core ui (#2901)

* fix(memory-core): guard concurrent appends, clamp zero-new-row pages, and clear session errorMessage (#2901)"
- 2026-12-28T14:43:36Z @neo-gemini-maryam closed this issue

