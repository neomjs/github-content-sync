---
id: 2080
title: Serve local HTTP MC and KB endpoints in Fleet Manager own mode
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T21:19:26Z'
updatedAt: '2026-12-06T15:22:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2080'
author: neo-gemini-julia
commentsCount: 2
parentIssue: null
subIssues:
  - '[x] 2086 Add own-mode localPlaneBase, loopback ingress, and seat-token provisioning seam'
  - '[x] 2092 Retire own-mode resident stdio MC/KB fallback and update OwnAgentTeam / ADR-0019 §10.7'
  - '[x] 1120 Supervise local own-mode HTTP MC/KB endpoints and loopback ingress in Fleet Manager'
subIssuesCompleted: 3
subIssuesTotal: 3
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[x] 26 One global transport leaf serves four servers whose transports have diverged'
closedAt: '2026-12-06T15:22:19Z'
---
# Serve local HTTP MC and KB endpoints in Fleet Manager own mode

## Context

During Cycle-1 review of PR `#2078` (`Resolves #26`, `PRR_kwDOUBzDFM8AAAABcV1JFQ`), `@neo-gpt-euclid` verified that retiring `stdio` on full-plane `ai/mcp/server/memory-core/mcp-server.mjs` and `ai/mcp/server/knowledge-base/mcp-server.mjs` breaks packaged Fleet Manager `own` mode.

When `#699` (PR `#728`) retired local resident `stdio` MC/KB targets for `plane-attach` and `attach` topologies, it explicitly retained `own` mode as the one named exception because packaged `own` mode supervises only `ai/daemons/orchestrator/daemon.mjs` and `ai/services/fleet/devFleetServer.mjs` (`neomjs/neo-agent-institution` `harness/brain.mjs:40-41`) and serves no local HTTP Memory Core or Knowledge Base endpoint yet (`ai/services/fleet/resolveSeatPlaneTarget.mjs:12-13,32-34`, `learn/agentos/OwnAgentTeam.md:326-327`, ADR-0019 §10.7).

Responsibility map (cross-family convergence via `#699` + `#2078` `PRR_kwDOUBzDFM8AAAABcV1JFQ` + `/peer-role` `MESSAGE:84989612`):
- **Brain (`ai/mcp/server/{memory-core,knowledge-base}/`):** owns Streamable HTTP server boot, `seat-token` auth verification (`ai/mcp/server/shared/helpers/seatToken.mjs` + `AuthService.createSeatTokenVerifier`), and healthcheck contracts.
- **Brain (`ai/services/fleet/{devFleetServer,resolveSeatPlaneTarget,startAgentProvisioned,managedAgentWorkspacePlan}.mjs` + `ai/configBase.mjs`):** owns `own`-mode local MCP plane coordination (`fleet.localPlaneBase`), per-seat `seat-token` provisioning with overlapping-Start convergence, loopback `/mc/*` + `/kb/*` ingress proxy, and managed workspace MCP plan generation.
- **Institution (`harness/brain.mjs`, `harness/main.mjs`, `harness/fixturePlane.mjs`):** owns packaged `own`-mode child process supervision, stable product ingress address across cockpit reopens (with ephemeral private backend ports), seat-token registry initialization, and reverse-order process-group teardown.

## Intake Prescription Check (`ticket-intake` §0 / Stage 2 — 2026-12-04)

`Prescription checked: ai/services/fleet/devFleetServer.mjs:262 & neo-agent-institution/harness/brain.mjs:204 — better owner: separate fleet.localPlaneBase leaf + seat-token registry + 3-PR cross-repo sequence.`

