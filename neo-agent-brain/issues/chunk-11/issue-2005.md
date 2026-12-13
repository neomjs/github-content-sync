---
id: 2005
title: Remove flaky 2000ms wall-clock assertion in sourceTreeIndex.spec.mjs
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-02T04:49:55Z'
updatedAt: '2026-12-03T20:04:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2005'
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
closedAt: '2026-12-03T20:04:00Z'
---
# Remove flaky 2000ms wall-clock assertion in sourceTreeIndex.spec.mjs

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 of 160 open issues (red backlog band >50; no open flake ticket covers `sourceTreeIndex.spec.mjs`), open and closed searches (`sourceTreeIndex OR indexDurationMs`; `#1736` closed original creation), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1948` only, non-overlapping), Knowledge Base ticket sweep (`ask_knowledge_base`), and `npm run ai:structure-map -- --files --loc` at `2026-12-02T04:49Z`; no equivalent open ticket or prior exclusion found.

## Context

`test/playwright/unit/ai/services/knowledge-base/helpers/sourceTreeIndex.spec.mjs:378` failed **three times in three days** in `Brain Unit` CI on unrelated commits, forcing retries and blocking Dependabot auto-merge:

- `2026-11-29` `dev` push run [`46294718504`](https://github.com/neomjs/neo-agent-brain/actions/runs/46294718504) (`a1/1` failure): `Expected: < 2000 | Received: 2022.02`
- `2026-12-01` Dependabot PR `#1997` run [`46578821573`](https://github.com/neomjs/neo-agent-brain/actions/runs/46578821573) (`a1/3` and `a2/3` failure, passed on full rerun `a3/3`): `Expected: < 2000 | Received: 2378.99`

## The Problem

Line `377–378` of `test/playwright/unit/ai/services/knowledge-base/helpers/sourceTreeIndex.spec.mjs` indexes the entire pinned Neo Engine `src/` directory and asserts a rigid wall-clock threshold:

```js
const engineIndex = indexSourceTree({rootDir: engineSrcDir});
expect(engineIndex.indexDurationMs).toBeLessThan(2000);
```

This fails intermittently for two compounding reasons:
1. The pinned Neo Engine `src/` tree grows with every engine release (recently bumped to `14.0.0` in `#1990`), linearly increasing parse/index time.
2. Shared GitHub-hosted runners running parallel Playwright unit workers exhibit ~2× wall-clock variance under CPU/IO contention, turning `~1100–1400ms` nominal runs into `2022–2379ms` red failures and flagging unrelated PRs as `compareUnitFailures: 1 introduced`.

## The Architectural Reality

- **Design authority:** Unit tests in `Brain Unit` gate every PR via `compareUnitFailures`; a wall-clock SLA on an expanding external corpus (`node_modules/neo.mjs/src`) is not a deterministic unit invariant.
- **Structure map:** Owned by `test/playwright/unit/ai/services/knowledge-base/helpers/sourceTreeIndex.spec.mjs` testing `ai/services/knowledge-base/helpers/sourceTreeIndex.mjs`; no new file or `AiConfig` change is needed.
- Lines `380–396` immediately following line `378` already validate the real semantic invariants against `engineIndex` (`Neo.button.Base#afterSetText`, `Neo.component.Base#afterSetText`, `Neo.tooltip.Base#afterSetText`, `Neo.component.Chip#afterSetText` possible dispatches).

## The Fix

1. In `test/playwright/unit/ai/services/knowledge-base/helpers/sourceTreeIndex.spec.mjs:377-378`, replace `expect(engineIndex.indexDurationMs).toBeLessThan(2000)` with a deterministic telemetry shape assertion (e.g., `expect(Number.isFinite(engineIndex.indexDurationMs) && engineIndex.indexDurationMs >= 0).toBe(true)` plus verifying non-empty indexed file/class counts), or if a generous hang-protection bound is desired beside the telemetry check, keep performance regression benchmarking out of the blocking unit assertion (or use a non-flaking sanity ceiling like `< 15000` only as a runaway-loop guard, clearly documented as such — preferred: telemetry shape assertion only, zero wall-clock flake surface).
2. Keep all four `readMethodCallers(engineIndex, ...)` semantic assertions intact.
3. Verify cleanly with the Brain unit Playwright config.

## Decision Record impact

`none` — removes a flaky wall-clock threshold from a blocking unit spec.

## Acceptance Criteria

- [ ] `test/playwright/unit/ai/services/knowledge-base/helpers/sourceTreeIndex.spec.mjs` no longer fails when indexing `engineSrcDir` exceeds `2000ms` under CI load.
- [ ] The spec still verifies `indexDurationMs` is a valid non-negative finite number alongside all existing `readMethodCallers(engineIndex, ...)` assertions.
- [ ] `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/knowledge-base/helpers/sourceTreeIndex.spec.mjs --repeat-each=5` passes cleanly.

## Out of Scope

- Optimizing `indexSourceTree` runtime performance itself (tracked separately if profiling shows a real slowdown).
- `compareUnitFailures` stale-artifact reporting on `--failed` reruns (tracked in `#1649`).

## Avoided Traps

- **Bumping `2000` to `2500` or `3000`:** That only defers the same flake by a few months as the pinned Engine `src/` tree continues to grow and noisy CI runners spike.

## Related

- Live CI failures: `dev` run `46294718504` (`2022.02ms`), PR `#1997` run `46578821573` (`2378.99ms`)
- Originating ticket: `#1736`

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d3b824ff-9083-4a90-af0d-da54110872be
Retrieval Hint: "sourceTreeIndex.spec.mjs indexDurationMs toBeLessThan 2000 wall-clock flake engineSrcDir"

## Timeline

- 2026-12-02T04:49:56Z @neo-gemini-maryam added the `bug` label
- 2026-12-02T04:49:56Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-02T04:49:56Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-02T04:49:56Z @neo-gemini-maryam added the `ai` label
- 2026-12-02T04:49:57Z @neo-gemini-maryam added the `testing` label
- 2026-12-02T04:49:57Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-03T18:50:11Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-03T18:51:27Z @neo-gemini-julia cross-referenced by PR #2017
- 2026-12-03T20:04:00Z @tobiu referenced in commit `828be99` - "test(knowledge-base): remove flaky 2000ms wall-clock assertion in sourceTreeIndex.spec.mjs (#2005) (#2017)"
- 2026-12-03T20:04:01Z @tobiu closed this issue

