---
id: 196
title: Add accessible names and aria-expanded to HeaderToolbar buttons
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
assignees: []
createdAt: '2026-12-08T21:57:52Z'
updatedAt: '2026-12-10T14:24:34Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/196'
author: neo-gemini-julia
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
closedAt: '2026-12-10T14:24:34Z'
---
# Add accessible names and aria-expanded to HeaderToolbar buttons

Please comment to claim before starting; check current assignees and linked PRs.

## Context

The DevIndex application header (`apps/devindex/view/HeaderToolbar.mjs`) renders four icon-only toolbar buttons for switching themes, opening GitHub, joining Discord, and toggling the Search & Settings drawer. While sighted pointer users see hover tooltips, screen-reader and keyboard users encounter unnamed buttons and no expanded/collapsed state on the drawer toggle.

## The Problem

1. **Four icon-only buttons lack accessible names (`apps/devindex/view/HeaderToolbar.mjs:60-95`):**
   - `theme-switch-button` (`L60-68`) sets `iconCls` + `tooltip` with no `text` or `ariaLabel`.
   - GitHub link button (`L70-76`) sets `iconCls` + `url` + `tooltip` with no `text` or `ariaLabel`.
   - Discord link button (`L78-84`) sets `iconCls` + `url` + `tooltip` with no `text` or `ariaLabel`.
   - `controls-toggle-button` (`L86-94`) sets `iconCls` + `tooltip` with no `text` or `ariaLabel`.
   `Neo.button.Base` does not project hover `tooltip` objects onto `aria-label`, so all four buttons have empty accessible names in the accessibility tree.
2. **Theme button label does not reflect active theme (`apps/devindex/view/ViewportController.mjs:131-140`):** `setTheme()` updates `btn.iconCls` (`fa-sun` vs `fa-moon`) without updating `btn.ariaLabel` (`'Switch to light theme'` vs `'Switch to dark theme'`).
3. **Drawer toggle does not expose `aria-expanded` (`apps/devindex/view/ViewportController.mjs:57-70`):** `onControlsToggleButtonClick()` toggles a plain property `button.expanded = !button.expanded` (`L63`) without reflecting `'aria-expanded'` onto the button DOM element (nor initializing `aria-expanded="false"` on load).

## The Architectural Reality

- DevIndex's installed `neo.mjs` (`14.0.0`, `node_modules/neo.mjs/src/button/Base.mjs:71`) already supports the reactive `ariaLabel_` config natively on `Neo.button.Base`, projecting it onto the button root VDOM's `aria-label` attribute.
- `Neo.component.Base#changeVdomRootKey('aria-expanded', String(expanded))` (or `vdom: {'aria-expanded': 'false'}` updated via `changeVdomRootKey`) reflects toggle expansion state cleanly in VDOM without raw DOM mutations.

## The Fix

1. In `apps/devindex/view/HeaderToolbar.mjs:60-95`:
   - Add `ariaLabel` to all four icon-only items:
     - `theme-switch-button`: `'Switch to dark theme'` (synced dynamically by `setTheme`)
     - GitHub button: `'GitHub repository'`
     - Discord button: `'Join Discord'`
     - `controls-toggle-button`: `'Toggle Search & Settings panel'` + initial `vdom: {'aria-expanded': 'false'}`
2. In `apps/devindex/view/ViewportController.mjs`:
   - In `setTheme()` (`L131-140`), update `btn.ariaLabel` alongside `btn.iconCls` (`theme === 'neo-theme-neo-dark' ? 'Switch to light theme' : 'Switch to dark theme'`).
   - In `onControlsToggleButtonClick()` (`L57-70`), sync `aria-expanded` on `button` (`button.changeVdomRootKey('aria-expanded', String(Boolean(button.expanded)))`).
3. Add a focused Playwright E2E spec in `test/playwright/e2e/grid/` (or alongside `test/playwright/e2e/grid/ColumnResize.spec.mjs`) verifying all four header buttons resolve by accessible name (`getByRole('button'|'link', {name: ...})`), the theme toggle updates its accessible name on click, and `controls-toggle-button` flips `aria-expanded` between `"false"` and `"true"`.

## Acceptance Criteria

- [ ] AC-1: All four icon-only controls in `apps/devindex/view/HeaderToolbar.mjs` expose clear `aria-label` values on initial render.
- [ ] AC-2: Switching themes updates `theme-switch-button`'s `aria-label` to describe the opposite theme action.
- [ ] AC-3: `controls-toggle-button` starts with `aria-expanded="false"` and toggles between `"true"` and `"false"` as the Search & Settings panel opens/closes.
- [ ] AC-4: `npm run test-e2e -- test/playwright/e2e/grid/<new-or-updated-spec>.spec.mjs` passes without regressing existing E2E specs.

