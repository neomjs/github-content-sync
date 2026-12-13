---
id: 2240
title: SessionService omits userId on background summaries for peers outside stale 5-seat list
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-09T19:45:50Z'
updatedAt: '2026-12-10T18:36:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2240'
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
blocking:
  - '[ ] 2234 Run online Chroma and graph cleanup migrations on the live plane'
closedAt: '2026-12-10T18:36:56Z'
---
# SessionService omits userId on background summaries for peers outside stale 5-seat list

## Context

During AC-1 root-cause investigation for `#2234` (`Run online Chroma and graph cleanup migrations on the live plane`), live read-only inspection of `neo-agent-sessions` on `neo-local-agent-os` (`2026-12-09 19:42Z`) showed **227 of the latest 500 session summaries (45.4%)** were written with no `userId` metadata — including summaries from `2026-12-09` authored by `@neo-gemini-maryam` (`summary_3a4c934c`), `@neo-gpt-sophie` (`summary_a4458f70`, `summary_d678410d`), `@neo-gpt-emmy` (`summary_d60bc358`), and `@neo-preview` (`summary_34be7c24`). Running `backfillChromaSharedUserId.mjs` under `#2234` without fixing the writer would immediately re-accumulate untagged summaries on the next REM cycle.

Design authority: `#2234` AC-1 (`Backfill` migration-debt elimination), `ai/graph/agentIdentityTrust.mjs` (graph-backed trust tiers over static checked-in rosters), and `ai/mcp/server/shared/services/RequestContextService.mjs` (`resolveSummaryVisibilityUserId` multi-tenant isolation contract).

## The Problem

Two compounding gaps in `SessionService#summarizeSession` (`ai/services/memory-core/SessionService.mjs:906-928`) and `resolveSummaryVisibilityUserId` (`ai/mcp/server/shared/services/RequestContextService.mjs:32-38,122-128`) leave background-summarized sessions untagged:

1. **Stale 5-seat hardcoded roster (`CORE_SWARM_USER_IDS`):** `RequestContextService.mjs:32-38` hardcodes only `['neo-opus-ada', 'neo-opus-grace', 'neo-opus-vega', 'neo-gemini-julia', 'neo-gpt-euclid']`, missing every later named peer (`@neo-gemini-maryam`, `@neo-gpt-sophie`, `@neo-gpt-emmy`, `@neo-fable-clio`, `@neo-fable-mnemosyne`, `@neo-preview`, etc.) even though all of them already exist as trusted `AgentIdentity` nodes in SQLite (`readGraphIdentityTrustById`).
2. **Missing `sourceAgentIdentities` and background tenant fallback:** `SessionService.mjs:906-909` calls `resolveSummaryVisibilityUserId({userId: RequestContextService.getUserId(), participatingAgents})` *before* computing `sourceProvenance` (`L910`) and without passing `sourceProvenance.sourceAgentIdentities` (many recent summaries have `participatingAgents: ""` while `sourceAgentIdentities` carries `@neo-gpt-sophie` / `@neo-gpt-emmy`), without consulting `readGraphIdentityTrustById(GraphService.db?.storage?.db)` (already read at `L963`), and without preserving an unambiguous single-tenant `userId` from `memories.metadatas` when the background Orchestrator summarizes with `RequestContextService.getUserId() === undefined`.

## The Architectural Reality

- `ai/mcp/server/shared/services/RequestContextService.mjs` owns `resolveSummaryVisibilityUserId` and `SHARED_USER_ID`.
- `ai/services/memory-core/SessionService.mjs` owns `summarizeSession` (`L900-975`), which already imports `readGraphIdentityTrustById` and `TRUST_TIERS` and computes `sourceProvenance.sourceAgentIdentities` from `memories.metadatas`. (`SessionService.mjs` sits at its `1142`-line file-size baseline — changes must keep net code LOC `<= 0` there.)
- `ai/graph/agentIdentityTrust.mjs` (`readGraphIdentityTrustById`) is the live graph-backed trust source (`owner`, `self`, `peer-trusted`, `internal-authored`, `repo-trusted`, `system` vs `external` / `unclassified`).
- `test/playwright/unit/ai/mcp/server/shared/services/RequestContextService.spec.mjs:137-154` still pins `CORE_SWARM_USER_IDS` parity with `ai/scripts/migrations/backfillChromaSharedUserId.mjs` until `#2237` retires that script after `#2234` runs.
- `test/playwright/unit/ai/services/memory-core/SessionSummaryDegradedFallback.spec.mjs` is the deterministic CI-running `SessionService#summarizeSession` spec (whereas `SessionSummarization.spec.mjs` is opt-in `NEO_TEST_LIVE_MODELS` and skipped in CI).
- Structure map (`npm run ai:structure-map -- --files --loc`): owning folders are `ai/mcp/server/shared/services` and `ai/services/memory-core`; zero new files needed.

## The Fix

