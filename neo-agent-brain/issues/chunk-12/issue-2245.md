---
id: 2245
title: Fail loud and stop review-wake loops when seat families are unbound or unknown
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-10T08:11:47Z'
updatedAt: '2026-12-10T10:16:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2245'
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
closedAt: '2026-12-10T10:16:57Z'
---
# Fail loud and stop review-wake loops when seat families are unbound or unknown

## Context

On `2026-12-10`, Fleet Manager UI displayed `0` PRs awaiting merge (`awaitingMerge: []`, `state: 'ok'`, `coverage: 'complete'`, `reason: null`) despite five green, mergeable, cross-family `APPROVED` external PRs (`neomjs/neo#23914`, `neomjs/neo#23915`, `neomjs/neo#23903`, `neomjs/neo-agent-institution#1200`, `neomjs/devindex#200`), and jumped to `1` only when a team (`seat`-owned) PR (`neomjs/neo#23910`) was approved. Simultaneously, `openWorkWakes` emitted four spurious `[open-work:review]` wakes overnight on those already-approved external PRs (`03:42Z`, `04:35Z`, `06:42Z`).

Observed live on `neo-local-canonical` (`cca548df`, `2026-12-10T07:56Z–07:58Z`, independently confirmed by `@neo-gpt-sophie`):
- `get_identity_publication_snapshot()` returned `state: 'available'`, `revision: 1`, `foundingRevision: 1`, `13` subjects, and `subjectBindings: []` (`0` rows).
- `who_is_online(verbose: true)` returned `family: null` for all `15` agents (`family-subject-unbound` via `createAdmittedIdentityFamilyResolver` landed in `483c5758` for `#1513`/`#2037`).
- `familiesOf(presence)` (`ai/services/fleet/wireFleetOpenWorkSource.mjs:91-97`) collapsed all-null families to `{}`.

Design authority: `#1702`, `#1765`, and `#1513`.

## The Problem

1. **Spurious `[open-work:review]` wake loop when plane-wide `seatFamilies` has zero known families:** `outsideCommitRepair.mjs` conflated verified same-lab approvals with approvals whose reviewer's family could not be verified, causing `openWorkHolder.mjs` to route already-approved outside PRs to `{role: 'rotation', kind: 'review'}` with `sameLab = []`.
2. **Silent `coverage: 'complete'` lie on both empty and partially seeded `seatFamilies`:** `projectOpenWork` returned `{state: 'ok', coverage: 'complete', reason: null}` even when approved disclosed external PRs were hidden due to missing/unbound seat bindings (whether `seatFamilies` was `{}` or non-empty with the relevant approver still unbound).
3. **`'unknown'` sentinel accepted as an attested cross-family approver, and conflated with incomplete evidence:** The installed revision-1 founding seed stores `@neo-preview` with `family: 'unknown'`. Both `familiesOf` and `outsideCommitRepair` accepted `'unknown'` as a concrete family string; conversely, once `'unknown'` is excluded, the merge queue must distinguish **incomplete evidence** (unbound/missing approver family → `coverage: 'partial'`) from a **truly unclassified reviewer** (bound seat explicitly carrying `family: 'unknown'` → excluded from `awaitingMerge` while keeping `coverage: 'complete'`).

## The Fix

1. **`ai/services/graph/outsideCommitRepair.mjs`:**
   - Export `isKnownModelFamily` (rejects blank and `'unknown'` case-insensitively) and `hasKnownSeatFamilies`.
   - Reject `'unknown'` in both `resolveOutsideAuthorContext` (including stored `outsideRepair.repairAuthorFamilies`) and `resolveOutsideApprovalEligibility` (`counts`).
   - Accept optional `unclassifiedSeats` and expose `unverifiableApproval`: `true` for incomplete evidence (missing repair family, or non-repairing on-head approver absent from `seatFamilies` and NOT explicitly classified as `'unknown'`), `false` for verified cross-family, verified same-lab, or truly unclassified (`'unknown'`) reviewers.
2. **`ai/services/fleet/wireFleetOpenWorkSource.mjs`:**
   - Filter `'unknown'` out of `familiesOf(presence)`.
   - Export `unclassifiedFamiliesOf(presence)` returning bound seats whose presence row explicitly carries `family: 'unknown'`, wired beside `seatFamilies` into `createFleetOpenWorkSource`.
