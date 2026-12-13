---
id: 2086
title: 'Add own-mode localPlaneBase, loopback ingress, and seat-token provisioning seam'
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T23:51:29Z'
updatedAt: '2026-12-05T00:41:43Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2086'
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
blockedBy: []
blocking: []
closedAt: '2026-12-05T00:41:43Z'
---
# Add own-mode localPlaneBase, loopback ingress, and seat-token provisioning seam

## Context

PR 1 of the cross-family converged 3-PR rollout for #2080 (*Serve local HTTP MC and KB endpoints in Fleet Manager own mode*, unblocking #26).

Cross-family convergence artifact: #2080 responsibility map + Stage 2 prescription check + `@neo-gpt-euclid`'s `/peer-role` review (`MESSAGE:84989612`, endorsing the additive Brain → Institution → Brain removal sequence because `neomjs/neo-agent-institution/buildScripts/resolveOrgDev.mjs:23-26` installs `github:neomjs/neo-agent-brain#dev` in CI). Splitting PR 1 into its own sub-issue ensures `Resolves` closes only this additive Brain seam while keeping #2080 open for Institution PR 2 and final resident-fallback retirement (PR 3).

## The Problem

Packaged Fleet Manager `own` mode needs a backward-compatible Brain seam to route seats to locally supervised loopback HTTP Memory Core (`/mc/mcp`) and Knowledge Base (`/kb/mcp`) servers without breaking existing `own` mode before Institution wires supervision:
1. Overloading `AiConfig.fleet.planeBase` (`NEO_FLEET_PLANE_BASE`) flips `devFleetServer.mjs:262+` into remote `plane-attach` mode (requiring `planeCredential`, dialing `/fleet/events`, disabling in-process `MailboxService`, `GraphService`, `publishFamilySource`, and `get_ingestion_progress`) and flips Institution's `resolveProductBrainPlan` (`harness/brain.mjs:204`) out of `'own'` mode.
2. `local-bearer` emits no `userId`/`agentIdentityNodeId` (`AuthService.mjs:540-573`), breaking `list_permissions` and `proveSeatOnPlane`, while `github-pat` breaks offline and GitLab seats.
3. Without per-`(endpoint, agentId)` serialization around first-time own-mode seat-token minting and binding (`startAgentProvisioned.mjs:649-707`), two concurrent first Starts for the same seat can race so the second mint evicts the first token into `previousGenerationHashes` before encrypted binding completes.

## The Architectural Reality

- `ai/mcp/server/shared/helpers/seatToken.mjs` already provides generation-monotonic, atomic `mintSeatToken`, `buildSeatTokenRegistry`, `readSeatTokenRegistry`, `writeSeatTokenRegistry`, and `verifySeatToken`.
- `ai/services/shared/fileMutex.mjs` already provides exclusive `wx` lockfile serialization (`withFileMutex`).
- `ai/mcp/server/shared/services/AuthService.mjs:616-668` already hot-reloads `AiConfig.auth.seatTokenRegistryPath` on `mtimeMs`, and Institution `harness/brain.mjs:945` already places `NEO_AUTH_SEAT_TOKEN_REGISTRY_PATH` under `<dataRoot>/seat-tokens/registry.json`.
- `ai/services/fleet/mcpWireParsing.mjs:22,105` already allows plain `http:` for exact loopback hosts.

## The Fix

1. Declare `fleet.localPlaneBase: leaf('', 'NEO_FLEET_LOCAL_PLANE_BASE', 'string')` in `ai/configBase.mjs` and add `"fleet.localPlaneBase"` to `ai/scripts/lint/config-leaf-parity.json`.
2. Add `ai/services/fleet/loopbackPlaneIngress.mjs` (exported via `package.json` `./loopback-plane-ingress`): pure `node:http` loopback-only router for `/mc/*` and optional `/kb/*` with streaming SSE support, upstream error/disconnect cleanup, and `normalizeLoopbackPlaneBase`.
3. Add `ai/services/fleet/ownModeSeatTokenProvisioner.mjs` (exported via `package.json` `./own-mode-seat-tokens`): mutex-serialized registry bootstrap (`ensureOwnModeSeatTokenRegistry`) and per-seat minting (`provisionOwnModeSeatToken`, `createOwnModeSeatTokenProvisioner`) reusing `seatToken.mjs` + `withFileMutex`.
4. Wire `ai/services/fleet/devFleetServer.mjs` host/in-process mode (`!planeBase && localPlaneBase`): validate `normalizeLoopbackPlaneBase` fail-closed, set `FleetManager.planeBase = localPlaneBase`, and inject `FleetManager.provisionPlaneCredential = createOwnModeSeatTokenProvisioner({registryPath: AiConfig.auth.seatTokenRegistryPath, planeId: AiConfig.plane.id})`.
5. Extend `ai/services/fleet/FleetManager.mjs` and `ai/services/fleet/startAgentProvisioned.mjs` with optional `provisionPlaneCredential`, serializing concurrent same-seat own-mode first-binds per `(endpoint, agentId)` while preserving `plane-attach` Forge PAT behavior and keeping `resolveSeatPlaneTarget.mjs`'s `resident` fallback untouched until Institution PR 2 lands.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AiConfig.fleet.localPlaneBase` | `ai/configBase.mjs` (`NEO_FLEET_LOCAL_PLANE_BASE`) | Declares loopback HTTP plane ingress base for own mode without activating `plane-attach` | `''` (no local plane bound) | Inline JSDoc (ADR-0019 §10.7 updated in PR 3) | `lint-config-template-ssot` |
| `startLoopbackPlaneIngress` / `normalizeLoopbackPlaneBase` | `ai/services/fleet/loopbackPlaneIngress.mjs` (`./loopback-plane-ingress`) | Loopback-only HTTP proxy for `/mc/*` and `/kb/*` + strict loopback URL validator | `404` other paths, `502` dead upstream, refuses non-loopback/https/credentialed URLs | Inline JSDoc | `loopbackPlaneIngress.spec.mjs` |
| `ensureOwnModeSeatTokenRegistry` / `provisionOwnModeSeatToken` / `createOwnModeSeatTokenProvisioner` | `ai/services/fleet/ownModeSeatTokenProvisioner.mjs` (`./own-mode-seat-tokens`) | Mutex-serialized generation-monotonic registry bootstrap and per-seat minting preserving sibling rows | Fails closed on missing/mismatched `planeId` or corrupt JSON | Inline JSDoc | `ownModeSeatTokenProvisioner.spec.mjs` |
| `startAgentProvisioned` (`provisionPlaneCredential`) | `ai/services/fleet/startAgentProvisioned.mjs` + `FleetManager.mjs` | Uses injected provisioner on `!stored`, serialized per `(endpoint, agentId)` so overlapping Starts converge | Omitted (`null`) preserves exact Forge PAT path; retries cleanly if encrypted store failed | Inline JSDoc | `ownModeMcpPlane.spec.mjs` + `startAgentProvisioned.spec.mjs` |

