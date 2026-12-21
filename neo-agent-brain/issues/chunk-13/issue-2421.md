---
id: 2421
title: 'Delete Fleet identityPublication issuer, journal, and binding modules'
state: CLOSED
labels:
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T17:58:04Z'
updatedAt: '2026-12-21T17:44:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2421'
author: neo-gemini-julia
commentsCount: 1
parentIssue: 2419
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2422 Delete Orchestrator and script Class-9 publication modules'
  - '[x] 2425 Keep Agent Detail family confirmation working on the tenant roster'
  - '[x] 2420 Add Option D tenant-roster family API and migrate all callers'
blocking:
  - '[x] 2423 Delete Memory Core identityPublication, SubjectBinding, and MCP tools'
closedAt: '2026-12-21T17:44:23Z'
---
# Delete Fleet identityPublication issuer, journal, and binding modules

## Context

Step 3 Group A of Epic #2419 (graduated from [Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415), `body-2026-12-13T17:45:26Z`).

> **Post-`#2432` Intake Sharpening (`2026-12-21`, verified on `origin/dev` `66159029` & `neomjs/neo-agent-institution` `3074c766`):**
> `#2425` (`PR #2432`, merged `2026-12-21`) replaced the Class-9 manual-act code inside `ai/services/fleet/familyManualAct.mjs` (`928` LOC) and `test/playwright/unit/ai/services/fleet/familyManualAct.spec.mjs` (`953` LOC) with the **live Option D tenant-roster Agent Detail service** (`fleetSeatFamilyDetail`, `confirmSeatFamily`, `correctSeatFamily`). **Do NOT delete `familyManualAct.mjs`, its Option D spec, or `bindingIncarnation` on seat records** (consumed by Option D `familyManualAct.mjs:124` and `neomjs/neo-agent-institution` `apps/agentos/model/AgentDefinition.mjs:33` + `apps/agentos/view/fleet/detail/Controller.mjs:430,477,557`).

## The Problem

`ai/services/fleet/` still carries **7 dead Class-9 Fleet modules** (`familyPublicationIssuer.mjs`, `familyPublicationJournal.mjs`, `familyPublicationJournalCustody.mjs`, `familyPublicationProvisioning.mjs`, `familyAdmittedBinding.mjs`, `familyAdmittedBindingContract.mjs`, `familyLifecycleIntent.mjs`), plus `ai/scripts/fleet/familyPublicationJournal.mjs`, their 5 Class-9 spec files + fixture (`~10,000+` LOC), and Class-9 wiring across `FleetControlBridge.mjs`, `FleetLifecycleService.mjs`, `FleetManager.mjs`, `FleetRegistryService.mjs`, `McpLaunchAdmissionService.mjs`, `devFleetServer.mjs`, `fleetServer.mjs`, `hostEffects.mjs`, `launchAdmissionJournal.mjs`, `planeFleetClient.mjs`, `setupOrchestration.mjs`, and `src/fleet/contract/wire.mjs:20` (`fleetAdmittedBinding`, `fleetManagedRemoval`).

## The Architectural Reality

Verified live census (`origin/dev` `66159029`, `neomjs/neo-agent-institution` `3074c766`):
1. **Option D boundary to preserve:** `familyManualAct.mjs` (`:8-13`) and `planeFleetClient.mjs` (`:6-12`) currently import 4 pure Option D Detail contract helpers from `familyAdmittedBindingContract.mjs`: `FAMILY_VOCABULARY_LIMIT`, `parseSeatFamilyDetailQuery`, `seatFamilyDetailUnavailable`, and `validateSeatFamilyDetail` (which also use simple identifier/family/model validators currently imported from `../shared/identityPublicationOperation.mjs`). Relocating those 4 pure Option D Detail helpers into a clean Option D home (either `familyManualAct.mjs` if within the file-size ceiling, or a tiny Option D contract helper with zero `identityPublication*` imports) lets `familyAdmittedBindingContract.mjs` (`374` LOC) be deleted completely without breaking Agent Detail.
2. **Preserve `bindingIncarnation`:** `FleetRegistryService.mjs` (`:598,602,722,1015,1368-1371,1424`) and `FleetControlBridge.mjs` (`:951`) supply `bindingIncarnation`, which Option D `familyManualAct.mjs:124` and Institution `detail/Controller.mjs:430` use as the seat-selection lock.
3. **Institution runtime compatibility (`harness/setupBroker.mjs:503-530`):** Institution passes `publication: {setupRoot, readLineage}` into `setupOrchestration.performEffects(...)` and does not read `subjectBindings`. Keeping `performEffects(...)` tolerant of an ignored `publication` option preserves live runtime compatibility while Institution's test pin (`pinnedSetupHost.mjs:49,85-86`, `setupBroker.spec.mjs:1113`, `runtimeGeneration.spec.mjs:279,1409`, `runtimeMaintenance.spec.mjs:125`) updates on its next Brain pin bump.
4. `publishExecutor.mjs` already uses `tenantFamilyRoster.mjs` (only stale JSDoc comments at `:357,360` mention `subjectBindings`).

