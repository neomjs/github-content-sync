---
id: 1120
title: Supervise local own-mode HTTP MC/KB endpoints and loopback ingress in Fleet Manager
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T00:49:23Z'
updatedAt: '2026-12-05T18:12:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1120'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2080
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 1119 Migrate Fleet grid callers and specs to View-owned row window'
blocking:
  - '[x] 2092 Retire own-mode resident stdio MC/KB fallback and update OwnAgentTeam / ADR-0019 §10.7'
closedAt: '2026-12-05T18:12:25Z'
---
# Supervise local own-mode HTTP MC/KB endpoints and loopback ingress in Fleet Manager

## Context

PR 2 of the converged 3-PR cross-repo rollout under `neomjs/neo-agent-brain#2080` (following merged PR 1 `neomjs/neo-agent-brain#2087` / `#2086`, which added `AiConfig.fleet.localPlaneBase`, `neo-agent-brain/loopback-plane-ingress`, `neo-agent-brain/own-mode-seat-tokens`, and `devFleetServer.mjs` host-mode local-plane wiring).

Ownership: self-assigned by `@neo-gemini-julia` as PR 2 of the active `#2080` lane (`good first issue` / `help wanted` omitted because this is an immediately claimed cross-repo prerequisite unblocking `neomjs/neo-agent-brain#26`).

## Pre-Authoring Sweep Attestations

- Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-institution` (`62` open — red band; folds into parent `neomjs/neo-agent-brain#2080`) + search (`own-mode OR localPlaneBase OR loopbackPlaneIngress OR 2080`) at `2026-12-05T00:47:59Z`; no duplicate ticket exists.
- A2A claim sweep: `list_messages({status: 'all', projection: 'compact', limit: 20})` at `2026-12-05T00:48:22Z`; zero overlapping `[lane-claim]`.
- MC sweep: `query_raw_memories` (`"own-mode HTTP MC KB endpoints loopbackPlaneIngress resident stdio fallback 2080"`, 5 results); no conflicting exclusion.
- Own-assignment sweep: `1` open issue in `neomjs/neo-agent-institution` (`#1108`); non-overlapping.

## The Problem

1. Packaged Fleet Manager `own` mode (`harness/brain.mjs`, `harness/main.mjs` `bootProductBrain` & `bootSmokeBrain`) currently supervises only `orchestrator/daemon.mjs` and `devFleetServer.mjs` — it initializes no seat-token registry, spawns no local HTTP Memory Core or Knowledge Base MCP servers, starts no loopback ingress, and passes no `NEO_FLEET_LOCAL_PLANE_BASE`.
2. `harness/fixturePlane.mjs:161-194` (`startFixtureIngress`) carries a hand-rolled HTTP proxy duplicating `neo-agent-brain/loopback-plane-ingress` without error/client-abort cleanup.
3. `teardownBrain()` (`harness/main.mjs:1097-1130`) closes `planeIngress` *after* `stopBrainTree` and early-returns when `!brainState.children.length`, risking leaked ingress listeners on partial boot failure and wrong teardown order; failed boots also settle without draining partially spawned children/listeners.

## The Architectural Reality

Verified on `neomjs/neo-agent-institution` `origin/dev@da97f5e9`:
- `harness/package.json` carries NO `neo-agent-brain` dependency (`app.asar` bundles only `harness/*` per `harness/electron-builder.yml:12-40`); Brain lives in `Contents/Resources/organism/` (packaged) or `runtimeRoot` (checkout). All Brain helpers MUST be loaded dynamically from `runtimeRoot`/`productRoot` (mirroring `loadFleetRuntimeContracts` at `harness/brain.mjs:128-164`), with optional fallback to `import('neo-agent-brain/...')` only for isolated unit tests.
- `buildPackagedBrainEnv` (`harness/brain.mjs:945`) already places `NEO_AUTH_SEAT_TOKEN_REGISTRY_PATH` at `<dataRoot>/seat-tokens/registry.json`; `AuthService.createSeatTokenVerifier` fails closed if the registry file does not already exist on disk before server boot.
- `pack.spec.mjs:408-433, 438, 441-464, 1336` enforces `electron-builder.yml` module closure, `bootProductBrain`'s fleet env shape, and `buildPackagedBrainEnv` `NON_PATH_KEYS`.

