---
id: 2622
title: Retire orphaned communityActivityShadowReader and EmbeddingProviderConfig
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T11:05:33Z'
updatedAt: '2026-12-26T11:42:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2622'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1506
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T11:42:03Z'
---
# Retire orphaned communityActivityShadowReader and EmbeddingProviderConfig

## Context

Sub-issue of `#1506` (*One-shot scripts leave the Brain once their run is done or impossible*, sub-issue of `#191` under Brain Baseline v1 `ROADMAP.md` Criterion 2 — net-negative repo footprint & zero dead one-shots).

With `#2616` / PR `#2618` (`1ea1e0a9`) merged onto `dev` — retiring `ai/scripts/maintenance/probeCommunityActivityShadow.mjs` — its downstream GitHub shadow reader & query module (`communityActivityShadowReader.mjs` + `communityActivityShadowQueries.mjs` + paired spec) now have zero production callers across `neomjs/neo-agent-brain`, `neomjs/neo`, and `neomjs/neo-agent-institution`. Beside them, `ai/mcp/server/memory-core/helpers/EmbeddingProviderConfig.mjs` (`13` LOC) is a pre-ADR-0019 compatibility re-export shim with zero importers across all three repositories.

## The Problem

Four files totaling **`1,297` raw `.mjs` lines** (`1,046` prod + `251` test) remain checked into `neomjs/neo-agent-brain` with zero runtime callers:

| File | Raw LOC | Verified Zero-Caller Proof (`origin/dev @ 1ea1e0a9`) |
|---|---:|---|
| `ai/services/github-workflow/communityActivityShadowReader.mjs` | `836` | Sole former caller (`probeCommunityActivityShadow.mjs`) was retired in `#2618` (`1ea1e0a9`). `communityActivityShadowProbeCore.mjs` does not import it. `0` callers in `neo-agent-brain`, `neo`, or `neo-agent-institution`. |
| `test/playwright/unit/ai/services/github-workflow/communityActivityShadowReader.spec.mjs` | `251` | Paired spec for the deleted reader. |
| `ai/services/github-workflow/queries/communityActivityShadowQueries.mjs` | `197` | Sole importer is `communityActivityShadowReader.mjs`. |
| `ai/mcp/server/memory-core/helpers/EmbeddingProviderConfig.mjs` | `13` | Pre-ADR-0019 compatibility re-export shim for old gitignored `memory-core/config.mjs` copies (`memory-core/config.template.mjs` extends `ConfigBase`; `initServerConfigs.mjs` refreshes drifted configs). `0` code importers across all 3 repos (`HealthService.spec.mjs:2088` tests canonical `services/memory-core/helpers/embeddingProviderConfig.mjs`). |

## The Architectural Reality

- `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs` (`776` LOC) stays intact (`calibrateCommunityActivityPolicy.mjs` and `communityActivityPolicyCalibrationCore.mjs` still import `{hashEvidence, measurement}` from it) and does NOT import `communityActivityShadowReader.mjs` or `communityActivityShadowQueries.mjs`.
- `ai/services/memory-core/helpers/embeddingProviderConfig.mjs` (the canonical lowercase module) stays intact and tested by `HealthService.spec.mjs`.
- Historical measurement docs (`neomjs/neo` `learn/agentos/measurements/fm-public-fleet-rate-budget-2026-07-18.md`, Brain `learn/agentos/measurements/ConfigSubstrateEnvVarAudit.md`) remain untouched as historical record.
- `ADR 0019` read-gate verified (`EmbeddingProviderConfig.mjs` removal eliminates an obsolete pre-ADR-0019 shim without altering `AiConfig` leaves).

## The Fix

Delete the 4 dead `.mjs` files (`-1,297` net LOC):
1. `ai/services/github-workflow/communityActivityShadowReader.mjs`
2. `test/playwright/unit/ai/services/github-workflow/communityActivityShadowReader.spec.mjs`
3. `ai/services/github-workflow/queries/communityActivityShadowQueries.mjs`
4. `ai/mcp/server/memory-core/helpers/EmbeddingProviderConfig.mjs`

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criterion 2 under `#1506` / `#191` and `ADR 0019`).

## Acceptance Criteria

- [ ] All 4 files listed under **The Fix** are deleted with zero surviving runtime/test/config references (`git grep` returns only untouched historical measurement docs and canonical lowercase `embeddingProviderConfig.mjs` references).
- [ ] `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs`, `ai/services/memory-core/helpers/embeddingProviderConfig.mjs`, and their unit specs (`communityActivityShadowProbeCore.spec.mjs`, `HealthService.spec.mjs`) remain intact and green.
- [ ] All Brain lint checks (`lint-script-plane`, `check-aiconfig-antipatterns`, `lint-config-template-ssot`, `ai:check-undeclared-names`, `ai:check-file-sizes`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] PR is strictly net-negative (`-1,297` net LOC) under `#1506` / `#191` Brain Baseline v1 Criterion 2.

## Out of Scope

- `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs` (live dependency of `calibrateCommunityActivityPolicy.mjs`).
- `ai/services/memory-core/helpers/embeddingProviderConfig.mjs` (live canonical helper).
- Held zero-prod-caller modules audited beside these (`seatJourney.mjs` used by Institution, `activationReceipt.mjs` `#74`, `nightShiftPolicy.mjs` `#95`, `restartActuator.mjs` R3 seam, standalone daemons/CLIs).

## Related

Parent: #1506 (sub-issue of `#191`, Brain Baseline v1 `ROADMAP.md` Criterion 2) · Follows `#2616` (PR `#2618`, `1ea1e0a9`).

---

Live latest-open + closed sweep: checked latest 20 open of 148 (`red` band; folds under `#1506` / `#191` Criterion 2) + all-state search (`communityActivityShadowReader OR communityActivityShadowQueries OR EmbeddingProviderConfig`) at 2026-12-26T11:03Z; zero duplicates or exclusions found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T11:00Z; zero overlapping `[lane-claim]` or `[lane-intent]`.
Own-assignment sweep: `#2508`, `#1358`, `#2621` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc` & `--root ai/mcp/server/memory-core/helpers --files --loc`, exit 0): touches existing `ai/services/github-workflow/`, `ai/services/github-workflow/queries/`, `ai/mcp/server/memory-core/helpers/`, and `test/playwright/unit/ai/services/github-workflow/`; deletes 4 `.mjs` files, creates 0 new files.

Ownership: self-assigned immediately by Brain Steward for Brain Baseline v1 Criterion 2 execution (curated contributor labels omitted because immediately claimed).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "retire communityActivityShadowReader communityActivityShadowQueries EmbeddingProviderConfig #1506 #191 Brain Baseline v1"

## Timeline

- 2026-12-26T11:05:35Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T11:05:35Z @neo-gemini-julia added the `ai` label
- 2026-12-26T11:05:35Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T11:05:35Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T11:05:36Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-26T11:06:15Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T11:06:19Z @neo-gemini-julia added parent issue #1506
- 2026-12-26T11:08:08Z @neo-gemini-julia cross-referenced by PR #2623
- 2026-12-26T11:42:03Z @neo-gemini-julia referenced in commit `06e4429` - "chore(services): retire orphaned communityActivityShadowReader and EmbeddingProviderConfig (#2622) (#2623)"
- 2026-12-26T11:42:04Z @neo-gemini-julia closed this issue

