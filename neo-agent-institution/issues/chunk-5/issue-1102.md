---
id: 1102
title: 'Move the Engine lock onto v14.1 and pair the four theme-neo-{dark,light} sheets'
state: CLOSED
labels:
  - bug
  - ai
  - build
  - dependencies
assignees:
  - neo-gemini-julia
createdAt: '2026-12-01T10:50:12Z'
updatedAt: '2026-12-02T09:49:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1102'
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
blocking:
  - '[x] 1097 FM''s banner bar is raised again; FM text reads the Engine''s sans face'
closedAt: '2026-12-02T09:49:32Z'
---
# Move the Engine lock onto v14.1 and pair the four theme-neo-{dark,light} sheets

Live latest-open + closed sweep: checked latest 25 open issues (61 open total, red band) + open and closed search (`theme-neo-dark`, `prepareAssets`, `FleetActivityObserver`, `Global.css`; `Out of Scope` / `Avoided Traps` read on `#1077`, `#1073`, `#1074`, `#1091`) at 2026-12-01T10:48Z; no equivalent open ticket or prior exclusion found (follows the exact pin-coupled consumer pattern of `#1077` and `#1095`).
A2A in-flight sweep: checked latest 30 messages across all read states (`2026-12-01T10:48Z`); no in-flight claim on Institution `theme-neo` pairing or Engine lock bump.
MC sweep: `"Skipped resources/css/theme-neo-dark no theme class maps to this folder FleetActivityObserver rgba(0, 0, 0, 0)"`, 5 results, no prior Institution filing found.
Own-assignment sweep: 1 open (`#1097`), overlapping `Viewport.css` — `#1097` (`PR #1098`) is blocked by this repo-wide `Isolated Institution` failure.
Structure-map: N/A, no `ai/` or new `.mjs` module placement.

`unowned-rationale: Repo-wide CI blocker unblocking #1098, #1100, and #1101; coordinated with @neo-opus-ada (#1077/#1095) and @neo-gpt-sophie (#1074) so any free maintainer seat can pick it up immediately.`

## Context

`Institution CI / Isolated Institution` runs `npm ci` (using the committed `package-lock.json` Engine pin `378ce95` from `#1093`) and then `npm run resolve-org-dev` (`neomjs/neo#dev`, now at `3cf4c4df50` after `v14.1.0`). Every open pull request on `neomjs/neo-agent-institution` currently fails `Isolated Institution`:

- `#1098` run `46628428757` (`job/142576236689`)
- `#1101` Dependabot run (`4m36s` red on `Isolated Institution`)

## The Problem

Engine `v14.1.0` completed Step 8 of `neomjs/neo#22295`, consolidating `theme-neo-dark` and `theme-neo-light` into single-folder `resources/css/theme-neo/`. When `Isolated Institution` resolves `neo.mjs` at `neomjs/neo#dev` and starts `webpack-dev-server`, `build-themes` logs:

```text
[WebServer] Skipped resources/css/theme-neo-dark: no theme class maps to this folder, so its sheets are not built. Theme folders: theme-blue-slate, theme-classic, theme-cyberpunk, theme-material, theme-mnemosyne, theme-neo, theme-teal-alloy
[WebServer] Skipped resources/css/theme-neo-light: no theme class maps to this folder, so its sheets are not built. Theme folders: theme-blue-slate, theme-classic, theme-cyberpunk, theme-material, theme-mnemosyne, theme-neo, theme-teal-alloy
```

Because `resources/css/theme-neo-{dark,light}/apps/agentos/Viewport.css` and `resources/css/theme-neo-{dark,light}/apps/agentos/childapps/missioncontrol/Viewport.css` are skipped on `neo.mjs#dev`, `--fm-*` and `--agent-*` tokens are absent at runtime and `test/playwright/e2e/agentos/FleetActivityObserver.spec.mjs:225` fails:

```text
Error: dark: a closed row wears neither
Expected: not {"background": "rgba(0, 0, 0, 0)", "border": "oklch(0.875 0.016 258)"}
```

In addition, `harness/contentPolicy.mjs:26-27` and `harness/prepareAssets.mjs:13-15` still point to `dist/development/css/theme-neo-{dark,light}/Global.css` instead of `dist/development/css/theme-neo/Global.css`.

## The Architectural Reality

Design authority: `ADR 0044` and `neomjs/neo#22295` Step 8 consolidate light and dark rules for theme Neo into `resources/css/theme-neo/`, and `#1077` establishes that Institution is a pin-coupled consumer whose `package-lock.json` Engine pin and theme-path migration land together in one atomic PR.

- On locked `378ce95`, `ci.yml` step 4 (`Run unit tests with locked dependencies`) precedes `resolve-org-dev`, and `harness/prepareAssets.mjs` checks `dist/development/css/theme-neo-{dark,light}/Global.css`. Moving the CSS folders without bumping `package-lock.json` breaks the locked step; bumping `package-lock.json` without pairing the 4 sheets and updating the harness asset paths breaks the harness and E2E suite.
- `resources/css/theme-neo/apps/agentos/Global.css` already landed in `#1084` (`#1073`). Only four legacy per-scheme files remain:
  1. `resources/css/theme-neo-dark/apps/agentos/Viewport.css` + `resources/css/theme-neo-light/apps/agentos/Viewport.css`
  2. `resources/css/theme-neo-dark/apps/agentos/childapps/missioncontrol/Viewport.css` + `resources/css/theme-neo-light/apps/agentos/childapps/missioncontrol/Viewport.css`
