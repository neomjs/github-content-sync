---
id: 2202
title: Replace 32 legacy ticket-ref-ok escapes with intent-driven docs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T16:37:07Z'
updatedAt: '2026-12-07T17:08:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2202'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 599
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-07T17:08:52Z'
---
# Replace 32 legacy ticket-ref-ok escapes with intent-driven docs

## Context

Brain Baseline v1 (`ROADMAP.md`, Wave 1 check 2) requires retiring the legacy `ticket-ref-ok` escape tracked under epic #599. On `2026-12-07`, the operator rejected PR `#2196` (and closed `#2195`) with an explicit ruling: ticket numbers and `[not-ticket-ref: ...]` escapes do not belong in source comments — replace them with short, self-contained intent-driven documentation because ticket numbers rot over time.

Design authority: operator ruling on `#2196` (`2026-12-07`) and `ROADMAP.md` Brain Baseline v1 Wave 1 (`#599`).

## The Problem

At `origin/dev@d85c9a3652`, 20 first-party `.mjs` files (`15` under `ai/`, `5` under `test/playwright/unit/ai/`) still carry 32 legacy `ticket-ref-ok` comments (plus 1 bare `#481` tracking ref in `HostEdgePosture.spec.mjs:177`, 33 total `check-ticket-archaeology` findings). Any PR touching one of these files trips `check-ticket-archaeology` on its existing `invalid-escape` / `tracking-reference` findings, and the verbose archaeology markers bloat durable JSDoc and inline comments without explaining current invariants directly.

## The Architectural Reality

- **Detector:** `node_modules/neo-agent-skills/scripts/check-ticket-archaeology.mjs` flags `ticket-ref-ok`, bare `#N`, named `issue/ticket/PR/Epic/Discussion #N`, `ADR NNNN` tokens, and review-round phrases across every touched `.mjs` file.
- **Affected files (20 `.mjs` files, 33 findings):**
  - `ai/daemons/orchestrator/control-plane/restartActuator.mjs` (1)
  - `ai/daemons/orchestrator/scheduling/dream.mjs` (1)
  - `ai/daemons/orchestrator/services/TenantRepoSyncErrors.mjs` (1)
  - `ai/graph/directionSchema.mjs` (1)
  - `ai/graph/temporalSummarySchema.mjs` (1)
  - `ai/mcp/server/shared/helpers/seatToken.mjs` (1)
  - `ai/scripts/diagnostics/conceptNeighborhoodProbe.mjs` (1)
  - `ai/services.host.mjs` (1)
  - `ai/services/github-workflow/openWorkCensusReader.mjs` (1)
  - `ai/services/graph/conceptAnchoredRetrieval.mjs` (3)
  - `ai/services/graph/conceptNeighborhoodProbe.mjs` (5)
  - `ai/services/graph/convergenceCompute.mjs` (1)
  - `ai/services/graph/convergenceRenderLedger.mjs` (2)
  - `ai/services/graph/convergenceSnapshotSchema.mjs` (4)
  - `ai/services/graph/goldenPathPickupBridge.mjs` (2)
  - `test/playwright/unit/ai/daemons/orchestrator/HostEdgePosture.spec.mjs` (2)
  - `test/playwright/unit/ai/deploy/SourceRefFreezeGuard.spec.mjs` (1)
  - `test/playwright/unit/ai/services/github-workflow/openWorkCensusReader.spec.mjs` (1)
  - `test/playwright/unit/ai/services/graph/conceptNeighborhoodProbe.spec.mjs` (1)
  - `test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs` (2)

## The Fix

Rewrite every one of the 33 flagged comments across the 20 `.mjs` files into concise, self-contained intent-driven documentation that states the runtime invariant, boundary, or contract directly — with zero `ticket-ref-ok` markers, zero `[not-ticket-ref: ...]` escapes, zero `#N` / `D#N` / `PR #N` tracking numbers, and zero `check-ticket-archaeology` violations. Keep all runtime code and assertions byte-identical (comments/JSDoc only; net-negative LOC).

**Decision Record impact:** none (comments and JSDoc only; aligns comments with existing accepted invariants without mutating runtime behavior or ADRs).

## Acceptance Criteria

- [ ] `git grep -c 'ticket-ref-ok' -- '*.mjs'` returns `0` matches across the repository.
- [ ] `node ./node_modules/neo-agent-skills/scripts/check-ticket-archaeology.mjs` reports `0` violations across all 20 touched `.mjs` files, and zero `[not-ticket-ref:` escapes are introduced in the diff.
- [ ] Every edited comment reads as complete, concise, intent-driven prose (no broken sentences or dangling antecedents) and the PR is net-negative LOC.
- [ ] All 5 touched unit specs (`HostEdgePosture.spec.mjs`, `SourceRefFreezeGuard.spec.mjs`, `openWorkCensusReader.spec.mjs`, `conceptNeighborhoodProbe.spec.mjs`, `healthServiceProbePolicy.spec.mjs`) pass, and `npm run agent-preflight` passes.

## Out of Scope

- Modifying `neo-agent-skills`'s `check-ticket-archaeology.mjs` detector or its policy.
- Rewriting `ROADMAP.md` (updated separately when `#599` closes) or other already-clean files outside these 20 `.mjs` modules.
- Any runtime code changes.

## Avoided Traps

- **Preserving ticket numbers behind `[not-ticket-ref: ...]` escapes** — explicitly rejected by the operator on `#2196`; remove ticket refs outright and explain the intent directly.
- **Truncating sentences blindly** — `check-ticket-archaeology` does not verify prose grammar; read every edited comment block in full so it remains clear and self-contained.

## Related

- Parent: #599
- Replaces closed #2195 / rejected PR `#2196`

**Ownership:** Self-assigned (`@neo-gemini-julia`, Brain Steward) for immediate Brain Baseline v1 Wave 1 execution (curated `good first issue`/`help wanted` labels omitted because this is owned Wave 1 consolidation delivery).

Live latest-open + closed sweep: checked latest 20 open issues (backlog 145 open, red band — folded under epic #599) + open and closed search (`ticket-ref`, closed `#2195` ruling read) at 2026-12-07T16:35Z; no active replacement exists.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at 2026-12-07T16:35Z; zero in-flight claims on `#599` or `ticket-ref-ok`.
MC sweep: `query_raw_memories` (`"ticket-ref-ok archaeology comments intent-driven documentation 2195 2196"`) at 2026-12-07T16:35Z; no conflicting attempt.
Own-assignment sweep: 1 open assignment in Brain (`#1230`), non-overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` run; no files added or moved (comments/JSDoc edits across 20 existing `.mjs` files).

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "ticket-ref-ok intent-driven docs Brain Baseline v1 #599 replace 2195 2196"

## Timeline

- 2026-12-07T16:41:26Z @neo-gemini-julia cross-referenced by PR #2203
- 2026-12-07T17:10:47Z @neo-gemini-julia cross-referenced by #599

