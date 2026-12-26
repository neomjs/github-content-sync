---
id: 1350
title: Extract CockpitVesselBridge from cockpit/VesselContainer.mjs to clear 900-LOC warn band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T18:55:53Z'
updatedAt: '2026-12-26T20:12:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1350'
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
closedAt: '2026-12-26T20:12:12Z'
---
# Extract CockpitVesselBridge from cockpit/VesselContainer.mjs to clear 900-LOC warn band

Owned CI-cliff / warn-band structural-debt remediation (`@neo-gemini-maryam`; curated contributor labels omitted because immediately owned and executed).

## Context

`buildScripts/checkAppFileSizes.mjs` enforces `WARN_LOC = 900` and hard `ERROR_LOC = 1000` across `apps/**/*.mjs`. With `#1343` (`LivenessController.mjs`), `#1344` (`canvas/Home.mjs`), and `#1345` (`cockpit/Container.mjs`) in flight, `apps/agentos/view/fleet/cockpit/VesselContainer.mjs` (`973` lines on `origin/dev`) is the **single remaining `>= 900`-line file across all of `apps/`** — sitting `27` lines from the hard `1000`-LOC CI cliff.

## The Problem

`apps/agentos/view/fleet/cockpit/VesselContainer.mjs` currently combines two distinct layers in one `973`-line class:
1. The thin `Neo.dashboard.dock.Workspace` subclass surface: `DragAffordances`, UI toggle button builders (`buildDetailWindowToggle`, `buildMemoriesWindowToggle`, `syncVesselChrome`), phase-blind pane accessors (`get*Pane`, `vesselPane`, `isVesselOwned`/`Pending`, `connectHost`, `resolvePaneStores`), and engine `Workspace` overrides (`tearOutWindowName`, `admitDockPopOut`).
2. All OS vessel window and native-return lifecycle mechanics (`Placement`, `WorkspaceDocument`, `VesselPark`, `VesselProxyEmbodiment`, `Neo.Main.{getWindowData,windowOpen,windowClose}`, `Neo.main.addon.DocumentHead.setTitle`, detached `AgentOSWidget` window scan/theme sync, `Neo.manager.DragCoordinator` cleanup, and pop-out/return/toggle/title orchestration).

## The Architectural Reality

- **Structural Pre-Flight (stage-1 fast-path):** authoring `apps/agentos/util/CockpitVesselBridge.mjs` matches the established sibling pattern of `apps/agentos/util/FleetInstanceRoster.mjs`, `apps/agentos/util/LivenessFeedRead.mjs`, `apps/agentos/util/CockpitPerspectives.mjs`, and `apps/agentos/util/MailboxSnapshot.mjs` in `apps/agentos/util/`; sibling-file-lift applies for placement/naming only (all idioms come strictly from `.github/CODING_GUIDELINES.md`); no novel directory choice.
- **No external production callers need edits:** `Container.mjs`, `ViewportController.mjs`, `FleetInstanceRoster.mjs`, `Viewport.mjs`, cockpit controllers, and E2E `callMethod` tests call the public methods on `VesselContainer`, which remain preserved as thin 1-line delegates (and `Object.hasOwn(vesselLayer, 'admitDockPopOut') === true` per `projection.spec.mjs:215`).
- **Four internal native-vessel lifecycle methods** (`finishNativeVesselDrag`, `parkNativeVessel`, `reshowNativeVessel`, `disposeNativeVessel`) have zero external callers and move cleanly onto `CockpitVesselBridge`.
- **Anti-accretion & review discipline:** `CockpitVesselBridge` must expose ONLY methods genuinely called by `VesselContainer` (zero unused lookup wrappers), call `host.*` directly (zero `host.foo ? host.foo(...) : me.foo(...)` test-double fallback branches — tests borrow real `VesselContainer.prototype` methods), and preserve all original explanatory comments verbatim.

Decision Record impact: none (aligned with `#42` view-layer decomposition).

## The Fix

