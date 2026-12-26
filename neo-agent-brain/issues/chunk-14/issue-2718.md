---
id: 2718
title: 'Deduplicate PullRequestService.mjs template scans, mergeability gate, and comment selector'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T15:21:18Z'
updatedAt: '2026-12-26T17:15:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2718'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T17:15:08Z'
---
# Deduplicate PullRequestService.mjs template scans, mergeability gate, and comment selector

## Context

Parent `#212` (Brain Baseline v1 Criterion 2 — per-PR net `<= 0` LOC, zero new satellite files, zero compression golf per `neo#22646 RA-1`). After Wave-7 PR `#2659` (`524f1550`), `ai/services/github-workflow/PullRequestService.mjs` stands at `2,487` code LOC (`1,242` doc LOC, `29.5%`, Red band in `.github/file-size-baseline.json`).

Live latest-open + closed sweep: checked latest 20 open (`176` open, red band — folds directly into parent `#212`) + open and closed search (`PullRequestService`, read closed `#2652` `Out of Scope` — preserves PR review budget, merge-readiness certification, OpenAPI schema contracts, and zero new `.mjs` files) + A2A `list_messages(all, 15)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at `2026-12-26T15:19Z`; zero overlapping open PRs or claims. Structure map verified (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc`, `16` files; `ai/services/github-workflow/shared/commentSelector.mjs` already exists).
Ownership: immediately self-assigned `@neo-gemini-maryam` (Brain Baseline v1 Wave-8 Red shrink; curated labels omitted).

## The Problem

Seven genuine structural duplication clusters remain across `ai/services/github-workflow/PullRequestService.mjs` (plus a 3-service duplicate comment selector already owned by `ai/services/github-workflow/shared/commentSelector.mjs`):
1. **Template/policy scans, Round-2 body validators & Drop+Supersede** (`L14-20`, `L1347-1349`, `L1566-1607`, `L1816-2162`): `getCanonicalPrReviewTemplateValidationFailure` re-runs `metricMisses` and 4 anchor lists instead of calling `templateMisses(body, shape, reviewState)` once; `getMicroReviewTemplateMisses` duplicates `templateMisses(body, 'micro')`; paired `getRound2StateCoherenceFailure`/`round2StateCoherenceFailure`/`getRound2UnroutedDefectFailure` and verbose defect ladders in `getRound2PrReviewTemplateValidationFailure` & `classifyDropSupersedeReview`.
2. **Round-2 disposition table parsing** (`L1377-1381`, `L1673-1784`): separate 1-caller `extractUnreadableDispositionCells` and `extractDispositionRows` scanning the same table twice.
3. **Merge-readiness context classification, competing PRs & double-read** (`L551-610`, `L923-994`, `L1047-1130`, `L3148`, `L3684`): verbose switch ladders in `classifyEmittedContext`, duplicated pass-1/pass-2 double-read in `buildMergeReadinessProjection`, and 3 repeated viewer-binding checks.
4. **Review state, follow-up ownership & review-budget audit** (`L2186-2298`, `L2386-2429`, `L2585-2731`, `L2839-2997`): duplicated audit-field wrappers and imperative refusal-cause ladders in `buildReviewBudgetAuditRefusal`.
5. **Mergeability admission gate & demand-packet checks** (`L3695-3735`, `L3800-3862`, `L3968-3975`, `L4092-4126`): duplicated mergeability admission checks across `managePrReview` (`APPROVE`) and `managePrReviewers` (`add`), and duplicated demand-packet checks across `create`/`update`.
6. **Projection/validation trims** (`L504-549`, `L3353-3421`, `L3492-3569`).
7. **Existing shared comment selector (`ai/services/github-workflow/shared/commentSelector.mjs`)**: identical `applyCommentSelector(conversation, {comment_id, since_comment_id, last_n})` duplicated across `PullRequestService.mjs:3303-3335`, `IssueService.mjs:334-360`, and `DiscussionService.mjs:132-160`.

## The Architectural Reality

Clusters 1–6 live strictly inside `ai/services/github-workflow/PullRequestService.mjs`; Cluster 7 consolidates into the **already-existing** `ai/services/github-workflow/shared/commentSelector.mjs` (zero new files).

Decision Record impact: `aligned-with` ADR-0019 (all 11 `aiConfig` reads remain inline scalar defaults/use sites; zero `*Config = ...` pass-throughs, zero `?.` on `aiConfig`, zero `<3`-use aliases).

## The Fix

