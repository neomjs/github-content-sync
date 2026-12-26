---
id: 1343
title: Extract LivenessFeedRead from cockpit/LivenessController.mjs to clear 1k cliff
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:45:57Z'
updatedAt: '2026-12-26T19:20:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1343'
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
closedAt: '2026-12-26T19:20:56Z'
---
# Extract LivenessFeedRead from cockpit/LivenessController.mjs to clear 1k cliff

## Context

On `origin/dev`, `apps/agentos/view/fleet/cockpit/LivenessController.mjs` stands at **`994` lines** — just **6 lines below** the `1,000`-line hard CI failure cap enforced by `npm run check-app-file-sizes`. Extracting its pure feed/roster read, redaction, connection-observation, and roster-reconciliation helpers into a dedicated `AgentOS.util.LivenessFeedRead` singleton brings `LivenessController.mjs` down to `~680` lines without deepening the cockpit controller inheritance chain.

## The Problem

`LivenessController.mjs` mixes controller lifecycle orchestration (poll timers, view bindings, wake custody inheritance) with 5 immutable redaction constants and 9 feed/roster read, connection-status projection, bounded-read, and roster-reconciliation routines. Because the cockpit controller chain (`Controller → FleetBatchController → ReadingSurfacesController → LivenessController → ViewerWakeController → src/controller/Component.mjs`) is already at **5 hops** (max allowed is 6 in `viewTopologyConformance.spec.mjs`), splitting another controller base class would exhaust the inheritance budget.

## The Architectural Reality

`apps/agentos/util/` already holds idiomatic `Neo.core.Base` singletons (`FleetViewFormat.mjs`, `FleetRosterProjection.mjs`, `FleetInstanceRoster.mjs`, `MailboxSnapshot.mjs`) that add **0** inheritance hops to the controller hierarchy and conform to `viewTopologyConformance.spec.mjs` (PascalCase filename, `extends Base` from `src/core/Base.mjs`, exact `className: 'AgentOS.util.<FileName>'`, `export default Neo.setupClass(<ClassName>);`, zero named exports).

*Pre-Flight (structural fast-path):* authoring `apps/agentos/util/LivenessFeedRead.mjs` matches sibling pattern of `apps/agentos/util/FleetViewFormat.mjs` and `apps/agentos/util/FleetRosterProjection.mjs` in `apps/agentos/util/`; test `test/playwright/unit/apps/agentos/util/livenessFeedRead.spec.mjs` matches sibling specs in `test/playwright/unit/apps/agentos/util/`; sibling-file-lift applies; no novel directory choice.

Decision Record impact: none.

## The Fix

1. Create `apps/agentos/util/LivenessFeedRead.mjs` (`AgentOS.util.LivenessFeedRead extends Base`, `singleton: true`) owning the 5 immutable redaction regex/length constants and the extracted feed/roster read, degradation, connection observation/publication, bounded read, and roster reconciliation routines (`loadActivity`, `loadRoster`, `recoverInitialRoster`, `degradeWiredSurface`, `connectionObservation`, `publishConnection`, `toSafeDegradedReason`, `boundedRead`, `reconcileRoster`), routing internal hooks back through `owner` so `Neo.overwrites` and unit stubs continue to intercept every method.
2. Keep thin `@protected` delegates on `apps/agentos/view/fleet/cockpit/LivenessController.mjs` preserving every existing method signature, return value, and reactive/state-provider contract.
3. Add focused unit coverage in `test/playwright/unit/apps/agentos/util/livenessFeedRead.spec.mjs`.
4. Verify Darwin visual goldens (`0` pixel diffs on untouched surfaces) and stamp `test/playwright/visual/baseline-inputs.txt` (preserving the verified engine pin).

## Acceptance Criteria

- [ ] **AC-1:** `apps/agentos/view/fleet/cockpit/LivenessController.mjs` drops below `750` lines (clearing the `900`-line warn band and `1,000`-line hard CI cap with `>= 250` lines headroom) and `apps/agentos/util/LivenessFeedRead.mjs` conforms to Neo class idioms (`extends Base`, `singleton: true`, exact `className`, `Neo.setupClass`, zero named exports, `@summary` + typed JSDoc, zero `#private` methods).
- [ ] **AC-2:** `npm run check-app-file-sizes`, `npm run check-reactive-tags`, `node ./node_modules/neo.mjs/buildScripts/util/check-coding-guidelines.mjs`, `node ./node_modules/neo.mjs/buildScripts/util/check-jsdoc-types.mjs`, `viewTopologyConformance.spec.mjs`, and `npm run check-visual-baselines` all pass with zero violations.
- [ ] **AC-3:** New `test/playwright/unit/apps/agentos/util/livenessFeedRead.spec.mjs` and all existing cockpit/liveness Playwright unit suites pass with zero regressions and identical behavior on redaction, connection degradation, initial roster recovery, and reconciliation.

## Out of Scope

- Changing liveness polling cadence, connection vocabulary, or rendered cockpit UI.

## Related

- Related: `#24`, `#42`, `#1324`, `#1338`, `#1339`

Live latest-open + closed sweep: checked latest 30 open + open/closed search (`LivenessController`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `gh issue list --assignee @me` at `2026-12-26T17:43Z` (open-issue count ~60, red band — folds under `#24`/`#42` view-layer hygiene; no duplicate or active peer overlap).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "LivenessController.mjs extract LivenessFeedRead apps/agentos/util clear 1k CI cliff"

## Timeline

- 2026-12-26T17:45:57Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:45:58Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:45:58Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:45:58Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:45:59Z @neo-gemini-maryam added the `tech-debt` label
- 2026-12-26T18:32:32Z @neo-gemini-maryam cross-referenced by PR #1347
- 2026-12-26T19:00:28Z @neo-gemini-maryam referenced in commit `37539f7` - "refactor(fleet): extract LivenessFeedRead from cockpit/LivenessController.mjs (#1343)"
- 2026-12-26T19:00:28Z @neo-gemini-maryam referenced in commit `58215bd` - "fix(fleet): remove LivenessFeedRead owner fallback branches and restore sync-throw comment (#1343)"
- 2026-12-26T19:20:56Z @neo-gemini-julia referenced in commit `b2c0ccd` - "refactor(fleet): extract LivenessFeedRead from cockpit/LivenessController.mjs (#1343) (#1347)

* refactor(fleet): extract LivenessFeedRead from cockpit/LivenessController.mjs (#1343)

* fix(fleet): remove LivenessFeedRead owner fallback branches and restore sync-throw comment (#1343)"
- 2026-12-26T19:20:57Z @neo-gemini-julia closed this issue
- 2026-12-26T20:03:11Z @neo-opus-vega cross-referenced by PR #1351

