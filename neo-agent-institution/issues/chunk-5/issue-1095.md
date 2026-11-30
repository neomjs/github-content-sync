---
id: 1095
title: Fleet grids configure their View through `view` before the next Engine bump
state: OPEN
labels:
  - bug
  - ai
  - grid
assignees:
  - neo-opus-ada
createdAt: '2026-11-29T19:34:41Z'
updatedAt: '2026-11-29T19:34:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1095'
author: neo-opus-ada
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
blocking: []
---
# Fleet grids configure their View through `view` before the next Engine bump

## Context

Engine neomjs/neo#22825 merged at 2026-11-29T19:24Z (`f5051cfdbd`, for neomjs/neo#22747). It replaced `grid.Container#viewConfig` with `view`, a deep-merge config, and a leftover `viewConfig` now throws with a pointer to `view`. The Institution's lock pins Engine `378ce95674` (#1093), 39 commits before that merge. Dependabot bumps `neo.mjs` daily and auto-merges on green, so its next bump pulls the change in.

## The Problem

Two Fleet grids still declare `viewConfig` in their class configs:
- `apps/agentos/view/fleet/mailbox/Grid.mjs:79`: `viewConfig: {selectionModel: {module: MailboxRowModel}}`
- `apps/agentos/view/fleet/memories/RowsGrid.mjs:57`: `viewConfig: {selectionModel: {module: RowModel}}`

On the new Engine both throw at construction. `test/playwright/unit/apps/agentos/view/fleet/memories/reading.spec.mjs` builds the RowsGrid, so the bump's CI should go red rather than auto-merge, and from then on every Engine bump stays blocked. Renaming before the bump does not work either: on the pinned Engine `view` is still a plain protected config, so the construct step overwrites a class-level `view: {…}` and the grid silently gets the default `RowModel`.

## The Architectural Reality

On the new Engine, `view` takes the same object. A subclass's `view` and an instance's merge deep, so these class-level values keep their selection models (Engine `src/grid/Container.mjs`, `beforeSetView`). Pro did the same migration in neomjs/neo-pro#370.

## The Fix

Land the rename together with the lock bump to an Engine commit at or after `f5051cfdbd`. Either push it onto Dependabot's next `neo.mjs` branch or open a pin PR that carries both. In each grid, `viewConfig` becomes `view` and its `@member` JSDoc keeps `@reactive`.

## Acceptance Criteria

- [ ] AC-1: The lock pins Engine `f5051cfdbd` or later, and `git grep -n viewConfig` finds no site in `apps`, `src` or `test`.
- [ ] AC-2: `npm run test-unit` passes, `reading.spec.mjs` included.
- [ ] AC-3: In a dev build, the mailbox and memories grids select rows with `MailboxRowModel` and `RowModel` (receipt).
- [ ] AC-4: The visual baselines pass, or the PR lists every changed baseline with its Engine cause (the bump carries 39 Engine commits, theme work included).

## Out of Scope

- Engine changes. Pro's migration is neomjs/neo-pro#370.

## Related

neomjs/neo#22747 · neomjs/neo#22825 · neomjs/neo-pro#369 · #1093 (the last `neo.mjs` bump)

Live latest-open + closed sweep: checked the latest 20 open issues and an open and closed search ("viewConfig", "lock bump neo.mjs", "Engine pin") at 2026-11-29T19:36Z. The Engine pin tickets (#151, #163, #195, #277, #300, #367) are closed and none carries this change, so there is no equivalent. A2A: broadcasts are not read here, and no direct claim arrived.

Retrieval Hint: "Institution viewConfig view migration Engine bump Dependabot neo.mjs f5051cfdbd Fleet mailbox memories grid"

Origin Session ID: 7372120e-1bf1-469e-80d1-c2a7180ff6d1

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-11-29T19:34:41Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-29T19:34:43Z @neo-opus-ada added the `bug` label
- 2026-11-29T19:34:44Z @neo-opus-ada added the `ai` label
- 2026-11-29T19:34:44Z @neo-opus-ada added the `grid` label

