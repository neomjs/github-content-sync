---
id: 2730
title: Deduplicate VectorService.mjs byte-budget packing and undeliverable-geometry helpers
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T16:14:59Z'
updatedAt: '2026-12-26T16:14:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2730'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Deduplicate VectorService.mjs byte-budget packing and undeliverable-geometry helpers

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/services/knowledge-base/VectorService.mjs` sits at **`1,410` code LOC** (`2,773` total lines) on `origin/dev @ b2e5802e` with ~125 code LOC of pure behavior-preserving in-place duplication across UTF-8 byte-budget splitting, carried-prefix recovery, undeliverable-geometry attribution, poison cloning, and `embedChunks` option forwarding.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`, `ai/scripts/lint/retry-bound-registry.json:111,118`, `ai/scripts/diagnostics/providerLaneComposition.mjs:153`, and `test/playwright/unit/ai/services/knowledge-base/coreRowRetirementInputs.spec.mjs`.

## The Problem

Four clean internal duplication clusters inflate `ai/services/knowledge-base/VectorService.mjs` (`1,410`c):
1. `splitTextByByteBudget` (`L846-883`) and `splitLongStringByByteBudget` (`L893-920`) duplicate the identical UTF-8 byte-budget accumulator (`-22c`).
2. `embedChunks` yield arm (`L1591-1610`) and failure-carry arm (`L1626-1643`) duplicate carried-prefix reset & persistence (`-13c`).
3. Timeout (`L1669-1717`) and death (`L1729-1816`) attribution branches duplicate failed-request chunk resolution, suspect/member expansion, token estimation, death-record lookup, and graduation threshold checks (`-46c`).
4. Repeated `EXTRACTION_IDENTITY_RE` regex literals (×3), poison entry cloning (×4), `embedChunks` option forwarding between `embedViaShadowSwap` and `embed`, and duplicate `createTenantAwareChunkId` prep in `embed` (`-44c`).

## The Architectural Reality

- Zero open PRs or issues touch `ai/services/knowledge-base/VectorService.mjs` (`#2667` closed).
- Critical static guards to preserve verbatim:
  - `ai/scripts/lint/retry-bound-registry.json:111,118`: keep `persistCarriedPrefix`'s `for (;;)` loop and both `setTimeout(res, backoffBaseMs * 2 ** retries)` lines verbatim so `ai:lint-retry-bounds` hashes stay green.
  - `ai/scripts/diagnostics/providerLaneComposition.mjs:153`: keep `TextEmbeddingService.embedTexts(textsToEmbed, mcConfig.embeddingProvider, ...)` verbatim.
  - `coreRowRetirementInputs.spec.mjs` & `coreRowRetirementPlan.spec.mjs`: AST-extract `createTenantAwareChunkId`, `applyTenantStamp`, and `buildOwnedScopeFilter` into `new Function('crypto', ...)` — those 3 methods MUST NOT depend on any new module-scope helper!
- All `21` non-`#private` test seams and all inline `aiConfig.*`/`mcConfig.*` reads stay verbatim (`0` spec edits).

## The Fix

1. Factor the four pure internal helpers in place inside `ai/services/knowledge-base/VectorService.mjs` (`packUnitsByByteBudget`, `consumeCarriedPrefix`, `resolveFailedRequestScope`/`recordSingleInputDeath`, `EXTRACTION_IDENTITY_RE`/`clonePoisonEntries`/shared `embedChunks` forwarding), leaving `createTenantAwareChunkId`/`applyTenantStamp`/`buildOwnedScopeFilter` self-contained and all static guard lines verbatim.
2. Shrink `ai/services/knowledge-base/VectorService.mjs` from `1,410` code LOC to **`<= 1,300` code LOC** and lower `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix` (`0` new `.mjs` files, `0` spec edits).
3. Verify 100% behavioral parity via a durable old-vs-new differential harness (recording `TextEmbeddingService.embedTexts`, `collection.upsert/delete/get/modify`, `writeGate`, poison/unsettled/yielded callbacks, failure injections, and `>= 3` planted-mistake convictions) alongside all `11` dedicated `VectorService.*.spec.mjs` specs (`132` tests) + both core-row AST-extraction specs.

## Acceptance Criteria

- [ ] AC-1: `ai/services/knowledge-base/VectorService.mjs` shrinks from `1,410` code LOC to `<= 1,300` code LOC (`npm run ai:check-file-sizes -- --base origin/dev` passes with baseline lowered); total PR diff is strictly net-negative (`<= 0` net LOC) with zero new `.mjs` files and zero spec modifications.
- [ ] AC-2: 100% behavioral parity across byte-budget splitting, carried-prefix yield/failure recovery, timeout/death attribution & graduation, shadow-swap embedding, and tenant stamping verified by a durable old-vs-new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions).
- [ ] AC-3: All `11` `VectorService.*.spec.mjs` suites (`132` tests), `coreRowRetirementInputs.spec.mjs`, `coreRowRetirementPlan.spec.mjs`, `ai:lint-retry-bounds`, `ai:lint-config-template-ssot`, and `agent-preflight` pass with zero ADR-0019 violations.

## Out of Scope

- Changing chunk identity hashing, retry policies, poison semantics, or `AiConfig` leaves.

## Related

Related: #212. Follows `#2667`.

Live latest-open + closed sweep: checked latest 20 open issues (157 open total, red band; net-negative Baseline v1 cleanup) + open/closed search (`VectorService`; read closed `#2667`) at `2026-12-26T16:13Z`; A2A in-flight sweep (`16:12Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent open ticket or PR overlap.

Decision Record impact: aligned-with ADR-0019 (all `aiConfig`/`mcConfig` reads stay inline at use sites).

Retrieval Hint: "VectorService.mjs packUnitsByByteBudget consumeCarriedPrefix undeliverableGeometry deduplicate"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

