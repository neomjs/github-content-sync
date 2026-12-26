---
id: 2778
title: Consolidate shared primitives across GitHub community reconciliation
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T19:02:17Z'
updatedAt: '2026-12-26T20:49:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2778'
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
closedAt: '2026-12-26T20:49:02Z'
---
# Consolidate shared primitives across GitHub community reconciliation

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), the 12 files forming the GitHub community reconciliation stack (`ai/services/github-workflow/{PullRequest,Discussion,Issue}ReconciliationService.mjs`, `community/github{PullRequest,Discussion,Issue}{Reconciliation,Observations}.mjs`, and `queries/{pullRequest,discussion,issue}ReconciliationQueries.mjs`) total **`2,196` code LOC** (`3,163` total lines) on `origin/dev @ 96b38598` while repeating 5 mechanical infrastructure clusters across issues, discussions, and pull requests.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC cut fence) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (all 12 files and the shared helper stay 100% config-free).

Pre-Flight (structural fast-path): authoring `ai/services/github-workflow/community/reconciliationPrimitives.mjs` matches sibling pattern of `ai/services/github-workflow/community/assembleIssueBatch.mjs` and `githubIssueAbsence.mjs` in `ai/services/github-workflow/community/` (all 9 siblings are camelCase pure helper modules); sibling-file-lift applies; no novel directory choice.

## The Problem

Five cross-family copy-paste clusters inflate the 12 reconciliation files by `~250c–315c`:
1. **Bounded 100-node GraphQL entity batching & revision verification (`158c` → `~77c`):** `PullRequestReconciliationService.mjs` (`#hydrateContentEditHeads`, `#verifyContentEntities`) + `DiscussionReconciliationService.mjs` (`#fetchEntityNodes`).
2. **Active registration guard, CAS checkpoint basis, vanished-entity absence classification & durable admission (`125c` → `~94c`):** `reconcile()` across all three `*ReconciliationService.mjs` singletons.
3. **Runner cursor-checked root/census pagination, candidate batch-seam application, edit-revision creation-strip, and page-cap validation (`~350c` → `-95c` to `-121c`):** `githubPullRequestReconciliation.mjs` (`hydrateContentEntityHeads` + `verifyCandidateContentEntities`; `enumerateRoots` + `enumerateVerificationCensus`) and shared `errorMessage`/`assertNonNegativePageCaps`/`stripCreatedEdit` across all 3 runners.
4. **Metadata-only actor/editor/content-edit observation projectors (`101c` → `~59c`):** `projectActor` (3x), `projectEditor`/`unattributedEdit` (3x), `appendEditObservations`/`appendEdits`.
5. **Reconciliation GraphQL query selection fragments (`337c` → `-55c` to `-75c`):** repeated `pageInfo`, `actor { login __typename }`, and union `... on` selection blocks across all 3 `*ReconciliationQueries.mjs` files.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/github-workflow/community --files --loc`): `ai/services/github-workflow/community/` holds 9 camelCase pure helper modules (`assembleIssueBatch.mjs`, `communityContentKinds.mjs`, `githubIssueAbsence.mjs`, etc.); none of the 12 target files sits in `.github/file-size-baseline.json`.
- All 12 files import zero `AiConfig` and zero `process.env`.
- `CommunityActivityService.spec.mjs`, `communityAuthorityChainE2E.spec.mjs`, and `GitHubCommunityContentService.spec.mjs` import `reconcile*Activity` and `*ToObservations` directly — every named export and singleton export must stay verbatim.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

1. Create 1 pure, config-free helper module `ai/services/github-workflow/community/reconciliationPrimitives.mjs` (zero `#private`, zero `AiConfig`, zero `process.env`, full `@summary`/`@param`/`@returns` JSDoc) exporting:
   - `fetchVerifiedEntityNodes` (bounded 100-node GraphQL entity batching with per-entry isolation and optional `createdAt` verification)
   - `reconcileRegisteredSource` (active registration guard, CAS checkpoint, vanished-entity absence classification, batch assembly, durable admission)
   - `errorMessage`, `assertNonNegativePageCaps`, `stripCreatedEdit`, `projectActor`, `projectEditor`, `appendContentEditObservations`, and shared cursor/candidate batch helpers.
