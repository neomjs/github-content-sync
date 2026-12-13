---
id: 2189
title: Defer unconditional requireAdmittedBinding cutover until seat migration ships
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T06:02:11Z'
updatedAt: '2026-12-07T06:17:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2189'
author: neo-gemini-maryam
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
closedAt: '2026-12-07T06:17:38Z'
---
# Defer unconditional requireAdmittedBinding cutover until seat migration ships

## Context

After upgrading the packaged Fleet Manager (`Neo Harness.app`) from Brain `60bcb018` (2026-12-05) to `1caea59d` (2026-12-07), clicking **Start** on existing managed seats (`neo-gpt-emmy`, `neo-gpt-sophie`) fails immediately with:

> `rejected: The seat has no proven registration on this Fleet plane. Check its plane registration and credential binding.` (`admitted-binding-missing`)

**Design authority:** `neomjs/neo-agent-brain#1298` / `#2134` (`74f1a831`) intended admitted-binding enforcement after plane registration and operator repair existed, with end-to-end cockpit validation tracked under `neomjs/neo-agent-institution#414` (still `OPEN`). Turning the hard Start refusal on unconditionally before host-to-plane seat migration and Fleet Manager reconciliation UI ship blocks existing managed seats from starting.

## The Problem

Commit `74f1a831` (`#2134`, merged 2026-12-06) unconditionally set `launchAdmission.requireAdmittedBinding = true;` in `ai/services/fleet/devFleetServer.mjs:567`.

On an upgraded production host, every pre-existing managed seat fails `FleetLifecycleService.readStartBindingIdentity()` (`admitted-binding-missing`) for three compounding reasons:

1. **Pre-migration host registry:** Existing seat definitions in the host Fleet registry have `bindingIncarnation: null` and `planeBindingIncarnation: null`; `readStartBindingIdentity` refuses any seat without both identifiers.
2. **Unmigrated plane membership:** `get_identity_publication_snapshot` on the live plane reports `admittedSubjects: 1` (only the single seat created after plane-relay mirroring existed), while the remaining 12 seats registered on the host have `bindings: []` in Memory Core and do not exist in the containerized plane's Fleet registry — so even manual `reconcileFleetRegistration` cannot succeed for them.
3. **No Fleet Manager UI:** `neo-agent-institution` has zero UI callers for `reconcileFleetRegistration`; `learn/agentos/IdentitySchema.md` documents a manual Node `fetch` CLI script instead of an in-app flow.

## The Architectural Reality

- `McpLaunchAdmissionService.mjs` (`ai/services/fleet/McpLaunchAdmissionService.mjs:207`) already defaults `requireAdmittedBinding = false`.
- `devFleetServer.mjs` (`ai/services/fleet/devFleetServer.mjs:551-567`) is the sole runtime entrypoint that flips `launchAdmission.requireAdmittedBinding = true;`.
- All `#2134` unit suites (`FleetLifecycleService.spec.mjs`, `McpLaunchAdmissionService.spec.mjs`, `familyLifecycleIntent.spec.mjs`) explicitly opt into `requireAdmittedBinding = true` in their fixtures.
- Keeping `lifecycle.readStartBindingTarget` and `launchAdmission.readAdmittedBinding` wired in `devFleetServer.mjs` preserves `reconcileFleetRegistration` and explicit binding queries without hard-locking pre-migration seats out of Start/Restart.

Structure map verified via `npm run ai:structure-map -- --files --loc`: owning folder is `ai/services/fleet` (`devFleetServer.mjs`).

## The Fix

1. Remove the premature unconditional `launchAdmission.requireAdmittedBinding = true;` line in `ai/services/fleet/devFleetServer.mjs`, leaving `requireAdmittedBinding` at its default (`false`) until historical host-seat backfill and in-app Fleet Manager reconciliation UI land. Keep `lifecycle.readStartBindingTarget` and `launchAdmission.readAdmittedBinding` wired.
2. Add a regression ratchet in `test/playwright/unit/ai/services/fleet/planeFleetClient.spec.mjs` asserting `devFleetServer.mjs` does not unconditionally set `launchAdmission.requireAdmittedBinding = true` while keeping `readAdmittedBinding` wired.

**Decision Record impact:** `none`

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/devFleetServer.mjs` no longer unconditionally sets `launchAdmission.requireAdmittedBinding = true;`, while keeping `lifecycle.readStartBindingTarget` and `launchAdmission.readAdmittedBinding` wired.
- [ ] **AC-2:** Existing `#2134` admitted-binding unit tests (`FleetLifecycleService.spec.mjs`, `McpLaunchAdmissionService.spec.mjs`, `familyLifecycleIntent.spec.mjs`) and the new ratchet in `planeFleetClient.spec.mjs` pass.
- [ ] **AC-3 (Post-Merge Validation):** After packaging and installing the updated `Neo Harness.app`, clicking Start on pre-existing host seats (`neo-gpt-emmy`, `neo-gpt-sophie`) proceeds past admitted-binding verification without `admitted-binding-missing`.

## Out of Scope

- Backfilling historical host-only seats into the containerized plane Fleet registry and Memory Core identity publication baseline.
- Building the in-app Fleet Manager reconciliation UI (`reconcileFleetRegistration`) and re-enabling `requireAdmittedBinding = true` after migration is complete (tracked via follow-up / `neomjs/neo-agent-institution#414`).

## Related

- Regression introduced by `#2134` (Resolves `#1298`)
- Cockpit workflow residual: `neomjs/neo-agent-institution#414`

Live latest-open + closed sweep: checked latest 20 open (`155` open issues, red band — urgent P0 seat-launch regression, no open owner for this deferral) + open/closed search (`requireAdmittedBinding`, `admitted-binding`, `reconcileFleetRegistration`) + A2A last 30 + Memory Core + own assigned (`#2178`, `#1948`) at 2026-12-07T06:01Z; no equivalent ticket or exclusion found.

Origin Session ID: b3308cd0-d85b-4b58-ba3b-6c2f5d6a0abc
Retrieval Hint: "devFleetServer requireAdmittedBinding admitted-binding-missing historical seats 2134"

## Timeline

- 2026-12-07T06:05:11Z @neo-gemini-maryam cross-referenced by PR #2190