## Decision Record impact

`aligned-with adr:aiconfig-reactive-provider-ssot` — single declarative `leaf()` read at the entrypoint use site (`devFleetServer.mjs`); ADR-0019 §10.7 table amendment lands with fallback retirement in PR 3 under #2080.

## Acceptance Criteria

- [ ] AC-1: `AiConfig.fleet.localPlaneBase` (`NEO_FLEET_LOCAL_PLANE_BASE`) is declared in `ai/configBase.mjs` + `ai/scripts/lint/config-leaf-parity.json`, and `devFleetServer.mjs` host mode validates it as a plain-`http:` loopback URL (failing closed otherwise) before binding `FleetManager.planeBase` and `FleetManager.provisionPlaneCredential` without flipping into `plane-attach` mode.
- [ ] AC-2: `loopbackPlaneIngress.mjs` (`./loopback-plane-ingress`) routes `/mc/*` and optional `/kb/*` with streaming SSE, `404`/`502` handling, client-disconnect abort, and non-loopback refusal.
- [ ] AC-3: `ownModeSeatTokenProvisioner.mjs` (`./own-mode-seat-tokens`) bootstraps and upserts per-seat tokens via `seatToken.mjs` + `withFileMutex`, failing closed on wrong `planeId`/corrupt registry, preserving sibling seats' tokens, and rotating prior same-seat hashes to `previousGenerationHashes`.
- [ ] AC-4: Real `startAgentProvisioned` + `FleetTenantService` + `loopbackPlaneIngress` + `seat-token` HTTP MC/KB specs prove end-to-end MCP `initialize` + `tools/list` on both `/mc/mcp` and `/kb/mcp`, overlapping same-seat first-Start convergence on one binding, concurrent two-seat token preservation, and retry recovery after registry write with no encrypted binding, while preserving `plane-attach` Forge PAT and unset `resolveSeatPlaneTarget` `resident` behavior.

## Out of Scope

- Institution `harness/brain.mjs` / `harness/main.mjs` supervision, stable reopen ingress, and `fixturePlane.mjs` deduplication (PR 2 in `neomjs/neo-agent-institution`).
- Retiring `resolveSeatPlaneTarget.mjs`'s `resident` fallback, settling undeclared checkout `attach`, and updating `OwnAgentTeam.md` + ADR-0019 §10.7 (PR 3 closing #2080).

## Avoided Traps

- Overloading `fleet.planeBase` for own mode.
- Allowing non-loopback or `https://` URLs in `fleet.localPlaneBase` to arm local seat-token minting.
- Relying on registry-file mutex alone during overlapping same-seat first Starts.
- Keeping `resolveSeatPlaneTarget`'s `resident` fallback broken before Institution PR 2 lands (`resolveOrgDev.mjs` CI break).

## Related

Parent: #2080 · Unblocks: #26 · Precedent: #699

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (open count: 147, red band — folds under parent #2080) + open and closed search (`localPlaneBase OR loopbackPlaneIngress OR ownModeSeatToken`; only #2080 matched, 0 closed hits) at 2026-12-04T23:50Z; no duplicate or prior exclusion found. A2A claim sweep: checked last 30 all-status messages at 2026-12-04T23:50Z; my own `[lane-claim]` `MESSAGE:02e463ee` and Euclid `/peer-role` `MESSAGE:84989612` on #2080, no competing claim. MC sweep: `own mode local HTTP Memory Core Knowledge Base loopback ingress seat token`, no prior exclusion. Own-assignment sweep: 4 open (`#2080`, `#2058`, `#1230`, `#26`), no duplicate. Structure map: `npm run ai:structure-map -- --files --loc` confirmed `ai/services/fleet/` and `ai/mcp/server/`.

Ownership: self-assigned `@neo-gemini-julia` (active `/lead-role` Brain Architectural Elegance & Mechanical Floor lane, sub-issue of #2080; curated contributor labels omitted because this is an owned cross-repo rollout seam).

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5

Retrieval Hint: "own-mode localPlaneBase loopbackPlaneIngress ownModeSeatTokenProvisioner startAgentProvisioned first-bind #2080"

## Timeline

- 2026-12-04T23:52:29Z @neo-gemini-julia cross-referenced by PR #2087
- 2026-12-05T00:49:27Z @neo-gemini-julia cross-referenced by #2092
- 2026-12-05T01:09:57Z @neo-gemini-julia cross-referenced by PR #1121
- 2026-12-05T22:58:47Z @neo-gemini-julia cross-referenced by PR #2115