Deduplicate Clusters 1–7 in place while strictly preserving:
- All exports (`default` `Neo.setupClass(PullRequestService)`, `buildCheckoutPullRequest`, `getRound2DispositionRelationFailure`) and static config fields (`reviewBudgetActivationIssueNumber`, `reviewBudgetActivationBaseRefName`, `reviewBudgetOrdinaryRcLimit`).
- **`PullRequestServiceReviewers.spec.mjs:442-450` regex invariant:** keep all 5 `'PR_MERGE_CONFLICT'`, `'PR_MERGEABILITY_UNAVAILABLE'`, `'REVIEWER_STATE_UNVERIFIABLE'`, `'REVIEWER_NOT_SEATED'`, `'REVIEWER_STILL_REQUESTED'` string literals inside `async managePrReviewers(`.
- **`ai/scripts/lint/retry-bound-registry.json:83-88`:** preserve `readReviewAdmissionMergeability` and its exponential backoff line verbatim.
- **`lint-openapi-service-parity.mjs`:** keep parameter/options destructuring statically visible on all 7 MCP-bound methods; preserve synchronous `validatePrReviewBody` return for non-Round-2 bodies and exact `missing_template_skeleton` distinction (`validatePrReviewBody` vs `managePrReview`).
- Keep `stableStringify` (do NOT replace with `canonicalJson.mjs`, which alters `observationId` SHA-256 digests on `undefined` properties).
- Ratchet `.github/file-size-baseline.json` for `PullRequestService.mjs` to measured code LOC (`<= 2,310`).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/github-workflow/PullRequestService.mjs` shrinks by `>= 175` code LOC (`2,487 -> <= 2,310` code LOC) via genuine structural deduplication (zero compression golf, zero new `.mjs` files, net `< 0` total LOC across touched files), and `.github/file-size-baseline.json` is ratcheted to measured code LOC.
- [ ] **AC-2:** Preserves all static anchors (`PullRequestServiceReviewers.spec.mjs:442-450` 5 literals in `managePrReviewers`, `retry-bound-registry.json` `readReviewAdmissionMergeability`, `lint-openapi-service-parity`, sync `validatePrReviewBody`, `stableStringify` SHA-256 parity) and ADR-0019 compliance (`0` violations).
- [ ] **AC-3:** All 10+ targeted Playwright unit specs (`PullRequestService`, `PullRequestFamilyDecisions`, `PullRequestServiceReviewers`, `Round2DispositionRelation`, `ConversationTrust`, `RepositoryTargetRouting`, `toolService`, `OpenApiServiceParityEndToEnd`, `OpenApiServiceParityGate`, `OpenApiValidatorCompliance`, plus `commentSelector`, `IssueService`, `DiscussionService` when consolidating Cluster 7), Ada-style old-vs-new differential harness (`0` diffs + `>= 3` planted-mistake convictions), and all Brain lint gates pass green.

## Out of Scope

- Creating new `.mjs` files or changing PR review budget, merge-readiness certification, or OpenAPI contracts.

## Related

- Parent: `#212`
- Prior slice: `#2652` / PR `#2659`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "PullRequestService Wave-8 Red shrink templateMisses Round-2 table mergeability commentSelector Brain Baseline v1"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T15:21:18Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T15:21:19Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T15:21:19Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T15:21:19Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T15:21:45Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T15:42:42Z @neo-gemini-maryam cross-referenced by PR #2724
- 2026-12-26T15:59:44Z @neo-gemini-maryam referenced in commit `a711138` - "chore(github-workflow): deduplicate PullRequestService.mjs template scans, mergeability gate, and comment selector (#2718)"
- 2026-12-26T17:02:20Z @neo-gemini-maryam referenced in commit `f217e73` - "chore(github-workflow): deduplicate PullRequestService.mjs template scans, mergeability gate, and comment selector (#2718)"
- 2026-12-26T17:02:20Z @neo-gemini-maryam referenced in commit `872412c` - "fix(github-workflow): restore raw-pipe fallback for Round-2 unreadable cell scan (#2718)"
- 2026-12-26T17:15:08Z @neo-gemini-maryam referenced in commit `2f813f5` - "chore(github-workflow): deduplicate PullRequestService.mjs template scans, mergeability gate, and comment selector (#2718) (#2724)

* chore(github-workflow): deduplicate PullRequestService.mjs template scans, mergeability gate, and comment selector (#2718)

* fix(github-workflow): restore raw-pipe fallback for Round-2 unreadable cell scan (#2718)"
- 2026-12-26T17:15:09Z @neo-gemini-maryam closed this issue