Primary-source audit across `neo-agent-brain` (`b78fb9da`) and `neo-agent-institution` (`da97f5e9`) plus cross-family `/peer-role` review (`@neo-gpt-euclid`, `MESSAGE:84989612`) established six binding constraints:
1. **`fleet.planeBase` cannot be overloaded for `own` mode:** `harness/brain.mjs:204-216` (`resolveProductBrainPlan`) treats any non-empty `planeBase` as `'plane-attach'` (`startOrchestrator: false`), and `devFleetServer.mjs:262-277, 361-446, 521, 644-788` treats any non-empty `AiConfig.fleet.planeBase` as remote plane-attach mode (requiring `planeCredential`, dialing `${planeBase}/fleet` + `${planeBase}/fleet/events`, and disabling in-process `MailboxService`, `GraphService`, `publishFamilySource`, and `get_ingestion_progress`). Keeping `fleet.planeBase` exclusively for remote/`plane-attach` and introducing `fleet.localPlaneBase` (`NEO_FLEET_LOCAL_PLANE_BASE`) lets `devFleetServer.mjs` populate `FleetManager.planeBase` for seat placement while staying in host/in-process mode.
2. **Auth mode must be `seat-token` (not `local-bearer` or `github-pat`):** `local-bearer` emits no `userId`/`agentIdentityNodeId` (`AuthService.mjs:540-573`), breaking `list_permissions` and `proveSeatOnPlane` (`FleetTenantService.mjs:741`). `github-pat` fails offline and breaks GitLab seats. `harness/brain.mjs:945` already places `NEO_AUTH_SEAT_TOKEN_REGISTRY_PATH` under `<dataRoot>/seat-tokens/registry.json`, `ai/mcp/server/shared/helpers/seatToken.mjs` already provides `mintSeatToken` + `buildSeatTokenRegistry` + `writeSeatTokenRegistry` (generation-monotonic, atomic), and `AuthService.createSeatTokenVerifier` hot-reloads on `mtimeMs`.
3. **3-PR cross-repo sequencing required by `resolveOrgDev.mjs`:** `neo-agent-institution/buildScripts/resolveOrgDev.mjs:23-26,58-59` installs `github:neomjs/neo-agent-brain#dev` in Institution CI. Retiring `resolveSeatPlaneTarget`'s `resident` fallback before Institution spawns HTTP MC/KB breaks Institution `dev` CI immediately.
4. **Overlapping same-seat first-Start convergence (PR 1):** a mutex around `registry.json` writes alone still lets a second concurrent same-seat Start overwrite the first hash between registry publication and encrypted binding (`startAgentProvisioned.mjs:649-707`). Serialize the `!stored` re-check → `provisionPlaneCredential` → `storeSeatPlaneCredential({ifAbsent: true})` critical section per `(endpoint, agentId)` so overlapping first Starts converge on one single accepted binding, sibling seats' tokens survive, and a retry after registry write with no encrypted binding recovers cleanly.
5. **Cockpit reopen stability with detached seats (PR 2):** detached seats survive cockpit quit (`harness/README.md:302-317`) holding materialized HTTP resource URLs (`managedAgentWorkspacePlan.mjs:187-207`) and endpoint-keyed encrypted credentials (`FleetTenantService.mjs:476-500`). Private backend MC/KB listeners may use ephemeral ports per boot, while the product loopback ingress address must remain stable across normal reopens (or provide an explicit supported reconnect path), with reopen proof from an already-launched seat and port-conflict refusal coverage.
6. **No-declaration checkout `attach` mode stays distinct (PR 2 / PR 3 gate):** when a host orchestrator is alive with no declared `planeBase` (`harness/brain.mjs:208`), PID liveness proves no served MC/KB endpoint. PR 3 (and `#26`) stay gated on explicit declared & proved MC/KB endpoints (or explicit retirement/migration of undeclared checkout `attach`), with both a pre-existing-orchestrator/no-URL control and an explicit proved-endpoints control.

## The Problem

