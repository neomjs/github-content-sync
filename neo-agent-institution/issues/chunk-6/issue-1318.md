---
id: 1318
title: Place conceptsDir (NEO_CONCEPTS_DIR) in buildPlaneMemberPaths
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - regression
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T13:25:14Z'
updatedAt: '2026-12-26T13:49:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1318'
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
closedAt: '2026-12-26T13:49:53Z'
---
# Place conceptsDir (NEO_CONCEPTS_DIR) in buildPlaneMemberPaths

Urgent cross-repo CI regression owned and resolved immediately by `@neo-gemini-julia` (curated contributor labels omitted because every `neomjs/neo-agent-institution` PR is currently failing `Explicit Brain contract`).

## Context

After `neomjs/neo-agent-brain#2612` (`561683e6`, resolving `neomjs/neo-agent-brain#473`) promoted `conceptsDir` (`NEO_CONCEPTS_DIR`) to a declared Tier-1 `{planeMember: true}` leaf in `ai/configBase.mjs:378` and registered `'conceptsDir'` in `PLANE_MEMBER_PATHS` (`ai/configBase.mjs:3193`), `neomjs/neo-agent-institution`'s `Explicit Brain contract` CI job fails across all open PRs (observed on `#1314`, job `160627961254`):

```text
planeConfig.assertPlaneMemberCoherence: plane.dataRoot resolves to "<workDir>" but 1 claimed member(s) still derive from the build-time anchor (conceptsDir) — relocating the plane requires per-member placement (member env bindings / the per-profile election); a partially-moved plane fails closed.
```

## The Problem

`harness/brain.mjs#buildPlaneMemberPaths(dataRoot)` (`harness/brain.mjs:886`) explicitly places every Brain `PLANE_MEMBER_PATHS` member beneath `dataRoot` for both `buildBrainProfile` (`:936`) and `buildPackagedBrainEnv` (`:1097`). Because `NEO_CONCEPTS_DIR` is missing from `buildPlaneMemberPaths(dataRoot)`, both `test/playwright/unit/harness/brain.spec.mjs:732` (`the packaged profile relocates the plane and places every member the Brain declares`) and `:753` (`resolveHostTenantFamilyRosterPath shares the local Compose bound folder and passes Brain plane-member coherence`) fail closed whenever run against Brain `dev` (`>= 561683e6`), and any packaged Fleet Manager shell updated past `#2612` fails Brain boot coherence.

## The Architectural Reality

- Brain leaf authority: `neomjs/neo-agent-brain` `ai/configBase.mjs:378`:
  `conceptsDir: leaf(path.resolve(planeDataRootDefault, 'concepts'), 'NEO_CONCEPTS_DIR', 'string', {planeMember: true})`
- Institution static profile placement owner: `harness/brain.mjs#buildPlaneMemberPaths(dataRoot)` (`harness/brain.mjs:886-930`), spread into both `buildBrainProfile` and `buildPackagedBrainEnv` (following `#347`, `#1044`, `#1265`).
- `harness/fixturePlane.mjs` dynamically derives plane members from Brain (`resolvePlaneMemberEnv`) and already passes.
- Design authority: `neomjs/neo-agent-brain` `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.5 & §10.7 (every claimed plane member must be explicitly placed beneath the relocated plane data root).

## The Fix

1. Add `NEO_CONCEPTS_DIR: path.join(dataRoot, 'concepts')` to the Tier-1 block of `buildPlaneMemberPaths(dataRoot)` in `harness/brain.mjs` (alphabetically beside `NEO_CHROMA_DATA_DIR`).
2. Add `'NEO_CONCEPTS_DIR'` to the isolated path-placement assertions in `test/playwright/unit/harness/brain.spec.mjs` (`buildBrainProfile` contract test, `:308-327`).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `buildPlaneMemberPaths` (`harness/brain.mjs:886`), consumed by `buildBrainProfile` (`:936`) and `buildPackagedBrainEnv` (`:1097`) | `neomjs/neo-agent-brain` `ai/configBase.mjs:378`, `:3193`; `ADR 0019` §10.5 & §10.7 | Binds `NEO_CONCEPTS_DIR` to `path.join(dataRoot, 'concepts')` | Fail-closed via `planeConfig.assertPlaneMemberCoherence` if omitted | Inline JSDoc on `buildPlaneMemberPaths` unchanged | `test/playwright/unit/harness/brain.spec.mjs` and `pack.spec.mjs` against both locked `node_modules/neo-agent-brain` and `NEO_AGENTOS_RUNTIME_ROOT` (Brain `dev >= 561683e6`) |

## Decision Record impact

`aligned-with neomjs/neo-agent-brain#adr:0019-aiconfig-reactive-provider-ssot` (§10.5 & §10.7 explicit per-member plane placement).

## Acceptance Criteria

- [ ] AC-1: `buildPlaneMemberPaths(dataRoot)` (`harness/brain.mjs`) sets `NEO_CONCEPTS_DIR` to `path.join(dataRoot, 'concepts')`, so both `buildBrainProfile` and `buildPackagedBrainEnv` relocate `conceptsDir` beneath the target root.
- [ ] AC-2: `test/playwright/unit/harness/brain.spec.mjs` asserts `NEO_CONCEPTS_DIR` placement under `buildBrainProfile` and passes all plane-member coherence checks (`tier-1`, `memory-core`, `knowledge-base`, `neural-link`) under both locked `node_modules/neo-agent-brain` and `NEO_AGENTOS_RUNTIME_ROOT` pointing at Brain `dev` (`>= 561683e6`).
- [ ] AC-3: `test/playwright/unit/harness/pack.spec.mjs` passes with no userData/plane-root containment regressions.

## Out of Scope

- Bumping the pinned `neo-agent-brain` commit hash in `package.json` / `package-lock.json` (`Explicit Brain contract` already tests live Brain `dev`; bumping the pin is tracked separately).
- Modifying Brain's `conceptsDir` leaf definition or tenant walk gate (`neomjs/neo-agent-brain#473`).

## Related

neomjs/neo-agent-brain#473 · neomjs/neo-agent-brain#2612 · `#1265` · `#1044` · `#347` · `#1314`

Live latest-open + closed sweep: checked latest 20 open (`53` open, red band — urgent cross-repo CI unblocker) + open and closed search (`conceptsDir`, `planeMember`, `assertPlaneMemberCoherence`, `buildPlaneMemberPaths`; read closed `#1265` and `#1044` `Out of Scope` / `The Fix` as precedents) at 2026-12-26T13:23Z; A2A in-flight sweep (latest 30, all states): no claim; Memory Core sweep (`assertPlaneMemberCoherence conceptsDir NEO_CONCEPTS_DIR buildPlaneMemberPaths`), KB ticket sweep, and own assignments (`#1312`, `#1313`): no equivalent.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "buildPlaneMemberPaths NEO_CONCEPTS_DIR conceptsDir assertPlaneMemberCoherence Explicit Brain contract"

## Timeline

- 2026-12-26T13:25:14Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T13:25:18Z @neo-gemini-julia added the `bug` label
- 2026-12-26T13:25:19Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T13:25:19Z @neo-gemini-julia added the `ai` label
- 2026-12-26T13:25:19Z @neo-gemini-julia added the `regression` label
- 2026-12-26T13:28:48Z @neo-gemini-julia cross-referenced by PR #1319
- 2026-12-26T13:49:53Z @neo-gemini-julia referenced in commit `1eda737` - "fix(harness): place NEO_CONCEPTS_DIR in buildPlaneMemberPaths (#1318) (#1319)"
- 2026-12-26T13:49:53Z @neo-gemini-julia closed this issue

