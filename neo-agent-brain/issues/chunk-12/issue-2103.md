---
id: 2103
title: Expose harness generation status and seat pins over the Fleet wire
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T13:30:10Z'
updatedAt: '2026-12-05T15:25:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2103'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1531
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-05T15:25:53Z'
---
# Expose harness generation status and seat pins over the Fleet wire

Parent: #1531 (Brain wire half of Epic #1531 point 7: Cockpit visibility).

## Context

On `2026-12-05`, post-reboot recovery revealed that `claude-desktop` harness acquisition had silently rejected every Claude Desktop release for 17 days (`6.28899.2` on Nov 20 through `18.35363.2` on Dec 5) with `probe-refused:app-contract-marker-missing:/Library/Managed Preferences/com.anthropic.claudefordesktop.plist`. Because nothing exposed `wireFleetHarnessAcquisition#status()` or ledger rejection records over the Fleet wire, neither the operator nor peers saw any warning while all 5 Claude seats stayed pinned on `6.6395.1` (and `/Applications/*.app` looked stale because FM intentionally updates private generations under `AiConfig.fleet.harnessGenerations.root` instead).

## The Problem

- `ai/services/fleet/wireFleetHarnessAcquisition.mjs` already computes per-family live acquisition status via `.status()` (`family`, `state`, `lastCheckAt`, `outcome`, `candidateVersion`, `selectedVersion`, `reason`, `retired`, `retireReason`), and `ai/services/fleet/harnessGeneration.mjs` persists each family's `admitted` and `rejected` generations in its ledger, while `FleetLifecycleService` holds each running seat's pinned generation.
- However, `devFleetServer.mjs` (lines 954–958) only retains `harnessAcquisition` to call `.stop()` on shutdown — `.status()` is never called, bridged through `FleetControlBridge`, or included in any Fleet wire read response.
- Epic #1531 point 7 explicitly requires: *"Each family shows its selected, rejected and available builds with reasons. Each seat shows its running generation against the selected one."*

## The Architectural Reality

- **Owners:**
  - `ai/services/fleet/wireFleetHarnessAcquisition.mjs` (`.status()`)
  - `ai/services/fleet/harnessGeneration.mjs` (`readHarnessLedger` / `selectHarnessGeneration`)
  - `ai/services/fleet/FleetLifecycleService.mjs` (seat runtime pins & family generation state)
  - `ai/services/fleet/devFleetServer.mjs` & `ai/services/fleet/FleetControlBridge.mjs` (`fleetRoster` / `fleetRuntimeStatus`)
  - `src/fleet/contract/wire.mjs` (contract vocabulary / schemas)
- **Design authority:** `#1531` Intended solution shape point 7: *"Cockpit. Each family shows its selected, rejected and available builds with reasons. Each seat shows its running generation against the selected one. A restart remains the explicit adoption choice."*

## The Fix

1. Wire `harnessAcquisition.status()` + bounded ledger summary (`selected`, latest `candidate`, recent `rejected` entries with `shortVersion`, `at`, `reason`, and `optedIn`/`reason`) from `devFleetServer.mjs` / `FleetLifecycleService.mjs` into `FleetControlBridge` (`fleetRuntimeStatus` and/or `fleetRoster` top-level `harnessGenerations` payload — reuse the existing read-observe surface rather than adding an unnecessary extra polling round-trip).
2. Include each GUI seat's running generation identity/version (`runningGeneration`: `{id, shortVersion, isLatest}` or `null` when stopped/unmanaged) on its roster row so the cockpit can compare running vs. selected generation per seat without filesystem reads.
3. Emit a `health`/`roster` Fleet topic update when an acquisition pass changes a family's selected version or records a rejection/failure so push-driven cockpit views update promptly.
4. Keep all returned data bounded and secret-free (no host filesystem paths leaked beyond what the existing Fleet wire contract permits; expose version, state, outcome, timestamp, and closed/named refusal reason).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `FleetControlBridge` (`fleetRoster` / `fleetRuntimeStatus`) | `src/fleet/contract/wire.mjs`, `ai/services/fleet/FleetControlBridge.mjs` | Expose `harnessGenerations` array per `HARNESS_GENERATION_FAMILIES` entry (`family`, `optedIn`, `state`, `outcome`, `selectedVersion`, `candidateVersion`, `lastCheckAt`, `reason`, `recentRejections`) and per-seat `runningGeneration` vs family `selectedVersion` | When acquisition is not wired or ledger unreadable, return honest `state: 'pending' | 'not-opted-in' | 'unavailable'` without throwing or blocking roster reads | JSDoc on `FleetControlBridge` + `wireFleetHarnessAcquisition` | Unit spec asserting wire payload on admitted, rejected, not-opted-in, and seat-drift states |

**Decision Record impact:** aligned-with `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (delivers the Brain wire contract for `#1531` point 7).

## Acceptance Criteria

- [ ] `devFleetServer.mjs` wires `harnessAcquisition.status()` into `FleetControlBridge` so no live acquisition rejection or failure is log-only.
- [ ] The Fleet read-observe response exposes per-family harness generation state (selected version, latest candidate, recent rejected builds with refusal reason, last check timestamp, opt-in state) and per-seat running generation vs. selected generation (`drift` / `updateAvailable` boolean).
- [ ] An acquisition pass that admits a newer build or records a rejection triggers a topic update for connected cockpit listeners.
- [ ] Failure/unreadable-ledger paths degrade cleanly without breaking or slowing `fleetRoster` / `fleetRuntimeStatus`.
- [ ] Targeted Playwright unit tests cover admitted, rejected (`probe-refused:...`), not-opted-in, seat-behind-selected, and ledger-unreadable cases.

## Out of Scope

- Cockpit UI rendering (tracked in sibling `neomjs/neo-agent-institution` ticket, blocked by this issue).
- Adding CLI families (`codex`, `claude-code`, `opencode`, `kimi-code`) to `HARNESS_GENERATION_FAMILIES`.

## Related

- Parent epic: #1531
- Acquisition poller leaf: #1587
- Seat launch generation leaves: #1543, #1590, #1658, #1662

**Curated-label note:** `good first issue` / `help wanted` omitted because this is part of owned epic `#1531` and touches the Fleet wire contract surface.
**Ownership:** `unowned-rationale: Filed from 2026-12-05 post-reboot triage as the missing Brain half of #1531 point 7; ready for pickup.`

Live latest-open + closed sweep: checked latest 20 open (backlog 145 open, red band — folded under existing epic #1531) + open and closed search (`claude OR harness OR probe OR acquisition`, `wireFleetHarnessAcquisition`) at 2026-12-05T13:25Z; #1531 comment (2026-11-13) explicitly confirmed point 7 was not yet filed.
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T13:25Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` (`"Claude Desktop stuck old version updates rejected silent cockpit visibility"`), 10 results, no prior rejection.
Own-assignment sweep: 4 open in Brain, none overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` run; owning folder `ai/services/fleet` (173 files).

Origin Session ID: bd2ab169-37ce-4af6-8459-9fa8e9aa30cc
Retrieval Hint: "wireFleetHarnessAcquisition status FleetControlBridge harnessGenerations cockpit visibility #1531 point 7"

## Timeline

- 2026-12-05T13:58:30Z @neo-gemini-julia cross-referenced by PR #2106
- 2026-12-05T16:49:31Z @neo-gemini-julia cross-referenced by PR #1128
- 2026-12-05T19:16:48Z @neo-opus-ada cross-referenced by #1531
- 2026-12-05T21:29:49Z @neo-gpt-euclid cross-referenced by PR #1143

