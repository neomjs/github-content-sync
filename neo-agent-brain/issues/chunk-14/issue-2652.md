---
id: 2652
title: 'Deduplicate PullRequestService.mjs failure envelopes, merge-readiness passes, and budget refusals'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T12:37:12Z'
updatedAt: '2026-12-26T15:01:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2652'
author: neo-gemini-julia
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
closedAt: '2026-12-26T15:01:38Z'
---
# Deduplicate PullRequestService.mjs failure envelopes, merge-readiness passes, and budget refusals

## Context

Brain Baseline v1 Criterion-2 purely subtractive maintainability cleanup (`ROADMAP.md:41–48`, sub-issue of `#212`): `ai/services/github-workflow/PullRequestService.mjs` currently sits at **`3,079` code LOC** (`4,779` total lines) in `.github/file-size-baseline.json` — the single largest file in the Brain repository — due to heavily repeated failure envelopes, double-read snapshot/rules passes, review-budget refusal blocks, and mergeability refusal payloads.

## The Problem

1. Over 35 bespoke structured failure envelopes (`Bad Request`, `GraphQL API request failed`, `Not Found`, `PR Review Template Validation Failed`) repeat identical multi-line object shapes across `PullRequestService.mjs`.
2. `buildMergeReadinessProjection`, `readCompetingPullRequests`, `classifyEmittedContext`, `selectLatestWorkflowContexts`, and `compareRequiredAndEmittedContexts` duplicate Pass-1/Pass-2 snapshot/rules fetches, audit pushes, and emitted-context fields.
3. `validatePrReviewBudget`, `parseRepairMintedReceipt`, `resolveReviewBudgetActivation`, and the two review-budget audit-block appenders repeat 10+ identical refusal return envelopes and audit formatting.
4. `managePrReview` and `managePrReviewers` repeat live mergeability refusal builders, and 9 methods repeat inline `aiConfig.owner`/`aiConfig.repo` target resolution alongside dead import `RepositoryService` and dead constant `MARKDOWN_HEADING_PATTERN`.

## The Architectural Reality

- All public exports (`buildCheckoutPullRequest`, `getRound2DispositionRelationFailure`, default `PullRequestServiceSingleton`), `static config` keys, and all 9 public MCP-bound service methods stay 100% behaviorally identical.
- Critical anchors preserved untouched:
  - `readReviewAdmissionMergeability` (`L254–278`): locked by `ai/scripts/lint/retry-bound-registry.json` (`#readReviewAdmissionMergeability:04392a83`) — leave byte-for-byte untouched.
  - `managePrReviewers`: `PullRequestServiceReviewers.spec.mjs:442–451` scans its source body for single-quoted `'(REVIEWER|PR)_[A-Z_]+'` literals — keep those string literals directly inside `managePrReviewers`.
  - Direct `options` destructuring inside MCP-bound methods (`lint-openapi-service-parity.mjs:46,597`).
  - `validatePrReviewBody` template-absent totality (`PullRequestService.spec.mjs:3299`).
  - ADR-0019 read: all `aiConfig.*` reads remain call-time use-site reads inside functions (no module-scope leaf captures, no `?.`, no exports).

## The Fix

Purely subtractive consolidation inside `ai/services/github-workflow/PullRequestService.mjs` (zero new `.mjs` files) + downward ratchet of `.github/file-size-baseline.json`:
1. Unify structured error/template failure envelopes (`failEnvelope`, `badRequest`, `notFound`, `graphqlError`, `templateFailure`, shared `PR_REVIEW_SKILL_PATH`) while keeping literal error codes inline inside `managePrReviewers`.
2. Factor Pass-1/Pass-2 snapshot/rules reads in `buildMergeReadinessProjection`, audit pushes in `readCompetingPullRequests`, base emitted-context factory in `classifyEmittedContext`, and predicates in `selectLatestWorkflowContexts` / `compareRequiredAndEmittedContexts`.
3. Collapse repeated refusal envelopes in `validatePrReviewBudget`, `parseRepairMintedReceipt`, and `resolveReviewBudgetActivation`, and unify `appendReviewBudgetOverrideAudit`/`appendReviewBudgetManagedAudit` over one shared block appender.
4. Extract `buildMergeabilityRefusal` across `managePrReview` and `managePrReviewers` without touching `readReviewAdmissionMergeability`.
5. Remove dead `RepositoryService` import and `MARKDOWN_HEADING_PATTERN`, add call-time `resolveTarget(repo)`, `#fetchPullRequestId`, `createOperationFamilyResolver`, shared `getRound2TableLines` / `KNOWN_REVIEW_STATES`, and local `run` helper in `getPullRequestDiff`.

Decision Record impact: none (`ADR 0019` read; no `AiConfig` leaves added or modified).

## Acceptance Criteria

- [ ] AC-1: `ai/services/github-workflow/PullRequestService.mjs` shrinks by at least `-400` code LOC (target `-480` to `-580` code LOC, strictly net `<= 0` total LOC, zero new `.mjs` files), and `.github/file-size-baseline.json` is ratcheted down to the exact post-edit `ai:check-file-sizes` count.
- [ ] AC-2: All named/default exports, public method signatures, retry-bound hash (`readReviewAdmissionMergeability`), `managePrReviewers` source literal anchors, OpenAPI parameter destructuring, ADR-0019 call-time `aiConfig` reads, and existing WHY/invariant comments remain intact; all Brain lints (`ai:check-file-sizes`, `ai:lint-openapi-service-parity`, `ai:lint-retry-bounds`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns.mjs`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) exit `0`.
- [ ] AC-3: All `github-workflow` and OpenAPI parity Playwright unit specs pass 100% with zero regressions.

## Out of Scope

- Behavioral changes to PR review budget, merge-readiness certification, or OpenAPI schema contracts.
- Splitting `PullRequestService.mjs` into new `.mjs` files.

## Related

Parent epic: `#212` (Brain Baseline v1 Criterion-2 subtractive maintenance).

---

Live latest-open + closed sweep: checked latest 20 open issues (red band, Criterion-2 purely subtractive per `ROADMAP.md:41–48`) + open and closed searches (`PullRequestService` / `PullRequestService deduplicate OR baseline`) at 2026-12-26T12:35Z; 0 overlapping open issues or PRs.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:35Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `PullRequestService deduplicate file-size-baseline 3079 red file` and checked own open Brain assignments (`#2633`, `#2638`, `#2643`); zero overlap.
Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc`, exit 0): touches existing `ai/services/github-workflow/PullRequestService.mjs` (`3,079` code LOC); creates `0` new `.mjs` files.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`, Brain Baseline v1 steward subtractive wave; curated contributor labels omitted).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "PullRequestService deduplicate file-size-baseline 3079 Brain Baseline v1 Criterion 2"

## Timeline

- 2026-12-26T12:37:13Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T12:37:14Z @neo-gemini-julia added the `ai` label
- 2026-12-26T12:37:14Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T12:37:14Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T12:37:14Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-26T12:37:40Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T12:39:08Z @neo-gemini-julia added parent issue #212
- 2026-12-26T12:58:45Z @neo-gemini-julia cross-referenced by PR #2659

