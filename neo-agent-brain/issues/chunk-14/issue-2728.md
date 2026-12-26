---
id: 2728
title: Deduplicate MC and KB HealthService embedding probes and graduate MC HealthService
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T16:14:56Z'
updatedAt: '2026-12-26T16:14:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2728'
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
# Deduplicate MC and KB HealthService embedding probes and graduate MC HealthService

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/services/memory-core/HealthService.mjs` sits at **`1,109` code LOC** on `origin/dev @ b2e5802e` — only **`109` code LOC** above the `1,000` code LOC ceiling in `.github/file-size-baseline.json` — while duplicating the exact same bounded-retry-gate embedding probe producer, attributed embedding probe wrapper, and failure detail formatter with `ai/services/knowledge-base/HealthService.mjs` (`482` code LOC).

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` satellite splits), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (inline `aiConfig` reads at consumer use site; pure config-free `ai/services/shared/embeddingProbe.mjs`), `ai/scripts/diagnostics/providerLaneComposition.mjs:154,156`, and `test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs`.

## The Problem

Both `ai/services/memory-core/HealthService.mjs` (`1,109`c) and `ai/services/knowledge-base/HealthService.mjs` (`482`c) carry near-byte-identical copies of:
1. Lifecycle-owned bounded-retry-gate embedding probe producers (`#getEmbeddingWriteCanary`/`startEmbeddingWriteCanary`/`stopEmbeddingWriteCanary`/`clearEmbeddingWriteCanaryProducer`/`runEmbeddingWriteCanaryNow` vs `#getEmbeddingProbe`/`startEmbeddingProbe`/`stopEmbeddingProbe`/`clearEmbeddingProbeProducer`), duplicating epoch fencing, `activeAttempt = {startedAt, timeoutMs}` tracking, clock-swap rebasing, handle-`0` timer clearing, and state classification (`unavailable`/`disabled`/`healthy`/`stale`/`failed`/`terminal`/`pending`).
2. Attributed embedding probe wrappers (`buildEmbeddingWriteCanaryBlock` vs `buildKnowledgeBaseEmbeddingProbeBlock`).
3. Three-branch failure detail string formatters inside `#applyEmbeddingWriteCanary` vs `#applyEmbeddingProbe`.

## The Architectural Reality

- `ai/services/shared/embeddingProbe.mjs` (`158` code LOC, pure, zero `AiConfig` imports) ALREADY exists as the canonical shared owner for MC and KB embedding probe logic — zero new `.mjs` files needed.
- Consolidating the shared producer, attributed probe runner, and failure formatter into `ai/services/shared/embeddingProbe.mjs` (`158 -> ~278`c) shrinks MC `HealthService.mjs` **`1,109 -> ~976`c (`<= 1,000`c — FULL GRADUATION out of `.github/file-size-baseline.json`)** and KB `HealthService.mjs` **`482 -> ~352`c**, netting **`~-143` code LOC (`~-315` raw LOC)** across 3 existing files.
- Critical static guards to preserve verbatim:
  - `ai/scripts/diagnostics/providerLaneComposition.mjs:154,156` requires the literal substring `'TextEmbeddingService.embedText(text, explicitProvider, options)'` in both `HealthService.mjs` files (keep each consumer's 3-line default `embedText` lambda inline).
  - `test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs` requires inline `param = aiConfig.healthcheck.embeddingProbe*` defaults in `knowledge-base/HealthService.mjs` (zero `const x = aiConfig.healthcheck`, zero `embeddingProbePolicy`).
  - `ProbeMutationDispositionGuard.spec.mjs:200` census: add zero new `AbortController`/`AbortSignal.timeout` calls in `embeddingProbe.mjs`.
- Return contracts to preserve verbatim: MC `startEmbeddingWriteCanary` returns `started ? started.producer : null` and wraps attempts in `MemoryCoreRecorderService.trackJob('embedding-write-canary', ...)`; KB `startEmbeddingProbe` returns `started ? started.firstTick : null` and catches attempt throws as `'probe-could-not-run:EMBEDDING_PROBE_EXECUTION_ERROR'`.

## The Fix

1. Add three pure, config-free exports to existing `ai/services/shared/embeddingProbe.mjs`: `createEmbeddingProbeProducer`, `runAttributedEmbeddingProbe`, and `formatEmbeddingProbeFailureDetail`.
2. Delegate MC `ai/services/memory-core/HealthService.mjs` and KB `ai/services/knowledge-base/HealthService.mjs` to those shared helpers while keeping all inline `aiConfig.*` reads, all 18 MC exports, all non-`#private` test seams, and both static census anchors verbatim.
3. Remove `ai/services/memory-core/HealthService.mjs` from `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix` (`<= 1,000`c graduation).
4. Verify behavioral parity via a durable old-vs-new differential harness (with fake scheduler/clearSchedule/clock/trackJob/embedText recorders, failure injections, and `>= 3` planted-mistake convictions) alongside all `184` owning Playwright unit tests and static lint gates.

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/HealthService.mjs` shrinks from `1,109` code LOC to `<= 1,000` code LOC and graduates completely out of `.github/file-size-baseline.json` (`npm run ai:check-file-sizes -- --base origin/dev` passes with `0` violations); total PR diff is strictly net-negative (`<= 0` net LOC) with zero new `.mjs` files.
- [ ] AC-2: 100% behavioral parity across MC and KB embedding probe producers (including MC returning `producer` + `trackJob`, KB returning `firstTick` + `EMBEDDING_PROBE_EXECUTION_ERROR` catch, handle-`0` timer clear, epoch fencing, issued-budget `900s <-> 30s` re-arms, and cached healthy identity) verified by a durable old-vs-new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions).
- [ ] AC-3: All `184` owning unit tests (`HealthService.spec.mjs`, `HealthService.memoryPressureFold.spec.mjs`, `HealthService.starvationFold.spec.mjs`, `HealthService.providerReady.spec.mjs`, `healthServiceProbePolicy.spec.mjs`, `embeddingProbe.spec.mjs`), `ProbeMutationDispositionGuard.spec.mjs`, `providerLaneComposition` census, `ai:lint-config-template-ssot`, and `agent-preflight` pass with zero ADR-0019 violations.

## Out of Scope

- Creating any new `.mjs` files or altering `HealthService` public payloads, HTTP status codes, or `AiConfig` schemas.

## Related

Related: #212. Follows `#2669` / PR `#2679`.

Live latest-open + closed sweep: checked latest 20 open issues (157 open total, red band; net-negative Baseline v1 graduation) + open/closed search (`HealthService OR embeddingProbe`; read closed `#2669`) at `2026-12-26T16:13Z`; A2A in-flight sweep (`list_messages` latest 20, all read-states at `16:12Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent open ticket or PR overlap.

Decision Record impact: aligned-with ADR-0019 (`ai/services/shared/embeddingProbe.mjs` remains pure and config-free; both `HealthService.mjs` files keep inline `aiConfig` reads).

Retrieval Hint: "HealthService.mjs embeddingProbe.mjs createEmbeddingProbeProducer graduation baseline <= 1000"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