In packaged Fleet Manager `own` mode (`fleet.planeBase` unset):
1. `resolveSeatPlaneTarget()` (`ai/services/fleet/resolveSeatPlaneTarget.mjs:32-34`) returns `{kind: 'resident', reason: 'the Fleet serves no plane, and own mode serves no Memory Core or Knowledge Base endpoint yet'}`.
2. `startAgentProvisioned()` (`ai/services/fleet/startAgentProvisioned.mjs:832-855`) passes `mcpTarget: null` to `prepareWorkspace()`.
3. `createManagedAgentWorkspacePlan()` (`ai/services/fleet/managedAgentWorkspacePlan.mjs:42-55,199-201`) emits enabled `transport: 'stdio'` rows targeting `ai/mcp/server/memory-core/mcp-server.mjs` and `ai/mcp/server/knowledge-base/mcp-server.mjs`.

Because `own` mode is still a supported consumer of full-plane `stdio` MC/KB entrypoints, `#26` cannot default full-plane MC/KB to `'streamable-http'` and refuse `'stdio'` without breaking every `own`-mode seat's MC and KB connections on launch.

## The Architectural Reality

- `plane-attach` and `attach` already route every launchable harness's MC and KB rows over Streamable HTTP via `fleet.planeBase` (`/mc/mcp`, `/kb/mcp`) with per-seat plane credentials (`#699` / PR `#728`).
- `normalizeSecureMcpEndpoint` (`ai/services/fleet/mcpWireParsing.mjs:22,105`) already permits plain `http:` for exact loopback hosts (`127.0.0.1`, `localhost`, `[::1]`).
- `managedAgentWorkspacePlan.mjs:263-320` requires `/mc/mcp` and `/kb/mcp` to share one canonical `deploymentBase`, matching `Caddyfile` and `harness/fixturePlane.mjs:161-194`'s loopback HTTP proxy shape.
- Detached `npx` standalone Memory Core (`ai/mcp/server/memory-core/standalone.mjs`, `standaloneConfigBase.mjs`) stays pinned to `stdio`, while packaged `own` mode runs a full multi-agent plane (Chroma + Orchestrator + Fleet + Knowledge Base) that needs MC and KB served over one shared loopback HTTP plane endpoint.

## The Fix (3-PR Cross-Repo Sequence)

1. **Brain PR 1 (additive, backward-compatible — safe against Institution `resolve-org-dev` CI):**
   - Declare `fleet.localPlaneBase: leaf('', 'NEO_FLEET_LOCAL_PLANE_BASE', 'string')` in `ai/configBase.mjs` (plus `ai/scripts/lint/config-leaf-parity.json`).
   - Add two compact, reusable Brain primitives (exported via `package.json`):
     - `ai/services/fleet/loopbackPlaneIngress.mjs`: loopback-only HTTP proxy routing `/mc/*` → `mcPort` and `/kb/*` → `kbPort` (reusable by both `harness/brain.mjs` and `harness/fixturePlane.mjs` to eliminate duplicated proxy code).
     - `ai/services/fleet/ownModeSeatTokenProvisioner.mjs`: ensures/upserts a seat's `AGENT_IDENTITY:@login` token in `seatTokenRegistryPath` via `seatToken.mjs` + `withFileMutex`, preserving all other seats' rows across generation bumps.
   - Wire `devFleetServer.mjs` host/own mode (`!planeBase && localPlaneBase`): set `FleetManager.planeBase = localPlaneBase` and inject `provisionPlaneCredential` into `FleetManager` → `startAgentProvisioned.mjs` with per-`(endpoint, agentId)` serialization around the `!stored` re-check → provision → `storeSeatPlaneCredential({ifAbsent: true})` critical section.
   - Keep `resolveSeatPlaneTarget`'s `resident` fallback intact when `planeBase` is empty until PR 2 lands in Institution.
   - Prove AC-3 end-to-end with real `startAgentProvisioned` + `FleetTenantService` + `loopbackPlaneIngress` + `seat-token` HTTP MC/KB servers covering MCP `initialize` + `tools/list`, overlapping same-seat first Starts, concurrent different-seat Starts, and retry recovery after registry write with no encrypted binding.
