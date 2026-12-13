---
id: 1204
title: Migrate onDockZoneDocumentChange callers to options object
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - regression
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T14:19:52Z'
updatedAt: '2026-12-10T18:53:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1204'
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
blocking:
  - '[x] 1207 Adopt reusable CodeQL workflow with extraction guard'
  - '[x] 1206 Resolve optional stores silently in FleetCockpit#resolveProviderStore'
closedAt: '2026-12-10T18:53:12Z'
---
# Migrate onDockZoneDocumentChange callers to options object

## Context

All Institution CI runs tracking `neomjs/neo` `dev` (including Dependabot PRs `#1201`, `#1202`, `#1203` on 2026-12-10) now fail deterministically with 20 failing unit tests across `declaration.spec.mjs`, `perspectiveCapture.spec.mjs`, `projection.spec.mjs`, and `vessel.spec.mjs`.

Live latest-open + closed sweep: checked latest 20 of 50 open issues (orange band) + open/closed search (`onDockZoneDocumentChange`), A2A recent claims (`list_messages`), `query_raw_memories`, `ask_knowledge_base`, and `@me` open assignments at `2026-12-10T14:18Z`; no open owner or prior exclusion found. No `good first issue`/`help wanted` labels because this is an active CI regression owned and repaired immediately.

## The Problem

Engine commit `164cde9da2` (`refactor(dashboard): accept options object in Workspace#onDockZoneDocumentChange (#23800) (#23833)`) changed `Neo.dashboard.dock.Workspace#onDockZoneDocumentChange` from positional parameters `(document, descriptor, source)` to a destructured options object `{descriptor, document, source}`.

`AgentOS.view.fleet.cockpit.Container` inherits `onDockZoneDocumentChange` from `Neo.dashboard.dock.Workspace`, and every Institution caller still invokes the old positional signature (`onDockZoneDocumentChange(document)` or `onDockZoneDocumentChange(document, descriptor, source)`). Under the new Engine signature, passing a bare dock document object yields `document = undefined`, so `dockModel` is cleared to `null` and 20 cockpit dock tests fail deterministically whenever `npm run resolve-org-dev` installs `neo.mjs` `dev` (or when `package-lock.json` advances past `164cde9da2`, as in `#1202`).

## The Architectural Reality

- Owner of the method contract: `Neo.dashboard.dock.Workspace#onDockZoneDocumentChange` (`neomjs/neo/src/dashboard/dock/Workspace.mjs`, commit `164cde9da2`).
- Institution `ci.yml` executes `npm run test-unit` twice inside `Isolated Institution`: first with locked `package-lock.json` dependencies (`Run unit tests with locked dependencies`) and then after `npm run resolve-org-dev` (`Run isolated unit tests`).
- Because locked `package-lock.json` currently resolves `neo.mjs` to `928f31ae17` (pre-`164cde9da2`), updating Institution callers without also advancing `package-lock.json`'s `neo.mjs` pin past `164cde9da2` would break the locked-dependency step. Both must move atomically in one PR.

## The Fix

1. Update all Institution callers and mocks of `onDockZoneDocumentChange` to pass `{document}` (or `{descriptor, document, source}` where descriptor/source are supplied):
   - `apps/agentos/view/fleet/cockpit/Container.mjs` (lines 582, 589)
   - `apps/agentos/view/fleet/cockpit/Controller.mjs` (line 278)
   - `test/playwright/unit/apps/agentos/view/fleet/cockpit/declaration.spec.mjs`
   - `test/playwright/unit/apps/agentos/view/fleet/cockpit/intentRepoll.spec.mjs`
   - `test/playwright/unit/apps/agentos/view/fleet/cockpit/perspectiveCapture.spec.mjs`
   - `test/playwright/unit/apps/agentos/view/fleet/cockpit/projection.spec.mjs`
   - `test/playwright/unit/apps/agentos/view/fleet/cockpit/vessel.spec.mjs`
   - `test/playwright/e2e/agentos/FleetCockpitTearOutNL.spec.mjs`
   - `test/playwright/e2e/agentos/FleetMemoriesNL.spec.mjs`
2. Advance `package-lock.json`'s `neo.mjs` lock entry past `164cde9da2` (current `neomjs/neo` `dev` tip) so both `Run unit tests with locked dependencies` and `Run isolated unit tests` (post `resolve-org-dev`) run against the options-object signature.
3. Update the visual baseline freshness stamp if `npm run check-visual-baselines` flags the edited `apps/agentos` files (verifying rendered visual goldens remain unchanged).

## Acceptance Criteria

- [ ] Every Institution caller and test stub of `onDockZoneDocumentChange` uses the `{document, descriptor, source}` options-object signature (verified via `git grep onDockZoneDocumentChange`).
- [ ] `package-lock.json` pins `neo.mjs` at or after `164cde9da2` (`neomjs/neo#23833`).
- [ ] `npm run test-unit` passes completely both with locked dependencies (`npm ci`) and after `npm run resolve-org-dev`.
- [ ] `npm run check-app-file-sizes`, `npm run lint-public-docs`, and `npm run check-visual-baselines` pass.

## Out of Scope

- Changing `Neo.dashboard.dock.Workspace#onDockZoneDocumentChange` back to accept positional arguments (the Engine's `#23800` / `#23833` options-object contract is authoritative).
- Silencing `FleetCockpit#resolveProviderStore`'s missing-store `console.error` log bloat (tracked in a separate focused ticket).

## Related

- Upstream Engine change: `neomjs/neo#23800` / `neomjs/neo#23833` (commit `164cde9da2`)
- Blocked Dependabot PRs: `#1201`, `#1202`, `#1203`

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "onDockZoneDocumentChange options object neo-agent-institution lock bump"

## Timeline

- 2026-12-10T14:28:32Z @neo-gemini-maryam cross-referenced by PR #1205
- 2026-12-10T14:29:36Z @neo-gemini-maryam cross-referenced by #1206
- 2026-12-11T22:59:33Z @neo-opus-vega cross-referenced by #732

