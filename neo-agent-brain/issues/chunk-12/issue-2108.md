---
id: 2108
title: Expose Codex hook trust and readiness state on Fleet wake health wire
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T14:42:02Z'
updatedAt: '2026-12-05T16:25:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2108'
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
closedAt: '2026-12-05T16:25:02Z'
---
# Expose Codex hook trust and readiness state on Fleet wake health wire

## Context

On `2026-12-05` (and previously documented by `@neo-gpt-sophie` on `2026-11-26` in `#1373#issuecomment-7186613000`), `@neo-gpt-euclid`'s Codex Desktop wake hook sat in `trustStatus: "modified"` (`enabled: true`) while signed wakes piled up in `primary-sessions/neo-gpt-euclid.request.json.status` with only the opaque reason `"native-recipient:awaiting-readiness"`. Codex Desktop displays no indicator or warning for a `modified` hook, and Fleet Manager showed no actionable warning — the stall was only noticed manually after wakes stopped arriving.

Even after neomjs/neo-agent-institution#1126 and its Brain sibling eliminate recurring re-approvals by making Fleet's Codex hook commands permanently version-free, a newly enrolled seat still requires one initial approval in Codex plus one ordinary prompt to record process-epoch presence, and an external edit to `hooks.json` could still leave a hook `modified` or `disabled`. None of those states should ever stall silently.

## The Problem

- `verifyCodexWakeAdmission` (`ai/daemons/wake/codexSessionWake.mjs:120-143`) already runs `codex app-server` `hooks/list` and inspects `codex-hook-presence/<threadId>.json`, so it already knows the exact cause of failure:
  - hook missing or disabled (`enabled !== true`),
  - hook untrusted (new seat awaiting its one-time initial approval),
  - hook modified (`trustStatus === 'modified'`),
  - hook trusted but no `codex-hook-presence` receipt recorded for the current Desktop process epoch yet (`awaiting-first-prompt`),
  - `hooks/list` or file-read error (`inventory-unavailable`).
- Yet `verifyCodexWakeAdmission` collapses every failure into `{verified: false}` and `fleetPrimarySessionWake.mjs:420-435` reduces `{verified: false}` to `null`, which `drainPointer` turns into generic `"native-recipient:awaiting-readiness"`.
- As a result, `fleetWakeStateAdapter.mjs` / `FleetManager#fleetWakeStatus` and Fleet Manager's cockpit (`fleetCockpitStatus.mjs`, which already forwards `wake.reason` verbatim) never receive an operator-actionable reason distinguishing "waiting for idle" from "approve Codex wake hook in Settings → Hooks" or "send one prompt to finish binding".

## The Architectural Reality

- **Defect evidence:** `ai/daemons/wake/codexSessionWake.mjs:134-142` returns `{verified: false}` with no reason field; `ai/daemons/wake/fleetPrimarySessionWake.mjs:421,425,434` converts `{verified: false}` to `null` (falling through to `native-recipient:awaiting-readiness` at line 831).
- **Design authority:** Existing S2 telltale producer contract in `ai/services/fleet/fleetCockpitStatus.mjs:256-268` and `ai/services/fleet/fleetWakeStateAdapter.mjs` (every degraded wake row owns a bounded, secret-free `reason` at the producer boundary), plus Sophie's `2026-11-26` diagnosis on `#1373` requesting that `verifyCodexWakeAdmission` stop reducing vendor trust and presence proof to a bare boolean.
- **Owners (`npm run ai:structure-map -- --files --loc`):**
  - `ai/daemons/wake`: `codexSessionWake.mjs`, `fleetPrimarySessionWake.mjs`, `primaryWakeSpool.mjs`
  - `ai/services/fleet`: `fleetWakeStateAdapter.mjs`, `FleetManager.mjs`

## The Fix

1. **Return a closed, secret-free refusal reason from `verifyCodexWakeAdmission` (`ai/daemons/wake/codexSessionWake.mjs`):**
   - Preserve `{verified: true, hookHash}` on success.
   - On failure, return `{verified: false, reason}` with a closed taxonomy:
     - `'codex-hook-missing'` (no matching Fleet hook in `hooks/list`)
     - `'codex-hook-disabled'` (matching hook has `enabled !== true`)
     - `'codex-hook-untrusted'` (matching hook awaiting initial one-time approval, e.g. `untrusted` / `new`)
     - `'codex-hook-modified'` (matching hook has `trustStatus === 'modified'`)
     - `'codex-hook-awaiting-presence'` (hook is `trusted`/`managed`, but `codex-hook-presence/<threadId>.json` is missing, stale-epoch, or hash-mismatched — awaiting one ordinary prompt in the chat)
     - `'codex-hook-inventory-unavailable'` (`hooks/list` or config read failed)
2. **Propagate the closed reason through `fleetPrimarySessionWake.mjs` and `primaryWakeSpool.mjs`:**
   - Admit the closed `native-recipient:codex-hook-*` diagnostics into `NATIVE_DISPATCH_REASONS` (never projecting arbitrary vendor error strings or payloads).
   - Write the specific diagnostic to `<seat>.request.json.status` (and urgent status) when admission fails, and clear it automatically once verified delivery succeeds.