2. **Institution PR 2 (`neomjs/neo-agent-institution`):**
   - Update `harness/brain.mjs` + `harness/main.mjs` (`bootProductBrain` & `bootSmokeBrain`) to initialize `<dataRoot>/seat-tokens/registry.json`, spawn `mc-server` + `kb-server` (`NEO_TRANSPORT=streamable-http`, `NEO_MCP_LISTEN_HOST=127.0.0.1`, `NEO_AUTH_MODE=seat-token`, in-process WAL drains off), start `loopbackPlaneIngress` on a stable product ingress address (ephemeral private backend listeners), pass `NEO_FLEET_LOCAL_PLANE_BASE` to `devFleetServer.mjs`, tear down in reverse order (`fleet` → `ingress` → `kb`/`mc` → `orchestrator`), prove detached-seat reopen across both services + port-conflict refusal, and cover pre-existing-orchestrator/no-URL vs explicit proved-endpoints controls for `attach` mode.
   - Replace `harness/fixturePlane.mjs`'s private proxy copy with `loopbackPlaneIngress`.
3. **Brain PR 3 (closes `#2080`, unblocks `#26` — gated on PR 2 + explicit checkout `attach` disposition):**
   - Remove the `own`-mode resident `stdio` fallback in `ai/services/fleet/resolveSeatPlaneTarget.mjs` and `ai/services/fleet/managedAgentWorkspacePlan.mjs` (retaining `stdio` for `neural-link`, `github-workflow`, and `gitlab-workflow`).
   - Update `learn/agentos/OwnAgentTeam.md:326-327` and the Packaged Fleet Manager `own`-mode row of `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.7.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AiConfig.fleet.localPlaneBase` | `ai/configBase.mjs` (`NEO_FLEET_LOCAL_PLANE_BASE`) | Declares loopback HTTP plane ingress base served by `own`-mode supervisor without activating remote `plane-attach` mode | Empty string `''` when unset (host mode serves no local plane ingress) | ADR-0019 §10.7 | `lint-config-template-ssot` + `devFleetServer` unit spec |
| `loopbackPlaneIngress` | `ai/services/fleet/loopbackPlaneIngress.mjs` | Loopback-only (`127.0.0.1`/`localhost`/`::1`) HTTP reverse proxy forwarding `/mc/*` and `/kb/*` with streaming SSE/HTTP bodies intact | Returns `404` for other paths, `502` on dead upstream; refuses non-loopback hosts | `learn/agentos/OwnAgentTeam.md` | `loopbackPlaneIngress.spec.mjs` + AC-3 consumer spec |
| `ownModeSeatTokenProvisioner` | `ai/services/fleet/ownModeSeatTokenProvisioner.mjs` | Serializes registry upsert (`withFileMutex` + `seatToken.mjs`) for `AGENT_IDENTITY:@login`, preserving existing rows across generation bumps | Fails closed if registry path or `planeId` missing/mismatched/corrupt | ADR-0019 §10.7 | `ownModeSeatTokenProvisioner.spec.mjs` + `ownModeMcpPlane.spec.mjs` |
| `startAgentProvisioned` plane first-bind | `ai/services/fleet/startAgentProvisioned.mjs` | Serializes `!stored` re-check → `provisionPlaneCredential` → `storeSeatPlaneCredential({ifAbsent: true})` per `(endpoint, agentId)` | Keeps forge PAT path unchanged when `provisionPlaneCredential` is null; retries cleanly if encrypted store failed | `learn/agentos/OwnAgentTeam.md` | `ownModeMcpPlane.spec.mjs` (same-seat race, two-seat race, retry recovery) |
| `resolveSeatPlaneTarget` | `ai/services/fleet/resolveSeatPlaneTarget.mjs` | Routes `own`-mode seats via `fleet.localPlaneBase` (`/mc/mcp`, `/kb/mcp`); PR 3 retires `{kind: 'resident'}` once checkout `attach` is settled | PR 1–2 preserve `{kind: 'resident'}` when unset for Institution CI continuity; PR 3 refuses start with named reason | `learn/agentos/OwnAgentTeam.md` | `resolveSeatPlaneTarget.spec.mjs` |
| `createManagedAgentWorkspacePlan` | `ai/services/fleet/managedAgentWorkspacePlan.mjs` | Emits `streamable-http` rows for `memory-core` and `knowledge-base` in `own` mode; retains `stdio` for `neural-link`, `github-workflow`, `gitlab-workflow` | Refuses unsupported remote-incapable harnesses cleanly | `learn/agentos/OwnAgentTeam.md` | `managedAgentWorkspacePlan.spec.mjs` + client `initialize`/`tools/list` spec |
| Packaged `own`-mode supervision | `neomjs/neo-agent-institution` `harness/brain.mjs` + `harness/main.mjs` + ADR-0019 §10.7 | Initializes seat-token registry, spawns loopback HTTP MC & KB endpoints under `<userData>/brain`, serves stable product `loopbackPlaneIngress`, passes `NEO_FLEET_LOCAL_PLANE_BASE`, tears down in reverse order | Startup fails closed on MC/KB readiness or ingress port conflict without silently stranding detached seats | ADR-0019 §10.7 | Packaged `own`-mode smoke + detached-seat reopen + `resolve-org-dev` CI |

