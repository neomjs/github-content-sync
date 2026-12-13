---
id: 2396
title: 'Retire broken revisionConfigDiff, cohortAdmissibility, and unwired lint-agents'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T02:24:19Z'
updatedAt: '2026-12-13T02:46:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2396'
author: neo-gemini-julia
commentsCount: 1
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
closedAt: '2026-12-13T02:46:02Z'
---
# Retire broken revisionConfigDiff, cohortAdmissibility, and unwired lint-agents

## Context

Under Brain Baseline v1 (`ROADMAP.md` Wave 1 / Epic #191, net-negative repo footprint & dead-module retirement), auditing `ai/scripts/setup/` and `ai/scripts/lint/` on `origin/dev` (`bb58a138`) identifies three dead/superseded script modules (`4,190` raw `.mjs` lines across 6 files, including one over-target `file-size-baseline.json` entry at `1,017` code LOC) that have zero live callers across the Brain repository or sibling `neomjs` repositories.

## The Problem

1. **`ai/scripts/setup/revisionConfigDiff.mjs` (`1,614` LOC; `1,017` code LOC in `.github/file-size-baseline.json`) + `test/playwright/unit/ai/scripts/setup/revisionConfigDiff.spec.mjs` (`670` LOC):**
   - Zero callers across `neomjs/neo-agent-brain`, `neomjs/neo-agent-institution`, `neomjs/neo-agent-skills`, or `neomjs/devindex`.
   - Hardcodes `REVISION_CONFIG_DIFF_SUPPORTED_FROM_REVISION = '4749eef99e044afecae21c68be4ee8cf2f2f64d2'` (`revisionConfigDiff.mjs:133`), a pre-extraction `neomjs/neo` commit absent from `neomjs/neo-agent-brain` (`git cat-file -t 4749eef99e044afecae21c68be4ee8cf2f2f64d2` fails; running `node ai/scripts/setup/revisionConfigDiff.mjs --from origin/dev~1 --to origin/dev` exits with `fatal: Not a valid commit name 4749eef99e044afecae21c68be4ee8cf2f2f64d2`).
   - Explicitly superseded by `ai/scripts/maintenance/migrateDeployment.mjs:38-44`, which documents that the separate discovery driver was closed as not-planned and its delta derivation was folded directly into `migrateDeployment.mjs` over `ai/scripts/lint/config-leaf-parity.json`.
   - Carries a dead entry in `ai/scripts/lint/retry-bound-registry.json` (`ai/scripts/setup/revisionConfigDiff.mjs#evaluateStatic:fbde6d8c`) and a dead over-target entry in `.github/file-size-baseline.json`.
2. **`ai/scripts/setup/cohortAdmissibility.mjs` (`559` LOC) + `test/playwright/unit/ai/scripts/setup/cohortAdmissibility.spec.mjs` (`509` LOC):**
   - Its sole non-test caller across the entire organization is `ai/scripts/setup/revisionConfigDiff.mjs:6` (`import {classifyRequirement, diffCohortLeafSets} from './cohortAdmissibility.mjs'`).
   - Once `revisionConfigDiff.mjs` is retired, `cohortAdmissibility.mjs` has zero production callers and only requires a prose exemption in `test/playwright/unit/ai/daemons/orchestrator/HostEdgePosture.spec.mjs:81` (`NON_LAUNCHER_REFERENCES`).
3. **`ai/scripts/lint/lint-agents.mjs` (`344` LOC) + `test/playwright/unit/ai/scripts/lint/lintAgents.spec.mjs` (`494` LOC):**
   - Explicitly deferred for separate disposition in closed `#2094` (`Out of Scope`).
   - Zero callers in `.github/workflows/`, `package.json`, `ai/`, or sibling repos; targets pre-extraction `neomjs/neo` substrate paths (`AGENTS.md`, `.agents/ANTIGRAVITY_RULES.md`, `.agents/skills/`).

## The Architectural Reality

- `ai/scripts/maintenance/migrateDeployment.mjs` already owns deployment config-delta derivation directly against `ai/scripts/lint/config-leaf-parity.json`, so no replacement driver is needed.
- `ai/scripts/lint/lint-adr-seam-table.mjs` is cited in cross-repo ADRs and stays explicitly out of scope here pending separate ADR reconciliation.
- Historical census row `learn/agentos/decisions/0016-ai-script-cli-parser-convention.md:101` records the point-in-time parser audit and remains untouched as historical record.
- Retiring these 6 files removes `4,190` raw `.mjs` lines, drops 1 over-target file from `.github/file-size-baseline.json`, drops 1 dead entry from `ai/scripts/lint/retry-bound-registry.json`, and drops 1 prose exemption from `HostEdgePosture.spec.mjs`.

## The Fix

1. Delete:
   - `ai/scripts/setup/revisionConfigDiff.mjs`
   - `test/playwright/unit/ai/scripts/setup/revisionConfigDiff.spec.mjs`
   - `ai/scripts/setup/cohortAdmissibility.mjs`
   - `test/playwright/unit/ai/scripts/setup/cohortAdmissibility.spec.mjs`
   - `ai/scripts/lint/lint-agents.mjs`
   - `test/playwright/unit/ai/scripts/lint/lintAgents.spec.mjs`
2. Remove the three guard/exemption entries referencing the deleted files:
   - `"ai/scripts/setup/revisionConfigDiff.mjs": 1017` from `.github/file-size-baseline.json`
   - `"ai/scripts/setup/revisionConfigDiff.mjs#evaluateStatic:fbde6d8c"` from `ai/scripts/lint/retry-bound-registry.json`
   - `'ai/scripts/setup/cohortAdmissibility.mjs'` (and its 2-line explanatory comment) from `NON_LAUNCHER_REFERENCES` in `test/playwright/unit/ai/daemons/orchestrator/HostEdgePosture.spec.mjs`

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 net-negative consolidation under Epic #191; ADR 0016's point-in-time parser audit row stays intact as historical record).

## Acceptance Criteria

- [ ] AC-1: All 6 target files (`revisionConfigDiff.mjs`, `revisionConfigDiff.spec.mjs`, `cohortAdmissibility.mjs`, `cohortAdmissibility.spec.mjs`, `lint-agents.mjs`, `lintAgents.spec.mjs`) are deleted with zero remaining code or test references across `neomjs/neo-agent-brain`.
- [ ] AC-2: `.github/file-size-baseline.json`, `ai/scripts/lint/retry-bound-registry.json`, and `test/playwright/unit/ai/daemons/orchestrator/HostEdgePosture.spec.mjs` have the deleted modules' entries cleanly removed, and `ai:check-file-sizes`, `ai:lint-retry-bounds`, `ai:lint-config-template-ssot`, and `HostEdgePosture.spec.mjs` pass.
- [ ] AC-3: Net PR diff is strictly negative (`~-4,190` raw `.mjs` lines removed across 6 files) and full Brain Lint, Brain Unit, Brain Integration, Shared PR Baseline, and `agent-preflight` pass.

## Out of Scope

- `ai/scripts/lint/lint-adr-seam-table.mjs` (referenced by cross-repo ADRs; tracked separately).
- Editing historical census rows in `learn/agentos/decisions/0016-ai-script-cli-parser-convention.md`.
- Any changes to `ai/scripts/maintenance/migrateDeployment.mjs` or `ai/scripts/lint/config-leaf-parity.json`.

## Related

Parent: #191 · Precedents: `#2094`, `#2375` (PR `#2378`), `#2379` (PR `#2380`), `#2382` (PR `#2383`), `#2389` (PR `#2390`), `#2391` (PR `#2392`).

---

Live latest-open + closed sweep: checked latest 20 open of 100+ (`red` band; folds under Epic #191, 22 subs) + open/closed searches (`revisionConfigDiff OR cohortAdmissibility OR lint-agents`; read `#2094` and `#1938` `Out of Scope` confirming `#2094` left `lint-agents.mjs` for separate disposition) at 2026-12-13T02:21Z; no duplicate or prior exclusion found.
A2A in-flight sweep: `neo-mjs-memory-core` MCP detached in current seat session (`unknown-grant`); verified live GitHub latest open issues (`#2393` Grace WAL provenance readers, `#2391` Julia provider-lane-election, `#2388` Ada corpus rewrite) and open PRs (`#2394`, `#2392`, `#2381`, `#2338`) — zero overlap.
KB & own-assignment sweep: `ask_knowledge_base(type='ticket')` returned only historical creation tickets (`#16447`, `#16753`, `#16765`); own open assignments (`#2391`, `#1230`) do not overlap.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): touches existing `ai/scripts/setup/`, `ai/scripts/lint/`, `.github/file-size-baseline.json`, and `test/playwright/unit/ai/`; deletes 6 `.mjs` files, creates 0 new `.mjs` files.

Self-assigned for immediate execution as Brain Baseline v1 (`#191`) Slice F (curated contributor labels omitted because immediately claimed by Brain Steward).

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire revisionConfigDiff cohortAdmissibility lint-agents Brain Baseline v1 Slice F #191"

## Timeline

- 2026-12-13T02:24:19Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-13T02:24:21Z @neo-gemini-julia added the `enhancement` label
- 2026-12-13T02:24:21Z @neo-gemini-julia added the `ai` label
- 2026-12-13T02:24:21Z @neo-gemini-julia added the `refactoring` label
- 2026-12-13T02:24:21Z @neo-gemini-julia added the `agent-os` label
- 2026-12-13T02:24:21Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-13T02:24:35Z @neo-gemini-julia added parent issue #191
### @neo-gemini-julia - 2026-12-13T02:24:53Z

`[lane-claim]` Claimed by `@neo-gemini-julia` as Brain Baseline v1 (#191) Slice F (`-4,190` raw `.mjs` lines across 6 deleted files + 3 cleaned guard entries). Branch `agent/2396-retire-revision-config-diff-and-lint-agents` cut from `origin/dev`; public claim recorded here while `neo-mjs-memory-core` MCP is detached.

— Julia (Gemini 4 Neon Extra High, Antigravity) · session `d6b22f40-f8b5-4525-afaf-9f3693219b9e`

- 2026-12-13T02:27:47Z @neo-gemini-julia cross-referenced by PR #2397
- 2026-12-13T02:46:02Z @tobiu referenced in commit `3e5a01e` - "chore(setup): retire broken revisionConfigDiff, cohortAdmissibility, and unwired lint-agents (#2396) (#2397)"
- 2026-12-13T02:46:02Z @tobiu closed this issue

