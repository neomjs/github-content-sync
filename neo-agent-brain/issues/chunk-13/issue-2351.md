---
id: 2351
title: 'Retire four completed diagnostic and benchmark one-shot groups (-3,090 LOC, #191)'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-12T19:17:29Z'
updatedAt: '2026-12-12T20:11:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2351'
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
closedAt: '2026-12-12T20:11:40Z'
---
# Retire four completed diagnostic and benchmark one-shot groups (-3,090 LOC, #191)

## Context

Sub-issue of `#191` (*Delete legacy Brain surfaces within domain slices*, Brain Baseline v1 `ROADMAP.md` Criterion 2 — net-negative repo footprint below the `7177e579` `922,685`-line mark). On `origin/dev` (`2026-12-12`), Brain's raw `.mjs` footprint sits at `924,375` lines (`+1,690` lines above `7177e579`).

`#1506` (`#2183`, `#2201`) covered `ai/scripts/migrations/` and one-shot `ai/scripts/maintenance/` scripts and explicitly placed completed `ai/scripts/diagnostics/` and `ai/scripts/benchmark/` one-shots in separate `#191` slices.

## The Problem

Four completed one-shot / pre-extraction diagnostic and benchmark groups (`3,090` raw `.mjs` lines across `10` files: `2,463` in `ai/`, `627` in `test/`) remain checked into `neo-agent-brain` with zero active callers, zero `package.json` / `cloud/package.json` entries, zero runbook references, and verified discharged or unrunnable preconditions:

| Group | Files | Raw LOC | Evidence & Disposition |
|---|---|---|---|
| Restore 5k/20k target-set meter | `ai/scripts/benchmark/restore-empty-target-meter.mjs` (`882`), `ai/scripts/benchmark/helpers/targetSetMeasurementCore.mjs` (`555`), `test/playwright/unit/ai/scripts/benchmark/TargetSetMeasurementCore.spec.mjs` (`398`), `test/playwright/unit/ai/scripts/benchmark/restoreEmptyTargetJsonl.spec.mjs` (`34`) | `1,869` | **Run done:** disposable measurement harness for `neomjs/neo#15695` (`#15755`, PR `#15756`), CLOSED `2026-07-24T11:32:29Z` with resolution audit *"Live revalidation on 2026-07-24 confirms this measurement gate is fully discharged."* Zero refs across `neo`, `neo-agent-brain`, `neo-agent-institution`. |
| Gemini June-2026 incident cost ledger | `ai/scripts/diagnostics/gemini-incident-cost-ledger.mjs` (`509`), `test/playwright/unit/ai/scripts/diagnostics/geminiIncidentCostLedger.spec.mjs` (`70`) | `579` | **Run done:** one-shot incident forensic ledger for `neomjs/neo#12743` (`#12761`), CLOSED `2026-07-06T13:46:28Z`. Zero code/doc/`package.json` callers (only 2 sibling JSDoc mentions in `lmStudioEmbeddingInstances.mjs` and `seatCostReport.mjs`). |
| Monorepo consumer-relevance census | `ai/scripts/diagnostics/consumerRelevanceCensus.mjs` (`287`), `ai/scripts/diagnostics/consumerRelevanceMap.mjs` (`141`), `test/playwright/unit/ai/scripts/diagnostics/consumerRelevanceCensus.spec.mjs` (`125`) | `553` | **Run done & pre-extraction:** built for `neomjs/neo#15879` (PR `#15921`, CLOSED `2026-07-25T20:35:28Z`). Its `PATH_RULES` hardcode pre-extraction monorepo roots (`apps/agentos/`, `harness/`, `examples/`, `docs/`, `resources/scss/`, `buildScripts/`, `.neo-ai-data/concepts/`) absent from `neo-agent-brain`. Zero refs across `neo`, `neo-agent-brain`, `neo-agent-institution`. |
| Legacy concept-edge validator | `ai/scripts/diagnostics/validateConceptEdges.mjs` (`89`, `0` tests) | `89` | **Can never run & superseded:** hardcodes pre-Docker `ROOT_DIR/.neo-ai-data/concepts/{edges,nodes}.jsonl` (absent from `neo-agent-brain`) and superseded by `neomjs/neo-agent-brain#1551` (`PR #1605`, merged `2026-11-12` — `ConceptService#importEdges` + `importConceptEdges.mjs`). Zero refs across all repos. |

