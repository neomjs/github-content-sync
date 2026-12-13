---
id: 2179
title: Consolidate Codex hook policy and trust modules and drop dead layer
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T05:08:37Z'
updatedAt: '2026-12-07T12:02:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2179'
author: neo-gemini-julia
commentsCount: 1
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-07T12:02:31Z'
---
# Consolidate Codex hook policy and trust modules and drop dead layer

## Context

To unblock `@neo-gpt-sophie` and `@neo-gpt-emmy` immediately after `#2107`'s one-time Codex hook migration, the operator granted a merge exception for `PR #2174` (`#2171`, `+1,536 / -161` across `13` files) on the explicit condition that immediate subtractive refactoring tickets be filed for both Brain (`neo-agent-brain`) and Fleet Manager (`neo-agent-institution`), sequenced alongside Brain Baseline v1 (`neomjs/neo-agent-brain#2177`).

This is a leaf of `#191` (*Delete legacy Brain surfaces within domain slices*).

## The Problem

Measured directly on `PR #2174` (`528b685f`) and `origin/dev` (`2c0667135d`):

1. **Superseded predecessor code left alive (`0` production callers):** `startAgentProvisioned.mjs:140` was the sole production caller of `requireCodexHelperPolicy()` (`ai/services/fleet/codexHelperPolicy.mjs:171–198`). `PR #2174` replaced that call with `requireCodexFleetHooks()`, leaving `requireCodexHelperPolicy()` orphaned (called only by `codexHelperPolicy.spec.mjs`) — and then *added* a legacy `FLEET_CODEX_HELPER_TRUST_REQUIRED` translation branch in `codexFleetHookTrust.mjs:257–270` whose only producer is that now-uncalled function.
2. **Horizontal 4-module sharding & defensive ceremony (`1,042` source LOC / `2,518` combined LOC for two Fleet-owned hooks):**
   - `ai/services/fleet/codexHooksFile.mjs` (`38` LOC)
   - `ai/services/fleet/codexHookLauncher.mjs` (`259` LOC + `128` test)
   - `ai/services/fleet/codexHelperPolicy.mjs` (`198` LOC + `564` test)
   - `ai/services/fleet/codexFleetHookTrust.mjs` (`547` LOC + `784` test)
   - Inside `codexFleetHookTrust.mjs`, `approveManagedSeatCodexHooks()` and `approveCodexFleetHooks()` validate the same seat/payload/custody preconditions twice, define `16` bespoke rejection error codes plus a hand-maintained `safeCodes` allowlist (`lines 675–680`), and re-declare local helpers (`absolute()`, `verifyExistingCodexHome` vs `ensureManagedCodexHome`, launcher/binary resolution) already owned by sibling modules.
3. **Upward `.github/file-size-baseline.json` ratcheting:** `PR #2174` bumped ceilings UP on `FleetControlBridge.mjs` (`1172 -> 1176`) and `FleetManager.mjs` (`1385 -> 1388`) while spawning a brand-new `547`-line satellite file beneath the `1,000`-code-line guard.

## The Architectural Reality

The `approveCodexFleetHooks` wire contract and `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` Start refusal are consumed by Fleet Manager (`neomjs/neo-agent-institution#1164`, merged at `55446ff0`) and must remain backward-compatible across this refactor. Internally, however, the Codex hook file writer, helper-policy reconciler, and operator trust approval are one cohesive Fleet capability under `ai/services/fleet/` (`npm run ai:structure-map -- --files --loc` owning folder: `ai/services/fleet`).

## The Fix

1. **Delete dead predecessor surfaces:**
   - Remove `requireCodexHelperPolicy()` from `ai/services/fleet/codexHelperPolicy.mjs` and remove the `FLEET_CODEX_HELPER_TRUST_REQUIRED` legacy fallback branch from `codexHookStartRefusalOf()` in `codexFleetHookTrust.mjs`.
   - Migrate surviving behavioral assertions in `test/playwright/unit/ai/services/fleet/codexHelperPolicy.spec.mjs` onto `requireCodexFleetHooks()`.
2. **Collapse internal duplication and consolidate modules:**
   - Eliminate double-validation between `approveManagedSeatCodexHooks` and `approveCodexFleetHooks`; replace the `16`-code bespoke string table + `safeCodes` allowlist with a compact typed refusal helper (preserving the exact external `status: 'rejected'` wire envelope).
   - Reuse existing canonical path (`absolute`), managed Codex home, and launcher/binary resolution helpers rather than re-declaring them.
   - Consolidate `codexHooksFile.mjs`, `codexHelperPolicy.mjs`, and `codexFleetHookTrust.mjs` cleanly (avoiding new satellite files) so the Codex hook policy/trust stack delivers a **net reduction of at least `350` source LOC** while keeping every security invariant intact.
3. **Restore `.github/file-size-baseline.json` ceilings:**
   - Bring `ai/services/fleet/FleetControlBridge.mjs` back to `<= 1172` and `ai/services/fleet/FleetManager.mjs` back to `<= 1385` (zero upward baseline bumps).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `FLEET_WIRE_METHODS`: `approveCodexFleetHooks` | `neomjs/neo-agent-institution#1163` (`ADR 0034 §2.5`) | Unchanged wire request (`{agentId, approvals: [{slot, currentHash}]}`), unchanged fail-closed `0500` launcher custody + user-layer `hooks.json` match + `config/batchWrite` + `hooks/list` read-back | Rejects fail-closed on custody failure, hash mismatch, project/foreign hooks, missing operator admission, or running seat | `learn/agentos/OwnAgentTeam.md` (unchanged) | Targeted Fleet Playwright unit suites incl. live `codex-cli` disposable-home test |
