---
id: 1324
title: Deduplicate cockpit/Controller.mjs fenced pane readers to clear 1k-LOC CI cliff
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T15:01:31Z'
updatedAt: '2026-12-26T15:57:18Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1324'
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
closedAt: '2026-12-26T15:57:18Z'
---
# Deduplicate cockpit/Controller.mjs fenced pane readers to clear 1k-LOC CI cliff

Owned CI-cliff structural-debt remediation (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned and executed).

## Context

`buildScripts/checkAppFileSizes.mjs` enforces `WARN_LOC = 900` and hard `ERROR_LOC = 1000` across `apps/**/*.mjs`. On `origin/dev`, `apps/agentos/view/fleet/cockpit/Controller.mjs` sits at **995 lines** — just **5 lines** below failing CI on the next cockpit fix or feature.

## The Problem

- `apps/agentos/view/fleet/cockpit/Controller.mjs:8` imports `SourceHealth` with zero references anywhere in the file.
- Four pane-snapshot loaders (`loadMemories` `L573-614`, `loadSessionMemories` `L622-664`, `loadWakeRoutes` `L683-717`, `loadTasks` `L726-764`) duplicate the same ~35–43-line generation-fenced bridge read pattern (generation bump -> unavailable fallback -> `typeof bridge?.[verb] !== 'function'` -> `try/catch` await -> `!me.isDestroyed && generation === me[genKey]` guard -> state/pane write).
- `loadOperatorIdentity` + `deriveOperatorIdentityPosture` (`L868-930`) hold 63 lines of pure operator-identity derivation inside the view controller (forcing a single-use `TargetBinding` import at `L11`) even though `apps/agentos/util/OperatorInbox.mjs` (`727` LOC) already owns operator inbox/target-binding helpers.

## The Architectural Reality

- Zero overlap with open PR `#1320` (`#1313`) or any other open NAI PR (`cockpit/Controller.mjs` and `util/OperatorInbox.mjs` are untouched by `#1320`, and sit in distinct regions of `test/playwright/visual/__screenshots__/baseline-inputs.txt`).
- Test contracts `operatorSeatConflationParity.spec.mjs` and `operatorSeatIdentity.spec.mjs` invoke `FleetCockpitController.prototype.deriveOperatorIdentityPosture.call(...)` and `controller.loadOperatorIdentity()`, so both prototype methods MUST remain defined on `Controller` (delegating to `OperatorInbox` or staying inline).
- Zero `#private` methods added; all existing protected/public method names, state fields, unavailable reason strings, and Neo.mjs class idioms preserved verbatim.

## The Fix

1. Remove dead unused `SourceHealth` import (`Controller.mjs:8`).
2. Extract protected `readFencedPaneSnapshot({verb, params, label, genKey, fallback, inFlightKey, onLand})` on `Controller` to unify `loadMemories`, `loadSessionMemories`, `loadWakeRoutes`, and `loadTasks` while preserving every pre-await state mutation (`memoriesTarget`, `memoriesDrillSession`, `tasksReadInFlight`), call-entry `bridge` capture (`SessionRotation.admit`), `finally` decrement, and exact unavailable reason strings.
3. Move `loadOperatorIdentity` / `deriveOperatorIdentityPosture` helper bodies into `apps/agentos/util/OperatorInbox.mjs` (`727 -> ~790` LOC, well below `WARN_LOC = 900`) behind 1-line prototype delegates on `Controller` (dropping single-use `TargetBinding` import from `Controller.mjs`), shrinking `Controller.mjs` from `995` to `<= 850` LOC (well below `WARN_LOC = 900`, net negative repo LOC).
4. Re-stamp `test/playwright/visual/__screenshots__/baseline-inputs.txt` after verifying golden/unit suites.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/view/fleet/cockpit/Controller.mjs` drops from `995` to `<= 860` LOC (below `WARN_LOC = 900`), `OperatorInbox.mjs` stays below `900` LOC, net repo LOC is strictly negative (`<= -90` LOC), zero `#private` methods are added, and `npm run check-app-file-sizes` passes with zero warnings on both files.
- [ ] AC-2: All existing `Controller` prototype methods (`loadMemories`, `loadSessionMemories`, `loadWakeRoutes`, `loadTasks`, `loadOperatorIdentity`, `deriveOperatorIdentityPosture`), state fields, unavailable reason strings, and `SessionRotation.admit` / `tasksReadInFlight` behaviors remain preserved verbatim.
- [ ] AC-3: All owning unit specs (`tasksRead`, `wakeRoutesRead`, `vesselPaneIntents`, `operatorMailbox`, `operatorOwnInbox`, `operatorSeatIdentity`, `operatorSeatConflationParity`, `declaration`, `residentBoot`, `projection`), `npm run test-goldens`, and `npm run check-visual-baselines` pass cleanly at head.

## Out of Scope

- Touching any file in `#1313` / Draft PR `#1320` (`Viewport.mjs`, `cockpit/Container.mjs`, `LivenessController.mjs`, `ReadingSurfacesController.mjs`, `StateProvider.mjs`, `VesselContainer.mjs`, `roster/Container.mjs`).

## Related

`#55` · `#42`

Live latest-open + closed sweep: checked latest 20 open issues (`53` open, red band — urgent 5-line CI-cliff prevention with zero existing open owner) + open/closed search (`cockpit/Controller`, `checkAppFileSizes`) at `2026-12-26T15:00Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`), Memory Core rationale sweep (`query_raw_memories`), and own-assignment sweep (`#1313` only) confirm zero duplicate or overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "neo-agent-institution cockpit Controller 995 LOC checkAppFileSizes readFencedPaneSnapshot"

## Timeline

- 2026-12-26T15:01:32Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T15:01:32Z @neo-gemini-julia added the `ai` label
- 2026-12-26T15:01:32Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T15:02:20Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T15:23:58Z @neo-gemini-julia cross-referenced by PR #1326
- 2026-12-26T15:57:18Z @neo-gemini-julia referenced in commit `b2a2469` - "chore(agentos): deduplicate cockpit/Controller fenced pane readers (#1324) (#1326)"
- 2026-12-26T15:57:18Z @neo-gemini-julia closed this issue

