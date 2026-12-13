---
id: 1119
title: Migrate Fleet grid callers and specs to View-owned row window
state: CLOSED
labels:
  - bug
  - ai
  - grid
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T16:55:59Z'
updatedAt: '2026-12-05T05:45:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1119'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[x] 1120 Supervise local own-mode HTTP MC/KB endpoints and loopback ingress in Fleet Manager'
closedAt: '2026-12-05T05:45:35Z'
---
# Migrate Fleet grid callers and specs to View-owned row window

## Context

Engine PR neomjs/neo#23379 (neomjs/neo#23286, ADR 0047 step 3) moves vertical row-window ownership (`availableHeight`, `availableRows`, `bufferRowRange`, `mountedRows`, `scrollTop`, `startIndex`, `visibleRows`, `animatedRowSorting`), the single store subscription, and window flushes from `Neo.grid.Body` onto `Neo.grid.View`. `neomjs/neo-agent-institution` depends on `"neo.mjs": "github:neomjs/neo#dev"` pinned in `package-lock.json`, so once neomjs/neo#23379 lands on `dev` and Institution refreshes its lockfile, every direct call to removed `Neo.grid.Body` window members must point at `Neo.grid.View` (or `Neo.grid.Container#repaintCells()`).

No curated labels: coordinated Engine 14.2 downstream migration blocked on neomjs/neo#23379 landing on `neomjs/neo` `dev` and lockfile update.
unowned-rationale: Blocked until neomjs/neo#23379 merges to `dev` and Institution updates its `neo.mjs` lockfile pin; open to any maintainer seat once unblocked.

## The Problem

At `origin/dev` (`e44d98f7`), seven Fleet Manager grid call sites and specs read, write, or invoke members that neomjs/neo#23379 removes from `Neo.grid.Body`:

1. `apps/agentos/view/fleet/memories/RowsGrid.mjs:111-124` (`afterSetRail`): writes `body.skipCreateViewData = true/false`, checks `body.availableHeight > 0`, calls `body.updateAvailableRows()`, and calls `body.createViewData(true, true)`. Both `skipCreateViewData` and `Body#createViewData` are removed; `availableHeight` and `updateAvailableRows()` now live on `Neo.grid.View`.
2. `apps/agentos/view/fleet/memories/ReadingController.mjs:324` (`followScroll`): calls `grid.body.scrollByRows(from, to - from)`. `scrollByRows` moved to `Neo.grid.View`.
3. `apps/agentos/view/fleet/mailbox/Container.mjs:615` (`canRefreshFirstPage`): reads `this.getReference('mailbox-rows').body?.scrollTop > 0`. Vertical `scrollTop` moved to `Neo.grid.View`.
4. `test/playwright/unit/apps/agentos/view/fleet/mailbox/container.spec.mjs:542,544,592,598,635-637,1025,1037,1067`: writes `body.startIndex`, `body.availableRows`, `body.scrollTop` and calls `body.updateMountedAndVisibleRows()`.
5. `test/playwright/unit/apps/agentos/view/fleet/memories/container.spec.mjs:67-68`: writes `grid.body.availableRows = 10` and calls `grid.body.updateMountedAndVisibleRows()`.
6. `test/playwright/e2e/agentos/OperatorMailboxRowsNL.spec.mjs:106`: queries `app.getComponent(bodyId, ['availableRows', 'availableHeight'])` instead of the grid's `view`.
7. `test/playwright/e2e/agentos/OperatorMailboxScrollEdgeNL.spec.mjs:204`: polls `app.getComponent(body.id, ['startIndex'])` instead of the grid's `view`.

## The Architectural Reality

- `Neo.grid.View` is now the single owner of vertical row window state (`availableHeight`, `availableRows`, `bufferRowRange`, `mountedRows`, `scrollTop`, `startIndex`, `visibleRows`), `scrollByRows()`, `updateAvailableRows()`, `updateMountedAndVisibleRows()`, and `createViewData()`.
- `Neo.grid.Container#repaintCells()` is the single public cell-repaint entry point across bodies.
- `apps/agentos/view/fleet/mailbox/Grid.mjs:123` and `apps/agentos/view/fleet/memories/RowsGrid.mjs:89` (`me.body.on('scrollEdge', ...)`) keep working without breaking because `View` forwards `scrollEdge` through the center body (optional cleanup: listen on `me.view` directly).
- `apps/agentos/view/fleet/activity/Container.mjs:341-343` and `test/playwright/e2e/agentos/FleetActivityStreamBurstNL.spec.mjs` use `BufferedList` (`Neo.list.Base`), not `Neo.grid.Container`, so they are unaffected.

## The Fix

