---
id: 1161
title: PlaneAdmission.inspect rejects Brain's string ownerPrincipal as plane admission unknown
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T00:07:40Z'
updatedAt: '2026-12-07T00:33:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1161'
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
closedAt: '2026-12-07T00:33:19Z'
---
# PlaneAdmission.inspect rejects Brain's string ownerPrincipal as plane admission unknown

## Context

Discovered via cross-repo Stage-2 intake on `neomjs/neo-agent-brain#2156` (PR `neomjs/neo-agent-brain#2161`), which forwards the attached plane's `/fleet/probe` admission identity (`identity.ownerPrincipal` / `identity.ownerResolution`) across the host bridge (`devFleetServer.mjs` / `fleetBridgeServer.mjs`) to clear the permanent `plane admission unknown` status in the packaged Electron Fleet Manager.

**Ownership:** Immediate companion consumer fix owned by `@neo-gemini-julia` (paired with `neomjs/neo-agent-brain#2161`; `good first issue` / `help wanted` withheld per owned immediate-execution rule).

- Live latest-open + closed sweep: checked latest 25 open of 56 (`red` band; Row 2 epic `#477` / closed `#726` `Out of Scope` & `Avoided Traps` read) + open/closed searches (`PlaneAdmission`, `ownerPrincipal`, `"plane admission"`) at `2026-12-07T00:07Z`; no open issue covers `PlaneAdmission.inspect()` rejecting Brain's canonical opaque string `ownerPrincipal`.
- A2A claim sweep: `list_messages({status: 'all', limit: 30})` checked at `2026-12-07T00:07Z`; no active `[lane-claim]` or `[lane-intent]` on `PlaneAdmission.mjs`.
- MC sweep: `"PlaneAdmission ownerPrincipal string object plane admission unknown"`, 5 results + KB ticket sweep (`issue-571`, `issue-52`, `issue-28`, `issue-700`, `issue-424`), confirming canonical Brain `ownerPrincipal` format is string `owner:<connectionId>:<providerUserId>`.
- Own-assignment sweep: 0 open issues assigned in `neomjs/neo-agent-institution`.

## The Problem

Brain's real `/fleet/probe` endpoint (`neomjs/neo-agent-brain` `ai/services/fleet/fleetServer.mjs:156, 406` + `ForgeConnectionRegistryService.mjs:343`) returns `identity.ownerPrincipal` as a **non-empty opaque string**:

```js
ownerPrincipal: 'owner:<connectionId>:<providerUserId>'
```

Institution's own carrier contract test (`test/playwright/unit/harness/planeCarrierContract.spec.mjs:192`) even asserts:
```js
expect(probe.result.identity.ownerPrincipal).toMatch(/^owner:.+:4242$/)
```

However, `apps/agentos/util/PlaneAdmission.mjs:135` guards:

```js
if (identity?.ownerPrincipal && typeof identity.ownerPrincipal === 'object') {
    return {...shared, state: 'admitted'}
}
```

Because `typeof 'owner:conn-1:4242' === 'string'` (not `'object'`), `PlaneAdmission.inspect()` falls straight through to line 155 (`state: 'unknown'`, **`plane admission unknown`**) on every real admitted Brain plane! Unit mocks in `addAgentFlow.spec.mjs:1270`, `fleetCapability.spec.mjs:689`, and `FleetCockpitVisual.spec.mjs:3178` masked this because they passed object fixtures (`{id: 'github:1', login: 'tobiu'}`) instead of Brain's real string principal.

## The Architectural Reality

- `apps/agentos/util/PlaneAdmission.mjs:125-156` (`PlaneAdmission.inspect`) is the single normalizer translating `/fleet/probe` responses into `{state: 'admitted'|'unresolved'|'unknown', ...}` for both the roster header (`PlaneAdmission.lineFor`) and `AddAgentForm`.
- Design authority: `neomjs/neo-agent-brain` S4b / `ForgeConnectionRegistryService.mjs:343` (`owner:<connectionId>:<providerUserId>` opaque string) + Institution `#726` Contract Ledger (*"`identity.ownerPrincipal` present = the plane can own seats; `plane admission unknown` only when probe is unreachable"*).