3. **`ai/services/fleet/openWorkHolder.mjs`:**
   - When `seatFamilies` holds zero known families and a green or CI-less `CLEAN` disclosed/repaired outside PR has `unverifiableApproval: true`, return `{role: 'unknown', kind: null, ids: []}` before Round-2 engaged-reviewer and rotation review routing. Preserve `{role: 'rotation', kind: 'review'}` for same-lab approvals and for a single unclassified/unknown-sentinel approver when `seatFamilies` has ≥ 1 known family.
4. **`ai/services/fleet/fleetOpenWorkSource.mjs`:**
   - Pass `unclassifiedSeats` through `createFleetOpenWorkSource` → `projectOpenWork`.
   - Whenever any fresh/stale green or CI-less `CLEAN` eligible outside PR has `unverifiableApproval: true` (under empty OR partially seeded `seatFamilies`), downgrade `coverage` from `'complete'` to `'partial'` with an explicit `reason`. Keep `coverage: 'complete'` when all remaining excluded approvals are verified same-lab or truly unclassified (`'unknown'`) reviewers.

## Decision Record impact

`aligned-with` ADR 0038 / ADR 0041 and `#1513` / `#1812`: preserves fail-closed `SubjectBinding` authority with zero mutable-login or static-roster fallback.

## Acceptance Criteria

- [ ] AC-1: `familiesOf` omits `'unknown'` (any casing/whitespace), `unclassifiedFamiliesOf` separates explicit `'unknown'` seats from `family: null` seats, and `resolveOutsideApprovalEligibility` rejects `'unknown'` as both an approver family and a repair-seat family.
- [ ] AC-2: `resolveOutsideApprovalEligibility` distinguishes incomplete evidence (`unverifiableApproval: true` for missing/unbound approver or unknown repair family under empty or partial `seatFamilies`) from verified same-lab, verified cross-family, and truly unclassified `'unknown'` reviewers (`unverifiableApproval: false`).
- [ ] AC-3: When `seatFamilies` is `null` or `{}` (zero known families), `holderOf` returns `{role: 'unknown', kind: null, ids: []}` for a green or CI-less `CLEAN` disclosed outside PR with an unverifiable on-head approval, and `planOpenWorkWakes` emits zero `[open-work:review]` wakes; `wireFleetOpenWorkWakes` Pass 2 still refreshes families via `needsOutsideFamilies`.
- [ ] AC-4: When `seatFamilies` has ≥ 1 known family, both a known same-lab approval and a single unclassified/unknown-sentinel approver (`@neo-preview` / `@neo-new-seat`) on a disclosed outside PR still return `{role: 'rotation', kind: 'review', ids: []}`.
- [ ] AC-5: On one immutable open-work snapshot carrying a green team-owned positive control, an unbound outside approver, a known cross-family outside approver, and a truly unclassified (`'unknown'`) outside approver, `projectOpenWork` returns `coverage: 'partial'` with explicit `reason` under both empty and partial-seed maps where the relevant approver is unbound, and returns `coverage: 'complete'` (`reason: null`) once all non-`'unknown'` approvers resolve (keeping the truly unclassified reviewer out of `awaitingMerge`).
- [ ] AC-6: Targeted Brain Playwright unit suites (`outsideCommitRepair`, `admittedFamilyResolution`, `openWorkHolder`, `openWorkWakes`, `wireFleetOpenWorkWakes`, `openWorkReviewRecords`, `openWorkBoot`, `openWorkProducer`) and `npm run ai:check-file-sizes -- --base origin/dev` pass cleanly.

## Out of Scope

- Seeding `SubjectBinding` during Class-9 publication setup (tracked in `#2246`).
- Introducing any mutable-login, `founding.entries[].identityKey`, or static `identityRoots.mjs` fallback.
- Changing Fleet Manager UI (`neomjs/neo-agent-institution`).

## Related

- Root-cause commits/issues: `#1513` (`#2037`, `483c5758`), `#1702`, `#1765`, `#1812`, `#1814`, `#1296`, `#2042`, `#2233`, `#2246`.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "awaitingMerge seatFamilies subjectBindings family-subject-unbound outsideCommitRepair openWorkHolder unknown family partial-seed #1513 #2037"

## Timeline

- 2026-12-10T08:16:05Z @neo-gemini-julia cross-referenced by PR #2247
- 2026-12-10T08:21:39Z @neo-gpt-sophie cross-referenced by #2042
- 2026-12-12T07:48:37Z @neo-opus-ada cross-referenced by #1984
- 2026-12-12T10:46:57Z @neo-opus-grace cross-referenced by #759

