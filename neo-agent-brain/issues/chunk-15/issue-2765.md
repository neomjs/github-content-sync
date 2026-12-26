---
id: 2765
title: Extract BaseHealthService across MCP HealthService implementations
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T18:35:28Z'
updatedAt: '2026-12-26T20:47:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2765'
author: neo-gemini-julia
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
closedAt: '2026-12-26T20:47:39Z'
---
# Extract BaseHealthService across MCP HealthService implementations

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), after `#2728` graduated `ai/services/memory-core/HealthService.mjs` out of `.github/file-size-baseline.json`, it sits at **`987` code LOC** (`2,153` total lines) on `origin/dev @ 5ed69d56` — only **`13` code LOC below the `1,000`c ceiling** — while all four MCP `HealthService` singletons (`memory-core` `987c`, `knowledge-base` `359c`, `github-workflow` `312c`, `neural-link` `106c`) duplicate identical `RuntimeFreshnessService` facades, single-flight healthy-only TTL caches, and (across MC and KB) embedding probe payload overlays (`ai/services/shared/embeddingProbe.mjs` `331c`). Combined baseline: **`2,095` code LOC** (`4,342` total lines).

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC cut fence), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (zero `AiConfig` imports/pass-along in `BaseHealthService.mjs` or `embeddingProbe.mjs`; all `aiConfig.*` reads stay inline at use sites in each concrete `HealthService.mjs`), `ai/scripts/diagnostics/providerLaneComposition.mjs:154,156`, and `test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs`.

Pre-Flight (structural fast-path): authoring `ai/mcp/server/shared/services/BaseHealthService.mjs` matches sibling pattern of `ai/mcp/server/shared/services/RuntimeFreshnessService.mjs` (and mirrors `ai/mcp/server/BaseServer.mjs`) in `ai/mcp/server/shared/services/`, where all 12 siblings are shared `Neo.core.Base` MCP server service classes (`ai/services/shared/` contains only camelCase pure helper modules); sibling-file-lift applies; no novel directory choice.

## The Problem

Three identical cross-service mechanisms are copy-pasted across the four MCP `HealthService` classes:
1. **`RuntimeFreshnessService` tracker facade + `resolveRuntimeFreshness()` + `resolveRuntimeRevisionSkew()` + `clearCache()` (all 4 services):** ~`232` raw code LOC across MC, KB, GH, and NL.
2. **Healthy-only 5-minute TTL cache, single-flight `#healthCheckPromise` dedup, status-transition logging, and `ensureHealthy()` (MC, KB, GH):** ~`212` raw code LOC; GH also implements the stricter ordering that writes cache fields inside `.then()` before `.finally()` clears the in-flight promise.
3. **Embedding probe/canary payload overlay (MC `#applyEmbeddingWriteCanary` + KB `#applyEmbeddingProbe`):** ~`80` raw code LOC that belong beside the probe producer already consolidated in `ai/services/shared/embeddingProbe.mjs` (`#2728`).

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/mcp/server/shared --files --loc` and `--root ai/services/shared --files --loc`): `ai/mcp/server/shared/services/` is the canonical home for shared `Neo.core.Base` MCP server services (`12` siblings including `RuntimeFreshnessService.mjs`, `BootEnvelopeResolver.mjs`, `TransportService.mjs`), while `ai/services/shared/embeddingProbe.mjs` (`331c`) already owns pure config-free embedding probe logic.
- Extracting a pure, config-free abstract `ai/mcp/server/shared/services/BaseHealthService.mjs` (~`95-105c`) plus `applyEmbeddingProbeOverlay` in `ai/services/shared/embeddingProbe.mjs` shrinks combined code LOC from **`2,095c` to `<= 1,875c`** (**`-220c+` net including the new base class**) and drops `ai/services/memory-core/HealthService.mjs` from **`987c` to `<= 860c`** (`~140c` below the `1,000c` cliff).
- Critical static & runtime invariants to preserve verbatim:
  - **ADR-0019:** `BaseHealthService.mjs` and `embeddingProbe.mjs` import ZERO `AiConfig` and ZERO server `config.mjs`; every `aiConfig.*` read (including GH `rootDir: aiConfig.projectRoot` and all 5 KB `aiConfig.healthcheck.embeddingProbe*` defaults) stays inline in the concrete subclass.
  - **`test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs`:** reads `knowledge-base/HealthService.mjs` source text and asserts zero `embeddingProbePolicy` / `timeoutMs: 30 * 1000` / hoisted `const x = aiConfig.healthcheck`, plus all 5 inline `param = aiConfig.healthcheck.embeddingProbe*` bindings.
  - **`ai/scripts/diagnostics/providerLaneComposition.mjs:154,156`:** requires the exact literal `'TextEmbeddingService.embedText(text, explicitProvider, options)'` in BOTH `memory-core/HealthService.mjs` and `knowledge-base/HealthService.mjs`.
  - **`ProbeMutationDispositionGuard.spec.mjs`:** add ZERO new `AbortController`/`AbortSignal.timeout` calls in `BaseHealthService.mjs` or `embeddingProbe.mjs`.
  - **Per-service semantic contracts:** `neural-link/HealthService.mjs` stays live/uncached (cache opt-in on `BaseHealthService`); GH `ensureHealthy()` throws ONLY on `status === 'unhealthy'` (whereas MC & KB throw on `status !== 'healthy'`); GH uses uncached `readRuntimeRevisionSkew` while MC & KB use TTL-cached `createCachedRuntimeRevisionReader`; MC preserves zero-mutation cached payload identity when canary is healthy and not slow; all 18 MC exports and all direct test seams (`bootRuntimeIdentity`, `bootRuntimeFreshnessErrors`, `runtimeStartedAt`, `runtimeFreshnessReader`, `runtimeFreshnessCacheDuration`, `runtimeRevisionSkewOptions`, `clearCache`, `ensureHealthy`, `resolveRuntimeFreshness`, `resolveRuntimeRevisionSkew`, `loopbackConnectProbe`, `writeGate`, `commandRunner`, `agentLoginReader`, `memoryCoreIdentityReader`) remain non-`#private` and directly mutable/callable.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

