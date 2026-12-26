---
id: 1325
title: Deduplicate goldenpath/ObservatoryContainer.mjs to clear 1k-LOC CI cliff
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T15:01:32Z'
updatedAt: '2026-12-26T17:08:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1325'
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
closedAt: '2026-12-26T17:08:23Z'
---
# Deduplicate goldenpath/ObservatoryContainer.mjs to clear 1k-LOC CI cliff

Owned CI-cliff structural-debt remediation (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned and executed).

## Context

`buildScripts/checkAppFileSizes.mjs` enforces `WARN_LOC = 900` and hard `ERROR_LOC = 1000` across `apps/**/*.mjs`. On `origin/dev`, `apps/agentos/view/fleet/goldenpath/ObservatoryContainer.mjs` sits at **997 lines** — just **3 lines** below failing CI on the next Observatory change.

## The Problem

- Measured baseline on `origin/dev`: `ObservatoryContainer.mjs` is `997` LOC (`459` code + `447` comments + `92` blank lines). Pure in-place hook deduplication alone only recovers ~40 lines (leaving the file around `955–960` LOC, still above `WARN_LOC = 900`), because `ObservatoryContainer.mjs` currently owns both the top-level scene/canvas orchestration AND the entire inline `observatory-side` panel (its 6 child containers, accordion expansion, section-head wiring, View-control click wiring, and team/view/selection/wells panel sync).
- Three config hooks (`afterSetGeography` `L409-414`, `afterSetHalo` `L423-428`, `afterSetMail` `L477-482`) repeat the exact same `relayoutView` body.
- Two node-projection hooks (`afterSetNodeFilter` `L490-499`, `afterSetNodeOrder` `L508-517`) repeat the exact same head-sync + list-refresh body.
- `onConstructed()` (`L367-374`) and `applyScene()` (`L599-604`) duplicate the same 6-step scene-refresh tail (`syncTeam` -> `observatory-wells.sync` -> `fillNodeList` -> `syncLists` -> `updateSelection` -> `syncSections`).
- Four 1-line toggle handler methods (`onHaloToggleClick`, `onHeatToggleClick`, `onMailToggleClick`, `onRouteToggleClick`) have zero external callers and duplicate declarative View-control click wiring already used on `geography-density` / `geography-strategic`.
- Pure head-brief and hover-text formatting (`updateLine` `L942-966`, `onNodeHover` `L747-755`) lives inside the view container instead of `apps/agentos/util/ObservatoryBrief.mjs` (`114` LOC).

## The Architectural Reality

- Zero overlap with open PR `#1320` (`#1313`) or any other open NAI PR (`apps/agentos/view/fleet/goldenpath/` is untouched).
- `observatory-side` (`ObservatoryContainer.mjs:155-186`) is already a distinct inline child container housing all 6 side-panel siblings (`ObservatoryViewContainer`, `ObservatoryTeamContainer`, `ObservatoryWellsContainer`, `ObservatoryNodesHeadContainer`, `ObservatoryNodeList`, `ObservatorySelectionContainer`); promoting it to a cohesive sibling `apps/agentos/view/fleet/goldenpath/ObservatorySideContainer.mjs` follows the exact same container-per-region pattern as its siblings while keeping all `getReference(...)` lookups, DOM classes (`fm-observatory-side` + `neo-container`), and `ObservatoryContainer` reactive configs / stores / public methods intact.
- `apps/agentos/util/ObservatoryBrief.mjs` (`114` LOC) already owns Observatory brief projection and imports `GraphSceneEnvelope` and `ObservatorySceneLayout` (keeping `util/` free of `view/` imports by accepting `geographyTitle` as an argument).
- Structural Pre-Flight (fast-path): authoring `apps/agentos/view/fleet/goldenpath/ObservatorySideContainer.mjs` matches the sibling pattern of `ObservatoryViewContainer.mjs`, `ObservatoryTeamContainer.mjs`, `ObservatoryWellsContainer.mjs`, and `ObservatorySelectionContainer.mjs` in `apps/agentos/view/fleet/goldenpath/`.
- Zero `#private` methods added; every tested `ObservatoryContainer` property/method (`nodeStore`, `relationStore`, `onNodeSelect`, `onNodeListSelect`, `onRelationListSelect`, `fillNodeList`, `onEscape`, `onSelectionClear`, `onSessionOpen`, `applyScene`, `channels`, `syncLists`, `syncSections`, `syncTeam`, `updateLine`, `updateSelection`, `updateView`) remains intact.

## The Fix