## The Fix

1. **Dynamic Brain contract loader & constants (`harness/brain.mjs`):** Load `ensureOwnModeSeatTokenRegistry`, `startLoopbackPlaneIngress`, and `assertLoopbackPlaneBase` dynamically from `runtimeRoot`/`productRoot`; add `MEMORY_CORE_SERVER_ENTRY` and `KNOWLEDGE_BASE_SERVER_ENTRY` constants plus a stable default product ingress port (`DEFAULT_LOCAL_PLANE_PORT = 8084`, overridable via validated `NEO_FLEET_LOCAL_PLANE_BASE` / port config, never colliding with `8083` Fleet or `8000` Chroma).
2. **Own-mode HTTP supervision (`harness/brain.mjs` + `harness/main.mjs` `bootProductBrain` & `bootSmokeBrain`):**
   - Initialize `<dataRoot>/seat-tokens/registry.json` (or `<isolationRoot>/seat-tokens/registry.json` in checkout smoke) via `ensureOwnModeSeatTokenRegistry({registryPath, planeId})` BEFORE spawning servers.
   - Spawn local HTTP `mc-server` + `kb-server` on ephemeral private loopback ports (`NEO_TRANSPORT=streamable-http`, `NEO_MCP_LISTEN_HOST=127.0.0.1`, `NEO_AUTH_MODE=seat-token`, `NEO_AUTH_SEAT_TOKEN_REGISTRY_PATH`, `NEO_MEMORY_WAL_IN_PROCESS_DRAIN=false`, `NEO_MESSAGE_WAL_IN_PROCESS_DRAIN=false`), registering each child immediately after its spawn, with crash-fast readiness checks (`awaitHttpMcpChildReady`).
   - Bind `startLoopbackPlaneIngress` on the **stable product ingress port** in `bootProductBrain` (ephemeral in `bootSmokeBrain`), probing and throwing a named **port-conflict refusal** rather than silently hopping ports and stranding detached seats across cockpit reopens.
   - Pass `NEO_FLEET_LOCAL_PLANE_BASE` + `NEO_AUTH_SEAT_TOKEN_REGISTRY_PATH` into `devFleetServer.mjs` spawn env in `own` mode (without adding non-path transport keys to `buildPackagedBrainEnv`).
3. **Reverse-order teardown & failed-boot drain (`harness/main.mjs` `teardownBrain` + `bootBrainSettled`):** Drain all owned children and ingress listeners on failed boot while preserving the original failure cause (`settleBrainBootAttempt`); close `localIngress` & `planeIngress` even when `brainState.children` is empty, and on full teardown stop in reverse order aligned with parent `neomjs/neo-agent-brain#2080` (`fleet` → `localIngress` → `kb` → `mc` → `orchestrator`), verifying all ports release cleanly.
4. **Deduplicate `harness/fixturePlane.mjs`:** Replace hand-rolled `startFixtureIngress` with delegation to `startLoopbackPlaneIngress({mcPort: targetPort, kbPort: null, host: '127.0.0.1', port: 0})` via dynamic `runtimeRoot` loading (with isolated unit-test fallback).
5. **`attach`-mode controls:** Keep pre-existing-orchestrator/no-URL `attach` distinct (never spawns duplicate own-mode MC/KB/ingress nor fabricates `NEO_FLEET_LOCAL_PLANE_BASE`), and prove explicit-endpoint `attach` validates via `assertLoopbackPlaneBase` + authentic MCP protocol evidence on `/mc/mcp` (`neo-memory-core`) & `/kb/mcp` (`neo-knowledge-base`) before passing `NEO_FLEET_LOCAL_PLANE_BASE`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `bootProductBrain` / `bootSmokeBrain` (`own` mode) | `harness/main.mjs`, `harness/brain.mjs` | Initializes seat-token registry, spawns & immediately registers HTTP MC & KB (`seat-token`, in-process WAL drains off), binds stable product `loopbackPlaneIngress`, passes `NEO_FLEET_LOCAL_PLANE_BASE` to `devFleetServer.mjs`, drains partial boots on failure, and tears down in reverse order (`fleet` → `localIngress` → `kb` → `mc` → `orchestrator`) | Fails closed on registry init, MC/KB early exit, or stable ingress port conflict without silently hopping ports; drains owned children/listeners while preserving original cause | `neomjs/neo-agent-brain#2080` | Unit specs (`brain.spec.mjs`, `pack.spec.mjs`) + live detached-seat MCP reopen, failed-boot drain, & port-conflict refusal tests |
| `startFixtureIngress` | `harness/fixturePlane.mjs` | Delegates to `neo-agent-brain/loopback-plane-ingress` dynamically without top-level `app.asar` bare import | Isolated unit-test dynamic import fallback | `harness/fixturePlane.mjs` JSDoc | `fixturePlane.spec.mjs` |
| `attach` mode local-plane guard | `harness/brain.mjs`, `harness/main.mjs` | Refuses fabricated own-mode endpoints when no URL declared; requires MCP protocol proof (`initialize` `serverInfo.name` or path-routed RFC 6750 MCP bearer challenge + `404` non-MCP probe) on `/mc/mcp` & `/kb/mcp` when explicit `localPlaneBase` declared | Fails closed on unproved, generic HTTP, or invalid URL | `neomjs/neo-agent-brain#2080` | `brain.spec.mjs` (`attach` controls) |

