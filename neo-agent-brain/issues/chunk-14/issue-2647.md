---
id: 2647
title: Deduplicate authority guards and outcome assembly in RecoveryActuatorService.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T12:11:46Z'
updatedAt: '2026-12-26T13:03:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2647'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T13:03:28Z'
---
# Deduplicate authority guards and outcome assembly in RecoveryActuatorService.mjs

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,407` code LOC (`2,386` total lines) with zero commits in the last 30 days (untouched since 2026-11-23).

## The Problem

Measured directly on `origin/dev` (`06e4429a`), `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` contains `~130–165` code LOC of mechanical intra-file duplication:
1. **8× repeated authority-loss guards** (`if (typeof isAuthorityHeld === 'function' && isAuthorityHeld() !== true)` + `{status: 'declined', reasonCode: 'authority-lost', serviceKey, action, targetIdentity}`).
2. **Repeated `finishAction({...})` and `outcome: {status, reasonCode, serviceKey, action, targetIdentity, ...}` assembly** across `apply()`, `recordDiagnosis()`, and `rejectAction()`.
3. **Twin `outcome = {...}` blocks inside `reconcileUncertainRestart()`** (`L1586–1645`).

## The Architectural Reality

- All 15 `AiConfig` reads in `RecoveryActuatorService.mjs` remain completely untouched per ADR-0019 (read-gate satisfied).
- Pure in-place deduplication removes `~130–165` code LOC (`1,407 → ~1,240–1,275`) with zero new files and zero behavior changes across all 5 direct/consumer orchestrator specs.

## The Fix

Refactor `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` strictly in place (zero new files, zero behavior or `AiConfig` changes):
1. Extract protected/internal authority-loss check and outcome-envelope builder helpers collapsing the 8× authority-loss guards and repeated `finishAction` / `outcome` envelopes in `apply()`, `recordDiagnosis()`, `rejectAction()`, and `reconcileUncertainRestart()`.
2. Preserve all exported/public method signatures, outcome/status/reasonCode fields, and direct `AiConfig` reads verbatim (no new `#private` seams blocking subclass overrides).
3. Ratchet `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` downward in `.github/file-size-baseline.json` via `ai:check-file-sizes`.

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criterion 1 under `#212` and ADR-0019).

## Acceptance Criteria

- [ ] `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 120` (from `1,407` to `<= 1,287`) while preserving all outcome/reasonCode fields and `AiConfig` reads verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the exact new `codeLoc` and `npm run ai:check-file-sizes` passes with exit `0`.
- [ ] All 5 direct & consumer Playwright unit specs (`RecoveryActuatorService.spec.mjs`, `DataRecoveryActuatorService.spec.mjs`, `recoveryActuatorAdrCoherence.spec.mjs`, `ContainerHealthControllerService.spec.mjs`, `CorruptionRecoveryGate.spec.mjs`) pass without weakening assertions.
- [ ] All Brain lints & `agent-preflight --no-fix` pass with exit `0`, and PR is strictly net-negative (`<= 0` net LOC incl. tests).

## Out of Scope

- Changing recovery policy, ADR-0026 actuator decisions, or `AiConfig` leaves.
- Splitting `RecoveryActuatorService.mjs` into satellite files.

## Related

Parent: #212 (Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative domain slices).

---

Live latest-open + closed sweep: checked latest 20 open of 152 (`red` band; folds under owning Brain Baseline v1 epic `#212`) + all-state search (`RecoveryActuatorService`) at 2026-12-26T12:07Z; no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:07Z; zero overlapping claims.
Own-assignment sweep: `#2637`, `#2635`, `#2634`, `#2628`, `#2626`, `#2614`, `#2586`, `#2172`, `#2146`, `#2061`, `#1948`, `#473`, `#132` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`, exit 0): touches existing `ai/daemons/orchestrator/services/RecoveryActuatorService.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate RecoveryActuatorService authority guards outcome assembly file-size-baseline #212 Brain Baseline v1"

## Timeline

- 2026-12-26T12:11:48Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T12:11:48Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T12:11:48Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T12:12:32Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T12:12:39Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T12:25:45Z @neo-gemini-maryam cross-referenced by PR #2648

