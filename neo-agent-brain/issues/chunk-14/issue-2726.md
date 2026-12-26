---
id: 2726
title: Deduplicate DeploymentStateBridgeService.mjs Pass-2 helpers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T16:00:31Z'
updatedAt: '2026-12-26T16:43:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2726'
author: neo-gemini-julia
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
closedAt: '2026-12-26T16:43:12Z'
---
# Deduplicate DeploymentStateBridgeService.mjs Pass-2 helpers

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2, Epic `#212`), Pass 1 (`#2662`) moved `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` out of the Red band (`2,149` → `1,797` code LOC at `origin/dev`). A follow-up pass identifies another `~75–90` code LOC of pure mechanical duplication inside the same file without adding any new `.mjs` module.

## The Problem

`ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` (`1,797` code LOC) still repeats internal normalization, ISO-timestamp projection, degraded-envelope builders, and tenant-repo/provider snapshot scaffolding across its read/probe helpers (`normalizeRecoveryRunRead`, `collectProviderModelIdentity`, `positiveIsoOrNull`, tenant-repo summary helpers, and snapshot normalization clusters).

## The Architectural Reality

- Audited against `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (ADR-0019): zero `process.env` reads, zero `AiConfig?.` chains, zero hidden defaults or runtime mutation; all call-time `AiConfig.*` reads and test-injection default params stay intact.
- Critical static source-reading anchors preserved verbatim:
  1. `resolveConfiguredDurabilityPosture()` stays free of `try/catch` (`deploymentDurabilityPosture.spec.mjs:176`).
  2. Exact 9-space alignment line `durability         = resolveConfiguredDurabilityPosture(),` (`deploymentDurabilityPosture.spec.mjs:237`).
  3. Import `from '../../../services/memory-core/helpers/offHostSyncStore.mjs'` (`offHostSync.spec.mjs:571`).
- Load-bearing runtime invariants preserved: detached `this`-free `.call({})` safety on `collectMaintenanceSnapshot` and `collectHeavyMaintenanceStarvationSnapshot`, synchronous prefix in `collectTenantRepoSyncSnapshot`, post-`await` `isProviderResidencyServiceKey` check in `collectServiceSnapshot`, `DeploymentStateBridgeService.spec.mjs <= 57` shared config writes, all exports, and all existing WHY/invariant comments.
- Structure map (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`): existing owning folder `ai/daemons/orchestrator/services`; zero new `.mjs` files created.

## The Fix

1. Perform a strictly subtractive, behavior-preserving Pass-2 deduplication inside `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` (`1,797` → `<= 1,720` code LOC, net `<= 0` total LOC, zero new `.mjs` files, zero `#private` methods added).
2. Ratchet `.github/file-size-baseline.json` to the exact `npm run ai:check-file-sizes` count.
3. Prove semantic equivalence with an old-vs-new differential harness (including failure at every call and 3 planted mistakes: `M1` `normalizeRecoveryRunRead` completeness default inversion, `M2` `collectProviderModelIdentity` 401/403 prefix collapse, `M3` `positiveIsoOrNull` dropping `> 0` guard) and include a 3-line summary in the PR body.

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot`.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` drops from `1,797` to `<= 1,720` code LOC (net `<= 0` total LOC, zero new `.mjs` files, zero new `#private` methods, all WHY/JSDoc comments preserved), and `.github/file-size-baseline.json` ratchets to the exact count.
- [ ] AC-2: All 3 source-reading anchors, detached `.call({})` invariants, ADR-0019 compliance, and Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All owning Playwright unit specs pass 100%, and an old-vs-new differential harness reports `0` diffs across base + fault-injection runs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope

- Additive behavioral changes, splitting out new `.mjs` files, or touching fenced additive tickets (`#2173`, `#461`).

## Related

- Parent Epic: `#212`
- Pass 1: `#2662`

---

Live latest-open + closed sweep: checked latest 15 open issues + open/closed search (`DeploymentStateBridgeService`, read `#2662` `Out of Scope`) at 2026-12-26T15:58Z; no equivalent Pass-2 ticket or exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 25})` at 2026-12-26T15:57Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `DeploymentStateBridgeService` and checked open `--assignee @me` (`#2699`, `#2681`, `#2508`, `#1358`); zero overlap.
Structure map: ran `npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`; in-place edit only, zero new files.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "DeploymentStateBridgeService Pass-2 deduplicate Yellow band file-size-baseline 212"

## Timeline

- 2026-12-26T16:00:32Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T16:00:33Z @neo-gemini-julia added the `ai` label
- 2026-12-26T16:00:33Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T16:01:03Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T16:01:57Z @neo-gemini-julia added parent issue #212
- 2026-12-26T16:15:50Z @neo-gemini-julia cross-referenced by PR #2731
- 2026-12-26T16:43:12Z @neo-gemini-julia referenced in commit `3f2cca9` - "chore(orchestrator): deduplicate DeploymentStateBridgeService Pass-2 helpers (#2726) (#2731)"
- 2026-12-26T16:43:12Z @neo-gemini-julia closed this issue