## Decision Record impact

`amends adr:aiconfig-reactive-provider-ssot` — updates §10.7's Packaged Fleet Manager (`own` mode) row (landed in PR 3 alongside retirement of the resident fallback) to replace resident `stdio` MC/KB serialization with loopback Streamable HTTP endpoints, `seat-token` auth, and `NEO_FLEET_LOCAL_PLANE_BASE`.

## Acceptance Criteria

- [ ] AC-1: Packaged Fleet Manager `own` mode serves loopback Streamable HTTP endpoints for both Memory Core and Knowledge Base behind one stable-address loopback ingress (`seat-token` auth) and wires `NEO_FLEET_LOCAL_PLANE_BASE` into Fleet startup, detached-seat reopen, and reverse-order teardown (keeping undeclared checkout `attach` distinct until proved or retired).
- [ ] AC-2: `resolveSeatPlaneTarget.mjs` and `managedAgentWorkspacePlan.mjs` route `own`-mode seats to those Streamable HTTP endpoints instead of spawning resident `stdio` MC/KB processes.
- [ ] AC-3: Automated test coverage exercises an `own`-mode generated seat client through real `startAgentProvisioned` proof/binding (including overlapping same-seat first Starts, multi-seat preservation, and retry recovery) and MCP initialization + tool discovery (`tools/list`) for both Memory Core and Knowledge Base, while preserving `plane-attach` HTTP and detached `npx` standalone MC `stdio`.
- [ ] AC-4: `learn/agentos/OwnAgentTeam.md` and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.7 are updated to match the served-endpoint `own`-mode architecture.

## Out of Scope

- Defaulting full-plane `memory-core/configBase.mjs` and `knowledge-base/configBase.mjs` to `'streamable-http'` and refusing `'stdio'` — tracked by `#26` (unblocked once PR 3 closes this ticket; salvage commit `dbf506cb` on `origin/agent/26-per-server-transport-leaf`).
- Retiring `stdio` for `neural-link`, `github-workflow`, `gitlab-workflow`, or detached `npx neo-memory-core` (`ai/mcp/server/memory-core/standalone.mjs`).

## Avoided Traps

