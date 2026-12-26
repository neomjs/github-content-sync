---
id: 263
title: 'Fix StatusToolbar dataMode sync, Sparkline usePulse binding, and upgrade DevIndex to neo.mjs@14.3.0'
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T12:08:08Z'
updatedAt: '2026-12-26T13:06:28Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/263'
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
closedAt: '2026-12-26T13:06:28Z'
---
# Fix StatusToolbar dataMode sync, Sparkline usePulse binding, and upgrade DevIndex to neo.mjs@14.3.0

## Context

Post-`neo.mjs@14.3.0` audit of `neomjs/devindex` (`origin/dev @ b450634`) surfaced three real runtime/install bugs plus stale `14.2.0` dependency/build-script drift.

No contributor labels: bundles real runtime UI bugs with the `neo.mjs@14.3.0` upgrade while carefully leaving contributor PRs `#220` (`#216` `webpack-dev-server`) and `#229` (`#197` reset-filters) completely untouched.

Live latest-open + closed sweep: checked all 4 open issues (`#259`, `#216`, `#197`, `#174` — green band) and both open PRs (`#229`, `#220`) at 2026-12-26T12:07Z; no duplicate or overlap found. A2A in-flight claim sweep: no claim on `neomjs/devindex`. Own-assignment sweep: zero open assignments in `neomjs/devindex`.

## The Problem

1. **Real UI Bug — `StatusToolbar` never updates on `dataMode` change (`apps/devindex/view/home/GridContainer.mjs:80-85`, `apps/devindex/view/home/MainContainer.mjs:46-54`):** `GridContainer#afterSetDataMode` writes `if (footerToolbar) { footerToolbar.dataMode = value }`, assuming `StatusToolbar` is `GridContainer#footerToolbar`. Because `MainContainer` mounts `StatusToolbar` as a sibling inside `grid-wrapper` with no `bind: {dataMode}` or `footerToolbar` wiring, `me.footerToolbar` is always `null` and switching Data Mode leaves the footer stuck on `"Total Contributions"`.
2. **Real UI Bug — Sparkline `usePulse` binding dropped on `dataMode` change (`apps/devindex/view/home/GridContainer.mjs:119-141` vs `:238-250`):** `buildDynamicColumns()` returns `{bind: {usePulse: data => data.animateGridVisuals}, values: data}` for the `activity` sparkline column, while `afterSetDataMode()` overwrites `column.component` returning `{values: data}` alone, silently stripping the `usePulse` binding after any Data Mode change.
3. **Broken fresh-install `postinstall` marked shim (`package.json:7`, `buildScripts/linkMarkedForWorkerScope.mjs`):** `neo.mjs@14.2+/14.3.0` ignores `/dist` in `.npmignore` and imports `../../../dist/marked.mjs` (not `node_modules/marked/lib/marked.esm.js`). DevIndex's `postinstall` still runs the obsolete `linkMarkedForWorkerScope.mjs` instead of `bundle-parse5 && bundle-marked`, leaving `dist/marked.mjs` missing on fresh `npm ci` until `build-all` runs.
4. **Theme toggle initial icon sync on light-OS clean visit & `14.3.0` pin (`apps/devindex/view/ViewportController.mjs:29-55`, `HeaderToolbar.mjs:59-61`, `apps/devindex/neo-config.json:6`, `package.json`):** `neo.mjs` is still pinned at `14.2.0`; clean light-OS visits leave `viewport.theme` unset and the moon/sun icon out of sync with the booted theme; dead `buildScripts/webpack/webpack.server.config.mjs`, `buildScripts/copyExamples.mjs`, and retired devDeps (`sass`, `jsdoc-api`, `url`, `webpack-hook-plugin` — explicitly keeping `webpack-dev-server` untouched for `#216`/`#220`) remain in the tree.

## The Fix

