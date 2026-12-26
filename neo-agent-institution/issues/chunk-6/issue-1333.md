---
id: 1333
title: Extract CreateController from setup/CreateContainer.mjs to clear 1k-LOC CI cliff
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T16:10:32Z'
updatedAt: '2026-12-26T17:24:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1333'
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
closedAt: '2026-12-26T17:24:36Z'
---
# Extract CreateController from setup/CreateContainer.mjs to clear 1k-LOC CI cliff

## Context

`buildScripts/checkAppFileSizes.mjs` enforces a hard zero-exemption CI gate across `apps/**/*.mjs` (`WARN_LOC = 900`, `ERROR_LOC = 1000`; `> 1000` fails CI). On `origin/dev @ b2a24692`, `apps/agentos/view/setup/CreateContainer.mjs` sits at **`957` LOC** (43 lines from failing CI) and has no `Neo.controller.Component` — explicitly flagged in `#42` (Law-2 view-layer debt matrix) as a workflow-bearing view awaiting controller extraction.

Design authority: `buildScripts/checkAppFileSizes.mjs` (1,000-LOC CI ceiling), `#42` (Law-2 view/controller separation), `.github/CODING_GUIDELINES.md`, and sibling controller extractions (`#1324`/`#1326`, `#1330`).

## The Problem

1. **43-line CI cliff (`apps/agentos/view/setup/CreateContainer.mjs`, `957` LOC):** `CreateContainer` mixes declarative layout/projection (`L1-280`, `applyAsks`, `applyLede`, `applyQuietLine`, `publishRun`, `freshRunExits`) with ~445 lines of shell IPC, observation-ticket sequencing (`shell`, `callShell`, `takeTicket`, `isCurrent`, `refresh`, `reevaluate`, `admitReply`), and 14 UI action handlers (`onStepClick`, `onStartClick`, `runEffect`, `startFreshRun`, `onFreshRunClick`, `onPresetClick`, `onUseClick`, `onProviderKeyClick`, `onWakeChoice`, `onWakeEnableClick`, `onWakeDeclineClick`, `onChangeClick`, `onOtherChoicesClick`, `onDetailsClick`, `onCredentialClick`, `onProjectPastedClick`).
2. **Missing MVC controller (`#42` Law-2):** All workflow actions and shell IPC live directly on the view class rather than a dedicated `Neo.controller.Component`.

## The Architectural Reality

- `apps/agentos/view/setup/PresetCardsContainer.mjs:89` already dispatches `handler: 'up.onPresetClick'`, which resolves naturally through Neo's `controller.Component` handler chain.
- `test/playwright/unit/apps/agentos/view/setup/createContainer.spec.mjs` invokes handler methods directly on the `CreateContainer` instance (`door.onStartClick()`, `door.onPresetClick()`, etc.). Preserving thin 1-line delegating shims on `CreateContainer` (mirroring `#1330`'s `AddAgentForm` pattern) maintains 100% caller/test compatibility while giving `CreateContainer.mjs` `> 440` lines of CI headroom.
- Completely file-disjoint from all open PRs (`#1332`, `#1331`, `#1327`, `#1320`, `#1290`) and Maryam's `#1330`. Zero CSS, theme, or visual DOM changes.

## The Fix

1. Create `apps/agentos/view/setup/CreateController.mjs` (`AgentOS.view.setup.CreateController extends Neo.controller.Component`, `Neo.setupClass`, zero `#private` methods, multiline JSDoc + `@summary`, `let me = this`, zero `const` in class methods).
2. Move shell IPC, ticket sequencing (`ticketSeq`, `admittedTicket`), `refresh`/`reevaluate`/`admitReply`, `runEffect`/`startFreshRun`, and all UI action handlers from `CreateContainer.mjs` into `CreateController.mjs`.
3. Wire `controller: CreateController` (`@reactive`) on `CreateContainer.mjs`, route child button handlers through controller methods, preserve thin direct-call forwarding shims on `CreateContainer` for backward compatibility, keep `CreateContainer.mjs <= 560` LOC, and keep `CreateController.mjs <= 500` LOC.
4. Add focused unit coverage verifying `CreateController` MVC wiring, handler resolution, and delegation parity; verify unit specs, `FleetSetupCard.spec.mjs`, Darwin visual goldens, `check-app-file-sizes`, `check-reactive-tags`, and `check-visual-baselines`.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/view/setup/CreateContainer.mjs` shrinks from `957` LOC to `<= 560` LOC via extraction of `apps/agentos/view/setup/CreateController.mjs` (`npm run check-app-file-sizes` passes with `CreateContainer.mjs` cleanly out of the `900+` warn band).
- [ ] AC-2: All setup workflow behaviors (`up.onPresetClick`, shell IPC ticket admission, wake choice, fresh run, credentials, direct-call shims) work identically — `test/playwright/unit/apps/agentos/view/setup/{createContainer,panel,connectContainer}.spec.mjs`, `checkAppFileSizes.spec.mjs`, and `test/playwright/e2e/agentos/FleetSetupCard.spec.mjs` pass alongside focused `CreateController` unit tests.
- [ ] AC-3: Both `CreateContainer.mjs` and `CreateController.mjs` report `0` `check-reactive-tags` failures and satisfy `.github/CODING_GUIDELINES.md` (zero `#private` methods, zero module-scope helpers, multiline JSDoc + `@summary`, no unchanged ancestor defaults).
- [ ] AC-4: Darwin visual goldens on setup surfaces pass with zero pixel changes (`0` golden PNG changes), `baseline-inputs.txt` is cleanly stamped for `CreateContainer.mjs` + `CreateController.mjs`, and `npm run check-visual-baselines` passes.

## Out of Scope

- Redesigning setup steps, presets, or CSS in `resources/css/src/apps/agentos/setup/CreateContainer.css`.
- Touching `apps/agentos/view/fleet/**` or any files owned by `#1320`, `#1327`, `#1329`/`#1332`, `#1330`, or `#1331`.

## Related

Part of #42 (Law-2 view/controller separation). Sibling CI-cliff clearances: `#1324`/`#1326`, `#1325`/`#1327`, `#1329`/`#1332`, `#1330`.

Live latest-open + closed sweep: checked latest 40 open issues (57 open total, red band; justified to clear the 43-line CI cliff + `#42` Law-2 debt on `CreateContainer.mjs`) + open/closed search (`CreateController OR CreateContainer`) at `2026-12-26T16:07Z`; A2A in-flight sweep (`list_messages` latest 20, all read-states at `16:06Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent ticket or overlap.

Decision Record impact: none.

Retrieval Hint: "setup CreateContainer.mjs 957 LOC CreateController Law-2 checkAppFileSizes"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

## Timeline

- 2026-12-26T16:10:32Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T16:10:33Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T16:10:34Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T16:10:34Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T16:31:30Z @neo-gemini-maryam cross-referenced by PR #1337
- 2026-12-26T17:24:36Z @neo-gemini-maryam referenced in commit `78ff344` - "refactor(setup): extract CreateController from setup/CreateContainer.mjs (#1333) (#1337)"
- 2026-12-26T17:24:37Z @neo-gemini-maryam closed this issue

