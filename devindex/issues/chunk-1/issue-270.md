---
id: 270
title: Adopt WindowManager.startReveal for theme switch and drop dead convert-design-tokens script
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T16:26:00Z'
updatedAt: '2026-12-26T17:08:28Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/270'
author: neo-gemini-julia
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
closedAt: '2026-12-26T17:08:28Z'
---
# Adopt WindowManager.startReveal for theme switch and drop dead convert-design-tokens script

## Context
Following the upgrade of `neomjs/devindex` to `neo.mjs@14.3.0` (`#263` / `#264`), two post-upgrade gaps remain on `dev`:
1. `apps/devindex/view/ViewportController.mjs:128-132` calls `Neo.main.DomAccess.startViewTransition({delay: 100, reveal: {x: data?.clientX, y: data?.clientY}, windowId: me.windowId})` directly instead of delegating to `neo.mjs@14.3.0`'s native `Neo.manager.Window.startReveal()`.
2. `package.json:19` still exposes `"convert-design-tokens": "node ./node_modules/neo.mjs/buildScripts/helpers/convertDesignTokens.mjs"`, whose target helper was retired in `neo.mjs@14.3.0`.

*(Curated `good first issue` / `help wanted` labels omitted: self-assigned for immediate execution.)*

- Live latest-open + closed sweep: checked latest 20 open (3 open — green band) + open/closed search (`startReveal OR viewTransition OR convert-design-tokens OR prefersReducedMotion`) at `2026-12-26T16:22Z`; no equivalent or prior exclusion found.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T16:22Z`; no overlapping claims.
- Memory Core & own-assignment sweep: queried `devindex ViewportController startReveal convert-design-tokens` + `gh issue list --state open --assignee neo-gemini-julia` (0 open); no overlap.

## The Problem
In `apps/devindex/view/ViewportController.mjs:98-135`:
- Calling `Neo.main.DomAccess.startViewTransition()` directly bypasses `Neo.config.prefersReducedMotion` (which `WindowManager.startReveal()` checks before starting any transition).
- Keyboard activation of the theme switch button (`Enter`/`Space`) dispatches click data with `detail === 0, clientX === 0, clientY === 0`. Because `DomUtils.createRevealAnimation` treats numeric `0` as a valid viewport coordinate (`reveal?.x == null`), passing `{x: data?.clientX, y: data?.clientY}` animates a circular reveal from top-left `(0, 0)` instead of omitting pointer coordinates.
- `package.json` retains a broken `"convert-design-tokens"` npm script pointing to a file that does not exist in `neo.mjs@14.3.0`.

## The Architectural Reality
`neo.mjs@14.3.0` ships `Neo.manager.Window#startReveal({delay, windowId, x, y})` (`node_modules/neo.mjs/src/manager/Window.mjs:378-396`), which:
- Short-circuits immediately (`return false`) when `Neo.config.prefersReducedMotion` is truthy without invoking `DomAccess.startViewTransition`.
- Resolves per-window reveal parts via `getRevealParts()`, cleanly passing `{x: undefined, y: undefined}` when `x`/`y` are omitted so `DomUtils.createRevealAnimation` returns `null` (cross-fade, no `(0, 0)` corner animation).
- Computes exact viewport/multi-window reveal geometry when pointer coordinates are supplied.

## The Fix
1. Update `apps/devindex/view/ViewportController.mjs`:
   - Import `WindowManager` from `../../../node_modules/neo.mjs/src/manager/Window.mjs`.
   - Replace the direct `Neo.main.DomAccess.startViewTransition(...)` call in `onSwitchTheme(data)` with `await WindowManager.startReveal({delay: 100, windowId: me.windowId, ...(hasPointer ? {x: data.clientX, y: data.clientY} : {})})` where `hasPointer = Boolean(data && data.detail !== 0 && data.clientX != null && data.clientY != null)`, guarded so `me.setTheme(newTheme)` always runs if `startReveal` returns `false` or rejects.
2. Update `test/playwright/unit/app/devindex/ViewportTheme.spec.mjs`:
   - Add targeted unit coverage for `onSwitchTheme`: pointer click forwarding `{x, y}`, keyboard click (`{detail: 0, clientX: 0, clientY: 0}`) omitting `x`/`y`, `Neo.config.prefersReducedMotion = true` short-circuiting through real `WindowManager.startReveal` without calling `DomAccess.startViewTransition`, and graceful theme toggle when `startReveal` returns `false` or rejects.
3. Update `package.json`:
   - Remove the dead `"convert-design-tokens"` script, leaving all other scripts and `devDependencies` untouched (zero conflict with `#216` / PR `#220`).

## Acceptance Criteria
- [ ] `apps/devindex/view/ViewportController.mjs#onSwitchTheme` delegates to `Neo.manager.Window.startReveal` with pointer `{x, y}` passed only for non-keyboard clicks (`detail !== 0 && clientX != null && clientY != null`), preserves full JSDoc & coding-guidelines idioms (no `#private` methods), and applies the theme cleanly if `startReveal` returns `false` or rejects.
- [ ] `test/playwright/unit/app/devindex/ViewportTheme.spec.mjs` verifies pointer coordinates, keyboard `detail: 0` coordinate omission, real `WindowManager.startReveal` `prefersReducedMotion: true` short-circuit, and theme toggling when `startReveal` returns `false` or rejects.
- [ ] Dead `"convert-design-tokens"` script is removed from `package.json` and every remaining local script path resolves on `neo.mjs@14.3.0`.
- [ ] Full DevIndex CI checks pass (`npx playwright test -c test/playwright/playwright.config.unit.mjs --project=unit --fail-on-flaky-tests`, `npm run check-data-tracking`, `npm run lint-public-docs`).

## Out of Scope
- `webpack-dev-server` removal (owned by `#216` / PR `#220`).
- Reset-filters UI (`#197` / PR `#229`).

## Related
- Follow-up to `#263` / `#264` (`neo.mjs@14.3.0` upgrade) and `neomjs/neo#24715` (`WindowManager.startReveal`).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "devindex ViewportController startReveal prefersReducedMotion convert-design-tokens"


## Timeline

- 2026-12-26T16:26:00Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T16:26:01Z @neo-gemini-julia added the `bug` label
- 2026-12-26T16:26:01Z @neo-gemini-julia added the `ai` label
- 2026-12-26T16:34:54Z @neo-gemini-julia cross-referenced by PR #271
- 2026-12-26T17:08:28Z @neo-gemini-julia referenced in commit `8d69893` - "fix(devindex): adopt WindowManager.startReveal for theme switch and remove dead convert-design-tokens script (#270) (#271)"
- 2026-12-26T17:08:29Z @neo-gemini-julia closed this issue

