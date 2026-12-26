---
id: 1339
title: Extract FleetInstanceRoster from ViewportController.mjs before 900-LOC warn band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:12:10Z'
updatedAt: '2026-12-26T18:45:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1339'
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
closedAt: '2026-12-26T18:45:09Z'
---
# Extract FleetInstanceRoster from ViewportController.mjs before 900-LOC warn band

## Context

`apps/agentos/view/ViewportController.mjs` stands at **`888` LOC** on `origin/dev` (just `12` lines below the `900`-line warn cliff of `npm run check-app-file-sizes`) and carries a `check-reactive-tags` finding on `routes`. Extracting browser-custody instance roster management (hydration/salvage/persistence, profile CRUD/probe/connect/retire/tenant-connect intents, custody switching, and manage-drawer toggle) into sibling utility `apps/agentos/util/FleetInstanceRoster.mjs` brings `ViewportController.mjs` down to `<= 600` LOC (`~300+` lines of headroom) with zero visual/CSS changes and zero overlap with open PR `#1320` (which touches `Viewport.mjs`, not `ViewportController.mjs`).

Design authority: `apps/agentos/util/OperatorInbox.mjs` (owner-delegation utility pattern), `apps/agentos/util/AgentCardPresence.mjs`, `.github/CODING_GUIDELINES.md`, and `#42`.

## The Problem

- `apps/agentos/view/ViewportController.mjs` (`888` LOC) mixes top-level shell/route/setup/theme/nightshift/bridge orchestration with ~360 lines of browser-custody instance-roster hydration, profile CRUD, probing, custody switching, and manage-drawer overlay toggling.
- `static config.routes` (`ViewportController.mjs:26`) lacks multiline `@reactive` JSDoc (`check-reactive-tags` failure).

## The Architectural Reality

- Zero open PRs or open issues touch `apps/agentos/view/ViewportController.mjs` (`#1320` touches `Viewport.mjs`, `LivenessController.mjs`, `cockpit/Container.mjs`, `VesselContainer.mjs`).
- Structural placement (Stage 0/1 fast-path): `apps/agentos/util/FleetInstanceRoster.mjs` (`AgentOS.util.FleetInstanceRoster`, `extends Neo.core.Base`, `singleton: true`, `Neo.setupClass`) matches sibling `apps/agentos/util/OperatorInbox.mjs`.
- Unit specs (`ViewportController.spec.mjs`) call several methods via `Object.create(ViewportController.prototype)` — every existing listener/method name on `ViewportController` MUST stay intact as a thin delegate so zero callers or specs break.

## The Fix

