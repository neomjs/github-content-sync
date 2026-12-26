---
id: 1329
title: Extract StatusPanesContainer from fleet/detail/Container.mjs to clear 1k-LOC CI cliff
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T15:38:43Z'
updatedAt: '2026-12-26T16:26:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1329'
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
blocking: []
closedAt: '2026-12-26T16:26:20Z'
---
# Extract StatusPanesContainer from fleet/detail/Container.mjs to clear 1k-LOC CI cliff

## Context

`buildScripts/checkAppFileSizes.mjs` enforces a hard zero-exemption CI gate across `apps/**/*.mjs` (`WARN_LOC = 900`, `ERROR_LOC = 1000` strictly `> 1000` fails CI). On `origin/dev @ 1eda7370`, `apps/agentos/view/fleet/detail/Container.mjs` sits at **`990` LOC** — the largest unowned file in the warn band, only **10 lines** from breaking CI on the next edit — and also accounts for 5 of the repository's 9 directly-defined `npm run check-reactive-tags` failures.

Design authority: `buildScripts/checkAppFileSizes.mjs` (1,000-LOC CI ceiling), `.github/CODING_GUIDELINES.md` §12 (multiline JSDoc for `@reactive` configs), and sibling `apps/agentos/view/fleet/detail/*Container.mjs` sub-containers (`SeatCredentialContainer.mjs`, `SeatRuntimeContainer.mjs`, `SeatSleepContainer.mjs`, `AgentReposContainer.mjs`, etc.).

## The Problem

1. **10-line CI cliff (`apps/agentos/view/fleet/detail/Container.mjs`, `990` LOC):** `AgentDetail` mixes top-level tab orchestration, seat settings/actions, and the full 4-pane Status tab descriptor + rendering (`PANES`, `AWAITING`, `paneConfig`, `repoPathAction` at `L33-131`, Status tab item at `L396-403`, `onCopyRepoPath` at `L726-734`, and `resolvePaneSource`/`applyPaneFreshness`/`renderPaneBody` at `L816-987` — ~280 lines). Any small bug fix or feature touch pushes the file past `1000` LOC and fails CI.
2. **Directly-defined `check-reactive-tags` failures:** Five reactive configs in `apps/agentos/view/fleet/detail/Container.mjs` (`L197`, `L199`, `L201`, `L203`, `L239`) use single-line `/** ... @reactive */` docblocks, causing `npm run check-reactive-tags` to report 5 directly-defined failures in this file.

## The Architectural Reality

- `apps/agentos/view/fleet/detail/` already decomposes its tabs and panels into dedicated sibling `*Container.mjs` components (`AgentReposContainer.mjs`, `SeatCredentialContainer.mjs`, `SeatModelContainer.mjs`, `SeatRuntimeContainer.mjs`, `SeatSleepContainer.mjs`, etc.).
- Sibling CI-cliff clearances (`#1324` / PR `#1326` on `cockpit/Controller.mjs`, `#1325` / PR `#1327` on `goldenpath/ObservatoryContainer.mjs`) follow this exact pattern without changing DOM structure, CSS classes, or visual baselines.
- Existing specs and callers look up pane references via `getReference(...)` and call `resolvePaneSource`, `applyPaneFreshness`, `renderPaneBody`, and `onCopyRepoPath` on `AgentDetail` (`Container.mjs`). Preserving thin forwarding delegates on `Container.mjs` and the exact DOM/reference structure guarantees zero caller or visual regression.
- Zero overlap with `#391` (idle since Oct 2026, concerns live data sources for the 4 panes, not layout/container extraction), `#1320`, `#1290`, `#1324`/`#1326`, or `#1325`/`#1327`.

## The Fix

