---
id: 2422
title: Delete Orchestrator and script Class-9 publication modules
state: CLOSED
labels:
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T17:58:06Z'
updatedAt: '2026-12-14T02:24:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2422'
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
  - '[x] 2420 Add Option D tenant-roster family API and migrate all callers'
blocking:
  - '[ ] 2421 Delete Fleet identityPublication issuer, journal, and binding modules'
  - '[ ] 2423 Delete Memory Core identityPublication, SubjectBinding, and MCP tools'
closedAt: '2026-12-14T02:24:38Z'
---
# Delete Orchestrator and script Class-9 publication modules

## Context

Step 3 Group B of Epic #2419 (graduated from [Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415), `body-2026-12-13T17:45:26Z`). Removes Class-9 `identityPublication` / `SubjectBinding` defect probes, health checks, reserved REM-prefix lints, and one-shot binding CLI scripts across `ai/daemons/orchestrator/` and `ai/scripts/` after Step 2 (`#2420` / PR `#2426`, `84a6f14b`) migrated live callers onto Option D.

## The Problem

Orchestrator (`IdentityPublicationDefectService.mjs`, `deploymentDirectProbe.mjs`, `DeploymentStateBridgeService.mjs`, `datedItemsOverdue.mjs`, `Orchestrator.mjs`) and maintenance/setup/lint/lifecycle scripts (`subjectBindings.mjs`, `lint-rem-filenames.mjs`, `restoreReceipts.mjs`, `mcpHealthcheck.mjs`, `firstRun.mjs`, `revalidationSweep.mjs`, `migrateLegacyAdrIdentities.mjs`, `reconcileRawMemoryGraphIdentities.mjs`, `renameAgentIdentities.mjs`) still carry Class-9 publication/binding probes, CLI subcommands, and hooks that became dead weight after Option D.

## The Architectural Reality

Verified live intake census on `origin/dev` (`4fcae3e6`, post-`#2420` / `#2429`):
- `OrchestratorBase.mjs` already reached `0` Class-9 references in `#2420` (`84a6f14b`).
- `IdentityPublicationDefectService.mjs` also exported `reconcileSnapshotDefects`, which drives `DiskPressureDefectService` as well as the retired Class-9 defect service; moving the disk-only reconciler onto `DiskPressureDefectService.mjs` preserves disk-pressure alerts cleanly while deleting `IdentityPublicationDefectService.mjs`.
- `Orchestrator.mjs:814` passes `beforeGraphMutation: info => GraphService.fenceIdentityPublication(info)` into `createRestoreTargetSetStorage` (`ai/services/memory-core/helpers/restoreTargetSetStorage.mjs:91`, owned by Group C `#2423`, which currently requires a synchronous function). Replacing that with a synchronous no-op `() => {}` severs Orchestrator's Class-9 dependency without breaking `restoreTargetSetStorage` before Group C lands.
- `ai/scripts/lint/lint-rem-filenames.mjs` (`42` lines + its `REM Filename Lint` step in `.github/workflows/brain-lint.yml` + parity row in `lintWorkflowScanRootParity.spec.mjs`) exists solely for Class-9 `FAMILY_RECORD_KIND_PREFIXES`.
- `ai/scripts/fleet/familyPublicationJournal.mjs` (`141` lines) is directly imported/spawned by Fleet's `setupOrchestration.spec.mjs`, `familyAdmittedBinding.spec.mjs`, and `hostEffects.mjs` (and linked in `learn/agentos/IdentitySchema.md:442`); keeping it paired with Group A (`#2421`) keeps all Fleet specs and `lint-public-docs` green across the cut, while deleting the Class-9-only `test/playwright/unit/ai/services/fleet/familyPublicationProvisioning.spec.mjs` (`2,126` lines, which directly imports `ai/scripts/maintenance/subjectBindings.mjs`) keeps `dev` CI-green.
- `ai/scripts/lifecycle/revalidationSweep.mjs` migrates from `createAdmittedIdentityFamilyResolver` + `identityPublicationClient` onto Option D `readTenantFamilyRosterSource` + `createTenantFamilyResolver` (`ai/services/graph/tenantFamilyRoster.mjs`, `#2420`).
- Offline non-Class-9 migration obligations (`#2233`) remain intact in `migrateLegacyAdrIdentities.mjs`, `reconcileRawMemoryGraphIdentities.mjs`, and `renameAgentIdentities.mjs` using standard `db.transaction(...).immediate()` atomicity while stripping Class-9 preservation/binding hooks.
- `Prescription checked: ai/daemons/orchestrator/services/IdentityPublicationDefectService.mjs + ai/scripts/{lint,lifecycle,maintenance,migrations,setup}/ — owns the concern (with disk-only reconcileSnapshotDefects relocated to DiskPressureDefectService.mjs and revalidationSweep migrated to Option D tenantFamilyRoster.mjs).`

## The Fix

