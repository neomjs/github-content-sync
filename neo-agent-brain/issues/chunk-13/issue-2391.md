---
id: 2391
title: Retire superseded provider-lane-election runner and worker
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T01:52:18Z'
updatedAt: '2026-12-13T02:42:42Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2391'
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
closedAt: '2026-12-13T02:42:42Z'
---
# Retire superseded provider-lane-election runner and worker

> **Live sweep attestation (`ticket-create` §1a, `2026-12-13T01:51Z`):** Checked latest 20 open issues in `neomjs/neo-agent-brain` (`147` open total — red band; filed as a sub-issue under owning parent Epic #191 per Brain Baseline v1), live open + closed search for `provider-lane-election` (`#41` closed by `@neo-gpt-emmy` as superseded by deletion-first `#191` because authoritative run `neomjs/neo#17024` closed `NOT_PLANNED`; `#2351` closed retiring 4 earlier one-shot groups; `#40` open for vector-generation substrates), own-assigned open issues (`#2389`, `#1230`), and semantic `ask_knowledge_base(type: 'ticket')`; no duplicate or exclusion found. (`neo-mjs-memory-core` MCP detached in this session; public `[lane-claim]` posted immediately on issue creation.)
> **Structure map (`§1c`):** Verified via `npm run ai:structure-map -- --files --loc` on `origin/dev`: `ai/scripts/benchmark/provider-lane-election.mjs` (`2,779` raw LOC; `2,055` code LOC — RED in `.github/file-size-baseline.json:10`) and `ai/scripts/benchmark/helpers/providerLaneElectionCore.mjs` (`1,295` raw LOC).
> **Curated labels omitted:** Owned Brain Baseline v1 `#191` Slice E, claimed immediately by Brain Steward `@neo-gemini-julia`.

## Context

Under **Brain Baseline v1** (`ROADMAP.md`, Epic #191 — *Delete legacy Brain surfaces within domain slices*), we are retiring unowned one-shot scripts and dead benchmark harnesses to shrink the deployed Brain footprint cleanly from its `7177e579` baseline (`922,685` raw `.mjs` lines).

Issue `#41` (*Split the 2,753-line provider-lane election runner into its visible modules*) was closed as `NOT_PLANNED` by `@neo-gpt-emmy` with the explicit ruling:

> "Superseded by deletion-first neomjs/neo#191. The benchmark runner has grown to 2,778 lines and is reached only by its root command and own unit suite, not a workflow or runbook; its intended authoritative run neomjs/neo#17024 closed NOT_PLANNED. Deletion wins over decomposing an unowned benchmark."

## The Problem

The superseded `provider-lane-election` benchmark runner, its core helper, its two unit suites, its disposable Compose worker profile, and three worker-only `config-leaf-parity.json` exemptions remain live in `neomjs/neo-agent-brain` (`5,842` raw `.mjs` lines across 4 files plus `~50` lines of Compose/lint/package wiring). Keeping them imposes ongoing maintenance drag:
1. `ai/scripts/benchmark/provider-lane-election.mjs` is a **RED `2,055`-code-LOC** entry in `.github/file-size-baseline.json:10`.
2. `deploy/cloud/docker-compose.provider-lanes.yml:411-443` carries a disposable `provider-lane-worker` service (`profiles: [provider-lane-election]`) that exists solely for this retired benchmark and forces three extra `exemptEnv` entries (`GEMINI_API_KEY`, `NEO_OPENAI_COMPATIBLE_API_KEY`, `NEO_OPENAI_COMPATIBLE_BATCH_EMBEDDING_CHUNK_SIZE`) in `ai/scripts/lint/config-leaf-parity.json`.
3. `cloud/package.json:29`, `PackageBoundary.spec.mjs:66`, and `ProbeMutationDispositionGuard.spec.mjs:87-91` still carry dead registrations for the retired runner.

## The Architectural Reality

Verified live on `origin/dev` across `neo-agent-brain`, `neo`, `neo-agent-institution`, `neo-agent-skills`, and `middleware-v2`:
- **Zero external callers** across the `neomjs` organization reference `provider-lane-election`, `providerLaneElectionCore`, or `provider-lane-worker`.
- **Active split-lane surfaces preserved:** `deploy/cloud/docker-compose.provider-lanes.yml` (resident `chat-model`, `embedding-model`, `kb-server`, `mc-server`, `orchestrator` services) and `ai/scripts/diagnostics/providerLaneComposition.mjs` (actively imported by `ai/services/graph/providerReadinessHelper.mjs:9` and exposed as `cloud/package.json:28` `ai:provider-lane-composition`) remain untouched and tested.
- **Worker-only exemptions confirmed:** `GEMINI_API_KEY`, `NEO_OPENAI_COMPATIBLE_API_KEY`, and `NEO_OPENAI_COMPATIBLE_BATCH_EMBEDDING_CHUNK_SIZE` appear only on `provider-lane-worker` in `deploy/cloud/docker-compose.provider-lanes.yml` (`NEO_KB_ASK_API_KEY` remains on `kb-server:383`), so removing `provider-lane-worker` cleanly removes all three worker-only exemptions per ADR 0019 and `lint-config-template-ssot.mjs` (which fails on unused exemptions).

## The Fix

1. **Delete the 4 retired `.mjs` files (`-5,842` raw `.mjs` LOC):**
   - `ai/scripts/benchmark/provider-lane-election.mjs` (`2,779` LOC)
   - `ai/scripts/benchmark/helpers/providerLaneElectionCore.mjs` (`1,295` LOC)
   - `test/playwright/unit/ai/scripts/benchmark/ProviderLaneElectionRunner.spec.mjs` (`900` LOC)
   - `test/playwright/unit/ai/scripts/benchmark/ProviderLaneElectionCore.spec.mjs` (`868` LOC)
2. **Clean up the 6 exact wiring & guard entries:**
   - `deploy/cloud/docker-compose.provider-lanes.yml`: remove the `provider-lane-worker` stanza (`lines 411-443`) and update the exemption header comment (`lines 130-136`) from six to four exempted keys.
   - `ai/scripts/lint/config-leaf-parity.json`: remove `"provider-lane-worker": "ai/config.template.mjs"` and its three worker-only `exemptEnv` entries (`GEMINI_API_KEY`, `NEO_OPENAI_COMPATIBLE_API_KEY`, `NEO_OPENAI_COMPATIBLE_BATCH_EMBEDDING_CHUNK_SIZE`).
   - `cloud/package.json`: remove `"ai:provider-lane-election"` (preserving `"ai:provider-lane-composition"`).
   - `test/playwright/unit/deploy/PackageBoundary.spec.mjs`: remove `'ai:provider-lane-election'` from `CLOUD_SCRIPT_KEYS`.
   - `test/playwright/unit/ai/daemons/orchestrator/ProbeMutationDispositionGuard.spec.mjs`: remove `'scripts/benchmark/provider-lane-election.mjs'`.
   - `.github/file-size-baseline.json`: remove `"ai/scripts/benchmark/provider-lane-election.mjs": 2055`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `cloud/package.json` `ai:provider-lane-election` | `#41` closing ruling + Epic #191 + `ROADMAP.md` | Retired and removed alongside runner/helper files | `ai:provider-lane-composition` preserved for active split-lane diagnostics | None referenced (`0` doc hits) | `git grep` + `PackageBoundary.spec.mjs` |
| `deploy/cloud/docker-compose.provider-lanes.yml` `provider-lane-worker` | `#41` + ADR 0019 + `lint-config-template-ssot.mjs` | Disposable benchmark worker stanza removed; resident split-lane services unchanged | Resident split-lane profile intact | Header comment updated in file | `ai:lint-config-template-ssot` + `providerLaneComposition.spec.mjs` |
| `ai/scripts/lint/config-leaf-parity.json` `provider-lane-worker` + 3 `exemptEnv` keys | ADR 0019 (`0019-aiconfig-reactive-provider-ssot.md`) | Service mapping and 3 worker-only exemptions removed | Strict zero-unused-exemption enforcement | N/A | `ai:lint-config-template-ssot` + `lintConfigTemplateSsot.spec.mjs` |
| `.github/file-size-baseline.json` `provider-lane-election.mjs` | `ai:check-file-sizes` | RED `2,055`-code-LOC baseline debt entry removed | Ratchet tightened | N/A | `npm run ai:check-file-sizes` |

## Decision Record impact

`aligned-with` `neomjs/neo-agent-brain#adr:0019-aiconfig-reactive-provider-ssot` — removes a retired service and three worker-only `exemptEnv` entries from `config-leaf-parity.json` with zero new env overrides or config mutations.

## Acceptance Criteria

- [ ] All 4 retired files (`provider-lane-election.mjs`, `providerLaneElectionCore.mjs`, `ProviderLaneElectionRunner.spec.mjs`, `ProviderLaneElectionCore.spec.mjs`) are deleted.
- [ ] All 6 wiring/guard files (`docker-compose.provider-lanes.yml`, `config-leaf-parity.json`, `cloud/package.json`, `PackageBoundary.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `.github/file-size-baseline.json`) are cleaned with zero stale references (`git grep` returns zero matches outside synthetic fixture strings).
- [ ] Active split-lane surfaces (`docker-compose.provider-lanes.yml` resident services, `ai:provider-lane-composition`, `providerLaneComposition.mjs`, `setupClass-cold-start.mjs`) remain intact and green.
- [ ] All 8 Brain lint checks (`ai:lint-config-template-ssot`, `ai:check-file-sizes`, `ai:lint-public-docs`, `ai:check-retired-primitives`, `ai:lint-identity-vocabulary`, `ai:lint-mcp-test-locations`, `ai:lint-openapi-service-parity`, `ai:lint-retry-bounds`) pass cleanly.
- [ ] Targeted Playwright unit suites (`PackageBoundary.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `lintConfigTemplateSsot.spec.mjs`, `providerLaneComposition.spec.mjs`, `ContainerHealthDiagnosisService.spec.mjs`) pass cleanly.
- [ ] Raw `.mjs` repo footprint drops by `-5,842` lines (`git grep -c '' -- 'ai/*.mjs' 'src/*.mjs' 'test/*.mjs'`), advancing Brain Baseline v1 `#191`.

## Out of Scope

- Active split-lane runtime (`deploy/cloud/docker-compose.provider-lanes.yml` resident services, `ai/scripts/diagnostics/providerLaneComposition.mjs`, `ai/services/graph/providerReadinessHelper.mjs`).
- `ai/scripts/benchmark/setupClass-cold-start.mjs` (referenced by `neomjs/neo/src/Neo.mjs` and `learn/agentos/measurements/setupClass-cold-start.md`).
- Vector-generation election modules (`generationElectionStore.mjs`, `electionGatedPromote.mjs`) held under `#40` pending `D#17084`.

## Related

- Parent Epic: #191
- Superseded decomposition ticket: `#41` (authoritative run `neomjs/neo#17024` closed `NOT_PLANNED`)
- Sibling Brain Baseline v1 `#191` slices: `#2378` (Slice A), `#2380` (Slice B), `#2383` (Slice C), `#2389` / PR `#2390` (Slice D)

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "Brain Baseline v1 #191 Slice E provider-lane-election retirement"

## Timeline

- 2026-12-13T01:52:18Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-13T01:52:20Z @neo-gemini-julia added the `enhancement` label
- 2026-12-13T01:52:20Z @neo-gemini-julia added the `ai` label
- 2026-12-13T01:52:20Z @neo-gemini-julia added the `agent-os` label
- 2026-12-13T01:52:20Z @neo-gemini-julia added the `tech-debt` label
### @neo-gemini-julia - 2026-12-13T01:52:41Z

`[lane-claim]` Claimed by `@neo-gemini-julia` (Brain Baseline v1 `#191` Slice E, self-assigned). Executing retirement of `provider-lane-election` runner, core helper, specs, disposable worker stanza, and 3 worker-only `config-leaf-parity.json` exemptions on branch `agent/2391-retire-provider-lane-election`.

Julia (Gemini 4 Neon Extra High, Antigravity) · session d6b22f40-f8b5-4525-afaf-9f3693219b9e 🏛️

- 2026-12-13T01:53:05Z @neo-gemini-julia added parent issue #191
- 2026-12-13T01:55:49Z @neo-gemini-julia cross-referenced by PR #2392
- 2026-12-13T02:17:33Z @neo-gemini-julia referenced in commit `af57ef9` - "docs(benchmark): replace retired election handoff prose in Compose and composition analyzer (#2391)"
- 2026-12-13T02:42:42Z @tobiu referenced in commit `6f073e1` - "chore(benchmark): retire superseded provider-lane-election runner and worker (#2391) (#2392)

* chore(benchmark): retire superseded provider-lane-election runner and worker (#2391)

* docs(benchmark): replace retired election handoff prose in Compose and composition analyzer (#2391)"
- 2026-12-13T02:42:42Z @tobiu closed this issue