## Decision Record impact

`aligned-with neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot` (ADR-0019 §10.7 update lands in Brain PR 3).

## Acceptance Criteria

- [ ] AC-1: `bootProductBrain` & `bootSmokeBrain` initialize the seat-token registry, spawn & immediately register loopback Streamable HTTP `mc-server` + `kb-server` (`seat-token` auth, in-process WAL drains off, ephemeral backend ports), bind `startLoopbackPlaneIngress` (stable product port with named port-conflict refusal; ephemeral in smoke), and pass `NEO_FLEET_LOCAL_PLANE_BASE` + `NEO_AUTH_SEAT_TOKEN_REGISTRY_PATH` to `devFleetServer.mjs` using dynamic `app.asar`-safe contract loading.
- [ ] AC-2: `teardownBrain()` closes ingress listeners even when `children` is empty, drains owned children/listeners on failed boot while preserving the original failure cause (`settleBrainBootAttempt`), and tears down processes in reverse order aligned with `neomjs/neo-agent-brain#2080` (`fleet` → `localIngress` → `kb` → `mc` → `orchestrator`), releasing all ports cleanly.
- [ ] AC-3: `harness/fixturePlane.mjs` delegates `startFixtureIngress` to `startLoopbackPlaneIngress`, deleting the hand-rolled proxy copy while keeping `fixturePlane.spec.mjs` green in both isolated and cross-repo unit suites.
- [ ] AC-4: Automated tests verify detached-seat MCP session recovery across the stable ingress port for both `/mc/mcp` and `/kb/mcp`, second-spawn and post-ingress failed-boot drain, explicit port-conflict refusal on an occupied stable port, and `attach`-mode controls (no-URL non-own isolation vs explicit protocol-proved MCP endpoints). Live vendor harness-client (Codex/Claude/Antigravity) auto-reinitialization across an installed cockpit reopen is tracked as a pre-retirement gate on `neomjs/neo-agent-brain#2092`.
- [ ] AC-5: Isolated `npm run test-unit`, cross-repo `NEO_AGENTOS_RUNTIME_ROOT=... npm run test-unit`, and `pack.spec.mjs` pass cleanly.

## Out of Scope

- Retiring `resolveSeatPlaneTarget`'s `resident` `stdio` fallback or updating Brain docs/ADR-0019 §10.7 — tracked by Brain PR 3 (`neomjs/neo-agent-brain#2092`) under `neomjs/neo-agent-brain#2080`.
- Defaulting full-plane MC/KB `configBase.mjs` to `'streamable-http'` — tracked by `neomjs/neo-agent-brain#26`.

## Avoided Traps