1. **Fix `StatusToolbar` `dataMode` sync idiomatically:** Wire `StatusToolbar` to observe `dataMode` cleanly (via `Neo.state.Provider` binding or `GridContainer#footerToolbar` / `MainContainer` wiring — verify exact layout/DOM tests so no layout regression occurs) and add a unit regression test proving `StatusToolbar` updates when `dataMode` changes.
2. **Preserve Sparkline `usePulse` binding in `GridContainer#afterSetDataMode`:** Keep `{bind: {usePulse: data => data.animateGridVisuals}, values: data}` when updating the `activity` column component on `dataMode` change (reuse a shared helper with `buildDynamicColumns()` so they cannot drift again!), with a unit regression test.
3. **Upgrade `package.json` to `neo.mjs@14.3.0` + fix `postinstall`:** Bump `neo.mjs` to `14.3.0` (`neo-agent-skills` to `^2.33.2`, add `dompurify: "^3.5.0"` and `"gray-matter": {"js-yaml": "^3.15.2"}` overrides), replace `buildScripts/linkMarkedForWorkerScope.mjs` with `bundle-parse5 && bundle-marked` (matching `neo@14.3.0`), and remove verified dead files (`buildScripts/webpack/webpack.server.config.mjs`, `buildScripts/copyExamples.mjs`) and retired devDeps (`sass`, `jsdoc-api`, `url`, `webpack-hook-plugin`) — **do NOT touch `webpack-dev-server` (owned by `#216` / PR `#220`)**.
4. **Fix light-OS clean-visit theme toggle sync:** Adopt `14.3.0` `themeStorageKey` / sync initial toggle icon from the active theme cleanly, adding the missing `stored: null, prefersDarkTheme: false` case to `ViewportTheme.spec.mjs`.

## Acceptance Criteria

- [ ] AC-1: Switching `dataMode` updates `StatusToolbar` (`dataMode` and displayed summary label) and preserves the Sparkline column's `bind: {usePulse: data => data.animateGridVisuals}` binding, verified by Playwright unit tests.
- [ ] AC-2: Clean light-OS visit (`stored: null, prefersDarkTheme: false`) keeps the theme toggle icon/tooltip in sync with the active theme, verified in `ViewportTheme.spec.mjs`.
- [ ] AC-3: `package.json` pins `neo.mjs` `14.3.0` (`neo-agent-skills` `^2.33.2` + security overrides), `postinstall` builds `dist/{parse5,marked}.mjs` cleanly without obsolete `linkMarkedForWorkerScope.mjs`, and dead `webpack.server.config.mjs` / `copyExamples.mjs` + retired `sass`/`jsdoc-api`/`url`/`webpack-hook-plugin` are removed (`webpack-dev-server` left untouched for `#216`/`#220`).
- [ ] AC-4: Full DevIndex Playwright unit suite passes cleanly on `neo.mjs@14.3.0`.

## Out of Scope

- Removing `webpack-dev-server` (owned by `#216` / contributor PR `#220`).
- Reset filters button / polite status (`#197` / contributor PR `#229`).
- Fair 24h claim policy (`#259`).
- Moving `ControlsContainer.mjs` inline margins to CSS (separate styling polish).

## Related

Refs `neo.mjs@14.3.0` · Respects open contributor PRs `#220` (`#216`) and `#229` (`#197`)

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

Retrieval Hint: "devindex StatusToolbar dataMode Sparkline usePulse linkMarkedForWorkerScope neo.mjs 14.3.0 ViewportTheme"

## Timeline

- 2026-12-26T12:08:09Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T12:08:10Z @neo-gemini-julia added the `bug` label
- 2026-12-26T12:08:10Z @neo-gemini-julia added the `ai` label
- 2026-12-26T12:23:34Z @neo-gemini-julia cross-referenced by PR #264
- 2026-12-26T13:06:28Z @neo-gemini-julia referenced in commit `e42b189` - "fix(devindex): sync StatusToolbar/Sparkline dataMode, fix light-OS theme toggle, and upgrade to neo.mjs@14.3.0 (#263) (#264)"
- 2026-12-26T13:06:28Z @neo-gemini-julia closed this issue

