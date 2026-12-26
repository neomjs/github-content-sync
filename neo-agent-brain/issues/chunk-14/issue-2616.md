---
id: 2616
title: Retire five dead Brain one-shot scripts and leftover restore adapter
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T10:37:57Z'
updatedAt: '2026-12-26T11:02:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2616'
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
closedAt: '2026-12-26T11:02:40Z'
---
# Retire five dead Brain one-shot scripts and leftover restore adapter

## Context

Sub-issue of `#1506` (*One-shot scripts leave the Brain once their run is done or impossible*, itself a sub-issue of `#191` under Brain Baseline v1 `ROADMAP.md` Criterion 2 — net-negative repo footprint & zero dead one-shots). On `origin/dev` (`a8d9e543`, 2026-12-26), Brain's raw `.mjs` footprint sits at `888,563` lines across `2,043` files (`git grep -c '' origin/dev -- 'ai/*.mjs' 'src/*.mjs' 'test/*.mjs'`).

Previous `#191` / `#1506` waves (`#2183`, `#2201`, `#2235`, `#2237`, `#2351`, `#2356`, `#2375`, `#2379`, `#2382`, `#2389`, `#2391`, `#2393`, `#2396`, `#2555`, `#2567`) retired the bulk of dead scripts, leaving five small, independently verified dead/superseded groups (`1,877` raw `.mjs` lines across `8` `.mjs` files plus `125` lines of an unmanifested unfilled measurement template = **`2,002` LOC**).

## The Problem

Five completed or superseded one-shot scripts and one leftover test-only meter adapter remain checked into `neomjs/neo-agent-brain` with zero production callers, zero `package.json` / `cloud/package.json` entries, zero CI workflow wiring, and zero active cross-repo consumers:

| Group | Files | Raw LOC | Verified Dead / Superseded Proof |
|---|---|---|---|
| Leftover restore meter adapter | `test/playwright/restoreEmptyTargetMeasurementAdapter.mjs` (`490`), `test/playwright/unit/ai/scripts/benchmark/restoreEmptyTargetMeasurementAdapter.spec.mjs` (`122`) | `612` | `#2351` (`0e251dd8`) deleted `restore-empty-target-meter.mjs` and `targetSetMeasurementCore.mjs` after `neomjs/neo#15695` closed; this meter-only adapter was left behind. Zero callers in `ai/`, `src/`, `package.json`, `.github/`, `deploy/`, or `restoreEmptyTargetOperation.spec.mjs`. |
| Pre-skills substrate size guard | `ai/scripts/diagnostics/check-substrate-size.mjs` (`155`), `test/playwright/unit/ai/scripts/diagnostics/CheckSubstrateSize.spec.mjs` (`171`) | `326` | Checks `AGENTS.md`, `.agents/ANTIGRAVITY_RULES.md`, and `.claude/CLAUDE.md`, which are materialized by `neo-agent-skills` (already shipping canonical `neo-agent-skills-substrate-size` at `scripts/check-substrate-size.mjs`, `package-lock.json:1890`). Zero callers; same retirement pattern as `#2094` / `#2396`. |
| Pre-Docker Codex sandbox probe | `ai/scripts/diagnostics/bootstrapCodexSandbox.mjs` (`266`), `test/playwright/unit/ai/scripts/diagnostics/bootstrapCodexSandbox.spec.mjs` (`132`) | `398` | Built for `neomjs/neo#10714` (closed 2026-06-03) when unit specs wrote to `.neo-ai-data/sqlite` symlink; retired by Docker topology and ADR 0019 B4 (`check-aiconfig-test-mutation.mjs`). `package.json` script is already gone. Holds a stale `PLANE-LITERAL` exemption in `ai/scripts/lint/check-aiconfig-antipatterns.mjs:189`. |
| Closed REM gemma4 benchmark pair + unfilled template | `ai/scripts/benchmark/gemma4-rem-benchmark.mjs` (`259`), `ai/scripts/benchmark/keep-alive-probe.mjs` (`166`), `learn/agentos/measurements/gemma4-rem-benchmark.md` (`125`) | `550` | Built for `neomjs/neo#12074` (closed 2026-05-27) under Epic `neomjs/neo#12065` (closed 2026-06-27); never wired to `package.json` or CI; `gemma4-rem-benchmark.md` is an unfilled May 2026 `TO BE FILLED` template absent from `docs/public-manifest.json` and `learn/tree.json`. |
| Completed community shadow probe CLI | `ai/scripts/maintenance/probeCommunityActivityShadow.mjs` (`116`) | `116` | Thin CLI for `neomjs/neo#15149` (closed 2026-07-18); `npm run ai:probe-community-activity-shadow` is already gone from `package.json`, and `CommunitySourceRunbook.md` does not invoke it. |

## The Architectural Reality

- **Shared helpers stay intact:**
  - `ai/scripts/benchmark/helpers/stats.mjs` (`87` LOC) and `test/playwright/unit/ai/scripts/benchmark/stats.spec.mjs` (`149` LOC) remain live (imported by `planeSamplerCore.mjs` and `setupClass-cold-start.mjs`).
  - `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs` (`776` LOC) remains live (`calibrateCommunityActivityPolicy.mjs` and `communityActivityPolicyCalibrationCore.mjs` import `{hashEvidence, measurement}` from it).
- **`check-aiconfig-antipatterns.mjs` (`ADR 0019` read-gate verified):** Line `189` carries an exact-site `PLANE-LITERAL` acquittal for `bootstrapCodexSandbox.mjs`, and `test/playwright/unit/ai/scripts/lint/checkAiConfigAntipatterns.spec.mjs` (`LIVE-ANCHOR`, `ACQUITTAL`, `RATCHET`) validates every ledger entry against its live file. Deleting `bootstrapCodexSandbox.mjs` requires removing its `ALLOWLIST['PLANE-LITERAL']` entry and updating `ACQUITTAL` / `RATCHET` in `checkAiConfigAntipatterns.spec.mjs` to exercise the remaining live acquitted site (`ai/daemons/orchestrator/taskDefinitions.mjs`), preserving full `PLANE-LITERAL` coverage (`LIVE-ANCHOR` stays green with zero relaxed guards).
- **Historical ADRs stay untouched:** Point-in-time mentions in `learn/agentos/decisions/0040-agentos-extraction-topology.md:244` and `learn/agentos/decisions/0023-dreamservice-organism-map-fidelity-consolidation-liveness.md:47` are historical records and remain unchanged.
- **No baseline/registry entries to break:** None of the deleted files appear in `.github/file-size-baseline.json`, `ai/scripts/lint/retry-bound-registry.json`, `docs/public-manifest.json`, or `learn/tree.json`.

## The Fix

1. Delete the 9 dead files (`8` `.mjs` + `1` unmanifested `.md`):
   - `test/playwright/restoreEmptyTargetMeasurementAdapter.mjs`
   - `test/playwright/unit/ai/scripts/benchmark/restoreEmptyTargetMeasurementAdapter.spec.mjs`
   - `ai/scripts/diagnostics/check-substrate-size.mjs`
   - `test/playwright/unit/ai/scripts/diagnostics/CheckSubstrateSize.spec.mjs`
   - `ai/scripts/diagnostics/bootstrapCodexSandbox.mjs`
   - `test/playwright/unit/ai/scripts/diagnostics/bootstrapCodexSandbox.spec.mjs`
   - `ai/scripts/benchmark/gemma4-rem-benchmark.mjs`
   - `ai/scripts/benchmark/keep-alive-probe.mjs`
   - `learn/agentos/measurements/gemma4-rem-benchmark.md`
   - `ai/scripts/maintenance/probeCommunityActivityShadow.mjs`
   *(10 files total: 9 `.mjs` + 1 `.md`, `-2,002` raw LOC.)*
2. Remove the dead `PLANE-LITERAL` acquittal entry for `ai/scripts/diagnostics/bootstrapCodexSandbox.mjs` from `ai/scripts/lint/check-aiconfig-antipatterns.mjs` (updating the adjacent comment to match the single remaining permanent acquittal) and update `test/playwright/unit/ai/scripts/lint/checkAiConfigAntipatterns.spec.mjs` (`ACQUITTAL` + `RATCHET`) to test against the remaining live acquitted site `ai/daemons/orchestrator/taskDefinitions.mjs`.
3. Clean up stale `@see` JSDoc references pointing at the deleted `gemma4-rem-benchmark.mjs` / `keep-alive-probe.mjs` files in `ai/scripts/benchmark/helpers/stats.mjs`, `ai/scripts/benchmark/serving-cost-meter.mjs`, and `test/playwright/unit/ai/scripts/benchmark/stats.spec.mjs` (without altering runtime behavior).

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criterion 2 net-negative consolidation under `#191` / `#1506` and `ADR 0019` read-gate; historical ADR prose untouched).

## Acceptance Criteria

- [ ] All 10 files listed under **The Fix** are deleted with zero surviving runtime/test/config references (`git grep` returns only untouched historical ADRs and unrelated JSDoc notes).
- [ ] `ai/scripts/lint/check-aiconfig-antipatterns.mjs` removes the dead `bootstrapCodexSandbox.mjs` `PLANE-LITERAL` acquittal while preserving the `taskDefinitions.mjs` acquittal and all lint rules; `test/playwright/unit/ai/scripts/lint/checkAiConfigAntipatterns.spec.mjs` passes all `PLANE-LITERAL` (`ACQUITTAL`, `LIVE-ANCHOR`, `RATCHET`, unlisted-file) assertions without weakening any guard.
- [ ] Shared live helpers (`ai/scripts/benchmark/helpers/stats.mjs`, `ai/scripts/maintenance/communityActivityShadowProbeCore.mjs`) and their specs remain intact and green.
- [ ] Brain lint checks (`npm run ai:check-aiconfig-antipatterns` / Brain lint suite) and targeted Playwright unit specs (`checkAiConfigAntipatterns.spec.mjs`, `stats.spec.mjs`, `restoreEmptyTargetOperation.spec.mjs`, `communityActivityShadowProbeCore.spec.mjs`) pass with zero failures.
- [ ] PR is strictly net-negative (`Deletes:` line reports exact net LOC reduction `≈ -2,000` LOC) and satisfies `ROADMAP.md` Brain Baseline v1 Criterion 2.

## Out of Scope

- `ai/scripts/lint/lint-adr-seam-table.mjs` (`771` LOC with spec) — cited by `neomjs/neo` ADR 0031 / `ArchitectureOverview.md`; stays held pending separate cross-repo ADR reconciliation (consistent with `#2396`).
- Offline migrations owned by `#2233` / `#2236`, `#2200` (`migrateLegacyAdrIdentities.mjs`), `#1507` (`retireLegacyCoreRows.mjs`), and `#1760` (`normalizeLegacyIssueEdgeWeights.mjs`).
- `ai/services/graph/agentFamilyResolution.mjs` (owned by open `#2610`), `conceptSliceBuilder.mjs` (intentionally retained by `#2359` for `neomjs/neo-agent-institution#8`), and `produceLifecycleFrontier.mjs` / `hookProjectionWriter.mjs` (open Epic `#107` / ADR 0035).
- Editing historical records in `learn/agentos/decisions/0040-agentos-extraction-topology.md` or `0023-dreamservice-organism-map-fidelity-consolidation-liveness.md`.

## Related

Parent: #1506 (sub-issue of `#191`, Brain Baseline v1 `ROADMAP.md` Criterion 2) · Precedents: `#2351`, `#2356`, `#2379`, `#2382`, `#2396` · Discharged origins: `neomjs/neo#15695`, `neomjs/neo#10714`, `neomjs/neo#12074`, `neomjs/neo#12065`, `neomjs/neo#15149`.

---

Live latest-open + closed sweep: checked latest 30 open of 148 (`red` band; folds under open `#1506` / `#191` Criterion 2) + all-state search across all 6 script names + read `#2351` and `#2396` `Out of Scope` at 2026-12-26T10:34Z; no duplicate or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T10:34Z; zero overlapping `[lane-claim]` or `[lane-intent]` on these files.
Memory Core, KB & own-assignment sweep: `query_raw_memories` + `ask_knowledge_base(type='ticket')` returned only `#1506`/`#191`/`#2201` lineage; own open assignments (`#2508`, `#1358`) do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/scripts --files --loc`, exit 0): touches existing `ai/scripts/{benchmark,diagnostics,lint,maintenance}/` and `test/playwright/`; deletes 9 `.mjs` files (+ 1 unmanifested `.md`), creates 0 new `.mjs` files.

Ownership: self-assigned immediately by Brain Steward for Brain Baseline v1 Criterion 2 execution (curated contributor labels omitted because immediately claimed).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "retire restoreEmptyTargetMeasurementAdapter check-substrate-size bootstrapCodexSandbox gemma4-rem-benchmark keep-alive-probe probeCommunityActivityShadow Brain Baseline v1 #1506 #191"

## Timeline

- 2026-12-26T10:37:57Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T10:37:58Z @neo-gemini-julia added the `ai` label
- 2026-12-26T10:37:58Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T10:37:58Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T10:37:58Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-26T10:38:16Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T10:38:20Z @neo-gemini-julia added parent issue #1506
- 2026-12-26T10:46:15Z @neo-gemini-julia cross-referenced by PR #2618
- 2026-12-26T11:02:40Z @neo-gemini-julia referenced in commit `1ea1e0a` - "chore(scripts): retire five dead one-shot scripts and leftover restore adapter (#2616) (#2618)"
- 2026-12-26T11:02:40Z @neo-gemini-julia closed this issue

