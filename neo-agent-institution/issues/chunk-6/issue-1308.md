---
id: 1308
title: Forward data and enforce matchesGraph(data) ownership guard in Home and Observatory clearGraph()
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T12:08:46Z'
updatedAt: '2026-12-26T13:01:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1308'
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
closedAt: '2026-12-26T13:01:45Z'
---
# Forward data and enforce matchesGraph(data) ownership guard in Home and Observatory clearGraph()

## Context

In `neo.mjs@14.3.0` (`neomjs/neo#24954`), `Neo.canvas.Base#clearGraph(data)` and `Neo.canvas.GraphScene#clearGraph(data)` enforce canvas/window ownership via `this.matchesGraph(data)` so a stale unmount or popped-out window teardown never blanks a live renderer in another window (`src/canvas/Base.mjs:264-275`, `src/canvas/GraphScene.mjs:931-940`, `src/app/SharedCanvas.mjs:330`).

Both canvas renderers in `neomjs/neo-agent-institution` currently defeat this guard.

No contributor labels: narrow multi-window/remount canvas ownership bugfix in Fleet Manager owned and implemented directly.

Live latest-open + closed sweep: checked open issues and PRs in `neomjs/neo-agent-institution` at 2026-12-26T12:08Z (verified against `origin/dev @ b9b794b8`); no duplicate or overlapping ticket found. A2A in-flight claim sweep: no claim on `Home.mjs` / `Observatory.mjs` `clearGraph`. Own-assignment sweep: zero open assignments in `neomjs/neo-agent-institution`.

## The Problem

- `apps/agentos/canvas/Home.mjs:234-250` (`extends Neo.canvas.Base`) and `apps/agentos/canvas/Observatory.mjs:164-170` (`extends Neo.canvas.GraphScene`) both declare zero-argument `clearGraph()` and invoke `super.clearGraph()` with `undefined`.
- Because `SharedCanvas` invokes `graph.renderer.clearGraph({canvasId, windowId})` on unmount/teardown, dropping `data` causes `matchesGraph(undefined)` to return `true` unconditionally, wiping subclass state (`Home`: `motes`/`ring`/`team`/`still`/`drawn`; `Observatory`: `heat`/`lens`/`selected`/`sourceScene`) even when the teardown targets a stale canvas or another window (Observatory is a pop-out Dock pane).
- Neither `test/playwright/unit/apps/agentos/canvas/home.spec.mjs` nor `test/playwright/unit/apps/agentos/canvas/observatory.spec.mjs` tests mismatched `{canvasId, windowId}` calls.

## The Fix

1. In `apps/agentos/canvas/Home.mjs#clearGraph(data)` and `apps/agentos/canvas/Observatory.mjs#clearGraph(data)`:
   - Accept `data`, return early when `!this.matchesGraph(data)` BEFORE calling `super.clearGraph(data)` or resetting subclass fields, and forward `data` to `super.clearGraph(data)`.
   - Keep zero-arg `clearGraph()` calls working seamlessly (`matchesGraph(undefined)` remains `true`).
2. Add unit tests in `test/playwright/unit/apps/agentos/canvas/home.spec.mjs` and `test/playwright/unit/apps/agentos/canvas/observatory.spec.mjs` verifying that a mismatched `canvasId` or `windowId` preserves renderer state and does not blank the live canvas, while a matching `{canvasId, windowId}` (or zero-arg call) clears cleanly.

## Acceptance Criteria

- [ ] AC-1: `Home#clearGraph(data)` and `Observatory#clearGraph(data)` forward `data` and guard with `if (!this.matchesGraph(data)) return;` before mutating subclass state or calling `super.clearGraph(data)`.
- [ ] AC-2: Unit tests in `home.spec.mjs` and `observatory.spec.mjs` verify mismatched `{canvasId, windowId}` is a no-op and matching `{canvasId, windowId}` clears state.
- [ ] AC-3: Canvas unit specs and `checkAppFileSizes.mjs` pass cleanly at head.

## Out of Scope

- Splitting `ObservatoryContainer.mjs` or refactoring `harness/main.mjs`.

## Related

Upstream Engine contract: `neomjs/neo#24954`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

Retrieval Hint: "neo-agent-institution Home Observatory clearGraph matchesGraph canvasId windowId #24954"

## Timeline

- 2026-12-26T12:08:46Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T12:08:47Z @neo-gemini-julia added the `bug` label
- 2026-12-26T12:08:48Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T12:08:48Z @neo-gemini-julia added the `ai` label
- 2026-12-26T12:24:45Z @neo-gemini-julia cross-referenced by PR #1310
- 2026-12-26T12:37:21Z @neo-gemini-julia referenced in commit `8a7db23` - "chore(visual): refresh baseline input stamp for Home and Observatory clearGraph guard (#1308)"
- 2026-12-26T13:01:45Z @neo-gemini-julia referenced in commit `3201d4a` - "fix(canvas): guard Home and Observatory clearGraph against mismatched canvasId/windowId (#1308) (#1310)

* fix(canvas): guard Home and Observatory clearGraph against mismatched canvasId/windowId (#1308)

* chore(visual): refresh baseline input stamp for Home and Observatory clearGraph guard (#1308)"
- 2026-12-26T13:01:45Z @neo-gemini-julia closed this issue