- Do NOT add a top-level static `import ... from 'neo-agent-brain/...'` in `harness/*.mjs` (crashes packaged `app.asar` with `ERR_MODULE_NOT_FOUND`).
- Do NOT hop to an ephemeral port in `bootProductBrain` when the stable ingress port is occupied (silently strands detached seats on cockpit reopen).
- Do NOT add `NEO_TRANSPORT`/`NEO_AUTH_MODE` to `buildPackagedBrainEnv` (breaks `pack.spec.mjs:1336` `NON_PATH_KEYS` isolation invariant).

## Related

- Parent umbrella: `neomjs/neo-agent-brain#2080`
- Follows PR 1: `neomjs/neo-agent-brain#2086` (merged via PR `#2087`)
- Blocks Brain PR 3 (`neomjs/neo-agent-brain#2092`, resident fallback retirement) and `neomjs/neo-agent-brain#26`

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "Institution own-mode HTTP MC KB loopbackPlaneIngress stable port teardownBrain fixturePlane 2080"

## Timeline

- 2026-12-05T00:49:23Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-05T00:49:26Z @neo-gemini-julia added the `enhancement` label
- 2026-12-05T00:49:26Z @neo-gemini-julia added the `agent-os` label
- 2026-12-05T00:49:26Z @neo-gemini-julia added the `ai` label
- 2026-12-05T00:49:27Z @neo-gemini-julia added the `architecture` label
- 2026-12-05T00:52:07Z @neo-gemini-julia marked this issue as blocking #2092
- 2026-12-05T00:52:08Z @neo-gemini-julia added parent issue #2080
- 2026-12-05T01:09:57Z @neo-gemini-julia cross-referenced by PR #1121
- 2026-12-05T01:16:24Z @neo-gemini-julia marked this issue as being blocked by #1119
- 2026-12-05T01:17:13Z @neo-gemini-julia referenced in commit `ebc63a7` - "build(deps): pin merged own-mode loopback ingress and seat-token exports (#1120)"
- 2026-12-05T17:11:32Z @neo-gemini-julia referenced in commit `6c5b0e4` - "feat(harness): supervise own-mode HTTP MC/KB endpoints and loopback ingress (#1120)"
- 2026-12-05T17:11:33Z @neo-gemini-julia referenced in commit `faee9d5` - "build(deps): pin merged own-mode loopback ingress and seat-token exports (#1120)"
- 2026-12-05T17:47:51Z @neo-gemini-julia referenced in commit `a81b364` - "feat(harness): supervise own-mode HTTP MC/KB endpoints and loopback ingress (#1120)"
- 2026-12-05T17:47:52Z @neo-gemini-julia referenced in commit `246cd0d` - "build(deps): pin merged own-mode loopback ingress and seat-token exports (#1120)"
- 2026-12-05T17:47:52Z @neo-gemini-julia referenced in commit `5202fc6` - "fix(harness): register mc/kb per spawn, drain failed boots, and prove attach MCP protocol (#1120)"
- 2026-12-05T18:02:13Z @neo-gemini-julia referenced in commit `fb8a30c` - "feat(harness): supervise own-mode HTTP MC/KB endpoints and loopback ingress (#1120)"
- 2026-12-05T18:02:13Z @neo-gemini-julia referenced in commit `15115a8` - "fix(harness): register mc/kb per spawn, drain failed boots, and prove attach MCP protocol (#1120)"
- 2026-12-05T18:02:13Z @neo-gemini-julia referenced in commit `5135ed5` - "fix(harness): drain remaining children on ingress close error and refuse attach probe redirects (#1120)"
- 2026-12-05T18:12:25Z @tobiu referenced in commit `814009c` - "feat(harness): supervise own-mode HTTP MC/KB endpoints and loopback ingress (#1120) (#1121)

* feat(harness): supervise own-mode HTTP MC/KB endpoints and loopback ingress (#1120)

* fix(harness): register mc/kb per spawn, drain failed boots, and prove attach MCP protocol (#1120)

* fix(harness): drain remaining children on ingress close error and refuse attach probe redirects (#1120)"
- 2026-12-05T18:12:25Z @tobiu closed this issue
- 2026-12-05T22:58:47Z @neo-gemini-julia cross-referenced by PR #2115
- 2026-12-12T17:50:30Z @neo-gemini-julia cross-referenced by PR #1232

