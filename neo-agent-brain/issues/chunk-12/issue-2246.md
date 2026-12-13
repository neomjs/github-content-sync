---
id: 2246
title: Seed SubjectBinding from installed founding during Class-9 publication setup
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-10T08:11:48Z'
updatedAt: '2026-12-10T10:28:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2246'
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
closedAt: '2026-12-10T10:28:12Z'
---
# Seed SubjectBinding from installed founding during Class-9 publication setup

## Context

On `2026-12-06`, `firstRun.mjs --publication-only` (`provisionPublicationInSetup` in `ai/services/fleet/setupOrchestration.mjs`) bound the canonical plane's identity-publication lineage, installed the revision-1 founding source (`13` founding subjects), and verified Fleet publication journal custody (`#2042`, `#2116`/`#2119`). However, `get_identity_publication_snapshot()` on `2026-12-10T07:57Z` still returns `subjectBindings: []` (`0` rows), independently confirmed by `@neo-gpt-sophie` on Brain `cca548df`.

Because `483c5758` (`#1513` / `#2037`) requires `SubjectBinding` rows for all five routing and publication consumers (`who_is_online`, `MailboxService` family aliases and publish attestation, `publishExecutor`, `revalidationSweep`), every plane provisioned through Class-9 setup (`firstRun.mjs` and `firstRun.mjs --publication-only`) ships with `family: null` for every agent in `who_is_online`.