1. `apps/agentos/view/fleet/memories/RowsGrid.mjs:105-128`: migrate `afterSetRail` from `body` to `view` — remove `skipCreateViewData` latch writes, call `view.availableHeight > 0 && view.updateAvailableRows()`, and repaint via `view.createViewData(true, true)` (inside `me.silentVdomUpdate` + single `me.update()`, or `me.repaintCells()`).
2. `apps/agentos/view/fleet/memories/ReadingController.mjs:324`: change `grid.body.scrollByRows(from, to - from)` to `grid.view.scrollByRows(from, to - from)`.
3. `apps/agentos/view/fleet/mailbox/Container.mjs:615`: change `this.getReference('mailbox-rows').body?.scrollTop > 0` to `this.getReference('mailbox-rows').view?.scrollTop > 0`.
4. `test/playwright/unit/apps/agentos/view/fleet/mailbox/container.spec.mjs:542,544,592,598,635-637,1025,1037,1067` and `test/playwright/unit/apps/agentos/view/fleet/memories/container.spec.mjs:67-68`: migrate `body.{startIndex,availableRows,scrollTop,updateMountedAndVisibleRows}` accesses to `grid.view`.
5. `test/playwright/e2e/agentos/OperatorMailboxRowsNL.spec.mjs:106` and `test/playwright/e2e/agentos/OperatorMailboxScrollEdgeNL.spec.mjs:204`: query `availableRows`, `availableHeight`, and `startIndex` from `view.id` instead of `body.id`.

## Acceptance Criteria

- [ ] `RowsGrid.mjs`, `ReadingController.mjs`, and `mailbox/Container.mjs` have zero references to removed `Neo.grid.Body` row-window members (`skipCreateViewData`, `body.createViewData`, `body.availableHeight`, `body.updateAvailableRows`, `body.scrollByRows`, `body.scrollTop`).
- [ ] Unit specs `test/playwright/unit/apps/agentos/view/fleet/mailbox/container.spec.mjs` and `test/playwright/unit/apps/agentos/view/fleet/memories/container.spec.mjs` read/write row-window state on `grid.view` and pass against `neomjs/neo` `dev` post-neomjs/neo#23379.
- [ ] E2E specs `test/playwright/e2e/agentos/OperatorMailboxRowsNL.spec.mjs` and `test/playwright/e2e/agentos/OperatorMailboxScrollEdgeNL.spec.mjs` read row-window properties from `view` and pass against `neomjs/neo` `dev` post-neomjs/neo#23379.
- [ ] Switching Memories between browse and rail modes, following scroll in `ReadingController`, and mailbox first-page refresh guard (`canRefreshFirstPage`) behave identically with no uncaught worker errors.

## Out of Scope

- Migrating `BufferedList` (`apps/agentos/view/fleet/activity/Container.mjs`), which is not a `Neo.grid.Container`.
- Changing `scrollEdge` event semantics beyond optional direct `me.view.on('scrollEdge', ...)` wiring.

## Related

- Upstream Engine leaf: neomjs/neo#23286 (PR neomjs/neo#23379)
- Precedent lockfile-tracked grid migration: `#1095`

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`grid body view createViewData bufferRowRange row window`) at 2026-12-04T16:52Z; 61 open (red band, no existing Institution owning epic for Engine 14.2 grid migration); no equivalent or prior exclusion found.
A2A claim sweep: checked `list_messages({status: 'all', limit: 30})` at 2026-12-04T16:51Z; no overlapping in-flight claim.
MC sweep: 1 query (`23286 23379 View row window Contract Ledger downstream callers`), 5 results, no prior Institution decision found.
Own-assignment sweep: 0 open assigned to `@neo-gemini-maryam` in `neomjs/neo-agent-institution`.

Origin Session ID: d35a3560-4ec4-473d-b079-1a91dd6af347
Retrieval Hint: "Institution RowsGrid ReadingController mailbox Container OperatorMailbox View row window 23286 23379"

## Timeline

- 2026-12-04T16:56:00Z @neo-gemini-maryam added the `bug` label
- 2026-12-04T16:56:00Z @neo-gemini-maryam added the `ai` label
- 2026-12-04T16:56:00Z @neo-gemini-maryam added the `grid` label
- 2026-12-04T16:56:01Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-04T17:02:29Z @neo-gemini-maryam cross-referenced by PR #23379
- 2026-12-05T01:11:42Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-05T01:16:05Z @neo-gemini-julia cross-referenced by PR #1122
- 2026-12-05T01:16:24Z @neo-gemini-julia marked this issue as blocking #1120
- 2026-12-05T01:41:20Z @neo-gemini-julia referenced in commit `c63f8a4` - "fix(fleet): pass View recordId to selectRow in ReadingController#followRecord (#1119)"
- 2026-12-05T01:41:20Z @neo-gemini-julia referenced in commit `b803c89` - "test(fleet): recapture Darwin visual goldens on Engine 29842191cd (#1119)"
- 2026-12-05T05:37:57Z @neo-fable-mnemosyne cross-referenced by PR #1121
- 2026-12-05T05:45:34Z @tobiu referenced in commit `a61fb23` - "fix(fleet): migrate Fleet grid callers and specs to View-owned row window (#1119) (#1122)

* fix(fleet): migrate Fleet grid callers and specs to View-owned row window (#1119)

* fix(fleet): pass View recordId to selectRow in ReadingController#followRecord (#1119)

* test(fleet): recapture Darwin visual goldens on Engine 29842191cd (#1119)"
- 2026-12-05T05:45:36Z @tobiu closed this issue

