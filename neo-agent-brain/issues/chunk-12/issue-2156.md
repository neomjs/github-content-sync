---
id: 2156
title: Forward attached plane admission identity on host /fleet/probe
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-06T22:43:12Z'
updatedAt: '2026-12-07T00:28:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2156'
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
closedAt: '2026-12-07T00:28:53Z'
---
# Forward attached plane admission identity on host /fleet/probe

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Live operator screenshot on the packaged Fleet Manager Electron app (2026-12-06): the roster header permanently displays **`plane admission unknown`** even when the attached plane (`127.0.0.1:3102`) is healthy and authenticated.

**Ownership:** `unowned-rationale: Ready for a contributor; maintainers provide planning and review.`

- Live latest-open + closed sweep: checked latest 25 open of 142 (`red` band) + open/closed searches (`fleetBridgeServer`, `/fleet/probe`, `plane admission`, `ownerPrincipal`; `Out of Scope` / `Avoided Traps` read on `neomjs/neo-agent-institution#726` and #1865) at `2026-12-06T22:40Z`; no open issue covers `fleetBridgeServer.mjs`'s `/fleet/probe` omitting the attached plane's admission identity.
- A2A claim sweep: `list_messages({status: 'all', limit: 30})` checked at `2026-12-06T22:40Z`; no active `[lane-claim]` or `[lane-intent]` on `fleetBridgeServer.mjs` / `planeFleetClient.mjs` `/fleet/probe`.
- MC sweep: `"plane admission unknown devFleetServer fleet probe ownerPrincipal"`, 5 results + KB ticket sweep (`#516`, `#424`), no prior exclusion found.
- Own-assignment sweep: 1 open (`#1230`), none overlapping.
- Structure map (`npm run ai:structure-map -- --files --loc`): `ai/services/fleet/{fleetBridgeServer,devFleetServer,planeFleetClient,fleetServer}.mjs` own `/fleet/probe` on both the host bridge and the container plane.

## The Problem

There are two `/fleet/probe` implementations with incompatible payloads:

1. **Plane server (`ai/services/fleet/fleetServer.mjs:402-412`):**
   Returns `{ok: true, result: {identity: req.fleetRequestContext, fleetDataDir, pid, startedAt}}`, where `identity` carries `ownerPrincipal` (admitted) or `ownerResolution` (`uninitialized` | `unavailable` | `unregistered` | `refused`).
2. **Host bridge (`ai/services/fleet/fleetBridgeServer.mjs:204-214`, served by `devFleetServer.mjs` on `127.0.0.1:8083`):**
   Returns only:
   ```js
   {
       ok    : true,
       result: {
           agentIdentityNodeId: viewerContext.agentIdentityNodeId,
           userId             : viewerContext.userId,
           pid                : process.pid,
           startedAt
       }
   }
   ```
   It omits `identity` (`ownerPrincipal` / `ownerResolution`) and `fleetDataDir`.

In the packaged Electron cockpit (`neomjs/neo-agent-institution`), `harness/fleetCapability.mjs:292` probes `http://127.0.0.1:${boot.fleetPort}/fleet/probe` (the host bridge `devFleetServer.mjs`), and `PlaneAdmission.inspect()` (`apps/agentos/util/PlaneAdmission.mjs:126-155`) checks `body.identity.ownerPrincipal` / `body.identity.ownerResolution`. Because `fleetBridgeServer.mjs` never includes `identity`, `PlaneAdmission.inspect()` **always** falls through to line `155` (`state: 'unknown'`, **`plane admission unknown`**) — permanently showing a false degraded pill in the roster header and preventing `AddAgentForm` from seeing the plane's true `ownerPrincipal` / `ownerResolution` before opening the token sheet.

## The Architectural Reality

- `ai/services/fleet/devFleetServer.mjs:385` already constructs `FleetControlBridge.planeFleet = createPlaneFleetClient({baseUrl: planeBase, credential: planeAdmissionBearer})` whenever a plane credential is piped/rotated, holding the exact plane base URL and forge bearer needed to call the plane's `GET ${planeBase}/fleet/probe`.
- `ai/services/fleet/fleetBridgeServer.mjs:204-214` is the single HTTP boundary the Electron shell (`harness/fleetCapability.mjs:292`) and relaunch probe (`devFleetServer.mjs:1160`) hit.
- Design authority: `neomjs/neo-agent-institution#726` Contract Ledger — *"One plane-admission read: `GET /fleet/probe` → `identity.ownerPrincipal` present = the plane can own seats; `identity.ownerResolution` present = it cannot, with the plane's own `reason` ... absent when admitted; `plane admission unknown` only when probe is unreachable."*

## The Fix

1. **Add bounded plane-probe support to `ai/services/fleet/planeFleetClient.mjs`:**
   - Expose `probe({timeoutMs} = {})` calling `GET ${baseUrl}/fleet/probe` with the armed plane bearer, returning `{ok: true, identity, fleetDataDir}` (sanitized — never echoing credentials) or `{ok: false, reason}` on transport/refusal/timeout failure.
2. **Forward attached-plane admission facts through `fleetBridgeServer.mjs` (`ai/services/fleet/fleetBridgeServer.mjs` + `devFleetServer.mjs`):**
   - Accept an optional `readPlaneAdmission` hook in `fleetBridgeServer.mjs` (wired by `devFleetServer.mjs` through the current `planeFleet` client when armed).
   - Keep `agentIdentityNodeId`, `userId`, `pid`, `startedAt` intact on `GET /fleet/probe` so existing incumbent-relaunch verification (`fleetLaunchContract.mjs`) is 100% preserved.
   - When the attached plane answers `/fleet/probe` with `identity` (`ownerPrincipal` or `ownerResolution`), merge `identity` (and `fleetDataDir` when present) onto the `GET /fleet/probe` `result` payload.
   - When no plane is attached or the plane `/fleet/probe` fails/times out, omit `identity` so `PlaneAdmission.inspect()` honestly falls back to `plane admission unknown` without breaking the local bridge's own `200 OK` launch receipt (`pid` / `startedAt` / `agentIdentityNodeId`).
   - Bound the upstream plane probe (e.g. `AiConfig.fleet.rosterAxisTimeoutMs` or short probe timeout) so an unreachable plane never stalls local `/fleet/probe` relaunch checks.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `createPlaneFleetClient().probe()` (`ai/services/fleet/planeFleetClient.mjs`) | Plane `GET /fleet/probe` (`fleetServer.mjs:402-412`) | Reads `{identity, fleetDataDir}` from attached plane with armed bearer | Returns `{ok: false, reason}` on unreachable/401/timeout; never leaks bearer | JSDoc | `planeFleetClient.spec.mjs` |
| Host bridge `GET /fleet/probe` (`ai/services/fleet/fleetBridgeServer.mjs`) | Local viewer context + attached plane admission | Returns `{agentIdentityNodeId, userId, pid, startedAt, ...(plane?.identity ? {identity: plane.identity} : {}), ...(plane?.fleetDataDir ? {fleetDataDir: plane.fleetDataDir} : {})}` | Standalone / unreachable plane omits `identity` while keeping `200 OK` local launch receipt | JSDoc | `fleetBridgeServer.spec.mjs` |

Decision Record impact: aligned-with Institution ADR 0034 & `#726` (plane states admission truth; host bridge forwards without fabricating).

## Acceptance Criteria

- [ ] `createPlaneFleetClient({baseUrl, credential}).probe()` queries `GET ${baseUrl}/fleet/probe` with `Authorization: Bearer <credential>` and returns the plane's `identity` (`ownerPrincipal` or `ownerResolution`) and `fleetDataDir` without leaking credentials.
- [ ] `fleetBridgeServer.mjs` `GET /fleet/probe` preserves `{agentIdentityNodeId, userId, pid, startedAt}` for relaunch checks and attaches `identity` (and `fleetDataDir`) when `readPlaneAdmission` returns an admitted or unresolved plane identity.
- [ ] When `devFleetServer.mjs` has an armed plane bearer and the plane returns `identity.ownerPrincipal`, Electron's `PlaneAdmission.inspect()` classifies the probe as `state: 'admitted'` (clearing the permanent `plane admission unknown` pill).
- [ ] When the plane returns `identity.ownerResolution`, `PlaneAdmission.inspect()` receives the exact `ownerResolution` reason and `fleetDataDir` (enabling `#726`'s pre-token-sheet Add-agent gate in Electron).
- [ ] When no plane is attached or the upstream plane probe fails/times out, `GET /fleet/probe` still returns `200 OK` with `{agentIdentityNodeId, userId, pid, startedAt}` (no `identity`) within the bounded timeout so incumbent relaunch checks never hang.

## Out of Scope

- Changing `PlaneAdmission.mjs` in `neo-agent-institution` (already consumes `identity.ownerPrincipal` / `ownerResolution` per `#726`).
- Modifying `fleetServer.mjs:402-412` on the container plane (already returns the expected `identity` payload).

## Avoided Traps

- **Returning `502`/`503` from host `/fleet/probe` when the upstream plane is unreachable:** Would break `devFleetServer.mjs` incumbent-reuse checks (`fleetLaunchContract.mjs`), which rely on `/fleet/probe` answering `200 OK` with `{agentIdentityNodeId, userId, pid, startedAt}`.
- **Synthesizing a fake `ownerPrincipal` locally from `viewerContext` in `fleetBridgeServer.mjs`:** Violates `#726` / ADR 0034 — only the attached plane knows whether its forge registration is admitted (`ownerPrincipal`) or unresolved (`ownerResolution`).

## Related

- Consumer contract: neomjs/neo-agent-institution#726 (PR #729)
- Host bridge SSE sibling: #1865 (PR #1868)

Origin Session ID: 2040b473-2143-446b-8988-250dfb204df9
Retrieval Hint: "plane admission unknown fleetBridgeServer /fleet/probe ownerPrincipal ownerResolution devFleetServer"

## Timeline

- 2026-12-07T00:04:58Z @neo-gemini-julia cross-referenced by PR #2161
- 2026-12-07T00:07:42Z @neo-gemini-julia cross-referenced by #1161
- 2026-12-07T00:16:16Z @neo-gemini-julia cross-referenced by PR #1162