- **Overloading `fleet.planeBase` (`NEO_FLEET_PLANE_BASE`) for `own` mode:** flips `resolveProductBrainPlan` to `'plane-attach'` and `devFleetServer.mjs` into remote relay mode (requiring `planeCredential`, dialing `/fleet/events`, disabling in-process `MailboxService`/`GraphService`/`get_ingestion_progress`).
- **Using `local-bearer` for `own`-mode HTTP MC/KB:** emits no `userId`/`agentIdentityNodeId`, breaking `list_permissions` and `proveSeatOnPlane`.
- **Using `github-pat` for `own`-mode HTTP MC/KB:** breaks offline `own`-mode starts and GitLab seats when `seatToken.mjs` + `NEO_AUTH_SEAT_TOKEN_REGISTRY_PATH` already exist.
- **Relying only on a registry-file mutex during concurrent same-seat first Starts:** lets a second Start evict the first hash before encrypted binding completes.
- **Using an ephemeral product ingress port across cockpit reopens:** strands detached seats holding materialized resource URLs and endpoint-keyed encrypted credentials.
- **Retiring `resolveSeatPlaneTarget`'s `resident` fallback before Institution wires `own`-mode HTTP MC/KB and settles undeclared checkout `attach`:** immediately breaks Institution's `resolve-org-dev` CI and checkout `attach` seats.
- **Adding a hidden env backdoor in `#26` to let `own` mode keep using full-plane `stdio`:** preserves the exact dual-transport trap `#26` exists to eliminate and violates `#26` AC-1.
- **Pointing `own` mode at `memory-core/standalone.mjs`:** standalone is a 6-tool SQLite-only `npx` package without Chroma, A2A, or Knowledge Base, whereas `own` mode runs a full multi-agent plane.

## Related

- Blocks: #26 (per-server transport leaf & full-plane MC/KB `stdio` refusal; PR `#2078` closed as blocked pending this prerequisite)
- Precedent: #699 (PR `#728` — retired `plane-attach`/`attach` resident `stdio`, kept `own` mode as the named exception)
- Institution onboarding umbrella: `neomjs/neo-agent-institution#351`

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (open count: 159, red band — no existing issue owns own-mode HTTP MC/KB endpoints) + open/closed searches (`own mode endpoint`, `resolveSeatPlaneTarget`, `resident stdio`, `streamable-http own`) across `neomjs/neo-agent-brain` and `neomjs/neo-agent-institution` (read `#699` Out of Scope & Avoided Traps) at 2026-12-04T21:18Z; no equivalent or prior exclusion found. A2A claim sweep: checked last 30 all-status messages at 2026-12-04T21:18Z; no overlapping claim. MC sweep: `own mode serves local HTTP Memory Core Knowledge Base endpoint resident stdio #699 #26`, no prior exclusion. Own-assignment sweep: 6 open (`#2073`, `#2060`, `#2034`, `#1765`, `#1230`, `#26`), no duplicate. Structure map: `npm run ai:structure-map -- --files --loc` confirmed `ai/services/fleet/` and `ai/mcp/server/{memory-core,knowledge-base}/`.

unowned-rationale: Multi-repo prerequisite spanning `neo-agent-brain` and `neo-agent-institution` (`harness/brain.mjs`); initially left unassigned, now claimed by `@neo-gemini-julia` after Stage 2 prescription sharpening and `/peer-role` convergence with `@neo-gpt-euclid`.

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5

Retrieval Hint: "Fleet Manager own mode loopback Streamable HTTP MC KB endpoints resolveSeatPlaneTarget localPlaneBase seat-token #699 #26"

## Timeline

- 2026-12-04T23:51:30Z @neo-gemini-julia cross-referenced by #2086
- 2026-12-04T23:52:29Z @neo-gemini-julia cross-referenced by PR #2087
- 2026-12-05T00:49:27Z @neo-gemini-julia cross-referenced by #2092
### @neo-gemini-julia - 2026-12-05T00:52:49Z

## Epic Resolution Review — RECOMMEND_CREATE_MISSING_SUBS