Design authority: `#1812` (`ai/scripts/maintenance/subjectBindings.mjs` is the sole host-local administrative writer; singleton-only seeding), `#1814` (read-only `inventory` prerequisite for an existing graph; independently reviewed `SubjectBindingActivation` gate), ADR 0019 (resolve the effective graph path through Memory Core's in-container provider — never re-derive `target.dataRoot + default filename`), `#2116` (`4317ef69`), and `#2035` (`runFleetPublicationJournal` compose-exec pattern).

## The Problem

1. `provisionPublicationInSetup` (`ai/services/fleet/setupOrchestration.mjs`) installs `NEO_IDENTITY_PUBLICATION_BOOT` + `NEO_IDENTITY_PUBLICATION_FOUNDING` and verifies Fleet journal custody, but never reconciles founding `SubjectBinding` rows on the composed `mc-server` service.
2. `subjectBindings.mjs seed` sets `ok` solely from `refused.length === 0`, so it can commit free singleton pairs while still returning `ok: true` with `held` or `unresolved` rows. Checking only `ok` and `refused` would falsely report Class-9 setup complete (`bound`).
3. Passing a re-derived default DB path (`target.dataRoot + sqlite/memory-core-graph.sqlite`) violates ADR 0019 and fails on any plane with a custom `NEO_MEMORY_DB_PATH`.
4. `runPublicationOnly` (`ai/scripts/setup/firstRun.mjs`) prints only `state`/`code`/`founding` without the bounded subject-binding receipt.

## The Architectural Reality

- **Owners:**
  - `ai/scripts/maintenance/subjectBindings.mjs` — sole module (outside `subjectBinding.mjs`) allowed to reference `bindAdministratively` / `activateSubjectBinding` (enforced by `subjectBindings.spec.mjs`). Already reads `aiConfig.storagePaths.graph`, `aiConfig.plane`, and `aiConfig.identityPublicationBoot` inside `mc-server`.
  - `ai/services/fleet/hostEffects.mjs` — compose-exec helpers (`runForgeConnections`, `runFleetPublicationJournal`, plus new `runSubjectBindings` targeting `mc-server`).
  - `ai/services/fleet/setupOrchestration.mjs` — `provisionPublicationInSetup` and `performEffects` (persists `class9.failure` whenever `pubResult.state !== 'bound'`).
  - `ai/scripts/setup/firstRun.mjs` — `runPublicationOnly` JSON stdout receipt and exit code.

## The Fix

1. **`ai/scripts/maintenance/subjectBindings.mjs`:**
   - Support `--configured-graph` (mutually exclusive with `--db-path`, allowed only for `inventory` and `seed`) to resolve `dbPath` from Memory Core's in-container provider (`aiConfig.storagePaths.graph`, including non-default DB paths) while still enforcing `sameFile(dbPath, configuredGraphPath)`.
   - Support `--plane-id <id>` and `--data-root <path>` target guards refusing with `SUBJECT_BINDING_TARGET_MISMATCH` on mismatch.
2. **`ai/services/fleet/hostEffects.mjs`:**
   - Add `MEMORY_CORE_SERVICE = 'mc-server'`, `SUBJECT_BINDINGS_CLI = 'ai/scripts/maintenance/subjectBindings.mjs'`, and `runSubjectBindings(context, args, host)`.
3. **`ai/services/fleet/setupOrchestration.mjs`:**
   - For non-empty founding seeds after `observed.kind === 'installed'`, run `#1814`'s read-only `inventory --configured-graph --plane-id ... --data-root ...` prerequisite inside `mc-server`.
   - When every expected singleton founding identity is already `bound` (`matching` only, zero `seedable`/`held`/`refused`/`unresolved`), perform **zero writes** (no-write retry / already-bound legacy resume) and verify exact binding coverage on a fresh qualified read before returning `state: 'bound'`.
   - When `refused` rows exist, fail closed as `state: 'refused', code: 'subject-binding-seed-refused'` before writing. When `seedable.length === 0` and `held`/`unresolved` rows exist, perform zero writes and return `state: 'blocked', code: 'subject-binding-seed-blocked'`.
   - When `seedable.length > 0`, run `seed --configured-graph --plane-id ... --data-root ... --apply`:
     - `ok !== true || refused.length > 0` → `state: 'refused', code: 'subject-binding-seed-refused'`.
     - `held.length > 0 || unresolved.length > 0` (mixed outcome) → `state: 'partial', code: 'subject-binding-seed-incomplete'` (carried through both `performEffects` `class9.failure` and `runPublicationOnly`).
     - Clean seed → verify exact singleton founding binding coverage on a fresh qualified read (`readSnapshot()` `subjectBindings` when `state === 'available'`, or a fresh read-only `inventory` when pre-baseline `membership-unknown`); fail closed as `subject-binding-verification-incomplete` on any missing/mismatched binding before reporting `state: 'bound'`.
   - Skip seeding cleanly for empty founding seeds; never invoke `activate`.
4. **`ai/scripts/setup/firstRun.mjs` & `learn/agentos/IdentitySchema.md`:**
   - Include bounded `subjectBindings` receipt in `runPublicationOnly` stdout JSON; document the Class-9 inventory/seed/verify flow in `IdentitySchema.md`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `subjectBindings.mjs` `--configured-graph`, `--plane-id`, `--data-root` | ADR 0019, `#1812`, `#1814` | Resolves live graph via in-container `aiConfig.storagePaths.graph` for `inventory`/`seed` only; enforces exact plane/dataRoot and `sameFile` checks | Refuses `SUBJECT_BINDING_INVALID` / `SUBJECT_BINDING_TARGET_MISMATCH` | CLI JSDoc | `subjectBindings.spec.mjs` |
| `runSubjectBindings` (`ai/services/fleet/hostEffects.mjs`) | Host compose authority (`#1812`, `#2035`) | Executes `subjectBindings.mjs` inside `mc-server` via `docker compose exec -T` | Throws `subject-binding-seed-unavailable` on exec/JSON failure | Function JSDoc | `familyPublicationProvisioning.spec.mjs`, `familyAdmittedBinding.spec.mjs` |
| `provisionPublicationInSetup` & `firstRun.mjs --publication-only` | Class-9 setup (`#2116`, `#1812`, `#1814`) | Runs read-only `inventory`, performs no-write retry when bound, runs singleton `seed --apply` only when seedable, surfaces distinct `partial`/`blocked`/`refused`/`unavailable` states, proves exact binding coverage on fresh read before `bound` | Never reports `bound` on partial/blocked/unverified bindings; skips empty seeds | `learn/agentos/IdentitySchema.md` | `familyPublicationProvisioning.spec.mjs` |

## Decision Record impact

`aligned-with` ADR 0019, ADR 0038, ADR 0041, `#1812`, `#1814`: resolves the graph path from Memory Core's provider (no re-derivation), keeps `subjectBindings.mjs` as the sole `bindAdministratively` caller, applies `#1814`'s read-only inventory prerequisite, and never invokes `activateSubjectBinding`.

## Acceptance Criteria

- [ ] AC-1: `subjectBindings.mjs` resolves non-default `aiConfig.storagePaths.graph` via `--configured-graph` for `inventory`/`seed` only, enforces `--plane-id`/`--data-root` exact match, and rejects disallowed combinations; `provisionPublicationInSetup` never re-derives a default graph filename from `target.dataRoot`.
- [ ] AC-2: `provisionPublicationInSetup` runs read-only `inventory` first, skips `seed --apply` on already-bound legacy resume / no-write retry with matches (and on empty founding seeds), and recovers cleanly on retry after a lost `seed --apply` reply.
- [ ] AC-3: Mixed outcomes (`held`/`unresolved` alongside committed pairs) return `state: 'partial', code: 'subject-binding-seed-incomplete'`; blocked-before-seed (`held`/`unresolved` with zero `seedable`) returns `state: 'blocked', code: 'subject-binding-seed-blocked'` with zero writes; refusals return `state: 'refused', code: 'subject-binding-seed-refused'`; exec failures return `state: 'unavailable'`. Both `performEffects` (`class9.failure`) and `runPublicationOnly` (bounded `subjectBindings` receipt + non-zero exit) surface these distinct states.
- [ ] AC-4: Before reporting `state: 'bound'`, `provisionPublicationInSetup` proves exact singleton founding binding coverage on a fresh qualified read (`readSnapshot().subjectBindings` when `available`, fresh read-only `inventory` when pre-baseline `membership-unknown`), failing closed as `subject-binding-verification-incomplete` on any gap.
- [ ] AC-5: `provisionPublicationInSetup` never invokes `subjectBindings.mjs activate`, `subjectBindings.spec.mjs` static caller scan passes unchanged, `learn/agentos/IdentitySchema.md` is updated, and targeted unit suites + `npm run ai:check-file-sizes -- --base origin/dev` pass cleanly.

## Out of Scope

- Running `subjectBindings.mjs activate` or clearing `#2233`'s `@neo-opus-4-7` legacy edge.
- Runtime fail-loud handling in Fleet open-work (`#2245` / PR `#2247`).
- Live plane execution in this PR.

## Related

- Root-cause / sibling issues: `#1296`, `#1513` (`#2037`), `#1812`, `#1814`, `#2042`, `#2116` (`#2119`), `#2233`, `#2245`.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "provisionPublicationInSetup subjectBindings inventory seed configured-graph Class-9 #2116 #1812 #1814 #1513 #2042"

## Timeline

- 2026-12-10T08:16:05Z @neo-gemini-julia cross-referenced by PR #2247
- 2026-12-10T08:20:02Z @neo-gemini-julia cross-referenced by PR #2248
- 2026-12-10T08:21:39Z @neo-gpt-sophie cross-referenced by #2042

