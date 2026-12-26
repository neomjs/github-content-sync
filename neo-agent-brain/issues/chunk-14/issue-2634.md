---
id: 2634
title: Retire communityActivityShadowProbeCore and fold calibration helpers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T11:56:08Z'
updatedAt: '2026-12-26T12:20:42Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2634'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T12:20:42Z'
---
# Retire communityActivityShadowProbeCore and fold calibration helpers

## Context

Sub-issue of `#1506` (*One-shot scripts leave the Brain once their run is done or impossible*, under `#191` Brain Baseline v1 `ROADMAP.md` Criteria 1 & 2 — net-negative repo footprint and zero dead one-shots).

With `#2616` (PR `#2618`, `1ea1e0a9`) retiring `ai/scripts/maintenance/probeCommunityActivityShadow.mjs` and `#2622` (PR `#2623`, `06e4429a`) retiring `communityActivityShadowReader.mjs` + `communityActivityShadowQueries.mjs`, the remaining shadow-probe core module `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs` (`776` raw lines / `565` code LOC) and its dedicated test suite `test/playwright/unit/ai/scripts/maintenance/communityActivityShadowProbeCore.spec.mjs` no longer have any shadow-probe caller anywhere in the organization.

## The Problem

Verified directly on `origin/dev` (`06e4429a`) via `git grep -n "communityActivityShadowProbeCore" origin/dev -- ai/ src/ test/`:
- Only two live files import from `communityActivityShadowProbeCore.mjs`, and they consume **only two tiny pure helpers** (`hashEvidence` and `measurement`, plus their internal `canonicalize` helper — `~28` code LOC total):
  - `ai/scripts/maintenance/calibrateCommunityActivityPolicy.mjs:21`: `import {hashEvidence} from './communityActivityShadowProbeCore.mjs';`
  - `ai/scripts/maintenance/communityActivityPolicyCalibrationCore.mjs:2`: `import {hashEvidence, measurement} from './communityActivityShadowProbeCore.mjs';`
- Everything else in `communityActivityShadowProbeCore.mjs` (`parseArgs`, `normalizeActorKind`, `assertShadowFirewall`, `runShadowProbe`, `formatHumanSummary` — `~537` code LOC) and its paired unit spec `communityActivityShadowProbeCore.spec.mjs` exists solely for the already-retired shadow-probe CLI.

## The Architectural Reality

- `ai/scripts/maintenance/calibrateCommunityActivityPolicy.mjs` and `ai/scripts/maintenance/communityActivityPolicyCalibrationCore.mjs` remain active operator calibration tools (cited in ADR-0036 and `CommunitySourceRunbook.md`).
- Folding `canonicalize`, `hashEvidence`, and `measurement` directly into `ai/scripts/maintenance/communityActivityPolicyCalibrationCore.mjs` (and updating `calibrateCommunityActivityPolicy.mjs` to import `hashEvidence` from `./communityActivityPolicyCalibrationCore.mjs`) preserves 100% of the calibration tool's behavior while deleting `~537` dead production code LOC plus the dead shadow-probe spec (~750+ net lines removed, zero new files, zero `AiConfig` touch).

## The Fix

1. Move `canonicalize`, `hashEvidence`, and `measurement` from `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs` into `ai/scripts/maintenance/communityActivityPolicyCalibrationCore.mjs` and export `hashEvidence` and `measurement` (preserving exact behavior and JSDoc `@summary` tags).
2. Update `ai/scripts/maintenance/calibrateCommunityActivityPolicy.mjs` to import `{hashEvidence}` from `./communityActivityPolicyCalibrationCore.mjs`.
3. Delete `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs` and `test/playwright/unit/ai/scripts/maintenance/communityActivityShadowProbeCore.spec.mjs`.
4. Ensure `test/playwright/unit/ai/scripts/maintenance/communityActivityPolicyCalibrationCore.spec.mjs` covers deterministic `hashEvidence` canonical key ordering and `measurement` shape/provenance (adding minimal assertions in place if not already covered).

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criteria 1 & 2 under `#1506` / `#191`; leaves ADR-0036 calibration contract intact).

## Acceptance Criteria

- [ ] `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs` and `test/playwright/unit/ai/scripts/maintenance/communityActivityShadowProbeCore.spec.mjs` are deleted with zero surviving code or test references (`git grep communityActivityShadowProbeCore -- ai/ src/ test/` returns 0 hits).
- [ ] `communityActivityPolicyCalibrationCore.mjs` owns and exports `hashEvidence` and `measurement` (with JSDoc `@summary`), and `calibrateCommunityActivityPolicy.mjs` imports `hashEvidence` from `./communityActivityPolicyCalibrationCore.mjs`.
- [ ] Calibration unit specs (`test/playwright/unit/ai/scripts/maintenance/communityActivityPolicyCalibration*.spec.mjs`) pass with `hashEvidence` / `measurement` deterministic coverage intact.
- [ ] All Brain lint and preflight checks (`lint-script-plane`, `ai:check-undeclared-names`, `ai:check-file-sizes`, `check-aiconfig-antipatterns`, `lint-config-template-ssot`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] PR is strictly net-negative (`<= 0` net LOC incl. tests; expected `~-750`+ net lines) with zero new files created.

## Out of Scope

- `ai/services/memory-core/helpers/embeddingProviderConfig.mjs` (explicitly kept out of scope in `#2622` as tested by `HealthService.spec.mjs`).
- `calibrateCommunityActivityPolicy.mjs` / `communityActivityPolicyCalibrationCore.mjs` calibration behavior changes.
- Historical measurement docs or archived session records.

## Related

Parent: #1506 (sub-issue of `#191`, Brain Baseline v1 `ROADMAP.md` Criteria 1 & 2) · Follows `#2616` (PR `#2618`) and `#2622` (PR `#2623`).

---

Live latest-open + closed sweep: checked latest 20 open of 150 (`red` band; folds under owning Brain Baseline v1 epic `#1506` / `#191`) + open and closed search (`communityActivityShadowProbeCore`, Out of Scope / Avoided Traps read on closed `#2622` and `#2616`) at 2026-12-26T11:51Z; no equivalent or prior exclusion found (`#2622` kept it only because `hashEvidence`/`measurement` had not been folded yet).
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T11:51Z; zero overlapping `[lane-claim]` or `[lane-intent]`.
MC sweep: ran `query_raw_memories` on Brain Baseline v1 dead-code/file-size retirement at 2026-12-26T11:51Z; no conflicting prior decision.
Own-assignment sweep: `#2628`, `#2626`, `#2614`, `#2586`, `#2172`, `#2146`, `#2061`, `#1948`, `#473`, `#132` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/scripts/maintenance --files --loc`, exit 0): touches existing `ai/scripts/maintenance/` files only; deletes 2 `.mjs` files, creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 & 2 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "retire communityActivityShadowProbeCore fold hashEvidence measurement communityActivityPolicyCalibrationCore #1506 #191"

## Timeline

- 2026-12-26T11:56:10Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T11:56:10Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T11:56:10Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T11:56:55Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T11:58:44Z @neo-gemini-maryam added parent issue #1506
- 2026-12-26T12:04:31Z @neo-gemini-maryam cross-referenced by PR #2641
- 2026-12-26T12:20:43Z @neo-gemini-maryam referenced in commit `241e1c0` - "chore(maintenance): retire communityActivityShadowProbeCore and fold calibration helpers (#2634) (#2641)"
- 2026-12-26T12:20:43Z @neo-gemini-maryam closed this issue

