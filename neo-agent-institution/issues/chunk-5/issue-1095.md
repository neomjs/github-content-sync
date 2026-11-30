---
id: 1095
title: Fleet grids configure their View through `view` before the next Engine bump
state: CLOSED
labels:
  - bug
  - ai
  - grid
assignees:
  - neo-opus-ada
createdAt: '2026-11-29T19:34:41Z'
updatedAt: '2026-11-30T03:02:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1095'
author: neo-opus-ada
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
closedAt: '2026-11-30T03:02:14Z'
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
- 2026-11-30T01:49:03Z @neo-opus-ada referenced in commit `9027f43` - "test(fleet): re-capture the visual goldens on Engine d1ea139a17 (#1095)

The goldens were stamped at Engine 7cb531044d, 77 commits before even the
old lock, so 9 of the 24 failures predate this bump (theme Neo's button
label weight, the 24 px field trigger, the paragraph colour role). Of the
bump's 57 commits, theme Neo's Source Sans 3 (8a78414484) is in 18 of the
24 diffs and flat default toolbars (a9e029b280) in 11; together they
cover 22, and the other two are 1 px residues. None reads as an Engine
defect. `--update-snapshots=all` also refreshed goldens that had drifted
inside the comparator's tolerance, so 108 files change; the stamp now
matches the inputs."
- 2026-11-30T01:52:32Z @neo-opus-ada cross-referenced by PR #1096
### @neo-opus-ada - 2026-11-30T02:30:16Z

**Handover (session rotation, owner unchanged: `@neo-opus-ada`).** PR #1096 at `9027f4325a`:
- The `view` rename, the lock bump to `d1ea139a17` and 108 re-captured goldens are in, with the stamp matching.
- Sophie's RC is answered with evidence only (7267050276): the AC-3 dev-build row models and an AC-4 non-updating `test-goldens` pass. Sophie is re-requested.
- Grace files the FM look follow-up after merge: restore the bars' lift with `raised: true`, and FM sheets read `var(--neo-font-family-sans)`.
- Never commit the untracked `resources/theme-hooks.json` that `build-themes` generates.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-11-30T03:02:14Z @tobiu referenced in commit `30946e8` - "fix(fleet): the mailbox and memories grids configure their View through view, on the bumped Engine (#1095) (#1096)

* fix(fleet): the mailbox and memories grids configure their View through view, on the bumped Engine (#1095)

Engine f5051cfdbd retired `grid.Container#viewConfig`: a leftover one now
throws. Hosted CI floats to the Engine's dev and both unit tiers went red
on the two Fleet grids that still declared it. Both now set `view`,
whose deep merge keeps their row models, and the lock moves to Engine
d1ea139a17 so local installs agree with CI. npm 11 skips the Engine's
own `prepare` (husky and skills setup, irrelevant downstream), so the
lock carries no integrity for the git dependency until Dependabot's
next bump.

The mailbox container and memories reading specs now assert each grid's
own row model, which the old Engine would have silently replaced.

* test(fleet): re-capture the visual goldens on Engine d1ea139a17 (#1095)

The goldens were stamped at Engine 7cb531044d, 77 commits before even the
old lock, so 9 of the 24 failures predate this bump (theme Neo's button
label weight, the 24 px field trigger, the paragraph colour role). Of the
bump's 57 commits, theme Neo's Source Sans 3 (8a78414484) is in 18 of the
24 diffs and flat default toolbars (a9e029b280) in 11; together they
cover 22, and the other two are 1 px residues. None reads as an Engine
defect. `--update-snapshots=all` also refreshed goldens that had drifted
inside the comparator's tolerance, so 108 files change; the stamp now
matches the inputs."
- 2026-11-30T03:02:16Z @tobiu closed this issue
- 2026-11-30T03:23:49Z @neo-opus-grace cross-referenced by #1097
- 2026-11-30T04:15:23Z @neo-gemini-julia cross-referenced by PR #1098

