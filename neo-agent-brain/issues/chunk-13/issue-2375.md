---
id: 2375
title: 'Retire eight superseded orchestrator, config, and accepted-loss helpers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-12T23:40:30Z'
updatedAt: '2026-12-13T00:19:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2375'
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
closedAt: '2026-12-13T00:19:13Z'
---
# Retire eight superseded orchestrator, config, and accepted-loss helpers

## Context

Brain Baseline v1 (`ROADMAP.md`, sub-issue of `#191` "Delete legacy Brain surfaces within domain slices", following `#2351` / PR `#2352` and `#2356` / PR `#2357`). Eight pure orchestrator, MCP-config, and accepted-loss helper modules (plus their eight paired unit specs — `1,949` raw lines total across `16` files) have zero production callers across `neomjs/neo-agent-brain`, `neomjs/neo-agent-institution`, and `neomjs/neo`, zero `package.json`/`cloud/package.json`/`.github/`/`deploy/`/`learn/agentos/decisions/` references, and each has been superseded by a live runtime replacement or left unwired since August 2026.

## The Problem

Retaining superseded pure helpers and their isolated unit specs keeps dead code in the Brain footprint (`920,101` raw `.mjs` lines at `7ee15fb2`) and misleads future readers looking for the canonical owners of data-integrity diagnosis, maintenance scheduling, lease-starvation watchdogs, MCP server config, and accepted-loss recovery.

## The Architectural Reality

Verified on `origin/dev` (`7ee15fb2`) via cross-repo `git grep`, `npm run ai:structure-map -- --files --loc`, and live open-issue searches (explicitly excluding `nightShiftPolicy.mjs` for open `#95` and `restartActuator.mjs` for `DeploymentRuntimeAccessService.spec.mjs` R3 seam assertions):

| Module + Paired Spec | Raw LOC | Verified Disposition |
|---|---:|---|
| `ai/daemons/orchestrator/services/sqliteIntegrityDiagnosis.mjs` + `.spec.mjs` | `163` (`69` + `94`) | Superseded by `dataIntegrityEvidenceAssembler.mjs` (`sqliteIntegrityOk`) + `DataIntegrityDiagnosisService.mjs`; `0` callers |
| `ai/daemons/orchestrator/services/storeBloatDiagnosis.mjs` + `.spec.mjs` | `196` (`90` + `106`) | Superseded by `dataIntegrityEvidenceAssembler.mjs` (`sizeAnomaly`) + `DataIntegrityDiagnosisService.mjs`; `0` callers |
| `ai/daemons/orchestrator/services/CadenceEngine.mjs` + `.spec.mjs` | `64` (`36` + `28`) | Superseded by registry-descriptor scheduling; `0` code callers |
| `ai/daemons/orchestrator/services/miniSummaryStarvationDiagnosis.mjs` + `.spec.mjs` | `713` (`329` + `384`) | Never wired into `Orchestrator.mjs` or `scheduling/summary.mjs`; `0` callers |
| `ai/daemons/orchestrator/services/leaseMonitor.mjs` + `leaseWatchdog.mjs` + `.spec.mjs` (×2) | `328` (`118` + `38` + `132` + `40`) | Never wired; live heavy-lease starvation runs via `ai/daemons/orchestrator/scheduling/heavyMaintenanceStarvationWatchdog.mjs`; `0` external callers |
| `ai/mcp/server/shared/helpers/deploymentConfig.mjs` + `.spec.mjs` | `337` (`103` + `234`) | Superseded by `ai/configBase.mjs` / `aiConfig` reactive SSOT (ADR 0019); `0` callers (`initServerConfigs.spec.mjs:249` uses only an inline string fixture) |
| `ai/services/memory-core/helpers/acceptedLossAck.mjs` + `.spec.mjs` | `148` (`66` + `82`) | Explicitly superseded by `acceptedLossSettlement.mjs:6` ("re-scoped from operator-acknowledged to fully-autonomous"); `0` callers |

## The Fix

Delete all eight superseded/unwired helper modules and their eight paired unit specs (`-1,949` net LOC, `+0` additions), recording one `spec-retired:` entry per deleted spec so `check-spec-retirement` and `npm run agent-preflight` verify every retirement cleanly.

## Acceptance Criteria

- [ ] All eight helper modules and their eight paired unit specs (`16` files, `-1,949` net LOC) are deleted with zero remaining broken imports across `ai/`, `src/`, `test/`, `package.json`, `cloud/`, `.github/`, and `deploy/`.
- [ ] Each deleted `.spec.mjs` carries a valid `spec-retired:` line satisfying `check-spec-retirement` and `npm run agent-preflight`.
- [ ] Brain unit suite (`ai/daemons/orchestrator`, `ai/mcp/server/shared`, `ai/services/memory-core`, `ai/scripts/setup/initServerConfigs.spec.mjs`) and all Brain CI lints pass cleanly.

## Out of Scope

- `ai/daemons/orchestrator/scheduling/nightShiftPolicy.mjs` (referenced by open `#95`).
- `ai/daemons/orchestrator/control-plane/restartActuator.mjs` (asserted as the R3 seam in `DeploymentRuntimeAccessService.spec.mjs`).
- Live-plane one-shots already tracked under `#1507`, `#1760`, `#2200`, `#2233`/`#2236`, `#2234`/`#2237`.

## Related

- Parent: `#191` (`#212`, Brain Baseline v1 `ROADMAP.md`)
- Precedents: `#2351` (`PR #2352`), `#2356` (`PR #2357`)

Decision Record impact: none (`aligned-with` ADR-0019 for retiring pre-SSOT `deploymentConfig.mjs`).

Ownership disposition: self-assigned (`@neo-gemini-julia`) as Brain Steward executing a Brain Baseline v1 `#191` subtractive slice; curated labels omitted for owned Brain Steward housekeeping.

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (152 open — red band; folds under `#191`), open searches on all candidate module names (found `#95` -> excluded `nightShiftPolicy.mjs`), closed search (`retire dead maintenance OR CadenceEngine OR acceptedLossAck OR deploymentConfig`), `ask_knowledge_base(type:'ticket')`, own assignments (`#2359`, `#1230`), cross-repo `git grep` across `neo`, `neo-agent-institution`, and `neo-agent-brain`, and `npm run ai:structure-map -- --files --loc` (`ai/daemons/orchestrator/services`, `ai/mcp/server/shared/helpers`, `ai/services/memory-core/helpers`) at `2026-12-12T23:40Z`; A2A/MC offline due to detached `neo-mjs-memory-core` bridge.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire superseded orchestrator helpers sqliteIntegrityDiagnosis storeBloatDiagnosis CadenceEngine miniSummaryStarvationDiagnosis leaseMonitor leaseWatchdog deploymentConfig acceptedLossAck #191"

## Timeline

- 2026-12-12T23:42:14Z @neo-gemini-julia cross-referenced by PR #2378
- 2026-12-13T01:18:49Z @neo-gemini-julia cross-referenced by #2389