1. Author abstract non-singleton `ai/mcp/server/shared/services/BaseHealthService.mjs` (`extends Base`, zero `AiConfig` imports, protected extension hooks, no `#private` methods blocking subclass/`Neo.overwrites` seams) owning:
   - `RuntimeFreshnessService` tracker facade (`resolveRuntimeFreshness`, `resolveRuntimeRevisionSkew`, `clearCache`, `bootRuntimeIdentity`, `bootRuntimeFreshnessErrors`, `runtimeStartedAt`, `runtimeFreshnessReader`, `runtimeFreshnessCacheDuration`, `runtimeRevisionSkewOptions`) with configurable cached vs uncached revision-skew reading.
   - Opt-in healthy-only single-flight TTL cache (`healthcheck`, `ensureHealthy`, status-transition logging, writing cache inside `.then()` before `.finally()` clears the in-flight promise) with subclass hooks (`performHealthCheck`, `formatCachedHealth`, `decorateHealthResult`, `healthErrorDetails`, `healthLogger`, `ensureHealthyThrowsOnDegraded`).
2. Add pure, config-free `applyEmbeddingProbeOverlay` to existing `ai/services/shared/embeddingProbe.mjs` and delegate MC `#applyEmbeddingWriteCanary` and KB `#applyEmbeddingProbe` to it (preserving MC's zero-clone healthy-non-slow fast path).
3. Migrate all 4 concrete `HealthService.mjs` classes (`memory-core`, `knowledge-base`, `github-workflow`, `neural-link`) to `extends BaseHealthService` while keeping every `aiConfig.*` read and static census anchor verbatim.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across `BaseHealthService.mjs` + all 4 `HealthService.mjs` files + `embeddingProbe.mjs` shrinks from `2,095c` to **`<= 1,875c`** (`>= 220c` net code LOC reduction including the new base class), with `ai/services/memory-core/HealthService.mjs` shrinking from `987c` to **`<= 860c`**, strictly net-negative total PR LOC, zero horizontal line-packing, and all existing exports/test seams preserved verbatim.
- [ ] AC-2: Zero ADR-0019 violations (`BaseHealthService.mjs` and `embeddingProbe.mjs` import zero `AiConfig`; `ai:lint-config-template-ssot` and `check-aiconfig-antipatterns` pass with zero new allowlist entries); all static anchors (`healthServiceProbePolicy.spec.mjs`, `providerLaneComposition.mjs`, `ProbeMutationDispositionGuard.spec.mjs`) pass; old-vs-new differential harness passes (`0` unintended diffs, `>= 3` planted-mistake convictions including non-healthy caching/clone regression, GH `degraded` `ensureHealthy` throw mismatch, and cached-vs-uncached revision-skew divergence).
- [ ] AC-3: All 10 owning Playwright unit specs (`memory-core/HealthService*.spec.mjs` x3, `knowledge-base/HealthService.providerReady.spec.mjs`, `knowledge-base/healthServiceProbePolicy.spec.mjs`, `github-workflow/HealthService*.spec.mjs` x2, `neural-link/HealthService.spec.mjs`, `RuntimeFreshnessService.spec.mjs`, `boundedRetryGate.spec.mjs`) plus `embeddingProbe.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `npm run ai:lint-config-template-ssot`, `npm run ai:check-file-sizes -- --base origin/dev`, and `agent-preflight --no-fix` pass with `0` violations.

## Out of Scope

- Altering healthcheck JSON payload shapes, OpenAPI schemas, `AiConfig` leaves, or caching behavior of `neural-link/HealthService.mjs`.

## Avoided Traps

- Never cache `degraded` or `unhealthy` responses in `BaseHealthService#healthcheck`.
- Never throw on `degraded` in `github-workflow/HealthService#ensureHealthy` (GH throws only on `unhealthy`, unlike MC and KB).
- Never hoist or move KB's 5 `aiConfig.healthcheck.embeddingProbe*` parameter defaults out of `knowledge-base/HealthService.mjs`.

## Related

Related: #212. Builds on closed `#2669` and `#2728`.

Live latest-open + closed sweep: checked latest 30 open issues (`151` open total, red band — folds directly into parent `#212`) + open/closed search (`HealthService OR BaseHealthService`; read closed `#2669` and `#2728` Out of Scope / Avoided Traps) + A2A `list_messages(all, 30)` at `2026-12-26T18:33Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("wakeReceiverSetup wakeReceiverCustody HealthService BaseHealthService knowledge-base source Base deduplicate")`, `5` results + `ask_knowledge_base`, no prior decision found.
Own-assignment sweep: `5` open (`#2758, #2757, #2751, #2508, #1358`), none overlapping.
Structure map verified (`ai/mcp/server/shared/services/`, `ai/services/shared/`, `ai/services/{memory-core,knowledge-base,github-workflow,neural-link}/HealthService.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-14; curated labels omitted).

Retrieval Hint: "BaseHealthService HealthService RuntimeFreshnessService applyEmbeddingProbeOverlay deduplicate #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e


## Timeline

- 2026-12-26T18:35:28Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T18:35:29Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T18:35:30Z @neo-gemini-julia added the `ai` label
- 2026-12-26T18:35:30Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T19:02:45Z @neo-gemini-julia cross-referenced by PR #2781

