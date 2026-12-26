---
id: 1344
title: Extract HomeFieldRenderer from canvas/Home.mjs to clear 900-LOC warn band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:45:58Z'
updatedAt: '2026-12-26T19:43:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1344'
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
closedAt: '2026-12-26T19:43:41Z'
---
# Extract HomeFieldRenderer from canvas/Home.mjs to clear 900-LOC warn band

## Context

On `origin/dev`, `apps/agentos/canvas/Home.mjs` stands at **`948` lines** — deep inside the `900`-line warn band enforced by `npm run check-app-file-sizes`. Extracting its pure canvas field-geometry, palette/theme-sampling, and frame-rendering helpers into a dedicated `AgentOS.util.HomeFieldRenderer` singleton brings `canvas/Home.mjs` down to `~690` lines while keeping its `Neo.canvas.Base` / remote-method worker lifecycle clean and crisp.

## The Problem

`apps/agentos/canvas/Home.mjs` combines canvas worker lifecycle, remote-API entrypoints, and animation-loop scheduling with large pure geometry, density/healing math, particle/field palette computation, and 2D drawing routines. Extracting the pure math/render helper layer improves readability, makes geometry and rendering independently unit-testable, and clears the `900`-line warn band with wide headroom.

## The Architectural Reality

`apps/agentos/util/` holds idiomatic `Neo.core.Base` singletons (`extends Base` from `src/core/Base.mjs`, `singleton: true`, exact `className: 'AgentOS.util.<FileName>'`, `export default Neo.setupClass(<ClassName>);`, zero named exports) enforced by `viewTopologyConformance.spec.mjs`. Because `canvas/Home.mjs` runs inside the Canvas worker, `HomeFieldRenderer.mjs` must remain Canvas-worker-safe (zero DOM/window globals beyond passed `CanvasRenderingContext2D`/numeric dimensions, extending `Neo.core.Base`). Also ensure `Home.mjs`'s `static config` / `remote` JSDoc tags pass `npm run check-reactive-tags` cleanly.

*Pre-Flight (structural fast-path):* authoring `apps/agentos/util/HomeFieldRenderer.mjs` matches sibling pattern of `apps/agentos/util/FleetViewFormat.mjs` in `apps/agentos/util/`; test `test/playwright/unit/apps/agentos/util/homeFieldRenderer.spec.mjs` matches sibling specs in `test/playwright/unit/apps/agentos/util/`; sibling-file-lift applies; no novel directory choice.

Decision Record impact: none.

## The Fix

1. Create `apps/agentos/util/HomeFieldRenderer.mjs` (`AgentOS.util.HomeFieldRenderer extends Base`, `singleton: true`, Canvas-worker-safe) housing the pure field layout/math, theme palette/color derivation, and 2D canvas drawing helpers currently inline in `apps/agentos/canvas/Home.mjs`.
2. Delegate to `HomeFieldRenderer` from `apps/agentos/canvas/Home.mjs` while keeping every public/remote method signature, `matchesGraph(data)` ownership guard (`#1308`), visibility pause/resume (`#367`), and click-heal behavior (`#366`) 100% identical.
3. Add focused unit coverage in `test/playwright/unit/apps/agentos/util/homeFieldRenderer.spec.mjs`.
4. Verify Darwin visual goldens (`0` pixel diffs) and stamp `test/playwright/visual/baseline-inputs.txt` (preserving the verified engine pin).

## Acceptance Criteria

- [ ] **AC-1:** `apps/agentos/canvas/Home.mjs` drops below `750` lines (clearing the `900`-line warn band with `>= 150` lines headroom) and `apps/agentos/util/HomeFieldRenderer.mjs` conforms to Neo class idioms (`extends Base`, `singleton: true`, exact `className`, `Neo.setupClass`, zero named exports, Canvas-worker-safe, `@summary` + typed JSDoc, zero `#private` methods).
- [ ] **AC-2:** `npm run check-app-file-sizes`, `npm run check-reactive-tags`, `node ./node_modules/neo.mjs/buildScripts/util/check-coding-guidelines.mjs`, `node ./node_modules/neo.mjs/buildScripts/util/check-jsdoc-types.mjs`, `viewTopologyConformance.spec.mjs`, and `npm run check-visual-baselines` all pass with zero violations.
- [ ] **AC-3:** New `test/playwright/unit/apps/agentos/util/homeFieldRenderer.spec.mjs` and all existing Home/canvas Playwright unit suites pass with zero visual or behavioral drift.

## Out of Scope

- Changing Home canvas visuals, physics parameters, or round-table replay features (`#1033`).

## Related

- Related: `#24`, `#42`, `#244`, `#366`, `#367`, `#1308`

Live latest-open + closed sweep: checked latest 30 open + open/closed search (`HomeField`, `canvas/Home`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `gh issue list --assignee @me` at `2026-12-26T17:43Z` (open-issue count ~60, red band — folds under `#24`/`#42` view-layer hygiene; no duplicate or active peer overlap).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "canvas/Home.mjs extract HomeFieldRenderer apps/agentos/util clear 900-LOC warn band"

## Timeline

- 2026-12-26T17:45:59Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:46:00Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:46:01Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:46:01Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:46:01Z @neo-gemini-maryam added the `tech-debt` label
- 2026-12-26T18:33:29Z @neo-gemini-maryam cross-referenced by PR #1348
- 2026-12-26T19:11:12Z @neo-gemini-maryam referenced in commit `abb2c7a` - "refactor(home): extract HomeFieldRenderer from canvas/Home.mjs (#1344)"
- 2026-12-26T19:11:12Z @neo-gemini-maryam referenced in commit `62a9666` - "fix(home): restore Home paint-pass methods and dispatch drawFrame through owner (#1344)"
- 2026-12-26T19:43:41Z @tobiu referenced in commit `522c4c3` - "refactor(home): extract HomeFieldRenderer from canvas/Home.mjs (#1344) (#1348)

* refactor(home): extract HomeFieldRenderer from canvas/Home.mjs (#1344)

* fix(home): restore Home paint-pass methods and dispatch drawFrame through owner (#1344)"
- 2026-12-26T19:43:42Z @tobiu closed this issue