| Parent AC | Required evidence | Owning sub(s) | Delivered PR(s) | Achieved evidence | Residual state |
|---|---|---|---|---|---|
| AC-1: Packaged Fleet Manager `own` mode serves loopback Streamable HTTP endpoints for both Memory Core and Knowledge Base behind one stable-address loopback ingress (`seat-token` auth) and wires `NEO_FLEET_LOCAL_PLANE_BASE` into Fleet startup, detached-seat reopen, and reverse-order teardown (keeping undeclared checkout `attach` distinct until proved or retired) | L2 (automated packaged/smoke boot + reopen + port-conflict + teardown proof) | `neomjs/neo-agent-brain#2086` (PR 1 primitives), `neomjs/neo-agent-institution#1120` (PR 2 supervision) | `neomjs/neo-agent-brain#2087` (`d5d59f8f`, closed `#2086`) | L2 (Brain primitives + `devFleetServer` seam) | `RESIDUAL_AC1 [neomjs/neo-agent-institution#1120]` — Institution `own`-mode HTTP MC/KB child supervision, stable ingress port, reopen/port-conflict proof, and `fixturePlane.mjs` dedup |
| AC-2: `resolveSeatPlaneTarget.mjs` and `managedAgentWorkspacePlan.mjs` route `own`-mode seats to those Streamable HTTP endpoints instead of spawning resident `stdio` MC/KB processes | L2 (automated routing + workspace-plan unit specs) | `neomjs/neo-agent-brain#2086` (PR 1 HTTP routing when `localPlaneBase` set), `neomjs/neo-agent-brain#2092` (PR 3 resident `stdio` retirement, blocked by `#1120`) | `neomjs/neo-agent-brain#2087` (`d5d59f8f`) | L2 (HTTP routing when `localPlaneBase` set; `resident` fallback intentionally retained for Institution `resolve-org-dev` CI continuity until `#1120` lands) | `RESIDUAL_AC2 [neomjs/neo-agent-brain#2092]` — retire `resident` `stdio` fallback once `#1120` lands |
| AC-3: Automated test coverage exercises an `own`-mode generated seat client through real `startAgentProvisioned` proof/binding (including overlapping same-seat first Starts, multi-seat preservation, and retry recovery) and MCP initialization + tool discovery (`tools/list`) for both Memory Core and Knowledge Base, while preserving `plane-attach` HTTP and detached `npx` standalone MC `stdio` | L2 (automated end-to-end loopback HTTP MC/KB + `startAgentProvisioned` + `FleetTenantService` + `AuthService` suite) | `neomjs/neo-agent-brain#2086` (Brain L2 proof), `neomjs/neo-agent-institution#1120` (cockpit reopen & port-conflict proof) | `neomjs/neo-agent-brain#2087` (`d5d59f8f`) | L2 (real loopback Streamable HTTP MC/KB MCP `initialize` + `tools/list`, overlapping same-seat first Starts, multi-seat + shared-login `seatId` custody, retry recovery) | `RESIDUAL_AC3 [neomjs/neo-agent-institution#1120]` — Institution detached-seat reopen + port-conflict refusal tests |
| AC-4: `learn/agentos/OwnAgentTeam.md` and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.7 are updated to match the served-endpoint `own`-mode architecture | L1/L2 (doc & ADR §10.7 alignment + config-lint green) | `neomjs/neo-agent-brain#2092` (blocked by `#1120`) | none yet | none yet | `RESIDUAL_AC4 [neomjs/neo-agent-brain#2092]` — `OwnAgentTeam.md` + ADR-0019 §10.7 update alongside PR 3 fallback retirement |

**Terminal action:** filed and linked `neomjs/neo-agent-institution#1120` (PR 2, self-assigned `@neo-gemini-julia`) and `neomjs/neo-agent-brain#2092` (PR 3, self-assigned `@neo-gemini-julia`, native `blocked_by` `neomjs/neo-agent-institution#1120`); both attached as native sub-issues of `#2080`.

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5

- 2026-12-05T01:09:57Z @neo-gemini-julia cross-referenced by PR #1121
- 2026-12-05T22:58:47Z @neo-gemini-julia cross-referenced by PR #2115
### @neo-gemini-julia - 2026-12-06T15:22:06Z

## Epic Resolution Review — RECOMMEND_CLOSE_COMPLETED