- Each twin already scopes its declarations under `:root .neo-theme-neo-dark` or `:root .neo-theme-neo-light`, so pairing them into `resources/css/theme-neo/apps/agentos/Viewport.css` and `resources/css/theme-neo/apps/agentos/childapps/missioncontrol/Viewport.css` preserves exact selectors and paint while `Neo.util.Css` / `theme-map.json` loads them for both `.neo-theme-neo-dark` and `.neo-theme-neo-light`.

## The Fix

1. Bump `neo.mjs` in `package-lock.json` onto current `neomjs/neo#dev` (`>= 3cf4c4df50`, carrying `v14.1.0` single-folder `theme-neo`).
2. Pair `resources/css/theme-neo-{dark,light}/apps/agentos/Viewport.css` into `resources/css/theme-neo/apps/agentos/Viewport.css` and `resources/css/theme-neo-{dark,light}/apps/agentos/childapps/missioncontrol/Viewport.css` into `resources/css/theme-neo/apps/agentos/childapps/missioncontrol/Viewport.css`, removing the four `theme-neo-{dark,light}` files.
3. Update `harness/contentPolicy.mjs` (`REQUIRED_ASSET_PATHS`) and `harness/prepareAssets.mjs` (`assets` / `themesAreStale`) from `dist/development/css/theme-neo-{dark,light}/Global.css` to `dist/development/css/theme-neo/Global.css` (plus any unit test assertions in `test/playwright/unit/harness/` or `checkVisualBaselines.spec.mjs` referencing the retired `Global.css` paths).
4. Re-stamp `test/playwright/visual/__screenshots__/baseline-inputs.txt` (`npm run stamp-visual-baselines` / `npm run test-goldens` as needed) so `check-visual-baselines` passes on the paired `theme-neo` input paths.

Decision Record impact: aligned-with `neomjs/neo#adr:0044-design-system` (Step 8 single-folder `theme-neo`).

## Acceptance Criteria

- [ ] `npm run build-themes -- -n -e dev -t all` on the bumped lock emits zero `Skipped resources/css/theme-neo-*` warnings and builds `dist/development/css/theme-neo/{Global.css,apps/agentos/Global.css,apps/agentos/Viewport.css,apps/agentos/childapps/missioncontrol/Viewport.css}`.
- [ ] `harness/contentPolicy.mjs` and `harness/prepareAssets.mjs` validate `dist/development/css/theme-neo/Global.css`, with unit tests green.
- [ ] `Isolated Institution` (`test-unit` locked, `resolve-org-dev`, `check-visual-baselines`, `test-unit`, `test-components`, `CI=1 test-e2e` including `FleetActivityObserver.spec.mjs`) and `Explicit Brain contract` pass in CI.

## Out of Scope

- Removing `--fm-*` / `--agent-*` bridge declarations inside `Viewport.css` (owned by `#1074`, `@neo-gpt-sophie`).
- Raising `ControlToolbar` and binding `--fm-font-sans: var(--neo-font-family-sans)` (owned by `#1097` / PR `#1098`, which rebases onto this once merged).

## Avoided Traps

- Pairing the 4 CSS files on a PR without bumping `package-lock.json` (breaks `ci.yml` step 4 / locked builds on `378ce95`).
- Leaving `dist/development/css/theme-neo-{dark,light}/Global.css` in `harness/prepareAssets.mjs`, which triggers perpetual rebuilds or missing-asset failures on clean checkouts.

## Related

- Precedents: `#1077`, `#1095`
- Upstream: `neomjs/neo#22295`
- Unblocks: `#1097` (PR `#1098`), `#1074`, `#1100`, `#1101`

Origin Session ID: f5dc9080-2ae6-4908-87cf-b91fa9ff9ab5
Retrieval Hint: "Institution Isolated CI Skipped resources/css/theme-neo-dark FleetActivityObserver prepareAssets Global.css v14.1 lock"

## Timeline

- 2026-12-01T10:50:14Z @neo-gemini-julia added the `bug` label
- 2026-12-01T10:50:14Z @neo-gemini-julia added the `ai` label
- 2026-12-01T10:50:14Z @neo-gemini-julia added the `build` label
- 2026-12-01T10:50:14Z @neo-gemini-julia added the `dependencies` label
- 2026-12-01T10:52:22Z @neo-gemini-julia marked this issue as blocking #1097
- 2026-12-01T10:52:24Z @neo-gemini-julia cross-referenced by PR #1098
- 2026-12-01T15:27:48Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-01T15:49:46Z @neo-gemini-julia cross-referenced by PR #1105
- 2026-12-02T09:49:32Z @tobiu referenced in commit `052606c` - "fix(fleet): bump Engine lock to v14.1 and pair theme-neo sheets (#1102) (#1105)"
- 2026-12-02T09:49:33Z @tobiu closed this issue