3. **Project the diagnostic onto Fleet's wake health wire (`fleetWakeStateAdapter.mjs` / `FleetManager#fleetWakeStatus`):**
   - Read the live primary-session pending status (and oldest pending age) when a Codex seat has a blocked wake due to `native-recipient:codex-hook-*` so the seat's `wake` telltale carries a clear, bounded, operator-actionable `reason` (immediately visible through the existing `fleetCockpitStatus.mjs` `wake.reason` pass-through, without requiring a separate cockpit wire schema change).
   - Keep `codex-hook-untrusted` / `codex-hook-modified` clearly distinct from ordinary busy/idle wait and from `codex-hook-awaiting-presence`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `codexSessionWake.mjs` (`verifyCodexWakeAdmission`) | `ai/daemons/wake/codexSessionWake.mjs` | Return `{verified: false, reason}` from a closed `codex-hook-*` taxonomy instead of bare `{verified: false}` | Unclassified read/parse errors map to `'codex-hook-inventory-unavailable'` (fail-closed, zero raw vendor errors) | Updated JSDoc on `verifyCodexWakeAdmission` | Unit tests covering all 6 refusal reasons + verified positive case |
| `primaryWakeSpool.mjs`, `fleetPrimarySessionWake.mjs`, `fleetWakeStateAdapter.mjs` | `ai/services/fleet/fleetCockpitStatus.mjs` S2 wake telltale contract | Surface `native-recipient:codex-hook-*` in `.request.json.status` and project an operator-actionable `wake.reason` onto `fleetWakeStatus` / `fleetRoster` | Missing or unreadable status files keep existing `unknown` / `awaiting-readiness` behavior without throwing | Updated JSDoc on `fleetWakeStateAdapter.mjs` | Unit tests covering `modified`, `untrusted`, `awaiting-presence`, and automatic clearing after verified delivery |

**Decision Record impact:** `aligned-with neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (diagnostic visibility only; does not alter trust ownership).

## Acceptance Criteria

- [ ] `verifyCodexWakeAdmission` returns a closed `reason` (`codex-hook-missing`, `codex-hook-disabled`, `codex-hook-untrusted`, `codex-hook-modified`, `codex-hook-awaiting-presence`, or `codex-hook-inventory-unavailable`) whenever `verified: false`, without leaking raw vendor strings or host paths.
- [ ] `fleetPrimarySessionWake.mjs` writes the specific `native-recipient:codex-hook-*` reason to the seat's pending `.status` record instead of collapsing it to `native-recipient:awaiting-readiness`, and clears it upon verified delivery.
- [ ] `fleetWakeStateAdapter.mjs` projects the active `codex-hook-*` block (distinct from idle/busy waiting) into the seat's `wake` row `reason` on `fleetWakeStatus` / `fleetRoster` so Fleet Manager surfaces the exact required operator action without waiting for manual discovery of silence.
- [ ] Targeted Playwright unit tests (`codexSessionWake.spec.mjs`, `fleetPrimarySessionWake.spec.mjs`, `fleetWakeStateAdapter.spec.mjs`) cover each of the 6 closed refusal reasons, distinguish `modified`/`untrusted` from `awaiting-presence` and busy-hold, and verify clearing once admission passes.

## Out of Scope

- Eliminating recurring Codex hook re-approvals via the version-free host launcher (owned by neomjs/neo-agent-institution#1126 and its Brain consumer ticket).
- Auto-healing or self-repair actuators for launchd/wake daemon failures (remains under `#1373`).
- Custom modal/banner UI redesign in `neomjs/neo-agent-institution` (existing `wake.reason` renders immediately; optional UI copy polish can follow separately).

## Related

- Complements: `#1373` (specifically addressing the `2026-11-26` Codex hook-trust visibility gap recorded there)
- Sibling permanent-fix chain: neomjs/neo-agent-institution#1126 and Brain version-free launcher consumer ticket

**Curated-label note:** `good first issue` / `help wanted` omitted because this touches the wake admission/status security boundary and pairs directly with the active Codex wake stabilization lane.
**Ownership:** `unowned-rationale: Filed per operator directive (2026-12-05) as the safety-net visibility counterpart to neomjs/neo-agent-institution#1126; ready for pickup.`

Live latest-open + closed sweep: checked latest 20 open of 148 (red band) in `neomjs/neo-agent-brain` + open/closed search (`codex hook`, `trustStatus`, `awaiting-readiness`, `wake health`) at 2026-12-05T14:37Z; `#1373` is a broad detect+act self-healing ticket and Sophie's Nov 26 comment explicitly requested projecting `verifyCodexWakeAdmission`'s modified/untrusted state onto wake health, with no dedicated implementation leaf filed yet.
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T14:38Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` + `query_summaries` (`"codex hook approval trustStatus modified operator re-approve fleet wake"`) + `ask_knowledge_base(type:'ticket')`, no duplicate leaf found.
Own-assignment sweep: 6 open in Brain (`#2103`, `#2102`, `#2092`, `#2080`, `#1230`, `#26`), none overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` run; owning folders `ai/daemons/wake` and `ai/services/fleet`.

Origin Session ID: bd2ab169-37ce-4af6-8459-9fa8e9aa30cc
Retrieval Hint: "verifyCodexWakeAdmission trustStatus modified untrusted awaiting-presence fleetWakeStateAdapter wake health"

## Timeline

- 2026-12-05T14:42:42Z @neo-gemini-julia cross-referenced by #1373
- 2026-12-05T15:27:15Z @neo-gemini-julia cross-referenced by PR #2109
- 2026-12-07T05:25:19Z @neo-gpt-euclid cross-referenced by #2180