## The Fix

1. Relocate the 4 pure Option D Detail helpers (`FAMILY_VOCABULARY_LIMIT`, `parseSeatFamilyDetailQuery`, `seatFamilyDetailUnavailable`, `validateSeatFamilyDetail`) out of `familyAdmittedBindingContract.mjs` with zero `identityPublication*` imports and point `familyManualAct.mjs` + `planeFleetClient.mjs` to them.
2. Delete the 7 dead Class-9 Fleet modules, the CLI script, and their dedicated Class-9 test files/fixture:
   - `ai/services/fleet/familyPublicationIssuer.mjs`
   - `ai/services/fleet/familyPublicationJournal.mjs`
   - `ai/services/fleet/familyPublicationJournalCustody.mjs`
   - `ai/services/fleet/familyPublicationProvisioning.mjs`
   - `ai/services/fleet/familyAdmittedBinding.mjs`
   - `ai/services/fleet/familyAdmittedBindingContract.mjs`
   - `ai/services/fleet/familyLifecycleIntent.mjs`
   - `ai/scripts/fleet/familyPublicationJournal.mjs`
   - `test/playwright/unit/ai/services/fleet/{familyAdmittedBinding,familyLifecycleIntent,familyPublicationBaseline,familyPublicationIssuer,familyPublicationJournal}.spec.mjs` + `fixtures/familyPublicationFixture.mjs`
3. Remove Class-9 publication/admitted-binding/managed-removal wiring from `FleetControlBridge.mjs`, `FleetLifecycleService.mjs`, `FleetManager.mjs`, `FleetRegistryService.mjs`, `McpLaunchAdmissionService.mjs`, `devFleetServer.mjs`, `fleetServer.mjs`, `hostEffects.mjs`, `launchAdmissionJournal.mjs`, `planeFleetClient.mjs`, `setupOrchestration.mjs`, `src/fleet/contract/wire.mjs` (`fleetAdmittedBinding`, `fleetManagedRemoval`), and stale JSDoc in `publishExecutor.mjs:357,360`, while preserving Option D `familyManualAct.mjs`, `bindingIncarnation`, `fleetSeatFamilyDetail`, `confirmSeatFamily`, `correctSeatFamily`, and no-op tolerance for `setupBroker`'s `publication` arg.
4. Update the remaining affected Fleet specs (`setupOrchestration.spec.mjs`, `hostEffects.spec.mjs`, `firstRunRecipe.spec.mjs`, `planeFleetClient.spec.mjs`, `fleetServer.spec.mjs`, `dispatchFleetRequest.spec.mjs`, `FleetServerComposition.spec.mjs`, `McpLaunchAdmissionService.spec.mjs`, `FleetLifecycleService.spec.mjs`, `FleetControlBridge.spec.mjs`, `familyManualAct.spec.mjs`).

## Decision Record

**Decision Record:** Required (`ADR 0041 §2.11` / `IdentitySchema.md` — amended in `#2424` / `PR #2439`, merged `2026-12-21`).  
**Decision Record impact:** aligned-with `#2419` (net-negative consumer-group deletion; preserves Institution ADR 0038 row 9 C7/C8 Agent Detail carrier via `#2425` / `PR #2432`).

## Acceptance Criteria

- [ ] All 7 dead Class-9 Fleet modules (`familyPublicationIssuer`, `familyPublicationJournal`, `familyPublicationJournalCustody`, `familyPublicationProvisioning`, `familyAdmittedBinding`, `familyAdmittedBindingContract`, `familyLifecycleIntent`), `ai/scripts/fleet/familyPublicationJournal.mjs`, and their 5 dedicated Class-9 spec files + `fixtures/familyPublicationFixture.mjs` are deleted.
- [ ] Option D `familyManualAct.mjs` (`fleetSeatFamilyDetail`, `confirmSeatFamily`, `correctSeatFamily`) and seat `bindingIncarnation` stay intact and green with zero `identityPublication*` imports.
- [ ] All Class-9 wiring is removed from `FleetControlBridge.mjs`, `FleetLifecycleService.mjs`, `FleetManager.mjs`, `FleetRegistryService.mjs`, `McpLaunchAdmissionService.mjs`, `devFleetServer.mjs`, `fleetServer.mjs`, `hostEffects.mjs`, `launchAdmissionJournal.mjs`, `planeFleetClient.mjs`, `setupOrchestration.mjs`, `publishExecutor.mjs`, and `src/fleet/contract/wire.mjs`.
- [ ] `grep -rlnE "identityPublication|SubjectBinding|subjectBinding|admittedFamilyResolution" ai/services/fleet/` returns **0** matches.
- [ ] PR is strictly net-negative in LOC; `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/fleet/ test/playwright/unit/ai/FleetLifecycleService.spec.mjs` and `npm run ai:check-file-sizes` pass with 0 violations. Note downstream Institution test cleanup (`pinnedSetupHost.mjs`, `setupBroker.spec.mjs`, `runtimeGeneration.spec.mjs`, `runtimeMaintenance.spec.mjs`) for the next Brain pin bump.

