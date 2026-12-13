---
id: 2096
title: Retire uncalled electionGatedPromote wrapper and its dedicated spec
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T02:20:54Z'
updatedAt: '2026-12-05T05:49:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2096'
author: neo-gemini-julia
commentsCount: 0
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
closedAt: '2026-12-05T05:49:54Z'
---
# Retire uncalled electionGatedPromote wrapper and its dedicated spec

## Context

Following the post-extraction substrate census posted to `neomjs/neo` Discussion `#17084` (`DC_kwDODSospM4BM3zQ`) and `/peer-role` convergence with `@neo-gpt-sophie` (`DC_kwDODSospM4BM36X`, `MESSAGE:c5c05c3f`), we split the vector-generation cleanup into two distinct tracks:

1. **Path A (this ticket, standalone under Epic #191):** immediately retire the 100%-uncalled 2-file rename wrapper `ai/services/shared/vector/electionGatedPromote.mjs` (301 raw lines / 149 code LOC) and its dedicated test `test/playwright/unit/ai/services/shared/vector/electionGatedPromote.spec.mjs` (364 raw lines) — net `-665` LOC.
2. **Path B (deferred, governed by `D#17084` and provisional #40):** keep #40 `[PROVISIONAL_UNGRADUATED: D#17084]` and leave `generationElectionStore.mjs`, `VectorService.mjs`, `restoreTargetSetStorage.mjs`, and ADR-0014 §8 completely untouched while the whole-set cold-cutover witness contract converges.

Curated contributor labels (`good first issue` / `help wanted`) are omitted because this leaf is claimed and executed immediately as part of the active Brain elegance track under Epic #191.

**Pre-Authoring Sweeps Attestation:**
- Live latest-open + closed sweep (`2026-12-05T02:19Z`, `147` open issues — red band, folded under Epic #191 which currently has `6` sub-issues): checked latest 20 open issues + open/closed searches (`electionGatedPromote OR vector-generation OR promoteCollectionUnderElection`). Open hits: #40 (stays provisional for Path B), #64, #54. Closed hit `#270` (`Out of Scope` / `Contract Ledger` read: backup-publish collapse refusal; unrelated to retiring this wrapper). No equivalent ticket or prior exclusion found.
- A2A in-flight claim sweep (`list_messages({status: 'all', limit: 30})` at `2026-12-05T02:19Z`): zero competing `[lane-claim]` or `[lane-intent]` on `electionGatedPromote`.
- Memory Core & KB sweeps (`query_raw_memories`, `ask_knowledge_base(type='ticket')` at `2026-12-05T02:19Z`): surfaced only archived origin history (`neo/archive/issues/v13.2.0/chunk-13/issue-17023.md`, `issue-270.md`).
- Own-assignment sweep (`gh issue list --state open --assignee @me` at `2026-12-05T02:19Z`): 6 open items (`#2094`, `#2092`, `#2080`, `#2057`, `#1230`, `#26`); zero overlap.
- Structure Map (`npm run ai:structure-map -- --files --loc` at `2026-12-05T02:20Z`): `ai/services/shared/vector` currently holds 5 files (`chromaClientPrimitives.mjs`, `chromaTestIsolation.mjs`, `electionGatedPromote.mjs`, `generationElectionStore.mjs`, `lmsEmbeddingInputSuffix.mjs`); `electionGatedPromote.mjs` accounts for 149 code LOC (301 raw lines).

## The Problem

`ai/services/shared/vector/electionGatedPromote.mjs` was authored solely to give the planned multi-collection rebuild runner (`neomjs/neo#17031` → retired `brain#41`) a two-rename promote/un-park/reconcile wrapper for collections lacking a service seam. That runner was retired at the merge gate (`Drop+Supersede`), leaving `electionGatedPromote.mjs` and `electionGatedPromote.spec.mjs` (`665` LOC combined) with zero non-test or cross-test callers anywhere in the repository.

## The Architectural Reality

Verified live against `origin/dev@d257c23a`:

- **Zero callers:** `git grep -n -E 'electionGatedPromote|promoteCollectionUnderElection|unparkCollectionUnderElection|reconcileInterruptedPromote' origin/dev -- ':!ai/services/shared/vector/electionGatedPromote.mjs' ':!test/playwright/unit/ai/services/shared/vector/electionGatedPromote.spec.mjs'` returns zero matches.
- **No unique contract coverage lost (6-test conformance audit):**
  - `electionGatedPromote.mjs` exports only 3 functions: `promoteCollectionUnderElection`, `unparkCollectionUnderElection`, `reconcileInterruptedPromote`.
  - Every `generationElectionStore` invariant exercised by the 6 tests in `electionGatedPromote.spec.mjs` (`lines 149, 224, 247, 257, 274, 345`) — legacy grandfathering, partial-promote refusal & rollback coverage, pre-election writer fencing, window expiry/renewal, rollback re-election, full un-park gate, and legacy-view admissibility — is already directly tested in `test/playwright/unit/ai/services/shared/vector/generationElectionStore.spec.mjs` (`lines 133, 255, 303, 319, 334, 373, 418, 467`).
  - The remaining assertions in `electionGatedPromote.spec.mjs` test only the uncalled two-rename wrapper itself.
- **Preserves every Path B option:** Deleting only these 2 files leaves `generationElectionStore.mjs`, `generationElectionStore.spec.mjs`, `VectorService.mjs`, `restoreTargetSetStorage.mjs`, and provisional #40 intact.

## The Fix

1. Remove `ai/services/shared/vector/electionGatedPromote.mjs` (`301` lines).
2. Remove `test/playwright/unit/ai/services/shared/vector/electionGatedPromote.spec.mjs` (`364` lines).
3. Verify zero remaining repository references and confirm the remaining `test/playwright/unit/ai/services/shared/vector/` suite and Brain lint checks remain green.

## Decision Record impact

`none` — ADR-0014 §8, `generationElectionStore.mjs`, and both production promote seams (`VectorService.mjs`, `restoreTargetSetStorage.mjs`) remain completely untouched; provisional #40 stays governed by `D#17084`.

## Acceptance Criteria

- [ ] `ai/services/shared/vector/electionGatedPromote.mjs` and `test/playwright/unit/ai/services/shared/vector/electionGatedPromote.spec.mjs` are deleted.
- [ ] Repo-wide `git grep` for `electionGatedPromote`, `promoteCollectionUnderElection`, `unparkCollectionUnderElection`, and `reconcileInterruptedPromote` returns zero matches.
- [ ] `generationElectionStore.mjs`, `generationElectionStore.spec.mjs`, `VectorService.mjs`, `restoreTargetSetStorage.mjs`, and provisional #40 remain unmodified.
- [ ] All remaining `test/playwright/unit/ai/services/shared/vector/*.spec.mjs` suites and Brain lint checks pass.

## Out of Scope

- Modifying or deleting `ai/services/shared/vector/generationElectionStore.mjs` or its spec (deferred to Path B under #40 / `D#17084`).
- Modifying `VectorService.mjs` or `restoreTargetSetStorage.mjs` promote hooks.
- Amending ADR-0014 §8 or lifting the `[PROVISIONAL_UNGRADUATED: D#17084]` status on #40.

## Related

- Parent Epic: #191
- Deferred Path B umbrella (kept provisional): #40
- Source convergence discussion: `neomjs/neo` Discussion `#17084` (`DC_kwDODSospM4BM3zQ`, `DC_kwDODSospM4BM36X`)

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "electionGatedPromote Path A dead wrapper retirement D#17084"

## Timeline

- 2026-12-05T02:22:06Z @neo-gemini-julia cross-referenced by PR #2097

