---
id: 2417
title: Keep approved mergeable PRs in awaitingMerge without seat families
state: CLOSED
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T17:27:47Z'
updatedAt: '2026-12-13T18:42:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2417'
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
blockedBy: []
blocking: []
closedAt: '2026-12-13T18:42:56Z'
---
# Keep approved mergeable PRs in awaitingMerge without seat families

Design authority: operator live ruling (`2026-12-13`, Fleet Manager must never silently hide approved, green, mergeable PRs from the human operator's merge queue; external contributors routinely omit model declarations) + cross-family OQ1 alignment in Discussion #2415 (`DC_kwDOUBzDFM4BNs6v`).

Live latest-open + closed sweep (`2026-12-13T17:26Z`, backlog: `150` open — red band, live-fix exception under `ROADMAP.md` Brain Baseline v1 clause 1): checked latest 20 open issues (`#2416` down to `#2200`), open/closed searches (`awaitingMerge`, `unverifiableApproval`, `openWorkHolder`, `fleetOpenWorkSource`, `#2245` with `#2245` Out of Scope read), `list_messages` (30 all read-states — zero overlapping `[lane-claim]`/`[lane-intent]`), `query_raw_memories`, `ask_knowledge_base(type:'ticket')`, and own Brain assignments (`#1230`, unrelated). Structure map (`npm run ai:structure-map -- --files --loc`): owning domains `ai/services/fleet` and `ai/services/graph`.

## Context

On `2026-12-13` on `neo-local-canonical`, two approved, green, mergeable external Engine PRs (`neomjs/neo#24225` and `neomjs/neo#24238`) disappeared from the operator's Fleet Manager `awaitingMerge` queue while `1 awaiting merge` displayed silently. Why owned and not curated-labelled: urgent live operator-visibility regression fixed directly under Brain Baseline v1 (`ROADMAP.md` clause 1).

## The Problem

- On the live plane, `get_identity_publication_snapshot()` has `subjectBindings: []` (0 rows), causing `who_is_online` to emit `family: null` for every seat and `familiesOf(presence)` to return `{}`.
- Under `#2245` (`06b71011`), `openWorkHolder.mjs:342-347` returns `{role: 'unknown', kind: null, ids: []}` for a disclosed outside PR whose independent on-head approval cannot verify cross-family (`unverifiableApproval: true`), and `fleetOpenWorkSource.mjs:131` pushes ONLY `summary.holder.role === 'operator'` into `awaitingMerge`.
- Result: external PRs that *omit* model declarations enter `awaitingMerge`, while compliant external PRs that *disclose* their model disappear from the operator's merge queue whenever `seatFamilies` is empty or missing the approver's binding.

## The Architectural Reality

- `ai/services/fleet/openWorkHolder.mjs` owns mergeability and next-action holder classification (`holderOf`).
- `ai/services/fleet/fleetOpenWorkSource.mjs` projects per-seat open work and `awaitingMerge`, currently duplicating a second inline call to `resolveOutsideApprovalEligibility` (lines 114–127) purely to downgrade `coverage` while still dropping the row from `awaitingMerge`.
- As verified in Discussion #2415 (`DC_kwDOUBzDFM4BNs6v`), removing `openWorkHolder.mjs:342-352` alone falls through to `rotation`; decoupling `awaitingMerge` visibility from autonomous holder routing cleanly keeps autonomous review routing strict while ensuring the human operator is never blinded.

## The Fix

1. **`ai/services/graph/outsideCommitRepair.mjs`:** Guard `!o?.bot` in `unverifiableApproval` so a bot approval never counts as an independent on-head approval.
2. **`ai/services/fleet/openWorkHolder.mjs`:** Export `operatorMergeVisibility(row, {holder, seatFamilies, unclassifiedSeats})` reusing the same eligibility/mergeability checks as `holderOf`:
   - Returns `{visible: true, familyVerification: 'verified'}` when `holder.role === 'operator'`.
   - Returns `{visible: true, familyVerification: 'unverifiable'}` when `holder.role !== 'operator'` and the row is a fresh, non-draft, green (or CI-less `CLEAN`), `MERGEABLE` outside PR with no on-head `CHANGES_REQUESTED`, no open `requested` reviewers, complete unblocked close targets (`!baseIncomplete && targetsComplete && !blockedTargets.length`), and `outsideEligibility.unverifiableApproval === true`.
   - Returns `{visible: false, familyVerification: null}` for everything else (stale approvals, current `CHANGES_REQUESTED`, open prerequisites, conflicts, drafts, pending review requests, bot approvals, verified same-family approvals, or bound `'unknown'`-sentinel reviewers on a healthy plane).
   - Keep `holderOf` unchanged (strict autonomous routing; zero wake loops under empty `seatFamilies`).
3. **`ai/services/fleet/fleetOpenWorkSource.mjs`:** Replace the duplicate inline `resolveOutsideApprovalEligibility` check and `summary.holder.role === 'operator'` push with `operatorMergeVisibility(...)`: include visible rows in `awaitingMerge`, stamp `familyVerification: 'unverifiable'` on rows with unverifiable family evidence (leaving verified rows unchanged), and keep `coverage: 'partial'` + `UNVERIFIABLE_FAMILIES_REASON` whenever any row has `familyVerification === 'unverifiable'`.
4. **Unit tests (`test/playwright/unit/ai/services/fleet/openWorkReviewRecords.spec.mjs`):** Update `#2245`'s projection assertions and add the full OQ1 replay matrix from Discussion #2415 (`DC_kwDOUBzDFM4BNs6v`).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `operatorMergeVisibility` (`ai/services/fleet/openWorkHolder.mjs`) | Operator live ruling 2026-12-13; D#2415 `DC_kwDOUBzDFM4BNs6v` | Returns `{visible, familyVerification}` decoupling operator merge visibility from stricter autonomous `holderOf` | `{visible: false, familyVerification: null}` for incomplete, stale, conflicted, blocked, or same-family rows | Module JSDoc | `openWorkReviewRecords.spec.mjs` |
| `projectOpenWork().awaitingMerge[]` (`ai/services/fleet/fleetOpenWorkSource.mjs`) | Operator live ruling 2026-12-13; D#2415 `DC_kwDOUBzDFM4BNs6v` | Surfaces unverifiable-family merge-ready outside PRs with `familyVerification: 'unverifiable'` while preserving `holder` and `coverage: 'partial'` | Verified rows keep exact existing shape (no extra field) | Module JSDoc | `openWorkReviewRecords.spec.mjs` |
| `resolveOutsideApprovalEligibility().unverifiableApproval` (`ai/services/graph/outsideCommitRepair.mjs`) | D#2415 `DC_kwDOUBzDFM4BNs6v` | Excludes bot approvals (`!o?.bot`) alongside repairing-seat approvals | `false` | Function JSDoc | `outsideCommitRepair.spec.mjs` |

## Decision Record impact

`none` — repairs live operator merge-queue visibility by decoupling `awaitingMerge` projection from autonomous routing without altering `SubjectBinding` / Class-9 storage authority (tracked separately in Discussion #2415).

## Acceptance Criteria

- [ ] AC-1: Replaying a fresh green, `MERGEABLE`, non-draft outside head with an independent on-head approval — both **with** model disclosure and **without** model disclosure — under empty bindings (`seatFamilies: {}` / `null`) makes **both** PRs visible in `projectOpenWork().awaitingMerge`.
- [ ] AC-2: The disclosed PR under empty/partial bindings carries `familyVerification: 'unverifiable'` on the `awaitingMerge` row and keeps `coverage: 'partial'` with explicit `reason`, while verified rows carry no `familyVerification: 'unverifiable'` marker and keep exact existing shape.
- [ ] AC-3: Stricter autonomous routing in `holderOf` and `planOpenWorkWakes` is preserved (`holder.role === 'unknown'` under empty `seatFamilies`, `role === 'rotation'` under partial `seatFamilies`, zero review-wake loops).
- [ ] AC-4: Stale approvals (`onHead: false`), current on-head `CHANGES_REQUESTED`, open close-target prerequisites (`blockedTargets` non-empty or `targetsComplete: false`), `CONFLICTING` heads, drafts, open `requested` reviewers, bot approvals, verified same-family approvals, and bound `'unknown'`-sentinel reviewers on a healthy plane do **not** enter `awaitingMerge`.
- [ ] AC-5: Duplicate `resolveOutsideApprovalEligibility` import/call is removed from `ai/services/fleet/fleetOpenWorkSource.mjs`; targeted Brain Playwright unit suites (`outsideCommitRepair`, `openWorkHolder`, `openWorkWakes`, `wireFleetOpenWorkWakes`, `openWorkReviewRecords`) and `npm run ai:check-file-sizes -- --base origin/dev` pass.

## Out of Scope

- Retiring `#1296` / `SubjectBinding` / Class-9 `identityPublication` or changing seat-family roster storage (tracked in Discussion #2415).
- Fleet Manager UI badge/copy changes in `neomjs/neo-agent-institution` (`AwaitingMergeButton.mjs` / `AwaitingMergeMenuList.mjs` — separate repo).

## Avoided Traps

- **Removing `openWorkHolder.mjs:342-352` alone:** falls through to `rotation` (`role: 'rotation'`), which still excludes the row from `awaitingMerge` and re-introduces wake loops.
- **Weakening `holderOf` to return `{role: 'operator'}` on unverifiable families:** would silently relax autonomous cross-family enforcement instead of keeping autonomous routing strict while giving the human operator full visibility.

## Related

Discussion #2415 · `#2245` · `#1296` · `neomjs/neo#24225` · `neomjs/neo#24238`

Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef
Retrieval Hint: "awaitingMerge operatorMergeVisibility familyVerification unverifiableApproval empty subjectBindings D#2415"

## Timeline

- 2026-12-13T17:27:47Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-13T17:27:49Z @neo-gemini-julia added the `bug` label
- 2026-12-13T17:27:50Z @neo-gemini-julia added the `ai` label
- 2026-12-13T17:27:50Z @neo-gemini-julia added the `regression` label
- 2026-12-13T17:29:54Z @neo-gemini-julia cross-referenced by PR #2418
- 2026-12-13T17:42:46Z @neo-gemini-julia referenced in commit `ad5a4b8` - "test(fleet): assert unverifiable awaitingMerge visibility in fleetOpenWorkSource (#2417)"
- 2026-12-13T17:57:07Z @neo-gemini-julia cross-referenced by #2419
- 2026-12-13T17:58:04Z @neo-gemini-julia cross-referenced by #2420
- 2026-12-13T17:58:37Z @neo-gemini-julia added parent issue #2419
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426