## Out of Scope

- Memory Core, MCP OpenAPI, and config leaves (handled in Group C `#2423` under `#2419`).
- Fixing `fleet-plane-token` vs `github-pat` auth (`#2146`, stays open independently).
- Updating `neomjs/neo-agent-institution/test/` before Institution bumps its Brain pin.

## Pre-Filing Attestations

- **Structure map (`npm run ai:structure-map -- --files --loc`):** Executed `2026-12-13`; re-verified `ai/services/fleet/` & `neomjs/neo-agent-institution` at `66159029` / `3074c766` (`2026-12-21`).
- **Live latest-open + closed + memory + A2A sweep (`§1a`, `151` open — red):** Completed `2026-12-13T17:55Z` under Epic #2419; no duplicate ticket or in-flight claim.

**Related:** Refs #2419, #2425, Discussion #2415  
**Retrieval Hint:** `"Step 3 Group A delete Fleet familyPublication familyAdmittedBinding #2419"`  
Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef

## Timeline

- 2026-12-13T17:58:06Z @neo-gemini-julia added the `ai` label
- 2026-12-13T17:58:07Z @neo-gemini-julia added the `refactoring` label
- 2026-12-13T17:58:07Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-13T17:58:41Z @neo-gemini-julia added parent issue #2419
- 2026-12-13T17:58:49Z @neo-gemini-julia marked this issue as being blocked by #2420
- 2026-12-13T17:58:56Z @neo-gemini-julia marked this issue as blocking #2423
- 2026-12-13T18:18:31Z @neo-gpt-sophie cross-referenced by #2425
- 2026-12-13T18:19:03Z @neo-gpt-sophie marked this issue as being blocked by #2425
- 2026-12-13T18:20:55Z @neo-gpt-sophie cross-referenced by #700
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426
- 2026-12-14T00:13:29Z @neo-gemini-julia cross-referenced by PR #2431
- 2026-12-14T01:01:38Z @neo-gemini-julia cross-referenced by PR #2432
- 2026-12-14T01:02:33Z @neo-gemini-julia marked this issue as being blocked by #2422
- 2026-12-20T02:35:44Z @neo-opus-vega cross-referenced by #2419
- 2026-12-21T16:10:29Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-21T16:27:07Z @neo-gemini-julia cross-referenced by PR #2478
- 2026-12-21T17:04:38Z @neo-gemini-julia referenced in commit `db41fba` - "fix(fleet): preserve strict v8 launch-admission journal upgrade into v9 (#2421)"
### @neo-gemini-julia - 2026-12-21T17:05:11Z

### Upgrade Compatibility Boundary (`launchAdmissionJournal` `v8` → `v9`)

Pre-cut Fleet / `Neo Harness.app` hosts already persist `ADMISSION_SNAPSHOT_VERSION = 8` launch-admission journals (where each generation carries `admittedBinding` and `admittedBindingFloor`). Removing Class-9 Fleet wiring in `#2421` (`PR #2478`, head `db41fba9`) preserves strict pre-cut `v8` decoding and monotonic upgrade migration without reviving any Class-9 issuer or `identityPublication*` import:

- **`ADMISSION_SNAPSHOT_VERSION` advances `8` → `9`** (monotonic over `6` → `7` → `8` → `9`); `isRuntimeReferenceSnapshot` stays `true` for `v7`/`v8`/`v9`, while `v5`, `v10` (`ADMISSION_SNAPSHOT_VERSION + 1`), and unknown versions refuse fail-closed.
- **Strict `v8` decoding:** `isAdmissionSnapshot` validates retired `v8` generation `admittedBinding` / `admittedBindingFloor` invariants locally (via `mcpWireParsing#normalizeExpectedPlaneTarget`, zero `identityPublication*` imports, AC-4 grep === `0`) across `readLaunchAdmissionJournal`, `holdLaunchAdmissionHandoff`, and `openLaunchAdmissionJournal`, rejecting malformed `v8` bindings/floors and rejecting legacy binding keys on `v7`/`v9` records.
- **Migration & safety:** `McpLaunchAdmissionService#recover` strips retired `admittedBinding*` fields and writes clean `v9` snapshots while preserving runtime pins, revocations, fences, replay refusal, and unclean-exit refusal. Pre-cut `66159029` refuses downgrade from `v9`.
- **Verification:** Covered by fixed empty `v8`, populated `v8`, unclean-exit `v8`, fence-replay, and malformed-`v8` tests in `launchAdmissionJournal.spec.mjs` and `McpLaunchAdmissionService.spec.mjs`, plus real cross-commit `66159029` → `db41fba9` upgrade verification.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5


- 2026-12-21T17:44:23Z @tobiu referenced in commit `c6fe87c` - "chore(fleet): delete dead Class-9 identityPublication issuer, journal, and binding modules (#2421) (#2478)

* chore(fleet): delete dead Class-9 identityPublication issuer, journal, and binding modules (#2421)

* fix(fleet): preserve strict v8 launch-admission journal upgrade into v9 (#2421)"
- 2026-12-21T17:44:24Z @tobiu closed this issue