1. Delete `ai/daemons/orchestrator/services/IdentityPublicationDefectService.mjs`, `ai/scripts/maintenance/subjectBindings.mjs`, `ai/scripts/lint/lint-rem-filenames.mjs`, their dedicated tests (`IdentityPublicationDefectService.spec.mjs`, `subjectBindings.spec.mjs`, `lintRemFilenames.spec.mjs`, `migrateLegacyAdrIdentities.publication.spec.mjs`, and the Class-9-only `familyPublicationProvisioning.spec.mjs` that directly imports `subjectBindings.mjs`), and the `REM Filename Lint` step in `.github/workflows/brain-lint.yml` + `lintWorkflowScanRootParity.spec.mjs`.
2. Move disk-only `reconcileSnapshotDefects` onto `ai/daemons/orchestrator/services/DiskPressureDefectService.mjs` and remove Class-9 publication/binding probes and hooks from `Orchestrator.mjs`, `datedItemsOverdue.mjs`, `DeploymentStateBridgeService.mjs`, `deploymentDirectProbe.mjs`, `mcpHealthcheck.mjs`, `restoreReceipts.mjs`, `firstRun.mjs` (+ stale `--publication-only` paragraph in `ai/scripts/lifecycle/local-agent-os/README.md`), `migrateLegacyAdrIdentities.mjs`, `reconcileRawMemoryGraphIdentities.mjs`, and `renameAgentIdentities.mjs` — preserving all non-Class-9 restore, setup, healthcheck, and `#2233` offline migration behavior.
3. Migrate `ai/scripts/lifecycle/revalidationSweep.mjs` (and its spec) onto Option D `ai/services/graph/tenantFamilyRoster.mjs` + `createPlaneMailboxClient` (`who_is_online`).

## Decision Record

**Decision Record:** Required (`ADR 0041 §2.11` / `IdentitySchema.md` — amended in Group D).  
**Decision Record impact:** aligned-with `#2419` (net-negative consumer-group deletion).

## Acceptance Criteria

- [ ] `IdentityPublicationDefectService.mjs`, `subjectBindings.mjs`, `lint-rem-filenames.mjs`, their dedicated tests (`IdentityPublicationDefectService.spec.mjs`, `subjectBindings.spec.mjs`, `lintRemFilenames.spec.mjs`, `migrateLegacyAdrIdentities.publication.spec.mjs`, `familyPublicationProvisioning.spec.mjs`), and the `REM Filename Lint` CI step are deleted.
- [ ] All Class-9 publication/binding coupling is removed from `ai/daemons/orchestrator/` and `ai/scripts/` (with `revalidationSweep.mjs` migrated to Option D `tenantFamilyRoster.mjs`, disk-pressure reconciliation preserved on `DiskPressureDefectService.mjs`, and non-Class-9 healthchecks, setup, restore, and `#2233` offline migrations preserved).
- [ ] `grep -rlnE "identityPublication|SubjectBinding|subjectBinding|admittedFamilyResolution" ai/daemons/orchestrator/ ai/scripts/` returns **0** `.mjs` matches (leaving only `ai/scripts/lint/config-leaf-parity.json` for Group C if not yet merged).
- [ ] PR is strictly net-negative in LOC; targeted Orchestrator, script, Fleet-boundary, and lint Playwright unit tests and `npm run ai:check-file-sizes` pass with 0 violations.

## Out of Scope

- Fleet modules + Fleet volume CLI `ai/scripts/fleet/familyPublicationJournal.mjs` (Group A `#2421`, unblocked once this PR lands), Memory Core / OpenAPI / ADR-0019 config leaves (Group C `#2423`), and ADR/doc amendments (Group D `#2424`).
- Running `#2233` offline live-plane migrations.

## Pre-Filing Attestations

- **Structure map (`npm run ai:structure-map -- --files --loc`):** Executed `2026-12-13`; verified `ai/daemons/orchestrator/` and `ai/scripts/`.
- **Live latest-open + closed + memory + A2A sweep (`§1a`, `151` open — red):** Completed `2026-12-13T17:55Z` under Epic #2419; intake drift-checked at `origin/dev` `4fcae3e6`.

**Related:** Refs #2419, Discussion #2415, #2233  
**Retrieval Hint:** `"Step 3 Group B delete Orchestrator IdentityPublicationDefectService subjectBindings #2419"`  
Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef

## Timeline

- 2026-12-13T17:58:07Z @neo-gemini-julia added the `ai` label
- 2026-12-13T17:58:08Z @neo-gemini-julia added the `refactoring` label
- 2026-12-13T17:58:08Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-13T17:58:42Z @neo-gemini-julia added parent issue #2419
- 2026-12-13T17:58:51Z @neo-gemini-julia marked this issue as being blocked by #2420
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426
- 2026-12-14T00:13:29Z @neo-gemini-julia cross-referenced by PR #2431

