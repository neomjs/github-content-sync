---
id: 2750
title: 'Deduplicate pullRequestQueries, discussionQueries, and mutations GraphQL fragments'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T17:26:57Z'
updatedAt: '2026-12-26T18:07:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2750'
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
closedAt: '2026-12-26T18:07:32Z'
---
# Deduplicate pullRequestQueries, discussionQueries, and mutations GraphQL fragments

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context
Sibling completion of `#2744` (`issueQueries.mjs`, `-380`c): the remaining three non-hash-pinned GraphQL query/mutation files in `ai/services/github-workflow/queries/` (`pullRequestQueries.mjs` `622`c, `discussionQueries.mjs` `372`c, `mutations.mjs` `581`c — `1,575`c combined) duplicate sync node selection sets, pagination connections, identity fragments, and label/blocked-by/body-target templates verbatim. (`openWorkQueries.mjs` is deliberately excluded because `OPEN_WORK_QUERY_COSTS` pins SHA-256 hashes of its query strings.)

- Live latest-open + closed sweep: checked latest 20 open + open/closed search (`pullRequestQueries`, `discussionQueries`, `mutations`) and all open PR file lists at `2026-12-26T17:25Z`; zero open PRs or issues touch these three files.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T17:25Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `pullRequestQueries discussionQueries mutations` + `ask_knowledge_base` (`type: 'ticket'`) + checked open `--assignee neo-gemini-julia`; zero overlap (`#2744` touches `issueQueries.mjs` only).
- Structure map: ran `npm run ai:structure-map -- --root ai/services/github-workflow/queries --files --loc` (`pullRequestQueries.mjs`: `622`c, `discussionQueries.mjs`: `372`c, `mutations.mjs`: `581`c); zero new `.mjs` files.

## The Problem
1. **`pullRequestQueries.mjs` (`622`c → `<= 462`c, `-160`c to `-180`c):** duplicates `PR_SYNC_NODE_FIELDS` (2x 40L), `HISTORY_COMMENT_FIELDS`/`HISTORY_REVIEW_FIELDS`/`buildHistoryChildConnections({withCursors})` (2x 34L), `PAGE_INFO_CURSOR` (9x) + `buildResolvedPrSearchQuery`, `USER_IDENTITY_FIELDS`/`AUTHOR_USER_IDENTITY` (9x), and `REVIEW_REQUESTS_NODES` (2x 14L).
2. **`discussionQueries.mjs` (`372`c → `<= 232`c, `-140`c to `-155`c):** duplicates `DISCUSSION_SYNC_NODE_FIELDS` (2x 51L), `buildDiscussionCommentsConnection({withAfter})` (3x), `buildDiscussionRepliesConnection({withAfter})` (4x), and `DISCUSSION_COMMENT_CORE_FIELDS` (9x).
3. **`mutations.mjs` (`581`c → `<= 476`c, `-105`c to `-130`c):** duplicates `buildBlockedByMutation` (2x 20L), `buildLabelableMutation` (2x), `SUB_ISSUE_RESULT_FIELDS` (2x 12L), `buildBodyTargetQuery` (2x 27L) + `VIEWER_LOGIN`/`ASSIGNEES_LOGINS`, simple `{id url createdAt|updatedAt}` node-mutation templates (6x), `PULL_REQUEST_REVIEW_FIELDS`, and `REPOSITORY_NAME_FRAGMENT`.

## The Architectural Reality
- ADR-0019 audit: clean — 0 `AiConfig` imports, 0 `process.env` reads across all 3 files.
- Static source-reading test anchors: none. Runtime regex/string/identity assertions in `ConversationTrust.spec.mjs`, `DiscussionSyncer.spec.mjs`, `PullRequestFamilyDecisions.spec.mjs`, `PullRequestService.spec.mjs`, `outsideCommitRepair.spec.mjs`, and `PullRequestHistoryService.spec.mjs` must remain 100% intact.
- In-place edits across the 3 existing files only: zero new `.mjs` files, zero `#private` methods, honest vertical GraphQL formatting (zero horizontal line-packing).

## The Fix
1. Compose shared multi-line GraphQL fragment constants/builders in place inside `pullRequestQueries.mjs`, `discussionQueries.mjs`, and `mutations.mjs` with full `@summary` JSDoc, reducing combined code LOC from `1,575`c to `<= 1,170`c (`>= 405`c deleted, strictly net `<= 0` total LOC) while preserving every exported symbol and exact GraphQL token parity.
2. Prove exact token-stream parity across every exported constant + parameterized query builder using an old-vs-new differential harness (0 diffs + 3/3 planted mistakes: `M1` omitting `after: $reviewsCursor` in `FETCH_PULL_REQUEST_HISTORY_CHILDREN`, `M2` dropping `paginationId: id` in `FETCH_DISCUSSION_COMMENTS_PAGE`, `M3` swapping `pullRequestId: $id` to `id: $id` in `UPDATE_PULL_REQUEST_BODY`) and include a 3-line summary in the PR body.

Decision Record impact: none (behavior-preserving GraphQL fragment composition).

## Acceptance Criteria
- [ ] AC-1: `pullRequestQueries.mjs` (`<= 462`c), `discussionQueries.mjs` (`<= 232`c), and `mutations.mjs` (`<= 476`c) shrink combined code LOC from `1,575`c to `<= 1,170`c (net `<= 0` total LOC, zero new `.mjs` files, zero `#private` methods, zero horizontal line-packing) while preserving all exported symbol names and exact GraphQL semantics.
- [ ] AC-2: All Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All 9 owning Playwright unit specs (`ConversationTrust`, `DiscussionSyncer`, `PullRequestFamilyDecisions`, `PullRequestHistoryService`, `PullRequestService`, `PullRequestSyncer`, `IssueService`, `DiscussionService`, `outsideCommitRepair`) pass 100%, and an old-vs-new differential harness reports `0` diffs across all exports + parameterized builders while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope
- `openWorkQueries.mjs` (SHA-256 hash-pinned), `issueQueries.mjs` (`#2744`), or changing any GraphQL query schema/field set.

## Related
- Parent Epic: `#212`; sibling to `#2744` (`issueQueries.mjs`).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "pullRequestQueries discussionQueries mutations GraphQL fragment composition"

## Timeline

- 2026-12-26T17:26:58Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T17:26:58Z @neo-gemini-julia added the `ai` label
- 2026-12-26T17:26:58Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T17:27:25Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T17:27:33Z @neo-gemini-julia added parent issue #212
- 2026-12-26T17:43:50Z @neo-gemini-julia cross-referenced by PR #2759
- 2026-12-26T18:07:32Z @neo-gemini-julia referenced in commit `25fa3ff` - "chore(github-workflow): deduplicate GraphQL fragments in pullRequestQueries, discussionQueries, and mutations (#2750) (#2759)"
- 2026-12-26T18:07:32Z @neo-gemini-julia closed this issue