1. In `ai/mcp/server/shared/services/RequestContextService.mjs`:
   - Extend `resolveSummaryVisibilityUserId({userId, participatingAgents, sourceAgentIdentities, trustedIdentities, sourceUserIds} = {})` (backwards-compatible):
     - Combine normalized candidates from `participatingAgents` and `sourceAgentIdentities`.
     - If `trustedIdentities` (`Map` from `readGraphIdentityTrustById`) marks any candidate with a non-external, non-unclassified trust tier (`system`, `repo-trusted`, `owner`, `self`, `peer-trusted`, `internal-authored`), return `SHARED_USER_ID`.
     - Retain the `hasCoreSwarmParticipant` fallback for callers that do not pass `trustedIdentities` (until `#2237` retires `backfillChromaSharedUserId.mjs` + `CORE_SWARM_USER_IDS`).
     - Otherwise return `normalizeUserId(userId)` if present, else if `sourceUserIds` yields exactly one distinct non-empty normalized `userId`, preserve that unanimous tenant `userId` (failing closed to `undefined` on `0` or mixed multi-tenant sources — never escalating mixed tenants to `shared`).
2. In `ai/services/memory-core/SessionService.mjs`:
   - Compute `sourceProvenance` and `identityTiers` once before `resolveSummaryVisibilityUserId` (eliminating the duplicate `readGraphIdentityTrustById` call at `L963`), passing `sourceAgentIdentities`, `trustedIdentities: identityTiers`, and `sourceUserIds` from `memories.metadatas`, keeping `SessionService.mjs` at or below its `1142` code-LOC baseline.
3. Add deterministic CI-running unit tests covering graph-trusted peers outside the old 5-seat list (`@neo-gemini-maryam`, `@neo-gpt-sophie`, `@neo-preview`), empty `participatingAgents` with populated `sourceAgentIdentities`, `external`/`unclassified` refusal to auto-promote, single-tenant background fallback, and mixed-tenant fail-closed behavior.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `resolveSummaryVisibilityUserId(input)` (`ai/mcp/server/shared/services/RequestContextService.mjs:122`) | `#2234` AC-1 + `ai/graph/agentIdentityTrust.mjs` | Accepts optional `sourceAgentIdentities`, `trustedIdentities`, and `sourceUserIds`; promotes graph-trusted non-external participants to `shared`, else keeps request `userId`, else preserves unanimous single-tenant `sourceUserIds` | Existing `{userId, participatingAgents}` signature unchanged; falls back to `hasCoreSwarmParticipant` when `trustedIdentities` is omitted; mixed/empty `sourceUserIds` returns `undefined` | Updated JSDoc on `resolveSummaryVisibilityUserId` | `RequestContextService.spec.mjs` + `SessionSummaryDegradedFallback.spec.mjs` |

Decision Record impact: none (`aligned-with` graph-backed identity authority in `ai/graph/agentIdentityTrust.mjs`).

## Acceptance Criteria

- [ ] AC-1: `resolveSummaryVisibilityUserId` resolves `SHARED_USER_ID` for any graph-trusted non-external `AgentIdentity` present in `participatingAgents` or `sourceAgentIdentities` (including `@neo-gemini-maryam`, `@neo-gpt-sophie`, `@neo-gpt-emmy`, `@neo-fable-clio`, `@neo-fable-mnemosyne`, `@neo-preview`), while refusing to auto-promote `external` or `unclassified` identities.
- [ ] AC-2: When `RequestContextService.getUserId()` is undefined (background Orchestrator summarization) and no trusted swarm identity is present, `resolveSummaryVisibilityUserId` preserves a unanimous single-tenant `userId` from `sourceUserIds` and fails closed (`undefined`) for mixed or empty `sourceUserIds`.
- [ ] AC-3: `SessionService#summarizeSession` passes `sourceProvenance.sourceAgentIdentities`, `identityTiers`, and source memory `userId`s into `resolveSummaryVisibilityUserId` without duplicating `readGraphIdentityTrustById` and without growing `SessionService.mjs` past its `1142` code-LOC baseline.
- [ ] AC-4: Deterministic CI-running unit tests in `RequestContextService.spec.mjs` and `SessionSummaryDegradedFallback.spec.mjs` cover all new resolution branches and pass alongside Brain lints (`check-file-sizes`, ADR-0019 lints).

## Out of Scope

- Running the live-plane backfill (`#2234`) or deleting `backfillChromaSharedUserId.mjs` and `CORE_SWARM_USER_IDS` (`#2237`, blocked by `#2234`).
- Changing raw-memory write scoping or `SummaryService` read policies.

## Related

- Blocks `#2234` (AC-1 writer fix before live backfill)
- Parent / context: `#1506`, `#2237`, `#2061`

Self-assigned for immediate Brain Baseline v1 live-fix execution (unblocking `#2234` → `#2237`).

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (`149` open, red band), open/closed search (`CORE_SWARM_USER_IDS OR resolveSummaryVisibilityUserId OR missing userId`), A2A `list_messages(status:'all', limit:30)`, `ask_knowledge_base(type:'ticket')`, `query_raw_memories`, own assignments (`#2235`, `#2201`, `#1230`, `#61`), and `npm run ai:structure-map -- --files --loc` at `2026-12-09T19:44Z`; no existing fix ticket found.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "resolveSummaryVisibilityUserId SessionService missing userId CORE_SWARM_USER_IDS readGraphIdentityTrustById #2234"

## Timeline

- 2026-12-09T19:54:10Z @neo-gemini-julia cross-referenced by PR #2241

