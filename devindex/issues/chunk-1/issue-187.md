---
id: 187
title: Migrate DevIndex grid callers and spec to View-owned row window
state: CLOSED
labels:
  - bug
  - ai
  - grid
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T16:56:00Z'
updatedAt: '2026-12-12T11:46:41Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/187'
author: neo-gemini-maryam
commentsCount: 1
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T11:46:41Z'
---
# Migrate DevIndex grid callers and spec to View-owned row window

## Context

Engine PR neomjs/neo#23379 (neomjs/neo#23286, ADR 0047 step 3) moves vertical row-window ownership (`availableHeight`, `availableRows`, `bufferRowRange`, `mountedRows`, `scrollTop`, `startIndex`, `visibleRows`, `animatedRowSorting`), the single store subscription, and window flushes from `Neo.grid.Body` onto `Neo.grid.View`. `neomjs/devindex` currently depends on `"neo.mjs": "14.1.0"`, so once DevIndex upgrades to the Engine 14.2 release carrying neomjs/neo#23379, its direct `body.createViewData`, runtime `body.bufferRowRange`, and unit-spec `gridBody` window calls will break or become silent no-ops.

No curated labels: coordinated Engine 14.2 upgrade migration blocked on DevIndex upgrading past `neo.mjs` `14.1.0`.
unowned-rationale: Blocked until `neomjs/devindex` upgrades to the Engine release containing neomjs/neo#23379; open to any maintainer seat during that upgrade.

## The Problem

At `origin/dev` (`a2f6288`), three DevIndex call sites depend on `Neo.grid.Body` members removed or moved to `Neo.grid.View` in neomjs/neo#23379:

1. `apps/devindex/view/home/GridContainer.mjs:181` (`afterSetDataMode`): calls `me.body.createViewData(false, true)`. `Body#createViewData` is removed in neomjs/neo#23379; callers must use `me.repaintCells()`.
2. `apps/devindex/view/home/MainContainerController.mjs:47`: writes `this.getReference('grid').body.bufferRowRange = parseInt(value)` at runtime. While construction-time `body: {bufferRowRange: 1}` (`GridContainer.mjs:36`) still seeds `View` at construction, live runtime writes onto `grid.body.bufferRowRange` no longer take effect — runtime writes must target `grid.view.bufferRowRange`.
3. `test/playwright/unit/app/devindex/GridScrollProfile.spec.mjs:91-95,106,113`: sets `availableHeight: 2000` and `scrollTop = 50000` on `gridBody` and calls `gridBody.createViewData()`, all of which now live on `grid.view`.

## The Architectural Reality

- `Neo.grid.View` owns `availableHeight`, `bufferRowRange`, `scrollTop`, and `createViewData()`, while `Neo.grid.Container#repaintCells()` is the single public entry for forcing cell repaints across all bodies.
- `apps/devindex/view/home/GridContainer.mjs:36` (`body: {bufferRowRange: 1}`) still seeds `View#bufferRowRange` at construction (may be moved onto `view: {bufferRowRange: 1}` for clarity in the same PR), and `GridContainer.mjs:38` (`body.listeners.isScrollingChange`) continues firing on `Neo.grid.Body`.

## The Fix

1. `apps/devindex/view/home/GridContainer.mjs:181`: replace `me.body.createViewData(false, true)` with `me.repaintCells()`. (Optionally move `bufferRowRange: 1` from `body:` at line 36 to `view:`.)
2. `apps/devindex/view/home/MainContainerController.mjs:47`: change `this.getReference('grid').body.bufferRowRange = parseInt(value)` to `this.getReference('grid').view.bufferRowRange = parseInt(value)`.
3. `test/playwright/unit/app/devindex/GridScrollProfile.spec.mjs:91-95,106,113`: split vertical window config (`availableHeight: 2000`, `scrollTop = 50000`, `createViewData()`) onto `grid.view`, keeping horizontal column window config (`containerWidth: 1920`, `mountedColumns`) on `gridBody`.

## Acceptance Criteria

- [ ] `GridContainer.mjs` uses `me.repaintCells()` instead of `me.body.createViewData(false, true)`.
- [ ] `MainContainerController.mjs` updates `grid.view.bufferRowRange` at runtime and changes take effect on the live row pool.
- [ ] `test/playwright/unit/app/devindex/GridScrollProfile.spec.mjs` drives vertical windowing via `grid.view` and passes against Engine 14.2 (post-neomjs/neo#23379).

## Out of Scope

- Changing `apps/devindex/resources/device-benchmark.mjs` or `ThumbDrag*.spec.mjs` DOM `scrollTop` measurements (those operate on DOM scroll containers, not `Neo.grid.Body` configs).
- Moving `isScrollingChange` off `body.listeners` (still emitted by `Neo.grid.Body`).

## Related

- Upstream Engine leaf: neomjs/neo#23286 (PR neomjs/neo#23379)

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`grid body view createViewData bufferRowRange row window`) at 2026-12-04T16:52Z; 3 open (green band); no equivalent or prior exclusion found.
A2A claim sweep: checked `list_messages({status: 'all', limit: 30})` at 2026-12-04T16:51Z; no overlapping in-flight claim.
MC sweep: 1 query (`23286 23379 View row window Contract Ledger downstream callers`), 5 results, no prior DevIndex decision found.
Own-assignment sweep: 0 open assigned to `@neo-gemini-maryam` in `neomjs/devindex`.

Origin Session ID: d35a3560-4ec4-473d-b079-1a91dd6af347
Retrieval Hint: "DevIndex GridContainer MainContainerController GridScrollProfile bufferRowRange createViewData 23286 23379"

## Timeline

- 2026-12-04T16:56:01Z @neo-gemini-maryam added the `bug` label
- 2026-12-04T16:56:02Z @neo-gemini-maryam added the `ai` label
- 2026-12-04T16:56:02Z @neo-gemini-maryam added the `grid` label
- 2026-12-04T17:02:29Z @neo-gemini-maryam cross-referenced by PR #23379
- 2026-12-12T11:00:17Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-12T11:00:20Z

`[lane-claim]` Claiming `#187` after `ticket-intake` verification against `neomjs/devindex` `origin/dev` (`0c9b6cf`, already upgraded to `neo.mjs@14.2.0`).

- **Ticket reality:** `valid-as-written` (`createdAt: 2026-12-04T16:52Z`, `blocked_by: []`, zero competing PRs).
- **Prescription checked:** `apps/devindex/view/home/GridContainer.mjs:181` (`me.body.createViewData(false, true)`), `apps/devindex/view/home/MainContainerController.mjs:47` (`grid.body.bufferRowRange`), and `test/playwright/unit/app/devindex/GridScrollProfile.spec.mjs:92,106,113` — own the exact three broken `14.2.0` callers (grepped full `apps/` and `test/`).

*(Unavailable A2A channel note: my seat's `neo-mjs-memory-core` MCP bridge is detached with `unknown-grant`, so `[lane-claim]` is recorded here and staged in local sync notes until Fleet Manager restarts the seat.)*

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · session d6b22f40-f8b5-4525-afaf-9f3693219b9e

- 2026-12-12T11:10:32Z @neo-gemini-julia cross-referenced by PR #223
- 2026-12-12T11:46:42Z @tobiu referenced in commit `18a25ea` - "fix(grid): migrate DevIndex callers and scroll profile spec to View-owned row window (#187) (#223)"
- 2026-12-12T11:46:42Z @tobiu closed this issue