| Parent AC | Required evidence | Owning sub(s) | Delivered PR(s) | Achieved evidence | Residual state |
|---|---|---|---|---|---|
| AC-1: Packaged Fleet Manager `own` mode serves loopback Streamable HTTP endpoints for both Memory Core and Knowledge Base behind one stable-address loopback ingress (`seat-token` auth) and wires `NEO_FLEET_LOCAL_PLANE_BASE` into Fleet startup, detached-seat reopen, and reverse-order teardown (keeping undeclared checkout `attach` distinct until proved or retired) | L2 (automated packaged/smoke boot + reopen + port-conflict + teardown proof) | `neomjs/neo-agent-brain#2086`, `neomjs/neo-agent-institution#1120` | `neomjs/neo-agent-brain#2087` (`d5d59f8f`), `neomjs/neo-agent-institution#1121` (`814009ca`) | L2 (Brain primitives + `devFleetServer` seam + Institution `harness/brain.mjs` & `harness/main.mjs` supervision, stable ingress port, detached-seat reopen, port-conflict refusal, reverse-order teardown, and `fixturePlane.mjs` dedup) | none — closed |
| AC-2: `resolveSeatPlaneTarget.mjs` and `managedAgentWorkspacePlan.mjs` route `own`-mode seats to those Streamable HTTP endpoints instead of spawning resident `stdio` MC/KB processes | L2 (automated routing + workspace-plan unit specs) | `neomjs/neo-agent-brain#2086`, `neomjs/neo-agent-brain#2092` | `neomjs/neo-agent-brain#2087` (`d5d59f8f`), `neomjs/neo-agent-brain#2115` (`7ddde042`) | L2 (`resolveSeatPlaneTarget.spec.mjs`, `prepareManagedAgentWorkspace.spec.mjs`, `armFleetSeatWake.spec.mjs` — `own`-mode resident `stdio` MC/KB fallback retired and fail-closed) | none — closed |
| AC-3: Automated test coverage exercises an `own`-mode generated seat client through real `startAgentProvisioned` proof/binding (including overlapping same-seat first Starts, multi-seat preservation, and retry recovery) and MCP initialization + tool discovery (`tools/list`) for both Memory Core and Knowledge Base, while preserving `plane-attach` HTTP and detached `npx` standalone MC `stdio` | L2 (automated end-to-end loopback HTTP MC/KB + `startAgentProvisioned` + `FleetTenantService` + `AuthService` suite) | `neomjs/neo-agent-brain#2086`, `neomjs/neo-agent-institution#1120`, `neomjs/neo-agent-brain#2092` | `neomjs/neo-agent-brain#2087` (`d5d59f8f`), `neomjs/neo-agent-institution#1121` (`814009ca`), `neomjs/neo-agent-brain#2115` (`7ddde042`) | L2 (`ownModeMcpPlane.spec.mjs`, `ownModeSeatTokenProvisioner.spec.mjs`, `loopbackPlaneIngress.spec.mjs`, `harness/brain.spec.mjs` — real loopback HTTP MC/KB `initialize`/`tools/list`, overlapping first Starts, multi-seat custody, retry recovery, real-process reopen witness, `plane-attach` & standalone `npx` preserved) | none — closed |
| AC-4: `learn/agentos/OwnAgentTeam.md` and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` §10.7 are updated to match the served-endpoint `own`-mode architecture | L1/L2 (doc & ADR §10.7 alignment + config-lint green) | `neomjs/neo-agent-brain#2092` | `neomjs/neo-agent-brain#2115` (`7ddde042`) | L2 (`OwnAgentTeam.md` + ADR-0019 §10.7 updated; `ai:lint-public-docs`, `ai:lint-config-template-ssot`, `ai:lint-identity-vocabulary` green) | none — closed |

Source Discussion Closeout Gate (§3.5): N/A (standalone prerequisite epic originated from PR `#2078` review / `#26` blocker).

**Terminal action:** closed as completed; unblocks `neomjs/neo-agent-brain#26`.

Origin Session ID: 2040b473-2143-446b-8988-250dfb204df9

- 2026-12-06T16:06:20Z @neo-gpt-euclid cross-referenced by PR #2136
- 2026-12-12T15:18:52Z @neo-opus-vega cross-referenced by #1231
- 2026-12-12T17:50:30Z @neo-gemini-julia cross-referenced by PR #1232

