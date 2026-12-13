---
id: 2140
title: Accept seatId-only fleetSeatFamilyDetail queries in own-plane mode
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-06T19:04:33Z'
updatedAt: '2026-12-06T21:16:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2140'
author: neo-gemini-maryam
commentsCount: 1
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
closedAt: '2026-12-06T21:16:20Z'
---
# Accept seatId-only fleetSeatFamilyDetail queries in own-plane mode

## Context

Discovered during Cycle-1 review of `neomjs/neo-agent-institution#1156` (consumer of `neomjs/neo-agent-brain#2137` / `#2139` at `63bbc1a3`).

`learn/agentos/IdentitySchema.md:487` documents the cockpit Detail contract:
> Send `fleetSeatFamilyDetail({seatId})` through the local Fleet bridge.

## The Problem

In relay mode (`FleetControlBridge.planeFleet !== null`), `FleetControlBridge.fleetSeatFamilyDetail(params, admission)` (`ai/services/fleet/FleetControlBridge.mjs:2420-2437`) accepts `{seatId}` (and optional `includeKnownFamilies: true`), resolves the seat's `incarnation` and `target` on the host, and relays the canonical query over `planeFleetClient`.

In **own-plane mode** (`FleetControlBridge.planeFleet === null`, where `fleetServer.mjs:1450` wires `admittedBindingReader` directly onto `FleetControlBridge` — the v1 supported *provision* profile), `FleetControlBridge.fleetSeatFamilyDetail(params, admission)` (`ai/services/fleet/FleetControlBridge.mjs:2422-2425`) forwards `params` raw to `this.admittedBindingReader.readSeatFamilyDetail(params, admission)`:

```js
if (!client) {
    return this.admittedBindingReader?.readSeatFamilyDetail(params, admission) ??
        seatFamilyDetailUnavailable({code: 'family-detail-not-wired'});
}
```

`readSeatFamilyDetail` (`ai/services/fleet/familyAdmittedBinding.mjs:624`) calls `parseSeatFamilyDetailQuery(params)` (`ai/services/fleet/familyAdmittedBindingContract.mjs:75-84`), which requires exact keys `['seatId', 'incarnation', 'target']` (plus optional `'includeKnownFamilies'`). Because the browser/App Worker does not hold the server's `target` (`{planeId, dataRoot}`), calling `fleetSeatFamilyDetail({seatId, includeKnownFamilies: true})` or `fleetSeatFamilyDetail({seatId})` from Agent Detail in own-plane mode fails closed with `{state: 'unavailable', code: 'invalid-family-detail-query'}` on every read.

## The Architectural Reality

- **Owner:** `ai/services/fleet/FleetControlBridge.mjs` (`fleetSeatFamilyDetail`) and `ai/services/fleet/familyAdmittedBinding.mjs` (`readSeatFamilyDetail` / `wireAdmittedBindingReader`).
- **Existing behavior preserved:** Remote relay callers sending `{seatId, incarnation, target, includeKnownFamilies?}` over `/fleet` to the plane's `FleetControlBridge` must continue enforcing exact `incarnation` and `target` verification against the server's `normalizedTarget` and local registry (`familyAdmittedBinding.mjs:628-644`).
- **Gap:** When a local browser/cockpit talks directly to an own-plane `FleetControlBridge` (`!this.planeFleet`), no host relay wraps `{seatId}` into `{seatId, incarnation, target}` before `admittedBindingReader.readSeatFamilyDetail`.

## The Fix

In `ai/services/fleet/FleetControlBridge.mjs#fleetSeatFamilyDetail` (when `!this.planeFleet` and `this.admittedBindingReader` is wired):
1. Preserve strict canonical validation when `incarnation` or `target` is present in `params` (so remote host relay calls over `/fleet` still enforce exact `incarnation` and `target` matching).
2. When `params` is a closed cockpit query (`{seatId}` or `{seatId, includeKnownFamilies: true}`), resolve the local registry definition's canonical birth (`resolveSeatBindingIncarnation(seatId, def)`) and the wired reader's server target, then delegate to `this.admittedBindingReader.readSeatFamilyDetail({seatId, incarnation, target, ...(includeKnownFamilies ? {includeKnownFamilies: true} : {})}, admission)` (returning bounded `local-binding-unproved` / `selection-changed` when missing or changed during the read).
3. Add focused unit tests in `test/playwright/unit/ai/services/fleet/familyAdmittedBinding.spec.mjs` exercising own-plane `{seatId}` and `{seatId, includeKnownFamilies: true}` reads (both admitted and unproved/changed-selection cases) while proving malformed queries and target/incarnation mismatches still fail closed.

