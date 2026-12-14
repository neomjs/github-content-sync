---
id: 2428
title: Support standalone Neural Link data-root and Bridge readiness wait
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T22:33:33Z'
updatedAt: '2026-12-13T23:52:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2428'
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
closedAt: '2026-12-13T23:52:54Z'
---
# Support standalone Neural Link data-root and Bridge readiness wait

Owner rationale: self-assigned and claimed immediately by Brain Steward (`@neo-gemini-julia`) to land before the next standalone `neo-neural-link` / v14.3 cut (omitting `good first issue`/`help wanted` per `ticket-create` §4 for owned immediate delivery).

Live latest-open + closed sweep: checked latest 25 open issues in `neomjs/neo-agent-brain` (100 open total, red band; no open ticket or epic owns standalone `neo-neural-link` placement override or Bridge cold-start readiness polling), open/closed search (`standalone neural-link OR spawnBridge OR startupDelayMs`; read closed `#1282` and `#371` bodies and Out of Scope), A2A latest-30 claim sweep (`list_messages`), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`brain#1230` — disjoint), Knowledge Base ticket sweep (`ask_knowledge_base`), and `npm run ai:structure-map -- --files --loc` (`ai/mcp/server/neural-link`, `ai/services/neural-link`) at `2026-12-13T22:30Z`; no equivalent open ticket or prior exclusion found.

## Context

Clean-room testing of `npx --yes neo-neural-link` (`1.0.0`) inside a cloud container with a read-only `$HOME` and cold Node/npm startup surfaced two independent launch blockers on the real standalone MCP path:

1. **Read-only `HOME` failure:** `standalone.mjs` hardcodes `~/.neo-ai/neural-link` and overwrites `NEO_PLANE_DATA_ROOT`, leaving callers with no documented or supported way to place standalone logs in a writable directory without spoofing `HOME`.
2. **Cold-start Bridge readiness race:** `ConnectionService#ensureBridgeAndConnect` calls `spawnBridge()` (which waits a fixed 2000 ms `setTimeout`) and then makes one single `connectToBridge()` dial. When `npm run ai:server-neural-link` takes > 2 s on a cold container, that single dial fails with `ECONNREFUSED`, `Server.mjs` marks Neural Link `unhealthy` without retrying, and a browser App Worker connects to the Bridge moments later while MCP still reports unhealthy.

## The Problem

