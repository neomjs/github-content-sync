---
id: 2779
title: Consolidate forge GraphQL transport and GitLab workflow helpers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T19:02:19Z'
updatedAt: '2026-12-26T21:42:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2779'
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
closedAt: '2026-12-26T21:42:36Z'
---
# Consolidate forge GraphQL transport and GitLab workflow helpers

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/github-workflow/GraphqlService.mjs` (`247c`) and the GitLab workflow service/query stack (`GitLabClient.mjs` `143c`, `IssueService.mjs` `167c`, `MergeRequestService.mjs` `189c`, `queries/{mrQueries,issueQueries,mutations,mrMutations}.mjs` `441c`) total **`1,187` code LOC** (`2,226` total lines) on `origin/dev @ 96b38598` while duplicating the entire GraphQL/HTTP retry transport loop across both forges, duplicating error/label/comment/assignee helpers across `IssueService` and `MergeRequestService`, and repeating GraphQL selection/mutation blocks across all 4 GitLab query files.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC cut fence), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`, and `ai/scripts/lint/retry-bound-registry.json:90-103`.

Pre-Flight (structural fast-path): authoring `ai/services/shared/forgeGraphqlTransport.mjs` matches sibling pattern of `ai/services/shared/identityTrustClient.mjs`, `boundedRetryGate.mjs`, and `embeddingProbe.mjs` in `ai/services/shared/` (all 27 siblings are camelCase pure config-free helper modules); sibling-file-lift applies; no novel directory choice.

## The Problem

Three verified duplication clusters inflate these 8 files by `~255c–308c`:
1. **Forge HTTP/GraphQL retry & fetch loop (`250c` → `~143c`):** `GraphqlService.mjs` (`#getRetryDelay`, `#isRetryableNetworkError`, `#isRetryableHttpStatus`, `#sleep`, `#waitForRetry`, `#hasPartialData`, `#queryAt`, `#restAt`) and `GitLabClient.mjs` duplicate identical jittered-backoff retry, `Retry-After` parsing, partial-data detection, and GraphQL fetch-retry loops — even carrying two identical entries in `ai/scripts/lint/retry-bound-registry.json` (`L90` and `L97`).
2. **GitLab `IssueService` & `MergeRequestService` twin helpers (`356c` → `~234c`):** verbatim duplicates of `#apiErrorResponse`, `#mutationErrorResponse`, `#userErrors`, `#resolveLabelIds`, `manage*Comment` (`create`/`update`), `manage*Labels`, and `#setAssignees`/`#setReviewers` + `manage*Assignees`/`manage*Reviewers` (`APPEND`/`REMOVE`).
3. **GitLab GraphQL query & mutation fragments (`441c` → `~362c–376c`):** repeated MR/issue selection fields, `reviewers(first: 20)`, `pageInfo { hasNextPage endCursor }`, and `MutationOperationMode` mutation builders across `mrQueries.mjs`, `issueQueries.mjs`, `mutations.mjs`, and `mrMutations.mjs`.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/shared --files --loc`): `ai/services/shared/` hosts 27 pure camelCase helper modules; none of the 8 target files sits in `.github/file-size-baseline.json`.
- **ADR-0019:** `ai/services/shared/forgeGraphqlTransport.mjs` imports ZERO `AiConfig` and ZERO `process.env`. `GraphqlService.mjs` keeps its existing token resolution untouched; `GitLabClient.mjs`, `IssueService.mjs`, and `MergeRequestService.mjs` keep `aiConfig.gitlab.*` reads inline at use sites (never pass `projectPath` from `IssueService`/`MergeRequestService` into `GitLabClient` helpers — read `aiConfig.gitlab.projectPath` inline inside `GitLabClient`).
- **Retry-bound registry (`ai/scripts/lint/retry-bound-registry.json:90-103`):** replace the two duplicate `#getRetryDelay` entries (`GraphqlService.mjs` and `GitLabClient.mjs`) with ONE canonical entry pointing at `ai/services/shared/forgeGraphqlTransport.mjs#getRetryDelay:<hash>`.
- **Runtime test-patch compatibility:** `GraphqlService.spec.mjs` and `GitLabClient.spec.mjs` mutate `authTokenOverride`, `maxRetryAttempts`, `retryBaseDelayMs`, `retryMaxDelayMs`, `retryJitterRatio`, and `globalThis.fetch`; 14+ consumer specs monkey-patch `GraphqlService.query`/`rest` and `GitLabClient.query`. Consolidating GitLab shared helpers as methods on `GitLabClient.mjs` calling `this.query(...)` preserves 100% monkey-patch interception.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

