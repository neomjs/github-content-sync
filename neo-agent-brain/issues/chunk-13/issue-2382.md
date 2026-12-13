---
id: 2382
title: Retire orphaned Brain scripts and unwired diagnosis helper (Slice C)
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T00:37:48Z'
updatedAt: '2026-12-13T01:39:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2382'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-13T01:39:41Z'
---
# Retire orphaned Brain scripts and unwired diagnosis helper (Slice C)

Not labeled `good first issue` / `help wanted`: owned Brain Steward Baseline v1 subtractive consolidation slice under #191.

## Context

Under Brain Baseline v1 (`ROADMAP.md`, Epic #191 — *"One-shot & legacy retirement ... net-negative-LOC domain ownership slices"*), Slices A (`#2375` / PR `#2378`, `-1,949` LOC) and B (`#2379` / PR `#2380`, `-963` LOC) retired 15 dead helpers/scripts and their specs. A follow-up caller audit on `dev @ cda20059` identified four more orphaned modules (plus two unit specs) with zero production callers across `neomjs/neo-agent-brain`, `neomjs/neo-agent-institution`, and `neomjs/neo`:

1. `ai/scripts/diagnostics/printAiConfig.mjs` (`138` LOC) + `test/playwright/unit/ai/scripts/diagnostics/printAiConfig.spec.mjs` (`83` LOC)
2. `ai/daemons/orchestrator/services/vectorCountMonotonicityDiagnosis.mjs` (`73` LOC) + `test/playwright/unit/ai/daemons/orchestrator/services/vectorCountMonotonicityDiagnosis.spec.mjs` (`84` LOC)
3. `ai/scripts/maintenance/buildKbAgentFaqs.mjs` (`61` LOC)
4. `ai/scripts/lifecycle/harnessRouting.mjs` (`57` LOC)

## The Problem

Dead scripts and unwired diagnosis producers remain in `ai/` and `test/`, inflating repo footprint (`496` `wc -l` across 6 files), adding dead lint/audit surface, and leaving stale sibling references (`ai/daemons/orchestrator/services/dimensionConsistencyDiagnosis.mjs:6`).

## The Architectural Reality

Verified via `node ./ai/scripts/diagnostics/structureMap.mjs --files --loc` (`ai/daemons/orchestrator/services`: 44 files; `ai/scripts/diagnostics`: 34 files; `ai/scripts/lifecycle`: 23 files; `ai/scripts/maintenance`: 54 files) and cross-repo `rg` across `neo-agent-brain`, `neo-agent-institution`, and `neo`:

- **`printAiConfig.mjs`** — already retired from host/cloud entrypoints in `#197` (`f09b0bea`, `255fb1bc`, `a6f8493e`); `test/playwright/unit/ai/scripts/lint/scriptPlaneClosure.spec.mjs:920-924` already asserts `expect(rels).not.toContain('ai/scripts/diagnostics/printAiConfig.mjs')`. Zero callers anywhere in `package.json`, `cloud/`, `.github/`, or `ai/`.
- **`vectorCountMonotonicityDiagnosis.mjs`** — unwired pure detect-producer with zero production callers (unlike `dataIntegrityCoverageDiagnosis.mjs` wired in `Orchestrator.mjs:80` and `dimensionConsistencyDiagnosis.mjs` wired via `dimensionConsistencyGatherer.mjs:18` → `Orchestrator.mjs:82`; even `dataIntegrityModeClassifier.mjs:16-17` omits it). Only referenced in its own spec and a sibling JSDoc comment (`ai/daemons/orchestrator/services/dimensionConsistencyDiagnosis.mjs:6`).
- **`buildKbAgentFaqs.mjs`** — orphaned CLI wrapper whose `cloud/package.json` entrypoint was removed in `#214` (`4d3693ec`); zero callers anywhere.
- **`harnessRouting.mjs`** — orphaned wake helper whose last callers were retired when wake delivery delegated to `localWakeAdapters` (`#2051`, `87e82134`) and session rotation landed (`#1693`, `0a1f4cf9`); zero callers anywhere.

Design authority: `ROADMAP.md` (Brain Baseline v1 whole-plane net-negative footprint check) and Epic #191.

## The Fix

1. Delete all 6 orphaned files (`printAiConfig.mjs`, `printAiConfig.spec.mjs`, `vectorCountMonotonicityDiagnosis.mjs`, `vectorCountMonotonicityDiagnosis.spec.mjs`, `buildKbAgentFaqs.mjs`, `harnessRouting.mjs`).
2. Remove the stale sibling mention of `vectorCountMonotonicityDiagnosis` from the JSDoc comment in `ai/daemons/orchestrator/services/dimensionConsistencyDiagnosis.mjs:6`.
3. Verify zero dangling references across `ai/`, `test/`, `package.json`, `cloud/`, and `.github/`, and pass `npm run agent-preflight`, `scriptPlaneClosure.spec.mjs`, orchestrator unit tests, and repo lint/guard checks.

Decision Record impact: `aligned-with ADR 0019` (`learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` read in full; deletes retired `printAiConfig.mjs` with zero new `AiConfig` touches).

## Acceptance Criteria

- [ ] All 6 files (`ai/scripts/diagnostics/printAiConfig.mjs`, `test/playwright/unit/ai/scripts/diagnostics/printAiConfig.spec.mjs`, `ai/daemons/orchestrator/services/vectorCountMonotonicityDiagnosis.mjs`, `test/playwright/unit/ai/daemons/orchestrator/services/vectorCountMonotonicityDiagnosis.spec.mjs`, `ai/scripts/maintenance/buildKbAgentFaqs.mjs`, `ai/scripts/lifecycle/harnessRouting.mjs`) are deleted with zero remaining imports or script registrations across `ai/`, `test/`, `package.json`, `cloud/`, and `.github/`.
- [ ] `ai/daemons/orchestrator/services/dimensionConsistencyDiagnosis.mjs:6` no longer references the deleted `vectorCountMonotonicityDiagnosis` sibling.
- [ ] `npm run agent-preflight` (change-class `zero-delta`), `scriptPlaneClosure.spec.mjs`, `dimensionConsistencyDiagnosis.spec.mjs`, and Brain lint/guard checks pass on the branch.
- [ ] Net LOC diff is strictly negative (`~-496` LOC).

## Out of Scope

- Touching wired diagnosis modules (`dataIntegrityCoverageDiagnosis.mjs`, `dimensionConsistencyDiagnosis.mjs`, `dimensionConsistencyGatherer.mjs`).
- Retiring `sourceTreeIndex.mjs`/`codeIndex.mjs` (post-Wave-1 `D#2187` decision).

## Related

Related: #191, `#2375`, `#2379`

Live latest-open + closed sweep: checked latest 20 open issues (red band, `100+` open; folding into existing parent Epic #191 which has `18` sub-issues) + open/closed searches (`printAiConfig`, `vectorCountMonotonicityDiagnosis`, `buildKbAgentFaqs`, `harnessRouting`) + all `2` open Brain PRs (`#2381`, `#2338`) at `2026-12-13T00:36Z`; no equivalent open ticket or exclusion found. Own-assignment sweep: `1` open issue (`#1230`, unrelated). A2A in-flight claim / MC / KB sweeps: `neo-mjs-memory-core` MCP detached and `neo-mjs-knowledge-base` MCP returned `http-404` in this seat; verified zero overlapping open PRs on GitHub.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: `Brain Baseline v1 #191 Slice C retire printAiConfig vectorCountMonotonicityDiagnosis buildKbAgentFaqs harnessRouting`

## Timeline

- 2026-12-13T00:39:06Z @neo-gemini-julia cross-referenced by PR #2383
- 2026-12-13T01:18:49Z @neo-gemini-julia cross-referenced by #2389