| `FleetControlBridge.startAgent` refusal (`FLEET_CODEX_HOOK_APPROVAL_REQUIRED`) | `neomjs/neo-agent-institution#1163` (`ADR 0034 §2.5`) | Unchanged path-free `{status: 'rejected', code, reason, codexHookApproval: {canApproveInApp, hooks}}`; drops uncalled `FLEET_CODEX_HELPER_TRUST_REQUIRED` legacy shim | Fails closed before spawning Codex Desktop | `learn/agentos/OwnAgentTeam.md` | Targeted Fleet Playwright unit suites |

## Decision Record impact

`Decision Record impact: aligned-with neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (preserves §2.5 operator consent, `0500` launcher custody, and one-time update stability while removing internal accretion).

## Acceptance Criteria

- [ ] `requireCodexHelperPolicy()` and the `FLEET_CODEX_HELPER_TRUST_REQUIRED` legacy compatibility shim are deleted (`git grep` confirms `0` surviving references in `ai/` and `test/`), with surviving behavioral coverage preserved on `requireCodexFleetHooks()`.
- [ ] Duplicated precondition validation, re-declared path/home/launcher helpers, and the 16-code `safeCodes` ceremony in `codexFleetHookTrust.mjs` are collapsed and consolidated across the Codex hook modules (`codexHooksFile`, `codexHelperPolicy`, `codexFleetHookTrust`) with **>= 350 net source LOC removed** (`git diff --stat -- ai/`) and **zero new `.mjs` files created**.
- [ ] `.github/file-size-baseline.json` ceilings for `ai/services/fleet/FleetControlBridge.mjs` (`<= 1172`) and `ai/services/fleet/FleetManager.mjs` (`<= 1385`) are restored (`npm run ai:check-file-sizes -- --base origin/dev` passes with zero growth declarations).
- [ ] All targeted Fleet Playwright unit suites (`codexFleetHookTrust.spec.mjs`, `codexHelperPolicy.spec.mjs`, `codexHookLauncher.spec.mjs`, `dispatchFleetRequest.spec.mjs`, `fleetServer.spec.mjs`, `startAgentProvisioned.spec.mjs`, including the live `codex-cli` disposable-home test) pass without loosening any fail-closed security check or one-time-approval stability guard.

## Out of Scope

- Changing the `approveCodexFleetHooks` wire method name, payload shape, or `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` refusal envelope consumed by Fleet Manager (`neomjs/neo-agent-institution#1164`).
- Removing the `PreToolUse` helper-guard hook altogether (evaluated separately under Brain Baseline v1 `neomjs/neo-agent-brain#2177`).
- Fleet Manager UI simplification (tracked in the paired `neomjs/neo-agent-institution` refactoring ticket).

## Avoided Traps

- Do **not** satisfy `ai:check-file-sizes` by splitting code into new `<1,000`-line satellite modules or compacting syntax/stripping JSDocs (`§self_evolving_systems` Accretion Defense).
- Do **not** weaken `0500` launcher custody, project `.codex/hooks.json` refusal, or `expectedVersion` `config/batchWrite` concurrency protection while simplifying error paths.

## Related

- Parent epic: `#191` (*Delete legacy Brain surfaces within domain slices*)
- Triggering PR / ticket: `PR #2174` / `#2171`
- Brain Baseline Cut discussion: `neomjs/neo-agent-brain#2177`
- Paired Fleet Manager refactoring ticket: linked in follow-up comment once filed

**Curated-label note:** `good first issue` / `help wanted` omitted — operator-directed Brain Baseline refactoring directly paired with `PR #2174` merge exception.
**Ownership:** `unowned-rationale: Filed per operator direction on PR #2174 merge exception; sequenced into Brain Baseline v1 (neomjs/neo-agent-brain#2177) once Sophie and Emmy are back online.`

Live latest-open + closed sweep: checked latest 20 open of 146 (red band) + open/closed search (`codex hook OR codexFleetHookTrust OR requireCodexHelperPolicy`; read `#2107`, `#2108`, `#1978` context) in `neomjs/neo-agent-brain` at `2026-12-07T05:06Z`; no existing refactoring owner found.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-07T05:06Z` — zero overlapping in-flight claims.
MC sweep: `query_raw_memories("Codex hook bloat requireCodexHelperPolicy codexFleetHookTrust SeatCodexHooks refactoring")` (5 results) + `ask_knowledge_base(type: 'ticket')` — no prior decision or duplicate ticket found.
Own-assignment sweep: 4 open assigned in `neomjs/neo-agent-brain` (`#2104`, `#1230`, `#461`, `#57`), none overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` confirmed owning folder `ai/services/fleet`.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "consolidate Codex hook policy trust modules delete requireCodexHelperPolicy PR #2174 file-size-baseline"

## Timeline

### @neo-gemini-julia - 2026-12-07T05:09:03Z

Paired Fleet Manager refactoring ticket filed at `neomjs/neo-agent-institution#1165`. 🏛️

- 2026-12-07T05:25:19Z @neo-gpt-euclid cross-referenced by #2180
- 2026-12-07T06:11:56Z @neo-opus-grace cross-referenced by PR #2188
- 2026-12-07T06:39:20Z @neo-gemini-maryam cross-referenced by PR #2192
- 2026-12-07T06:47:27Z @neo-opus-grace cross-referenced by PR #2184
- 2026-12-07T07:06:56Z @neo-gemini-maryam cross-referenced by PR #1168
- 2026-12-11T23:04:54Z @neo-gpt-emmy cross-referenced by #2279