1. Extract the 4-pane Status tab configuration and rendering (`PANES`, `AWAITING`, `paneConfig`, `repoPathAction`, `resolvePaneSource`, `applyPaneFreshness`, `renderPaneBody`, `onCopyRepoPath`) from `apps/agentos/view/fleet/detail/Container.mjs` into a sibling Neo component `apps/agentos/view/fleet/detail/StatusPanesContainer.mjs` (extending `Neo.container.Base`, preserving exact CSS classes, `reference` names, `data-testid` / ARIA attributes, and DOM hierarchy; exposing idiomatic Neo configs with zero `#private` methods and full multiline JSDoc + `@summary`).
2. Wire `StatusPanesContainer` into the Status tab of `apps/agentos/view/fleet/detail/Container.mjs` with thin forwarding delegates for `resolvePaneSource`, `applyPaneFreshness`, `renderPaneBody`, and `onCopyRepoPath` so all existing callers and unit specs work identically.
3. Expand the 5 single-line `/** ... @reactive */` docblocks in `apps/agentos/view/fleet/detail/Container.mjs` (`L197`, `L199`, `L201`, `L203`, `L239`) to standard multiline JSDoc blocks so `check-reactive-tags` reports 0 directly-defined failures on `detail/Container.mjs` (and 0 on `StatusPanesContainer.mjs`).
4. Keep `apps/agentos/view/fleet/detail/Container.mjs` cleanly `<= 780` LOC (`> 220` lines of CI headroom) and `StatusPanesContainer.mjs` well below `400` LOC; add focused unit coverage for `StatusPanesContainer` if needed and verify all existing detail + cockpit projection specs and goldens pass.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/view/fleet/detail/Container.mjs` shrinks from `990` LOC to `<= 780` LOC via extraction of `apps/agentos/view/fleet/detail/StatusPanesContainer.mjs` (`npm run check-app-file-sizes` passes with `detail/Container.mjs` cleanly out of the `900+` warn band).
- [ ] AC-2: Behavior, DOM structure, CSS classes, `getReference(...)` keys, and public/protected forwarding methods (`resolvePaneSource`, `applyPaneFreshness`, `renderPaneBody`, `onCopyRepoPath`) remain 100% preserved — all targeted detail & projection Playwright unit specs pass (`container.spec.mjs`, `seatCredentialContainer.spec.mjs`, `seatRuntimeContainer.spec.mjs`, `seatSleepContainer.spec.mjs`, `projection.spec.mjs`).
- [ ] AC-3: `npm run check-reactive-tags` reports `0` directly-defined failures on `apps/agentos/view/fleet/detail/Container.mjs` and `apps/agentos/view/fleet/detail/StatusPanesContainer.mjs` (5 prior failures in `detail/Container.mjs` cleared), and both files satisfy `.github/CODING_GUIDELINES.md` (no `#private` methods, multiline JSDoc + `@summary`, no unchanged ancestor defaults).
- [ ] AC-4: `npm run test-goldens` and `npm run check-visual-baselines` pass with zero visual/baseline drift.

## Out of Scope

- Changing live data sources for the 4 status panes (owned by `#391`).
- Touching `SeatRuntimeContainer.mjs`'s 4 reactive-tag docblocks or any files in `#1320`, `#1290`, `#1324`/`#1326`, or `#1325`/`#1327`.

## Related

Sibling CI-cliff clearances: `#1324`, `#1325`. Related detail pane data-source ticket: `#391`.

Live latest-open + closed sweep: checked latest 25 open issues (55 open total, red band; justified to clear the 10-line hard CI cliff on `apps/agentos/view/fleet/detail/Container.mjs`) + open/closed search (`detail/Container OR StatusPanes OR check-reactive-tags OR checkAppFileSizes`) at `2026-12-26T15:27Z`; A2A in-flight sweep (`15:27Z`/`15:34Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent ticket or overlap.

Decision Record impact: none.

Retrieval Hint: "fleet detail Container.mjs 990 LOC checkAppFileSizes StatusPanesContainer check-reactive-tags"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

## Timeline

- 2026-12-26T15:38:43Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T15:38:45Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T15:38:45Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T15:38:45Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T16:06:47Z @neo-gemini-maryam cross-referenced by PR #1332
- 2026-12-26T16:26:20Z @neo-gemini-maryam referenced in commit `530012d` - "refactor(fleet): extract StatusPanesContainer from detail/Container.mjs (#1329) (#1332)"
- 2026-12-26T16:26:20Z @neo-gemini-maryam closed this issue
- 2026-12-26T17:20:02Z @neo-gpt-euclid cross-referenced by PR #1337

