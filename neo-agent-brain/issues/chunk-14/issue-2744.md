---
id: 2744
title: Deduplicate issueQueries.mjs GraphQL selection sets and timeline fragments
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T17:09:30Z'
updatedAt: '2026-12-26T18:24:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2744'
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
closedAt: '2026-12-26T18:24:54Z'
---
# Deduplicate issueQueries.mjs GraphQL selection sets and timeline fragments

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context
Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation), `ai/services/github-workflow/queries/issueQueries.mjs` stands at `790` code LOC (`175` doc, `995` total) on `origin/dev` (`3f2cca96`) — 5 lines below the 1,000-line total mark — because its GraphQL issue-sync field set and 20-type timeline connection are copy-pasted verbatim across three exported queries.

- Live latest-open + closed sweep: checked latest 20 open (`100` open — red band; Baseline v1 Criterion-2 subtractive work) + open/closed search (`issueQueries`) and all open PR file lists at `2026-12-26T17:06Z`; zero open PRs or issues touch `ai/services/github-workflow/queries/issueQueries.mjs` (`#2724` touches `PullRequestService`/`IssueService`/`DiscussionService`/`commentSelector.mjs` only).
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T17:06Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `issueQueries` + `ask_knowledge_base` (`type: 'ticket'`) + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/services/github-workflow/queries --files --loc` (`issueQueries.mjs`: `790`c); zero new `.mjs` files.

## The Problem
Four GraphQL fragments are duplicated verbatim inside `ai/services/github-workflow/queries/issueQueries.mjs`:
1. **`ISSUE_SYNC_FIELDS`** (2x copy, ~55c saved): `number`..`blocking(first: $maxSubIssues)` selection set is duplicated in `FETCH_ISSUES_FOR_SYNC` (L61-126) and `FETCH_SINGLE_ISSUE` (L426-480). (`buildIssuesListQuery` intentionally omits `closedAt` and `authorAssociation` and stays untouched.)
2. **`ISSUE_TIMELINE_ITEM_TYPES`** (3x copy, ~46c saved): all 20 `itemTypes` enum values (`REFERENCED_EVENT`..`BLOCKING_REMOVED_EVENT`) are repeated in `FETCH_ISSUES_FOR_SYNC` (L134-158), `FETCH_SINGLE_ISSUE` (L487-511), and `FETCH_ISSUE_TIMELINE_PAGE` (L674-695).
3. **`ISSUE_TIMELINE_NODES` / `buildIssueTimelineConnection({withAfter = false})`** (3x copy, ~230-245c saved): `pageInfo { hasNextPage endCursor }` + `__typename` + all 19 inline event/comment fragments are repeated 3 times (L162-288, L514-640, L697-801).
4. **`buildLabelIdsQuery(operationName, fieldName)`** (2x copy, ~10c saved): `GET_ISSUE_LABEL_IDS` (L841-855) and `GET_PULL_REQUEST_LABEL_IDS` (L867-881) differ only in operation name and root field (`issue` vs `pullRequest`).

## The Architectural Reality
- ADR-0019 audit: clean — 0 `AiConfig` imports, 0 `process.env` reads (pure GraphQL query strings).
- Static source-reading test anchors: none. Runtime string assertions to preserve: `ConversationTrust.spec.mjs` (`GET_ISSUE_CONVERSATION` must NOT contain `'reviews'`; `GET_ISSUE_CONVERSATION`, `FETCH_ISSUES_FOR_SYNC`, `FETCH_SINGLE_ISSUE`, `FETCH_ISSUE_TIMELINE_PAGE` must contain `'authorAssociation'`), `IssueStockAdmission.spec.mjs` (reference identity `=== GET_REPO_OPEN_STOCK`).
- In-place edit only: zero new `.mjs` files, zero `#private` methods, honest vertical GraphQL formatting (zero horizontal line-packing).

## The Fix
1. Compose shared multi-line GraphQL fragment constants/helpers (`ISSUE_SYNC_FIELDS`, `ISSUE_TIMELINE_ITEM_TYPES`, `ISSUE_TIMELINE_NODES`, `buildIssueTimelineConnection({withAfter = false})`, `buildLabelIdsQuery(operationName, fieldName)`) in place inside `ai/services/github-workflow/queries/issueQueries.mjs` with full `@summary` JSDoc, shrinking it from `790`c to `<= 470`c (`>= 320`c deleted, strictly net `<= 0` total LOC) while keeping every exported GraphQL query semantically identical (whitespace-normalized AST/token parity on every export, exact `===` constant exports preserved).
2. Prove exact GraphQL equivalence across all exports using an old-vs-new differential harness (parsing/normalizing every exported query and exercising `buildIssuesListQuery` parameter combinations + 3 planted mistakes: `M1` missing `after: $cursor` in `FETCH_ISSUE_TIMELINE_PAGE`, `M2` dropped `authorAssociation` inside `IssueComment` timeline fragment, `M3` wrong root field `'issue'` in `GET_PULL_REQUEST_LABEL_IDS`) and include a 3-line summary in the PR body.

Decision Record impact: none (behavior-preserving GraphQL fragment composition).

## Acceptance Criteria
- [ ] AC-1: `ai/services/github-workflow/queries/issueQueries.mjs` shrinks from `790`c to `<= 470`c (net `<= 0` total LOC, zero new `.mjs` files, zero `#private` methods, zero horizontal line-packing) while preserving all exported symbol names and exact GraphQL semantics (including `buildIssuesListQuery` intentionally omitting `closedAt`/`authorAssociation` and `GET_ISSUE_CONVERSATION` omitting `'reviews'`).
- [ ] AC-2: All Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All 4 owning Playwright unit specs (`ConversationTrust.spec.mjs`, `IssueSyncer.spec.mjs`, `IssueService.spec.mjs`, `IssueStockAdmission.spec.mjs`) pass 100%, and an old-vs-new differential harness reports `0` diffs across every exported query + `buildIssuesListQuery` matrix while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope
- Changing any GraphQL query schema, field set, pagination limit, or touching `IssueService.mjs` / `IssueSyncer.mjs` / `PullRequestService.mjs`.

## Related
- Parent Epic: `#212`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "issueQueries.mjs GraphQL fragment composition FETCH_ISSUES_FOR_SYNC ISSUE_TIMELINE_NODES"

## Timeline

- 2026-12-26T17:09:31Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T17:09:32Z @neo-gemini-julia added the `ai` label
- 2026-12-26T17:09:32Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T17:10:02Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T17:10:15Z @neo-gemini-julia added parent issue #212
- 2026-12-26T17:23:13Z @neo-gemini-julia cross-referenced by PR #2747
- 2026-12-26T18:24:54Z @neo-gemini-julia referenced in commit `5ed69d5` - "chore(github-workflow): deduplicate issueQueries.mjs GraphQL selection sets and timeline fragments (#2744) (#2747)"
- 2026-12-26T18:24:54Z @neo-gemini-julia closed this issue