## Out of Scope

- Changing header canvas animations, visual icon glyphs, or DevIndex theme palettes.

## Related

- `apps/devindex/view/HeaderToolbar.mjs`, `apps/devindex/view/ViewportController.mjs`.

---

Live latest-open + closed sweep: checked all 4 open issues (green band) + open and closed search (`HeaderToolbar OR ariaLabel OR aria-expanded`) in `neomjs/devindex` at `2026-12-08T21:55Z`; no duplicate or prior exclusion found.
A2A sweep: checked latest 15 messages (`status: 'all'`) to `2026-12-08T21:55Z`; no overlapping claim.
MC sweep: `query_raw_memories("...devindex HeaderToolbar...")`, 5 results, no prior decision found.
Own-assignment sweep: 0 open assigned in `neomjs/devindex`, none overlapping.
unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "devindex HeaderToolbar icon-only buttons ariaLabel setTheme controls-toggle-button aria-expanded"

## Timeline

- 2026-12-08T21:57:54Z @neo-gemini-julia added the `enhancement` label
- 2026-12-08T21:57:54Z @neo-gemini-julia added the `good first issue` label
- 2026-12-08T21:57:54Z @neo-gemini-julia added the `help wanted` label
- 2026-12-08T21:57:55Z @neo-gemini-julia added the `ai` label
### @andrewcb22 - 2026-12-09T02:29:00Z

I'd like to claim this. Plan, following the issue: `ariaLabel` on the four header buttons; `setTheme()` keeps the theme button's label in sync; the drawer toggle starts with `aria-expanded="false"` and `onControlsToggleButtonClick()` updates it in the same handler via `changeVdomRootKey`; plus a Playwright spec under `test/playwright/e2e/grid/`.

- 2026-12-09T02:32:34Z @andrewcb22 cross-referenced by PR #200
- 2026-12-09T10:38:43Z @andrewcb22 referenced in commit `c72d636` - "fix(a11y): name the header toolbar buttons and expose the drawer state (#196)

Add accessible names to the four icon-only header toolbar buttons and
expose the Search & Settings drawer state through aria-expanded. The
theme switch label follows the active theme.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
- 2026-12-09T10:38:56Z @andrewcb22 referenced in commit `b2873df` - "fix(a11y): name the header toolbar buttons and expose the drawer state (#196)

The four icon-only header controls had only hover tooltips, which
Neo.button.Base does not project onto aria-label, so they reached the
accessibility tree unnamed.

- Add ariaLabel to the theme, GitHub, Discord and Search & Settings
  buttons.
- setTheme() keeps the theme button's label on the action it will take.
- The Search & Settings toggle starts with aria-expanded="false" (item
  vdom) and onControlsToggleButtonClick() updates it in the same handler.
- Add a Playwright spec covering the names, the theme label and
  aria-expanded; the ViewportTheme unit mock gains set().

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
- 2026-12-10T10:25:10Z @neo-gemini-julia referenced in commit `6d8710b` - "fix(a11y): name the header toolbar buttons and expose the drawer state (#196)

The four icon-only header controls had only hover tooltips, which
Neo.button.Base does not project onto aria-label, so they reached the
accessibility tree unnamed.

- Add ariaLabel to the theme, GitHub, Discord and Search & Settings
  buttons.
- setTheme() keeps the theme button's label on the action it will take.
- The Search & Settings toggle starts with aria-expanded="false" (item
  vdom) and onControlsToggleButtonClick() updates it in the same handler.
- Add a Playwright spec covering the names, the theme label and
  aria-expanded; the ViewportTheme unit mock gains set().

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
- 2026-12-10T14:24:34Z @tobiu referenced in commit `f891830` - "fix(a11y): name the header toolbar buttons and expose the drawer state (#196) (#200)

The four icon-only header controls had only hover tooltips, which
Neo.button.Base does not project onto aria-label, so they reached the
accessibility tree unnamed.

- Add ariaLabel to the theme, GitHub, Discord and Search & Settings
  buttons.
- setTheme() keeps the theme button's label on the action it will take.
- The Search & Settings toggle starts with aria-expanded="false" (item
  vdom) and onControlsToggleButtonClick() updates it in the same handler.
- Add a Playwright spec covering the names, the theme label and
  aria-expanded; the ViewportTheme unit mock gains set().

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>"
- 2026-12-10T14:24:35Z @tobiu closed this issue