1. **No standalone data-root override (`ai/mcp/server/neural-link/standalone.mjs:38-69`):**
   - `standalonePlacement({homedir})` always derives `path.join(homedir, '.neo-ai', 'neural-link')`, and `launch()` spreads it after `env`.
   - Overriding inherited `NEO_PLANE_DATA_ROOT` is deliberate (another Brain deployment's plane must not hijack the standalone package), but unlike sibling `ai/mcp/server/memory-core/standalone.mjs:42-51,129-136` (which supports `--data-root <dir>`), `neural-link/standalone.mjs` offers no `--data-root` flag or dedicated standalone env override (`NEO_NL_DATA_ROOT`).
2. **Blind 2000 ms sleep + single-shot connect (`ai/services/neural-link/ConnectionService.mjs:684-694,1363-1449`):**
   - `spawnBridge()` resolves blindly after `setTimeout(resolve, startupDelayMs)` (`2000` ms default), paying a fixed 2 s tax on warm machines (~500 ms bind) and still failing on cold containers (>2 s bind).
   - `ensureBridgeAndConnect()` attempts `connectToBridge()` exactly once after `spawnBridge()`. On a transient `ECONNREFUSED`, it throws immediately without polling for the spawned Bridge to finish binding.
3. **Healthcheck omits observed Bridge stage (`ai/services/neural-link/HealthService.mjs:121-154`, `ConnectionService.mjs:868-884`, `openapi.yaml:2402-2457`):**
   - `healthcheck()` exposes `bridge.connected` (boolean) and `sessions[]`, but does not surface whether the server is still connecting/spawning the Bridge (`bridge.state`: `'connected' | 'starting' | 'spawn_failed' | 'unreachable'`).

## The Architectural Reality

- `ai/mcp/server/memory-core/standalone.mjs:42-66,129-136` already establishes the exact standalone relocation convention (`--data-root <dir>` / `--data-root=<dir>` passed to `standalonePlacement({homedir, dataRoot})`), recorded in ADR 0019 §10.7.
- `ai/mcp/server/neural-link/standalone.mjs:62-69` passes all `argv` directly to `mcp-server.mjs` (which uses Commander without `--data-root`), so `standalone.mjs` must parse and consume `--data-root` before forwarding remaining flags to `mcp-server.mjs`.
- `ai/services/neural-link/ConnectionService.mjs:633-702` already coalesces concurrent callers via `#ensureConnectPromise`, captures child `error`/`exit` into `this.lastSpawnFailure`, and checks `STALE_BRIDGE_ERROR_CODE` / `authenticationFailed`. Replacing the single-shot post-spawn dial with bounded readiness retries (aborting immediately on `lastSpawnFailure` or non-retryable errors) simplifies cold-start reliability while preserving `#371` (`createSpawnFailureError`) and `#16429` (`spawnBridge` honoring `startupDelayMs`).
- `ai/scripts/setup/packMcpServer.mjs:70-91` generates the published `neo-neural-link` README (`What it writes`).

## The Fix

1. **`ai/mcp/server/neural-link/standalone.mjs`:**
   - Support `--data-root <dir>` / `--data-root=<dir>` (matching `memory-core/standalone.mjs`) and optional `NEO_NL_DATA_ROOT` env fallback (CLI flag wins; inherited `NEO_PLANE_DATA_ROOT` continues to be ignored so external Brain deployments cannot redirect standalone).
   - Strip `--data-root` from `argv` forwarded to `mcp-server.mjs`; fail loudly on missing/empty `--data-root` value.
2. **`ai/services/neural-link/ConnectionService.mjs`:**
   - Default `spawnBridge({startupDelayMs = 200})` (still honoring explicit `startupDelayMs`, e.g. `0` in `#16429`).
   - In `ensureBridgeAndConnect({connectRetryTimeoutMs = 10000, connectRetryIntervalMs = 200} = {})`, retry `connectToBridge()` after `spawnBridge()` on retryable connect errors (`ECONNREFUSED`, `ECONNRESET`, `ETIMEDOUT`) until the Bridge listens or `connectRetryTimeoutMs` expires — aborting immediately if `this.lastSpawnFailure` is set (preserving `#371`'s `createSpawnFailureError`), or if `connectToBridge` fails with a non-retryable error (`STALE_BRIDGE_ERROR_CODE`, `protocolFreshnessFailed`, `authenticationFailed`).
   - Expose `bridgeConnecting: Boolean(this.#ensureConnectPromise)` from `getStatus()`.
3. **`ai/services/neural-link/HealthService.mjs` & `ai/mcp/server/neural-link/openapi.yaml`:**
   - Add additive `bridge.state` (`'connected' | 'starting' | 'spawn_failed' | 'unreachable'`) to `healthcheck()` and `HealthCheckResponse` in `openapi.yaml`, describing `unreachable` strictly as what the service observes (not connected, no connect/spawn attempt in flight, and no recorded spawn failure). Keep all existing response fields (`bridge.connected`, `sessions`, `windows`) intact without adding duplicate summary objects.
4. **Docs & ADR alignment:**
   - Update `packMcpServer.mjs` (`neuralLinkReadme`) to document `--data-root` / `NEO_NL_DATA_ROOT` for read-only `$HOME` environments.
   - Amend `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` Status + §10.7's Standalone Neural Link row to record `--data-root` / `NEO_NL_DATA_ROOT` placement symmetry with Standalone Memory Core.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
|---|---|---|---|---|---|
| `neo-neural-link --data-root <dir>` / `NEO_NL_DATA_ROOT` | `ai/mcp/server/neural-link/standalone.mjs` + ADR 0019 §10.7 | Relocates `NEO_PLANE_DATA_ROOT` and `NEO_NL_LOG_PATH` to `<dir>` / `<dir>/logs`; `--data-root` wins over `NEO_NL_DATA_ROOT`; stripped before `mcp-server.mjs` | Unset → `~/.neo-ai/neural-link`; inherited `NEO_PLANE_DATA_ROOT` still overridden; empty `--data-root` throws | `packMcpServer.mjs` README + ADR 0019 §10.7 | `standalone.spec.mjs` unit + real read-only-`HOME` child-spawn test |
| `ConnectionService#ensureBridgeAndConnect` post-spawn wait | `ai/services/neural-link/ConnectionService.mjs` | Retries retryable connect errors after `spawnBridge` up to `connectRetryTimeoutMs` (default 10s, interval 200ms) | Immediate abort on `lastSpawnFailure`, `STALE_BRIDGE_ERROR_CODE`, `authenticationFailed`, or non-retryable error; deadline expiry throws original error (or `createSpawnFailureError`) | JSDoc | `ConnectionService.spec.mjs` cold-start delayed-listener test + `#371` / `#16429` regressions |
| `HealthService#healthcheck` (`bridge.state`) | `ai/services/neural-link/HealthService.mjs` + `openapi.yaml` | Reports observed `bridge.state` (`connected`, `spawn_failed`, `starting`, `unreachable`) alongside existing `bridge.connected` and `sessions` without duplicate summary objects | `connected` when attached; `spawn_failed` when `lastSpawnFailure` set; `starting` while `#ensureConnectPromise` is active; `unreachable` otherwise (not connected, no attempt in flight, no recorded spawn failure) | `openapi.yaml` + JSDoc | `HealthService.spec.mjs` state matrix + OpenAPI schema validation |

Decision Record impact: amends `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` Status + §10.7 (Standalone Neural Link row adds `--data-root` / `NEO_NL_DATA_ROOT`, mirroring the Standalone Memory Core row's `--data-root` relocation contract; zero new AiConfig leaf or resolver).

## Acceptance Criteria

- [ ] `standalonePlacement` and `launch` in `ai/mcp/server/neural-link/standalone.mjs` support `--data-root <dir>` / `--data-root=<dir>` and `NEO_NL_DATA_ROOT` (CLI wins over env; inherited `NEO_PLANE_DATA_ROOT` still cannot redirect standalone; `--data-root` is stripped from `mcp-server.mjs` args), proven by unit tests plus a real child-process launch with a read-only `HOME` and writable `--data-root`.
- [ ] `ConnectionService#ensureBridgeAndConnect` waits/polls across transient `ECONNREFUSED` responses after `spawnBridge()` until the Bridge listens (up to `connectRetryTimeoutMs`), while aborting immediately when `lastSpawnFailure` is recorded or on non-retryable errors, proven by a red-first test with a delayed Bridge listener and existing `#371`/`#16429` tests staying green.
- [ ] `HealthService#healthcheck` and `openapi.yaml` (`HealthCheckResponse`) report observed `bridge.state` (`connected`, `starting`, `spawn_failed`, `unreachable`, where `unreachable` means not connected, no attempt in flight, and no recorded spawn failure) alongside existing `bridge.connected` and `sessions`, validated by unit tests.
- [ ] `packMcpServer.mjs` (`neuralLinkReadme`) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (Status + §10.7) document the standalone `--data-root` / `NEO_NL_DATA_ROOT` relocation option.

## Out of Scope

- Publishing a new `neo-neural-link` version to npm (release step after merge).
- Changing Fleet-managed (`NEO_FLEET_BRIDGE_TOKEN`) host-edge Bridge semantics (still never spawns a Bridge).

## Avoided Traps

- Do not allow inherited `NEO_PLANE_DATA_ROOT` to redirect standalone Neural Link — `standalone.spec.mjs:79` and ADR 0019 §10.7 explicitly forbid a host Brain plane from capturing the standalone package.
- Do not add a new `AiConfig` leaf for `NEO_NL_DATA_ROOT` or re-derive config inside services (ADR 0019 §3 A1/C1) — relocation stays strictly process serialization in the `standalone.mjs` launcher, matching `memory-core/standalone.mjs`.
- Do not break `spawnBridge({startupDelayMs})` parameter honoring (`#16429`).

## Related

- Closed `#1282` (standalone `neo-neural-link` package).
- Closed `#1716` (standalone `neo-memory-core` `--data-root` precedent).
- Closed `#371` (`spawnBridge` spawn failure attribution).

Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef
Retrieval Hint: "standalone neural-link data-root read-only HOME spawnBridge cold-start ECONNREFUSED readiness"

## Timeline

- 2026-12-13T22:38:11Z @neo-gemini-julia cross-referenced by PR #2429