1. Create 1 pure, config-free helper module `ai/services/shared/forgeGraphqlTransport.mjs` (zero `#private`, zero `AiConfig`, zero `process.env`, full JSDoc) owning `getRetryDelay`, `isRetryableNetworkError`, `isRetryableHttpStatus`, `sleep`, `waitForRetry`, `hasPartialData`, and shared fetch-retry/GraphQL-response execution parameterized by client retry config, auth header builder, `redirect: 'error'` flag (bound calls only), and partial-data / `error.graphqlErrors` semantics.
2. Migrate `GraphqlService.mjs` and `GitLabClient.mjs` onto `forgeGraphqlTransport.mjs`, and update `ai/scripts/lint/retry-bound-registry.json` to collapse the two duplicate entries into one.
3. Consolidate shared GitLab `IssueService`/`MergeRequestService` error, label-resolution, comment, and participant mutation helpers onto protected methods on `GitLabClient.mjs` (calling `this.query(...)`, reading `aiConfig.gitlab.projectPath` inline, zero new `#private` methods).
4. Factor repeated GraphQL selection fragments and mutation builders in `ai/services/gitlab-workflow/queries/{mrQueries,issueQueries,mutations,mrMutations}.mjs`.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across `forgeGraphqlTransport.mjs` + all 8 target files shrinks from `1,187c` to **`<= 930c`** (`>= 257c` net code LOC deleted including the new helper), strictly net-negative total PR LOC, zero horizontal line-packing, zero new `#private` methods, full JSDoc, zero `.github/file-size-baseline.json` edits, and all existing exports and mutable `static config` retry/auth seams preserved verbatim.
- [ ] AC-2: Zero ADR-0019 violations (`forgeGraphqlTransport.mjs` imports zero `AiConfig`/`process.env`; `aiConfig.gitlab.*` stays inline at use sites); `ai/scripts/lint/retry-bound-registry.json` net-shrinks from 2 duplicate entries to 1 (`npm run ai:lint-retry-bounds` passes); uncommitted old (`origin/dev`) vs new differential harness passes (`0` unintended diffs, `>= 3` planted mistakes convicted: `error.graphqlErrors` / `redirect: 'error'` scoping / auth scheme parity, `IssueService.listIssues` throw-propagation & `assigneeWarning` soft-fallback vs `MergeRequestService` catch-envelope, and `OPEN_WORK_MR_FIELDS` vs `ACTIVITY_MR_FIELDS` `pageInfo` + `UPDATE_ISSUE_LABELS` split-args parity).
- [ ] AC-3: All 7 owning Playwright unit specs (`github-workflow/GraphqlService`, `gitlab-workflow/GitLabClient`, `gitlab-workflow/IssueService`, `gitlab-workflow/MergeRequestService`, `fleet/gitlabLaneReader`, `github-workflow/ConversationTrust`, `github-workflow/RepositoryTargetRouting`), `npm run ai:lint-retry-bounds`, `npm run ai:lint-config-template-ssot`, `npm run ai:check-file-sizes -- --base origin/dev`, and `npm run agent-preflight -- --no-fix` pass with `0` violations.

## Out of Scope

- Changing GraphQL retry thresholds, GitHub/GitLab API schemas, auth resolution order, or touching `ai/services/fleet/gitlab*`.

## Avoided Traps

- Never omit `error.graphqlErrors = json.errors` on strict GitHub GraphQL throws (`#15977` caller recovery), and never apply `redirect: 'error'` to unbound calls.
- Never wrap `IssueService.listIssues` in `apiErrorResponse` or turn `IssueService.createIssue`'s soft `assigneeWarning` into a hard error.
- Never thread `projectPath` from `IssueService`/`MergeRequestService` into `GitLabClient` helpers (ADR-0019 pass-along ban) or route `manageIssueLabels` through `operationMode`.

## Related

Related: #212, #150.

Live latest-open + closed sweep: checked latest 30 open issues (`154` open total, red band — folds directly into parent `#212`) + open/closed search (`ReconciliationService OR GitLabClient OR GraphqlService OR wireFleet OR fleetReadModel`) + A2A `list_messages(all, 30)` at `2026-12-26T19:01Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("PullRequestReconciliationService GitLabClient GraphqlService wireFleet fleetReadModelPrimitives deduplicate")`, `5` results + `ask_knowledge_base`, no prior decision found.
Own-assignment sweep: `7` open (`#2766, #2765, #2764, #2758, #2757, #2508, #1358`), none overlapping.
Structure map verified (`ai/services/shared/`).
Ownership: immediately self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-15; curated labels omitted).

Retrieval Hint: "forgeGraphqlTransport GraphqlService GitLabClient IssueService MergeRequestService retry-bound-registry #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

## Timeline

- 2026-12-26T19:02:19Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T19:02:20Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T19:02:20Z @neo-gemini-julia added the `ai` label
- 2026-12-26T19:02:21Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T19:15:22Z @neo-gemini-julia cross-referenced by PR #2783
- 2026-12-26T21:22:24Z @neo-gemini-julia referenced in commit `64ca0d6` - "chore(workflow): consolidate forge GraphQL transport and GitLab workflow helpers (#2779)"
- 2026-12-26T21:22:24Z @neo-gemini-julia referenced in commit `c178110` - "fix(workflow): return or throw provider error when maxRetryAttempts drops during backoff (#2779)"
- 2026-12-26T21:42:36Z @tobiu referenced in commit `31de033` - "chore(workflow): consolidate forge GraphQL transport and GitLab workflow helpers (#2779) (#2783)

* chore(workflow): consolidate forge GraphQL transport and GitLab workflow helpers (#2779)

* fix(workflow): return or throw provider error when maxRetryAttempts drops during backoff (#2779)"
- 2026-12-26T21:42:36Z @tobiu closed this issue