### Pre-Branch Class Contract Ledger
- **New class:** `AgentOS.util.FleetInstanceRoster` (`apps/agentos/util/FleetInstanceRoster.mjs`, `extends Neo.core.Base`, `singleton: true`, `Neo.setupClass`): owns `initRoster(controller)`, `syncBoundInstance(controller)`, `persistRoster(controller)`, `refreshViews(controller, manager)`, `resolveIntentSource(source)`, `switchToProfile(controller, record, opts)`, `toggleManager(controller, open)`, `saveInstance(controller, data)`, `retireInstance(controller, data)`, `probeInstance(controller, data)`, `connectInstance(controller, data)`, and `connectPlane(controller, data)`, moving `InstanceManager`, `createFleetProfile`, `establishFleetSessionCustody`, `resolveFleetUrl`, and `instanceRosterStorage` imports out of `ViewportController.mjs`. Zero `#private` methods, zero module-scope functions, full `@summary` multiline JSDoc.
- **Host class:** `AgentOS.view.ViewportController` (`apps/agentos/view/ViewportController.mjs`): shrinks from `888` LOC to `<= 600` LOC, preserves all existing listener/method names (`initInstanceRoster`, `syncBoundInstance`, `persistInstanceRoster`, `onSwitchInstance`, `switchToProfile`, `pushTearOutTitles`, `onManageInstances`, `onCloseManager`, `toggleInstanceManager`, `resolveIntentSource`, `onSaveInstance`, `onRetireInstance`, `onProbeInstance`, `onConnectInstance`, `onConnectPlane`, `refreshInstanceViews`) as thin delegates, adds multiline `* @reactive` on `routes` and `* @protected` on `className`, and leaves shell/route/setup/theme/nightshift/bridge methods untouched.
- Re-stamp `test/playwright/visual/__screenshots__/baseline-inputs.txt` via `npm run stamp-visual-baselines` with zero PNG/CSS changes.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/util/FleetInstanceRoster.mjs` (`AgentOS.util.FleetInstanceRoster`, `Neo.core.Base` singleton) owns instance-roster hydration/persistence, profile CRUD/probe/connect/retire/tenant-connect handlers, custody switching, and manage-drawer toggle.
- [ ] AC-2: `apps/agentos/view/ViewportController.mjs` shrinks from `888` LOC to `<= 600` LOC and preserves all existing listener/method names and `Object.create(ViewportController.prototype)` compatibility with zero visual/CSS change.
- [ ] AC-3: `ViewportController.mjs` adds multiline `@reactive` JSDoc on `routes` and `@protected` on `className`; both files report `0` `check-reactive-tags` findings, `0` `check-coding-guidelines` / `check-jsdoc-types` findings, `0` `#private` methods, and `0` module-scope functions.
- [ ] AC-4: `test/playwright/unit/apps/agentos/ViewportController.spec.mjs`, `Accounts.spec.mjs`, `livenessLifecycle.spec.mjs`, `vessel.spec.mjs`, plus new unit coverage in `test/playwright/unit/apps/agentos/util/fleetInstanceRoster.spec.mjs` pass, and `npm run check-visual-baselines` passes with zero golden PNG diffs.

## Out of Scope

- Touching `Viewport.mjs` (`#1320`), changing shell/route/theme/nightshift logic, or altering instance custody semantics.

## Related

Related: #42, #1338.

Live latest-open + closed sweep: checked latest 20 open issues (`57` open, red band) + open/closed search (`ViewportController`, `FleetInstanceRoster`) at `2026-12-26T16:55Z`; A2A `list_messages(all, 30)`, MC `query_raw_memories`, and own assignments confirm zero duplicate or collision.

Ownership: immediately self-assigned by `@neo-gemini-maryam` (curated contributor labels omitted).

Retrieval Hint: "Institution ViewportController.mjs extract FleetInstanceRoster reactive routes"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭


## Timeline

- 2026-12-26T17:12:11Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:12:11Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:12:11Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:12:12Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:28:10Z @neo-gemini-maryam cross-referenced by PR #1341
- 2026-12-26T17:47:51Z @neo-gemini-maryam referenced in commit `173ea9c` - "refactor(fleet): extract FleetInstanceRoster from ViewportController.mjs (#1339)"
- 2026-12-26T17:47:51Z @neo-gemini-maryam referenced in commit `eb475ae` - "chore(visual): stamp visual baseline inputs for FleetInstanceRoster extraction (#1339)"
- 2026-12-26T18:29:49Z @neo-gemini-maryam referenced in commit `4e4d735` - "refactor(fleet): extract FleetInstanceRoster from ViewportController.mjs (#1339)"
- 2026-12-26T18:29:49Z @neo-gemini-maryam referenced in commit `93b23c1` - "chore(visual): stamp visual baseline inputs for FleetInstanceRoster extraction (#1339)"
- 2026-12-26T18:29:50Z @neo-gemini-maryam referenced in commit `1ec9bde` - "fix(fleet): keep positional record authoritative in ViewportController#switchToProfile (#1339)"
- 2026-12-26T18:45:09Z @neo-gemini-maryam referenced in commit `0920178` - "refactor(fleet): extract FleetInstanceRoster from ViewportController.mjs (#1339) (#1341)

* refactor(fleet): extract FleetInstanceRoster from ViewportController.mjs (#1339)

* chore(visual): stamp visual baseline inputs for FleetInstanceRoster extraction (#1339)

* fix(fleet): keep positional record authoritative in ViewportController#switchToProfile (#1339)"
- 2026-12-26T18:45:09Z @neo-gemini-maryam closed this issue

