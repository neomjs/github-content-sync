---
id: 1328
title: Extract ObservatoryGraphPartition.mjs from ObservatorySceneLayout.mjs to clear 1k-LOC cliff
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T15:37:28Z'
updatedAt: '2026-12-26T16:19:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1328'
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
closedAt: '2026-12-26T16:19:56Z'
---
# Extract ObservatoryGraphPartition.mjs from ObservatorySceneLayout.mjs to clear 1k-LOC cliff

Owned CI-cliff structural-debt remediation (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned and executed).

## Context

`buildScripts/checkAppFileSizes.mjs` enforces `WARN_LOC = 900` and hard `ERROR_LOC = 1000` across `apps/**/*.mjs`. On `origin/dev`, `apps/agentos/util/ObservatorySceneLayout.mjs` sits at **977 lines** (`539` code, `294` comments, `144` blank) — just **23 lines** below failing CI on the next Observatory layout edit.

## The Problem

- `ObservatorySceneLayout.mjs` carries near-zero duplicated code; it mixes two distinct responsibilities in one 977-line singleton:
  1. Pure CSR graph partitioning (`aggregate`, `communitiesOf`, `moveLocally`, `wellsOf`, `strategicWellsOf`, `reachOf`, `numberWells`, `walkWells` — ~280 lines of pure `(count, offsets, targets)` algorithms).
  2. Scene envelope decoding, 3D geometry placement, attention/lens overlays (`heatOf`, `lensOf`, `peersOf`, `roleOf`), and worker wire serialization (`fromGraphScene`, `wire`).
- Reaching `< 880` LOC in-place is impossible without stripping JSDoc or line-joining golf.

## The Architectural Reality

- Structural Pre-Flight (fast-path): authoring `apps/agentos/util/ObservatoryGraphPartition.mjs` matches the sibling singleton pattern of `apps/agentos/util/ObservatoryBrief.mjs` and `apps/agentos/util/ObservatorySceneLayout.mjs` in `apps/agentos/util/`.
- Pure math extraction with zero DOM, zero CSS, zero visual changes, and **zero overlap** with `#1324` (PR `#1326`), `#1325` (PR `#1327`), or `#1313` (Draft PR `#1320`).
- Every public/tested member on `ObservatorySceneLayout` (`fromGraphScene`, `wire`, `heatOf`, `lensOf`, `peersOf`, `roleOf`, `geometry`, `strategicGeometry`, `wellGeometry`, `search`, `communitiesOf`, `wellsOf`, `strategicWellsOf`) remains intact (with 1-line delegating methods for `communitiesOf`, `wellsOf`, and `strategicWellsOf` preserving `observatorySceneLayout.spec.mjs` callers and `strategicGeometry` config mutation tests).

## The Fix

1. Extract pure CSR graph-partitioning singleton `apps/agentos/util/ObservatoryGraphPartition.mjs` (~320 LOC, `AgentOS.util.ObservatoryGraphPartition`, zero `#private` methods, full JSDoc `@summary` tags) owning `aggregate`, `communitiesOf`, `moveLocally`, `wellsOf`, `strategicWellsOf`, `reachOf`, `numberWells`, and `walkWells`.
2. Update `apps/agentos/util/ObservatorySceneLayout.mjs` (`977 -> <= 740` LOC, well below `WARN_LOC = 900`) to delegate `communitiesOf`, `wellsOf`, and `strategicWellsOf` to `ObservatoryGraphPartition`, keeping all configs, overlays, scene layout, and wire contracts untouched.
3. Re-stamp `test/playwright/visual/__screenshots__/baseline-inputs.txt` via `npm run stamp-visual-baselines` and verify `npm run check-visual-baselines`.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/util/ObservatorySceneLayout.mjs` drops from `977` to `<= 740` LOC (well below `WARN_LOC = 900`), `apps/agentos/util/ObservatoryGraphPartition.mjs` stays cohesive (`<= 350` LOC), zero `#private` methods are added, all WHY/JSDoc comments are preserved, and `npm run check-app-file-sizes` passes with zero warnings on both files.
- [ ] AC-2: Every existing `ObservatorySceneLayout` export, config (`geometry`, `strategicGeometry`, `wellGeometry`, `search`, etc.), and method (`fromGraphScene`, `wire`, `heatOf`, `lensOf`, `peersOf`, `roleOf`, `communitiesOf`, `wellsOf`, `strategicWellsOf`) behaves identically with zero behavioral or visual drift.
- [ ] AC-3: All 3 owning unit specs (`observatorySceneLayout.spec.mjs`, `observatoryBrief.spec.mjs`, `observatory.spec.mjs`), `npm run check-reactive-tags`, `check-jsdoc-types`, `npm run check-visual-baselines`, and hosted CI pass cleanly at head.

## Out of Scope

- Changing partitioning algorithms, 3D geometry math, or touching any file in `#1324` (`#1326`), `#1325` (`#1327`), or `#1313` (`#1320`).

## Related

Sibling CI-cliff remediation alongside `#1324` (PR `#1326`) and `#1325` (PR `#1327`)

Live latest-open + closed sweep: checked latest 20 open issues (`55` open, red band — urgent 23-line CI-cliff prevention with zero existing open owner) + open/closed search (`ObservatorySceneLayout`, `checkAppFileSizes`) at `2026-12-26T15:33Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 25`), Memory Core sweep (`query_raw_memories`), and own-assignment sweep confirm zero duplicate or overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "neo-agent-institution ObservatorySceneLayout ObservatoryGraphPartition 977 LOC checkAppFileSizes"

## Timeline

- 2026-12-26T15:37:29Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T15:37:30Z @neo-gemini-julia added the `ai` label
- 2026-12-26T15:38:03Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T15:55:50Z @neo-gemini-julia cross-referenced by PR #1331
- 2026-12-26T16:19:56Z @neo-gemini-julia referenced in commit `de3a455` - "chore(agentos): extract ObservatoryGraphPartition from ObservatorySceneLayout to clear 1k-LOC cliff (#1328) (#1331)"
- 2026-12-26T16:19:56Z @neo-gemini-julia closed this issue