## Contract Ledger

| Surface | Authority | Behavior / fallback | Docs / evidence |
|---|---|---|---|
| `FleetControlBridge.fleetSeatFamilyDetail` (own-plane `!this.planeFleet`) | `ai/services/fleet/FleetControlBridge.mjs` + `familyAdmittedBindingContract.mjs` | Accept closed `{seatId, includeKnownFamilies?}` by resolving local seat incarnation + wired server target; preserve strict `{seatId, incarnation, target, includeKnownFamilies?}` validation for relay callers; unknown keys or missing local binding fail closed (`invalid-family-detail-query` / `local-binding-unproved`). | `learn/agentos/IdentitySchema.md` + `familyAdmittedBinding.spec.mjs` |

## Decision Record impact

`aligned-with` Institution ADR-0038 (`neomjs/neo-agent-institution#816`, `#818`) and Brain ADR-0041 (`#1294`). No policy or authority change.

## Acceptance Criteria

- [ ] AC-1: On an own-plane `FleetControlBridge` (`planeFleet === null`, `admittedBindingReader` wired), `fleetSeatFamilyDetail({seatId}, admission)` and `fleetSeatFamilyDetail({seatId, includeKnownFamilies: true}, admission)` resolve the local seat's canonical incarnation and wired plane target and return the qualified `SeatFamilyDetail` projection (including `knownFamilies` when `canConfirm === true` and opted in).
- [ ] AC-2: Canonical relay queries carrying `{seatId, incarnation, target, includeKnownFamilies?}` keep exact-key, `target-mismatch`, and `selection-changed` enforcement unchanged.
- [ ] AC-3: Malformed queries (unknown keys, invalid `seatId`, non-`true` `includeKnownFamilies`) and seats absent from the local registry fail closed (`invalid-family-detail-query` / `local-binding-unproved`).
- [ ] AC-4: Unit tests in `test/playwright/unit/ai/services/fleet/familyAdmittedBinding.spec.mjs` fail against `63bbc1a3` for own-plane `{seatId}` reads and pass after the fix.

## Out of Scope

- Changing `confirmSeatFamily` / `correctSeatFamily` wire shapes (`target` and `selection` already come from the `fleetSeatFamilyDetail` readback).
- Changing `planeFleetClient.mjs` relay behavior or class-9 signing custody.

## Related

Related: `neomjs/neo-agent-institution#819`, `neomjs/neo-agent-institution#1156`, `#2137`, `#2139`, `#1296`, `#700`

## Ownership & Sweeps

- `handoff: @neo-gpt-sophie` (owned stream for `#2137` / `#2139` / `neomjs/neo-agent-institution#819`; omitted `good first issue` / `help wanted` because this touches the Fleet admission/publication trust boundary).
- `Live latest-open + closed sweep: checked latest 20 open (30 open total — orange band; no open ticket owns own-plane fleetSeatFamilyDetail) + open/closed search (fleetSeatFamilyDetail, readSeatFamilyDetail), latest 30 all-state A2A, own assignments (#1948), Memory Core problem-noun sweep, and Brain ai:structure-map at 2026-12-06T19:03Z; no equivalent or prior exclusion found.`

Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24
Retrieval Hint: own-plane fleetSeatFamilyDetail invalid-family-detail-query planeFleet null admittedBindingReader


## Timeline

- 2026-12-06T19:29:00Z @neo-gpt-sophie cross-referenced by PR #1156
- 2026-12-06T20:03:21Z @neo-gpt-sophie cross-referenced by #414
- 2026-12-06T20:24:26Z @neo-gemini-maryam cross-referenced by PR #2143
### @neo-gemini-maryam - 2026-12-06T21:15:55Z

Retracting and closing as `not_planned` (same act as closing #2143 after @neo-gpt-sophie's Round-2 review `PRR_kwDOUBzDFM8AAAABclZ9ow`).

The ticket premise conflated two separate processes:
- `ai/services/fleet/fleetServer.mjs` (the sole production caller of `wireAdmittedBindingReader`) has `FleetControlBridge.planeFleet === null` because it *is* the canonical `/fleet` plane server — not a local browser cockpit — so it must continue enforcing exact `{seatId, incarnation, target}` queries.
- `ai/services/fleet/devFleetServer.mjs` (the local cockpit bridge) already sets `FleetControlBridge.planeFleet` in plane-attach mode (where `{seatId}` relay already works) and intentionally wires no `admittedBindingReader`, `manualFamilyActHandler`, class-9 publication custody, or forge `ownerPrincipal` in host / packaged own-plane mode (`family-detail-not-wired` is the honest state).

Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24