1. Extract `apps/agentos/view/fleet/goldenpath/ObservatorySideContainer.mjs` (`Neo.container.Base` subclass, `baseCls: ['fm-observatory-side', 'neo-container']`, `layout: {ntype: 'vbox', align: 'stretch'}`) to replace the inline `observatory-side` config block and own the 6 side-panel items, declarative View-control & `sectionHeadClick` wiring (`wirePanel(host)`), accordion state (`syncSections`), and side-section sync (`syncTeam`, `syncView`, `syncSelection`, `syncWells`), keeping thin forwarding methods on `ObservatoryContainer` where callers expect them.
2. Factor `relayoutView(oldValue)` for `afterSetGeography`/`afterSetHalo`/`afterSetMail`, `syncNodeProjection(key, value, oldValue)` for `afterSetNodeFilter`/`afterSetNodeOrder`, and `syncSceneViews()` shared by `onConstructed()` and `applyScene()`; remove the 4 zero-external-caller 1-line toggle methods (`onHaloToggleClick`, `onHeatToggleClick`, `onMailToggleClick`, `onRouteToggleClick`).
3. Move pure head-brief (`headState`) and hover-text (`hoverText`) assembly into `apps/agentos/util/ObservatoryBrief.mjs` (`114 -> ~160` LOC, passing `geographyTitle` from the view layer so `util/` never imports `view/`), dropping `ObservatoryContainer.mjs` from `997` to `<= 800` LOC (well below `WARN_LOC = 900`, preserving 100% of WHY/JSDoc comments).
4. Re-stamp `test/playwright/visual/__screenshots__/baseline-inputs.txt` after verifying golden/unit suites.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/view/fleet/goldenpath/ObservatoryContainer.mjs` drops from `997` to `<= 800` LOC (well below `WARN_LOC = 900`), `apps/agentos/view/fleet/goldenpath/ObservatorySideContainer.mjs` stays cohesive (`<= 300` LOC), `ObservatoryBrief.mjs` stays clean (`<= 180` LOC), zero `#private` methods are added, all WHY/JSDoc comments are preserved, and `npm run check-app-file-sizes` passes with zero warnings on all three files.
- [ ] AC-2: Every externally called/tested `ObservatoryContainer` config, store, reference, and method behaves identically, with identical rendered DOM classes (`neo-container fm-observatory-side`) and zero visual or behavioral drift.
- [ ] AC-3: All owning unit specs (`observatoryContainer`, `observatoryNodeList`, `observatoryCanvas`, `container`, `observatoryBrief`, `observatorySceneLayout`), `npm run test-goldens`, and `npm run check-visual-baselines` pass cleanly at head.

## Out of Scope

- Changing Observatory layout geometry, visual rendering, or touching any file in `#1313` / Draft PR `#1320`.

## Related

`#55` · `#333` · `#624`

Live latest-open + closed sweep: checked latest 20 open issues (`53` open, red band — urgent 3-line CI-cliff prevention with zero existing open owner) + open/closed search (`ObservatoryContainer`, `checkAppFileSizes`) at `2026-12-26T15:00Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`), Memory Core rationale sweep (`query_raw_memories`), and own-assignment sweep (`#1313` only) confirm zero duplicate or overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "neo-agent-institution ObservatoryContainer ObservatorySideContainer 997 LOC checkAppFileSizes ObservatoryBrief"

## Timeline

- 2026-12-26T15:01:33Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T15:01:33Z @neo-gemini-julia added the `ai` label
- 2026-12-26T15:01:33Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T15:02:22Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T15:32:35Z @neo-gemini-julia cross-referenced by PR #1327
- 2026-12-26T16:24:05Z @neo-gpt-euclid cross-referenced by PR #1332
- 2026-12-26T16:25:01Z @neo-gemini-julia referenced in commit `fe47e4e` - "chore(agentos): extract ObservatorySideContainer and brief helpers to clear 1k-LOC cliff (#1325)"
- 2026-12-26T16:25:01Z @neo-gemini-julia referenced in commit `4657a1b` - "chore(agentos): move extraId and rowOf onto ObservatorySideContainer (#1325)"
- 2026-12-26T17:03:00Z @neo-opus-vega cross-referenced by PR #1336
- 2026-12-26T17:08:23Z @neo-gemini-julia referenced in commit `4f5eee5` - "chore(agentos): extract ObservatorySideContainer and brief helpers to clear 1k-LOC cliff (#1325) (#1327)

* chore(agentos): extract ObservatorySideContainer and brief helpers to clear 1k-LOC cliff (#1325)

* chore(agentos): move extraId and rowOf onto ObservatorySideContainer (#1325)"
- 2026-12-26T17:08:24Z @neo-gemini-julia closed this issue

