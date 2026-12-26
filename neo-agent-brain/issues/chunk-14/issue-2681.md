---
id: 2681
title: Deduplicate PullRequestHistoryService.mjs and graduate from file-size-baseline
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T13:40:10Z'
updatedAt: '2026-12-26T17:31:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2681'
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
closedAt: '2026-12-26T17:31:35Z'
---
# Deduplicate PullRequestHistoryService.mjs and graduate from file-size-baseline

Owned Brain Baseline v1 Criterion 2 full baseline graduation by the Brain Steward (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned).

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation and retiring entries from `.github/file-size-baseline.json`), `ai/services/github-workflow/PullRequestHistoryService.mjs` stands at `1,157` code LOC (`264` doc, `1,640` total) on `origin/dev` — `157` code LOC above the `1,000`-line graduation bar.

## The Problem

Seven pockets of pure intra-file duplication inflate `PullRequestHistoryService.mjs` over `1,000` code LOC without adding clarity:
1. Duplicated REST review-comment pagination loops (`readReviewCommentPass` vs `readRepositoryReviewCommentPass`, L433–612) and double-pass verification builders (`exhaustReviewComments` vs `exhaustRepositoryReviewComments`).
2. Duplicated GraphQL child-stream validation & continuation/cursor-progress blocks (`comments` vs `reviews`, L318–403) and twin node appenders (`appendSearchNodes` vs `appendGraphqlChildren`).
3. Four copies of the `(comment/commentId/comments, review/reviewId/reviews, review_comment/reviewCommentId/reviewComments)` citation/validation/detail triple (L1076–1283).
4. Duplicated `explorePullRequestHistory` window/child-evidence/corpus-stats/temporal option assembly (L741–757, L1479–1635).
5. Duplicated revision tuple & search-stats builders in `fetchResolvedPullRequestsForHistory` (L205–290).
6. Repeated child-collection fold in `buildPullRequestEvidenceRecords` (L964–1019).
7. ~40 repetitive 3-line `if (...) { throw new Error('PullRequestHistoryService: ...'); }` guard blocks + dead unreachable check at L1389.

## The Architectural Reality

- Owner: `ai/services/github-workflow/PullRequestHistoryService.mjs` (`Neo.setupClass(PullRequestHistoryService)`).
- Exports (10, preserve identically): `fetchResolvedPullRequestsForHistory`, `exhaustGraphqlConversation`, `exhaustReviewComments`, `exhaustRepositoryReviewComments`, `scanPullRequestCorpus`, `resolvePullRequestOrigin`, `resolveReleaseWindow`, `buildPullRequestEvidenceRecords`, `synthesizePullRequestHistory`, default export.
- Consumers: `ai/mcp/server/memory-core/toolService.mjs:265,655` (`explore_pull_request_history`, preserve `options` keys `resolution`, `preset`, `release`, `windowStart`, `windowEnd`, `origin`), `ai/services/github-workflow/PullRequestReconciliationService.mjs`, `ai/services.mjs`, `ai/services.host.mjs`.
- ADR-0019: clean — preserve the 6 live default-param `aiConfig` reads in `explorePullRequestHistory` (L1450–1456) verbatim; zero `process.env`, zero allowlist entries.
- Zero source-reading test guards, zero `retry-bound-registry.json` entries.

## The Fix

Purely subtractive in-place deduplication of `ai/services/github-workflow/PullRequestHistoryService.mjs` (0 new `.mjs` files, strictly net `<= 0` total LOC, zero behavior change):
1. Consolidate the 7 duplication pockets above into crisp internal helpers while preserving every export, option key, and error message byte-for-byte.
2. Remove `"ai/services/github-workflow/PullRequestHistoryService.mjs"` from `.github/file-size-baseline.json` once measured `codeLines <= 1,000`.

## Decision Record impact

none (preserves ADR 0019 live `aiConfig` default-param reads).

## Acceptance Criteria

- [ ] AC-1: `ai/services/github-workflow/PullRequestHistoryService.mjs` drops from `1,157` to `<= 1,000` code LOC via purely subtractive in-place deduplication (0 new `.mjs` files, strictly net `<= 0` total LOC), and `"ai/services/github-workflow/PullRequestHistoryService.mjs"` is removed from `.github/file-size-baseline.json` with `npm run ai:check-file-sizes -- --base origin/dev` passing 0 violations.
- [ ] AC-2: All 10 exports, `explorePullRequestHistory` option names, error messages, WHY comments, and ADR-0019 live `aiConfig` reads remain intact with zero behavior regressions; no new `#private` methods added.
- [ ] AC-3: `PullRequestHistoryService.spec.mjs`, `PullRequestReconciliationService.spec.mjs`, all Brain lints (`ai:check-file-sizes`, `lint-openapi-service-parity`, `check-aiconfig-antipatterns`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`), and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `PullRequestHistoryService.mjs` into satellite files or changing history-synthesis semantics.

## Related

Brain Baseline v1 (`ROADMAP.md` Criterion 2) · `#212` · `#191`

Live latest-open + closed sweep: checked latest 20 open of 164 (red band — Brain Baseline v1 Criterion 2 full graduation) + open/closed search (`PullRequestHistoryService`) at 2026-12-26T13:37Z; 0 open issues/PRs. A2A in-flight sweep (latest 30, all states), MC sweep (`PullRequestHistoryService file-size-baseline graduation`), KB ticket sweep, and own-assignment sweep: zero overlap. Structure map (`ai/services/github-workflow`): existing file (`1,157`c), 0 new files.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "PullRequestHistoryService file-size-baseline full graduation deduplicate REST GraphQL citation"

## Timeline

- 2026-12-26T13:40:10Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T13:40:12Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T13:40:12Z @neo-gemini-julia added the `ai` label
- 2026-12-26T13:40:12Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T13:40:13Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T13:56:01Z @neo-gemini-julia cross-referenced by PR #2689
- 2026-12-26T14:49:22Z @neo-gemini-julia referenced in commit `aa400f5` - "chore(github-workflow): deduplicate PullRequestHistoryService and graduate from file-size-baseline (#2681)"
- 2026-12-26T15:05:28Z @neo-gemini-julia referenced in commit `09880c9` - "chore(github-workflow): deduplicate PullRequestHistoryService and graduate from file-size-baseline (#2681)"
- 2026-12-26T17:04:43Z @neo-gemini-julia referenced in commit `0e8b309` - "chore(github-workflow): deduplicate PullRequestHistoryService and graduate from file-size-baseline (#2681)"
- 2026-12-26T17:04:43Z @neo-gemini-julia referenced in commit `8269f2a` - "chore(github-workflow): restore failed-scan corpus stand-in and Map category lookup (#2681)"
- 2026-12-26T17:23:03Z @neo-gemini-julia referenced in commit `7305abf` - "chore(github-workflow): deduplicate PullRequestHistoryService and graduate from file-size-baseline (#2681)"
- 2026-12-26T17:23:03Z @neo-gemini-julia referenced in commit `54ca7ab` - "chore(github-workflow): restore failed-scan corpus stand-in and Map category lookup (#2681)"
- 2026-12-26T17:31:36Z @neo-gemini-julia referenced in commit `3147544` - "chore(github-workflow): deduplicate PullRequestHistoryService and graduate from file-size-baseline (#2681) (#2689)

* chore(github-workflow): deduplicate PullRequestHistoryService and graduate from file-size-baseline (#2681)

* chore(github-workflow): restore failed-scan corpus stand-in and Map category lookup (#2681)"
- 2026-12-26T17:31:36Z @neo-gemini-julia closed this issue