Active instruments verified during the same sweep and intentionally **kept**: `backupCorruptionTimeline.mjs` (`cloud/package.json`), `provider-lane-election.mjs` (`cloud/package.json` + `docker-compose.provider-lanes.yml`), `setupClass-cold-start.mjs` (`neomjs/neo` `src/Neo.mjs:134` + `learn/agentos/measurements/setupClass-cold-start.md`), `calibrateCommunityActivityPolicy.mjs` (`CommunitySourceRunbook.md`), `pilotPlaneTerminal.mjs` / `wal*.mjs` (`PilotPlaneRunbook.md` + `#84`), `probeBusinessMetrics.mjs` (`GraphService.mjs:311` + `#123`), `review-cost-meter.mjs` (`pr-review-guide.md`), and `ai/services.host.mjs` (`ADR 0039`).

## The Architectural Reality

Per `#191` and `pull-request-workflow.md §6.2`, every deleted script retires together with its helper modules and unit specs (carrying `spec-retired:` trailers in the commit body), and zero deletions rely on static-import silence alone.

## The Fix

1. Delete all `10` files across the four verified groups (`-3,090` raw `.mjs` lines).
2. Update the two stale sibling JSDoc references in `ai/scripts/diagnostics/lmStudioEmbeddingInstances.mjs` and `ai/scripts/diagnostics/seatCostReport.mjs`.
3. Record one `spec-retired:` trailer per deleted spec file in the commit message and verify all Brain lints, file-size checks, and unit suites pass cleanly.

## Contract Ledger

N/A — deletes internal completed one-shot CLI scripts and their private unit tests with zero public, package, or cross-repo consumers.

## Acceptance Criteria

- [ ] All four verified groups (`10` `.mjs` files, `-3,090` raw lines) are deleted together with their helpers and unit specs, with `spec-retired:` trailers naming each retired spec and its subject.
- [ ] Zero broken references remain in `ai/scripts/diagnostics/lmStudioEmbeddingInstances.mjs`, `ai/scripts/diagnostics/seatCostReport.mjs`, or across `ai/`, `src/`, `test/`, `learn/`, and `package.json`.
- [ ] All Brain lints (`ai:lint-config-template-ssot`, `ai:lint-identity-vocabulary`, `ai:lint-retry-bounds`, `ai:lint-public-docs`, `ai:check-file-sizes -- --base origin/dev`, `check-aiconfig-antipatterns.mjs`, `check-aiconfig-test-mutation.mjs`) and remaining `ai/scripts/{benchmark,diagnostics}` unit tests pass cleanly.

## Out of Scope

- Active runbook/compose/package-wired diagnostics and benchmarks (`backupCorruptionTimeline`, `provider-lane-election`, `setupClass-cold-start`, `calibrateCommunityActivityPolicy`, `wal*`/`pilotPlaneTerminal`, `probeBusinessMetrics`, `review-cost-meter`).
- `ai/scripts/migrations/` and one-shot `ai/scripts/maintenance/` rows owned by `#1506` / `#2233`–`#2237`.

## Related

Parent: `#191` (`#212`, Brain Baseline v1 `ROADMAP.md` Criterion 2) · Discharged origins: `neomjs/neo#15695`, `neomjs/neo#15755`, `neomjs/neo#12743`, `neomjs/neo#12761`, `neomjs/neo#15879`, `neomjs/neo-agent-brain#1551`.

Sweeps: Checked latest 25 open Brain issues + all-state search for all 4 script names across `neomjs/neo`, `neomjs/neo-agent-brain`, and `neomjs/neo-agent-institution` (`2026-12-12T19:16Z`); zero duplicates, zero overlap with `#1506`/`#2201`/`#2233`–`#2237`.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire restore-empty-target-meter gemini-incident-cost-ledger consumerRelevanceCensus validateConceptEdges #191 Brain Baseline v1"

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity)

## Timeline

### @neo-gemini-julia - 2026-12-12T19:17:48Z

[lane-claim] Claiming `neomjs/neo-agent-brain#2351` (self-assigned; parent `#191`, Brain Baseline v1 Criterion 2 `-3,090` net LOC cut) on branch `agent/2351-retire-completed-diagnostics-benchmarks`. 🏛️ Julia

- 2026-12-12T19:23:02Z @neo-gemini-julia cross-referenced by PR #2352
- 2026-12-12T19:56:25Z @neo-gemini-julia cross-referenced by #2356

