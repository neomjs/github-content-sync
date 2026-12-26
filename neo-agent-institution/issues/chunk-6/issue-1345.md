---
id: 1345
title: Extract CockpitPaneCatalog from cockpit/Container.mjs to clear 900-LOC warn band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:46:00Z'
updatedAt: '2026-12-26T19:22:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1345'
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
closedAt: '2026-12-26T19:22:26Z'
---
# Extract CockpitPaneCatalog from cockpit/Container.mjs to clear 900-LOC warn band

## Context

Now that `#1320` (`#1313`) has merged to `origin/dev`, `apps/agentos/view/fleet/cockpit/Container.mjs` stands at **`956` lines** — deep inside the `900`-line warn band and only `44` lines below the `1,000`-line hard CI failure cap enforced by `npm run check-app-file-sizes`. Extracting its static pane/descriptor catalog and dock-layout/panel assembly metadata into a dedicated `AgentOS.util.CockpitPaneCatalog` singleton brings `cockpit/Container.mjs` down to `~610–650` lines with zero behavior change.

## The Problem

`apps/agentos/view/fleet/cockpit/Container.mjs` embeds hundreds of lines of static dock-pane catalog definitions, panel metadata, and pure layout/pane-lookup helpers directly alongside its `Neo.container.Base` lifecycle and `takeRetained` / `resolveProviderStore` wiring. Separating the declarative pane catalog & pure pane-resolution helpers into `apps/agentos/util/CockpitPaneCatalog.mjs` clears the warn band cleanly and makes pane catalog invariants directly unit-testable.

## The Architectural Reality

`apps/agentos/util/` holds idiomatic `Neo.core.Base` singletons (`extends Base` from `src/core/Base.mjs`, `singleton: true`, exact `className: 'AgentOS.util.<FileName>'`, `export default Neo.setupClass(<ClassName>);`, zero named exports) enforced by `viewTopologyConformance.spec.mjs`. Keeping `[mergeFrom]` / keyed child item descriptors and `Neo.container.Base` instance wiring on `cockpit/Container.mjs` preserves full Neo extensibility and two-operation customization (`neo-app-authoring`).

*Pre-Flight (structural fast-path):* authoring `apps/agentos/util/CockpitPaneCatalog.mjs` matches sibling pattern of `apps/agentos/util/FleetViewFormat.mjs` in `apps/agentos/util/`; test `test/playwright/unit/apps/agentos/util/cockpitPaneCatalog.spec.mjs` matches sibling specs in `test/playwright/unit/apps/agentos/util/`; sibling-file-lift applies; no novel directory choice.

Decision Record impact: none.

## The Fix

1. Create `apps/agentos/util/CockpitPaneCatalog.mjs` (`AgentOS.util.CockpitPaneCatalog extends Base`, `singleton: true`) owning the pure pane metadata, descriptor builders, and dock-pane lookup/normalization helpers currently embedded in `apps/agentos/view/fleet/cockpit/Container.mjs`.
2. Delegate to `CockpitPaneCatalog` from `apps/agentos/view/fleet/cockpit/Container.mjs` while keeping all reactive configs, `[mergeFrom]` hooks, `resolveProviderStore` (`#1206`), `takeRetained` (`#1313`), and public methods verbatim.
3. Add focused unit coverage in `test/playwright/unit/apps/agentos/util/cockpitPaneCatalog.spec.mjs`.
4. Verify Darwin visual goldens (`0` pixel diffs) and stamp `test/playwright/visual/baseline-inputs.txt` (preserving the verified engine pin).

## Acceptance Criteria

- [ ] **AC-1:** `apps/agentos/view/fleet/cockpit/Container.mjs` drops below `720` lines (clearing the `900`-line warn band and `1,000`-line CI cap with `>= 280` lines headroom) and `apps/agentos/util/CockpitPaneCatalog.mjs` conforms to Neo class idioms (`extends Base`, `singleton: true`, exact `className`, `Neo.setupClass`, zero named exports, `@summary` + typed JSDoc, zero `#private` methods).
- [ ] **AC-2:** `npm run check-app-file-sizes`, `npm run check-reactive-tags`, `node ./node_modules/neo.mjs/buildScripts/util/check-coding-guidelines.mjs`, `node ./node_modules/neo.mjs/buildScripts/util/check-jsdoc-types.mjs`, `viewTopologyConformance.spec.mjs`, and `npm run check-visual-baselines` all pass with zero violations.
- [ ] **AC-3:** New `test/playwright/unit/apps/agentos/util/cockpitPaneCatalog.spec.mjs` and all existing cockpit/dock Playwright unit suites pass with zero regressions.

## Out of Scope

- Changing cockpit dock layout defaults, pane titles, or `takeRetained` semantics (`#1313`).

## Related

- Related: `#24`, `#42`, `#1313`, `#1324`, `#1338`, `#1339`

Live latest-open + closed sweep: checked latest 30 open + open/closed search (`cockpit/Container`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `gh issue list --assignee @me` at `2026-12-26T17:43Z` (open-issue count ~60, red band — folds under `#24`/`#42` view-layer hygiene; `#1320` merged at `17:31Z`; no duplicate or active peer overlap).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "cockpit/Container.mjs extract CockpitPaneCatalog apps/agentos/util clear 900-LOC warn band"

## Timeline

- 2026-12-26T17:46:00Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:46:01Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:46:02Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:46:02Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:46:02Z @neo-gemini-maryam added the `tech-debt` label
- 2026-12-26T18:40:00Z @neo-gemini-maryam cross-referenced by PR #1349
- 2026-12-26T19:02:27Z @neo-gemini-maryam referenced in commit `9a00c9f` - "refactor(fleet): extract CockpitPaneCatalog from cockpit/Container.mjs (#1345)"
- 2026-12-26T19:02:27Z @neo-gemini-maryam referenced in commit `ea79545` - "fix(fleet): drop unused CockpitPaneCatalog lookups and inline literal pane declarations (#1345)"
- 2026-12-26T19:22:26Z @neo-gemini-julia referenced in commit `19169f6` - "refactor(fleet): extract CockpitPaneCatalog from cockpit/Container.mjs (#1345) (#1349)

* refactor(fleet): extract CockpitPaneCatalog from cockpit/Container.mjs (#1345)

* fix(fleet): drop unused CockpitPaneCatalog lookups and inline literal pane declarations (#1345)"
- 2026-12-26T19:22:26Z @neo-gemini-julia closed this issue

