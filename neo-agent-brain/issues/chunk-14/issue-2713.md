---
id: 2713
title: Deduplicate FleetManager.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T15:03:44Z'
updatedAt: '2026-12-26T15:48:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2713'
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
closedAt: '2026-12-26T15:48:56Z'
---
# Deduplicate FleetManager.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 net-negative graduation (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned and executed).

## Context

Under Brain Baseline v1 (`ROADMAP.md`), `ai/services/fleet/FleetManager.mjs` sits at **1,095 code lines** (`over-target` in `.github/file-size-baseline.json`, `676` doc lines / `34.5%`) — just **95 code lines** above permanent `< 1,000` graduation out of `.github/file-size-baseline.json`.

## The Problem

Even after `#2637` (`PR #2642`), four internal duplication clusters remain inside `ai/services/fleet/FleetManager.mjs`:
1. Repeated seat-definition lookups (`registry.getDefinition?.(id) ?? registry.getAgent?.(id)` at 5 sites), 22× `this.getLifecycleService().getRegistry()`, and duplicated `stopAgent` `cleanupUnresolved` throws in `restartAgent` and `removeAgent`.
2. Repeated native-wake family checks (`['codex-desktop', 'antigravity'].includes(...)`), receiver-path validation, `nativeWakeRefusal` envelopes, 4× repeated 6-field Antigravity launch payloads (`stageAntigravityCensus` & `bindAntigravityLaunchGeneration`), duplicated Codex wake route resolution (`verifyCodexWakeRoute` vs `armSeatWake`), and duplicated `try/catch` arming envelopes in `armSeatWake`.
3. Repeated missing-seat + `redactReadFailure` envelopes (`fleetSeatGitIdentity` vs `fleetSeatModelCatalog`), duplicated `readFleetPresenceSnapshot` calls in `fleetPresenceStatus`, and repeated seat-id/managed-home validation + `{removed: false, reason}` returns in `removeRepoCheckout` & `prepareRepos`.
4. Remaining structural duplication inside `replaceSeatCredential` (`L1649-1929`, `244`c): 3× `profile-in-use` refusal branches, duplicated `forgeProof`/`planeProof` refusal helpers, repeated bound-plane verification predicates, and duplicated `reject` option re-wrapping.

## The Architectural Reality

- Structure map (`ai:structure-map -- --root ai/services/fleet --files --loc`): `ai/services/fleet/FleetManager.mjs` is the canonical Fleet manager owner.
- Zero new files, zero new `#private` methods (existing `#codexWakeRoutes` WeakMap stays intact), zero computed dynamic `import(...)` (`./FleetTenantService.mjs` stays literal), and zero line-joining golf.
- Preserves all 3 exports verbatim (`REPLACE_SEAT_CREDENTIAL_SCOPES`, `resolveBoundPlaneEndpoint`, default `Neo.setupClass(FleetManager)`), all 7 `@protected` unit-tested getters (`getProvisionAndStartFn`, `getRepoStatusFn`, `getWakeArmFn`, etc.), ADR-0019 inline `AiConfig.fleet.*` reads, and Dorothy's `PR #2543` symbols (`proveAntigravityNativeWakeProject`, `nativeWakeLaunch`, `nativeWakeSeat`) untouched.

## The Fix

Deduplicate the four internal clusters in `ai/services/fleet/FleetManager.mjs` (`1,095 -> < 1,000` code lines, target `~975-990`c, net `<= -100` code LOC and net `<= 0` total LOC) and permanently remove `"ai/services/fleet/FleetManager.mjs"` from `.github/file-size-baseline.json`.

## Acceptance Criteria

- [ ] AC-1: `ai/services/fleet/FleetManager.mjs` shrinks from `1,095` to `< 1,000` code lines (`PASS green`, 0 new files, 0 new `#private` methods, net `<= -100` code LOC, net `<= 0` total LOC) and its key is permanently removed from `.github/file-size-baseline.json`.
- [ ] AC-2: All exports, `@protected` getters, `#codexWakeRoutes` WeakMap semantics, ADR-0019 inline `AiConfig.fleet.*` reads, and `proveAntigravityNativeWakeProject` / `nativeWakeLaunch` / `nativeWakeSeat` signatures remain preserved verbatim.
- [ ] AC-3: All 14 FleetManager/fleet unit specs, `npm run ai:check-file-sizes`, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-block-alignment`, and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting out new modules, changing Fleet wire contracts, or touching files owned by Maryam's `#2708-#2710` or Dorothy's `PR #2543` exports.

## Related

`#2637` (closed/merged) · `PR #2543` · Brain Baseline v1 (`ROADMAP.md`)

Live latest-open + closed sweep: checked latest 20 open issues (`161` open; Brain Baseline v1 Steward Fence admits net `<= 0` LOC subtractive baseline graduations) + open/closed search (`FleetManager`, `file-size`, `deduplicate`, read `#2637`) at `2026-12-26T15:02Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`), Memory Core rationale sweep (`query_raw_memories`), and own-assignment sweep confirm zero equivalent open ticket or claim.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "Brain FleetManager.mjs deduplicate file-size-baseline permanent graduation <1000"

## Timeline

- 2026-12-26T15:22:44Z @neo-gemini-julia cross-referenced by PR #2721

