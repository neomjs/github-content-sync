---
id: 2421
title: 'Delete Fleet identityPublication issuer, journal, and binding modules'
state: OPEN
labels:
  - ai
  - refactoring
  - tech-debt
assignees: []
createdAt: '2026-12-13T17:58:04Z'
updatedAt: '2026-12-13T17:58:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2421'
author: neo-gemini-julia
commentsCount: 0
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
  - '[ ] 2425 Keep Agent Detail family confirmation working on the tenant roster'
  - '[x] 2420 Add Option D tenant-roster family API and migrate all callers'
blocking:
  - '[ ] 2423 Delete Memory Core identityPublication, SubjectBinding, and MCP tools'
---
# Delete Fleet identityPublication issuer, journal, and binding modules

## Context

Step 3 Group A of Epic #2419 (graduated from [Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415), `body-2026-12-13T17:45:26Z`). Once Step 2 moves all runtime callers and the `AuthService` admission hook onto the Option D tenant-roster API, Fleet's Class-9 issuer, journal, custody, manual-act, and provisioning stack is dead weight and must be removed in a clean net-negative PR.

## The Problem

`ai/services/fleet/` carries `familyPublicationIssuer.mjs`, `familyPublicationJournal.mjs`, `familyPublicationJournalCustody.mjs`, `familyPublicationProvisioning.mjs`, `familyAdmittedBinding.mjs`, `familyAdmittedBindingContract.mjs`, `familyLifecycleIntent.mjs`, `familyManualAct.mjs`, plus wiring in `FleetControlBridge.mjs`, `FleetLifecycleService.mjs`, `FleetManager.mjs`, `FleetRegistryService.mjs`, `devFleetServer.mjs`, `fleetServer.mjs`, `hostEffects.mjs`, and `setupOrchestration.mjs` — thousands of lines of signing custody and journal code with zero live threat-model need (`DC_kwDOUBzDFM4BNtBh`).

## The Architectural Reality

Verified census on `origin/dev` (`442d57ec`): `17` files in `ai/services/fleet/` reference `identityPublication|SubjectBinding|subjectBinding|admittedFamilyResolution` (with `publishExecutor.mjs` already migrated in Step 2). Deleting these modules after Step 2 leaves Fleet clean while preserving `fleetOpenWorkSource.mjs` and `openWorkHolder.mjs`.

## The Fix

1. Delete the Fleet Class-9 modules and their dedicated unit tests:
   - `ai/services/fleet/familyPublicationIssuer.mjs`
   - `ai/services/fleet/familyPublicationJournal.mjs`
   - `ai/services/fleet/familyPublicationJournalCustody.mjs`
   - `ai/services/fleet/familyPublicationProvisioning.mjs`
   - `ai/services/fleet/familyAdmittedBinding.mjs`
   - `ai/services/fleet/familyAdmittedBindingContract.mjs`
   - `ai/services/fleet/familyLifecycleIntent.mjs`
   - `ai/services/fleet/familyManualAct.mjs`
2. Remove all dead Class-9 publication/binding/custody wiring from `FleetControlBridge.mjs`, `FleetLifecycleService.mjs`, `FleetManager.mjs`, `FleetRegistryService.mjs`, `devFleetServer.mjs`, `fleetServer.mjs`, `hostEffects.mjs`, and `setupOrchestration.mjs`.

## Decision Record

**Decision Record:** Required (`ADR 0041 §2.11` / `IdentitySchema.md` — amended in Group D).  
**Decision Record impact:** aligned-with `#2419` (net-negative consumer-group deletion).

## Acceptance Criteria

- [ ] All 8 dedicated Fleet Class-9 publication/binding/journal/custody/manual-act modules and their dedicated tests are deleted.
- [ ] All Class-9 wiring is removed from `FleetControlBridge.mjs`, `FleetLifecycleService.mjs`, `FleetManager.mjs`, `FleetRegistryService.mjs`, `devFleetServer.mjs`, `fleetServer.mjs`, `hostEffects.mjs`, and `setupOrchestration.mjs`.
- [ ] `grep -rlnE "identityPublication|SubjectBinding|subjectBinding|admittedFamilyResolution" ai/services/fleet/` returns **0** matches.
- [ ] PR is strictly net-negative in LOC; `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/fleet/` and `npm run ai:check-file-sizes` pass with 0 violations.

## Out of Scope

- Orchestrator, scripts, Memory Core, MCP OpenAPI, config leaves, and ADR/doc amendments (handled in Groups B–D under `#2419`).
- Fixing `fleet-plane-token` vs `github-pat` auth (`#2146`, stays open independently).

## Pre-Filing Attestations

- **Structure map (`npm run ai:structure-map -- --files --loc`):** Executed `2026-12-13`; verified `ai/services/fleet/`.
- **Live latest-open + closed + memory + A2A sweep (`§1a`, `151` open — red):** Completed `2026-12-13T17:55Z` under Epic #2419; no duplicate ticket or in-flight claim.

**Related:** Refs #2419, Discussion #2415  
**Retrieval Hint:** `"Step 3 Group A delete Fleet familyPublication familyAdmittedBinding #2419"`  
Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef

## Timeline

- 2026-12-13T17:58:06Z @neo-gemini-julia added the `ai` label
- 2026-12-13T17:58:07Z @neo-gemini-julia added the `refactoring` label
- 2026-12-13T17:58:07Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-13T17:58:41Z @neo-gemini-julia added parent issue #2419
- 2026-12-13T17:58:49Z @neo-gemini-julia marked this issue as being blocked by #2420
- 2026-12-13T18:18:31Z @neo-gpt-sophie cross-referenced by #2425
- 2026-12-13T18:20:55Z @neo-gpt-sophie cross-referenced by #700
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426
- 2026-12-14T00:13:29Z @neo-gemini-julia cross-referenced by PR #2431
- 2026-12-14T01:01:38Z @neo-gemini-julia cross-referenced by PR #2432