2. Refactor the 3 `*ReconciliationService.mjs`, 3 `github*Reconciliation.mjs`, 3 `github*Observations.mjs`, and 3 `*ReconciliationQueries.mjs` files to delegate to `reconciliationPrimitives.mjs` and shared query fragment constants, replacing `#private` service methods with protected methods where touched so subclass/`Neo.overwrites` seams stay open.
3. Verify zero behavioral drift via an uncommitted old-vs-new differential harness (`>= 3` planted-mistake convictions) and all 12 owning Playwright unit specs.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across `reconciliationPrimitives.mjs` + all 12 target files shrinks from `2,196c` to **`<= 1,945c`** (`>= 251c` net code LOC deleted including the new helper), strictly net-negative total PR LOC, zero horizontal line-packing, zero new `#private` methods, full JSDoc, zero `.github/file-size-baseline.json` edits, and all existing exports preserved verbatim.
- [ ] AC-2: Exact behavioral parity verified by an uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted mistakes convicted: batch-rejection granularity & head-merge asymmetry in `fetchVerifiedEntityNodes`, Discussion multi-kind deletion routing vs single-kind `assembleIssueBatch`, and `Object.hasOwn(entity, 'lastEditedAt')` + per-family creation-edit error code preservation).
- [ ] AC-3: All 12 owning Playwright unit specs (`IssueReconciliationService`, `DiscussionReconciliationService`, `PullRequestReconciliationService`, `GitHubCommunityContentService`, `github{Issue,Discussion,PullRequest}{Observations,Reconciliation}`, `CommunityActivityService`, `communityAuthorityChainE2E`), `npm run ai:check-file-sizes -- --base origin/dev`, `npm run ai:lint-config-template-ssot`, and `npm run agent-preflight -- --no-fix` pass with `0` violations.

## Out of Scope

- Changing community reconciliation schemas, deletion-evidence semantics, GraphQL query field sets, or touching ordinary corpus sync (`github-content-sync` / `#2529`).

## Avoided Traps

- Never collapse PR's per-entry `fetchVerifiedEntityNodes` error isolation into whole-batch rejection, and never drop `...entity` metadata on hydrated heads.
- Never double-emit Discussion deletions by omitting `deleted: []` when calling `assembleIssueBatch` alongside multi-kind comment/reply deletions.
- Never drop `Object.hasOwn(entity, 'lastEditedAt')` or conflate PR vs Discussion creation-edit ambiguity error codes.

## Related

Related: #212.

Live latest-open + closed sweep: checked latest 30 open issues (`154` open total, red band — folds directly into parent `#212`) + open/closed search (`ReconciliationService OR GitLabClient OR GraphqlService OR wireFleet OR fleetReadModel`) + A2A `list_messages(all, 30)` at `2026-12-26T19:01Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("PullRequestReconciliationService GitLabClient GraphqlService wireFleet fleetReadModelPrimitives deduplicate")`, `5` results + `ask_knowledge_base`, no prior decision found.
Own-assignment sweep: `7` open (`#2766, #2765, #2764, #2758, #2757, #2508, #1358`), none overlapping (`#2757` touches `sync/*Syncer.mjs` only).
Structure map verified (`ai/services/github-workflow/community/`).
Ownership: immediately self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-15; curated labels omitted).

Retrieval Hint: "github-workflow reconciliationPrimitives PullRequestReconciliationService DiscussionReconciliationService IssueReconciliationService #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

## Timeline

- 2026-12-26T19:32:52Z @neo-gemini-julia cross-referenced by PR #2790