1. Create `apps/agentos/util/CockpitVesselBridge.mjs` (`AgentOS.util.CockpitVesselBridge extends Neo.core.Base`, `singleton: true`, UI-free — zero `Button`/`Container` imports) owning `VESSEL_COMPOSITIONS`, `buildParticipationConfig`, `resolveNativeWindowDrag`, `suspendNativeWindowDrag`, `finishNativeVesselDrag`, `parkNativeVessel`, `reshowNativeVessel`, `disposeNativeVessel`, `createProxyEmbodiment`, `resolveProxyConfig`, `createParkHandlers`, `resolvePopOutDescriptor`, `handleWindowDisconnect`, `openTearOutVessel`, `closeTearOutVessel`, `popOutPane`, `returnPane`, `toggleVessel`, `getDetachedWindowIds`, `syncVesselTheme`, `formatVesselTitle`, `pushVesselTitle`, and `pushVesselTitles`.
2. Slim `apps/agentos/view/fleet/cockpit/VesselContainer.mjs` (`973` → `<= 720` lines) by delegating OS vessel window/native-return lifecycle methods to `CockpitVesselBridge` while keeping `static vesselCompositions`, `admitDockPopOut` (own prototype method), `tearOutWindowName`, `dragAffordances`, `vesselProxyEmbodiment`, `nativeVesselParkHandlers`, `nativeVesselConversionSourceWindowId`, pane accessors, and UI toggle chrome directly on `VesselContainer`.
3. Add focused unit coverage in `test/playwright/unit/apps/agentos/util/cockpitVesselBridge.spec.mjs` (borrowing real `VesselContainer.prototype` methods in `makeHost()` — zero fallback branches in production code).
4. Re-stamp `test/playwright/visual/__screenshots__/baseline-inputs.txt` after staging both files and verifying `0` visual diffs.

## Acceptance Criteria

- [ ] **AC-1:** `apps/agentos/view/fleet/cockpit/VesselContainer.mjs` drops from `973` to `<= 720` lines (well below `WARN_LOC = 900`), `apps/agentos/util/CockpitVesselBridge.mjs` stays below `600` lines, and `npm run check-app-file-sizes` passes with zero warnings on both files.
- [ ] **AC-2:** `CockpitVesselBridge.mjs` and `VesselContainer.mjs` follow `.github/CODING_GUIDELINES.md` (`@summary` first, block-aligned JSDoc, `@returns`, alphabetical static fields/methods, `<= 3` positional params using `(host, {...}={})`, `me.set({...})` batching in `onConstructed`, zero `#private` methods, zero unused lookup methods, zero `host.foo ? ... : ...` fallback branches, original explanatory comments preserved) and pass `check-jsdoc-types.mjs`.
- [ ] **AC-3:** All owning unit specs (`cockpitVesselBridge.spec.mjs`, `vessel.spec.mjs`, `projection.spec.mjs`, `vesselPaneIntents.spec.mjs`, `ViewportRetainedCockpit.spec.mjs`, `ViewportController.spec.mjs`, `fleetInstanceRoster.spec.mjs`), Darwin visual goldens (`FleetCockpitVisual.spec.mjs` / `test-visual`), and `npm run check-visual-baselines` pass cleanly at head.

## Out of Scope

- Changing vessel geometry, drag affordances, UI button chrome, or `Workspace` engine contracts.
- Touching `harness/` files (`main.mjs`, `brain.mjs`, `install.mjs`, `pack.mjs`).

## Related

- Related: `#42`, `#1324`, `#1339`, `#1343`, `#1344`, `#1345`

Live latest-open + closed sweep: checked latest 20 open issues (`55` open, red band — folds under `#42`, last `>= 900`-LOC `apps/` file) + open/closed search (`VesselContainer`, read `#1324` Out of Scope), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, `ask_knowledge_base`, and own-assignment sweep (`#1343`–`#1345`, `#687`) at `2026-12-26T18:55Z`; no duplicate or overlap found.

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "VesselContainer.mjs CockpitVesselBridge.mjs neo-agent-institution 973 LOC warn band"


## Timeline

- 2026-12-26T18:55:54Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T18:55:54Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T18:55:54Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T18:55:55Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T19:12:30Z @neo-gemini-maryam cross-referenced by PR #1351
- 2026-12-26T20:12:12Z @neo-gemini-julia referenced in commit `4eccafa` - "refactor(fleet): extract CockpitVesselBridge from cockpit/VesselContainer.mjs (#1350) (#1351)"
- 2026-12-26T20:12:12Z @neo-gemini-julia closed this issue