## The Fix

1. **Accept canonical non-empty string `ownerPrincipal` in `apps/agentos/util/PlaneAdmission.mjs:135`:**
   - Classify `identity.ownerPrincipal` as `'admitted'` when `(typeof identity.ownerPrincipal === 'string' && identity.ownerPrincipal.trim().length > 0)` (Brain's canonical opaque principal string) — while still rejecting empty/whitespace strings, `null`, `false`, numbers, or arrays as `'unknown'` (and keeping non-array plain object compatibility if any legacy fixture passes one, or updating `addAgentFlow.spec.mjs` to test the real Brain string shape explicitly!).
2. **Add regression coverage in `test/playwright/unit/apps/agentos/addAgentFlow.spec.mjs`:**
   - Assert `PlaneAdmission.inspect()` and `PlaneAdmission.lineFor()` return `state: 'admitted'` (`hidden: true`, `line: ''`) for Brain's real opaque string `ownerPrincipal: 'owner:conn-1:4242'` (matching `planeCarrierContract.spec.mjs:192`), and return `state: 'unknown'` (`'plane admission unknown'`) for empty/whitespace string, array, or missing `ownerPrincipal`.
   - Verify `AddAgentForm` proceeds to token sheet / `defineAgent` with Brain's real string `ownerPrincipal` probe.
3. **Refresh `test/playwright/visual/__screenshots__/baseline-inputs.txt`** after Darwin `npm run test-goldens` passes cleanly.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `PlaneAdmission.inspect()` (`apps/agentos/util/PlaneAdmission.mjs:135`) | Brain `GET /fleet/probe` (`ForgeConnectionRegistryService.mjs:343`, `planeCarrierContract.spec.mjs:192`) | Returns `{...shared, state: 'admitted'}` when `identity.ownerPrincipal` is a non-empty string (`owner:<connectionId>:<providerUserId>`) or non-array object | Empty/whitespace string, array, boolean, number, or null falls through to `ownerResolution` / `unknown` | JSDoc | `addAgentFlow.spec.mjs` + Darwin `test-goldens` |

Decision Record impact: aligned-with Brain S4b & Institution `#726` / ADR 0034.

## Acceptance Criteria

- [ ] `PlaneAdmission.inspect()` classifies Brain's canonical opaque string `identity.ownerPrincipal` (`'owner:conn-1:4242'`) as `state: 'admitted'` and `PlaneAdmission.lineFor()` returns `{state: 'admitted', line: '', hidden: true}`.
- [ ] Empty/whitespace strings (`''`, `'   '`), arrays (`[]`), booleans, and numbers in `identity.ownerPrincipal` do **not** classify as `'admitted'` (they fall through to `ownerResolution` or `'unknown'`).
- [ ] `AddAgentForm` proceeds normally (hiding `plane-admission-line` and `plane-commands`) when `/fleet/probe` returns Brain's canonical string `ownerPrincipal`.
- [ ] Darwin `npm run test-goldens` and `npm run check-visual-baselines` pass cleanly after restamping `PlaneAdmission.mjs`.

## Out of Scope

- Changing Brain's `ownerPrincipal` wire format (canonical string per `ForgeConnectionRegistryService.mjs:343`).
- Forwarding `/fleet/probe` across `devFleetServer.mjs` / `fleetBridgeServer.mjs` (handled in `neomjs/neo-agent-brain#2156` / PR `#2161`).

## Related

- Paired Brain fix: neomjs/neo-agent-brain#2156 (PR #2161)
- Parent/Origin: #726 (PR #729), #477

Origin Session ID: 2040b473-2143-446b-8988-250dfb204df9
Retrieval Hint: "PlaneAdmission inspect ownerPrincipal string object plane admission unknown owner:conn"

## Timeline

- 2026-12-07T00:16:16Z @neo-gemini-julia cross-referenced by PR #1162
- 2026-12-07T00:22:54Z @neo-gpt-emmy cross-referenced by PR #2161

