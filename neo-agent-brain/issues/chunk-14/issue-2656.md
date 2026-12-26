---
id: 2656
title: Deduplicate ContainerHealthDiagnosisService.mjs probe and verdict builders
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T12:41:35Z'
updatedAt: '2026-12-26T14:35:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2656'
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
closedAt: '2026-12-26T14:35:08Z'
---
# Deduplicate ContainerHealthDiagnosisService.mjs probe and verdict builders

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,595` code LOC (`yellow`; `1,095` doc LOC) with zero commits in the last 30 days.

## The Problem

Measured directly on `origin/dev` (`241e1c0c`), `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` contains `~130–145` code LOC of mechanical intra-file duplication across probe inspection, diagnosis-event assembly, evidence-fact builders, and container saturation/verdict helpers — enough to drop the file cleanly out of the `yellow` band (`>= 1,500`) into `over-target` (`< 1,500`) strictly in place.

## The Architectural Reality

- ADR-0019 read-gate satisfied (`0019-aiconfig-reactive-provider-ssot.md`): all `AiConfig` use-site reads stay verbatim.
- Preserve the JSDoc block above `MEMORY_SATURATION_SCOPES` verbatim (`ContainerHealthDiagnosisService.spec.mjs:2318–2405` asserts on it), preserve all public exports and diagnosis event shapes, and add zero `#private` seams blocking subclass overrides.

## The Fix

Refactor `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` strictly in place (zero new files, zero behavior or `AiConfig` changes):
1. Extract cohesive module-internal / `@protected` helpers collapsing repeated evidence-fact assembly, diagnosis-event construction, and probe-verdict boilerplate while preserving exact field presence, ordering, and error reasons.
2. Ratchet `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` below `1,500` code LOC in `.github/file-size-baseline.json` (dropping `yellow -> over-target`).

Decision Record impact: none (aligned with Brain Baseline v1 Criterion 1 under `#212` and ADR-0019).

## Acceptance Criteria

- [ ] `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 115` (from `1,595` to `<= 1,480`, out of `yellow`) while preserving all exports, diagnosis shapes, `MEMORY_SATURATION_SCOPES` JSDoc contract, and ADR-0019 `AiConfig` reads verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the exact new `codeLoc` and `npm run ai:check-file-sizes -- --base origin/dev` exits `0`.
- [ ] All direct & consumer orchestrator Playwright unit specs (`ContainerHealthDiagnosisService.spec.mjs`, `ContainerHealthControllerService.spec.mjs`, `RecoveryActuatorService.spec.mjs`, and any consumer matching `git grep -l ContainerHealthDiagnosisService test/`) pass without weakening assertions.
- [ ] All Brain lints & `agent-preflight --no-fix` exit `0`, and PR is strictly net-negative (`<= 0` net LOC incl. tests).

## Out of Scope

- Changing container health thresholds, saturation ceilings (`#2172`/`#2173`), or splitting `ContainerHealthDiagnosisService.mjs` into satellite files.

## Related

Parent: `#212` (Brain Baseline v1 Criterion 1).

---

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (red band, folds under owning Brain Baseline v1 epic `#212`) + open PRs at 2026-12-26T12:38Z; zero duplicate or overlapping PR found (`TenantRepoSyncService` avoided after Julia's `#2653`).
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:36Z; zero overlapping claims.
MC rationale sweep: `query_raw_memories` (5 hits) checked at 2026-12-26T12:38Z.
Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`, exit 0): touches existing `ai/daemons/orchestrator/services/ContainerHealthDiagnosisService.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate ContainerHealthDiagnosisService probe verdict builders file-size-baseline #212"

## Timeline

- 2026-12-26T12:58:01Z @neo-gemini-maryam cross-referenced by PR #2658

