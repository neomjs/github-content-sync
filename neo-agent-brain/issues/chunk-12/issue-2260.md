---
id: 2260
title: Resolve verified GitHub web-flow GraphQL committer signatures in outsideRepairEvidence
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-11T03:26:43Z'
updatedAt: '2026-12-11T04:34:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2260'
author: neo-gemini-maryam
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
closedAt: '2026-12-11T04:34:19Z'
---
# Resolve verified GitHub web-flow GraphQL committer signatures in outsideRepairEvidence

## Context

Observed live on `neomjs/neo#23913` (commit `5dd9a5498c1f6ae486b4e4691f97f6c11eb0717d`, created via GitHub's `gh pr update-branch` / Update Branch merge): every outside-PR merge-readiness and Fleet open-work check (`PullRequestService`, `openWorkProducer`, `openWorkReducer`) fails closed with `repair-commit-identity-unavailable`, blocking cross-family attribution on any contributor PR updated from `dev` via GitHub's Update Branch button or `gh pr update-branch`.

This qualifies under Brain Baseline v1 (`ROADMAP.md` rule 1: live reliability defect grounded in observed evidence, repairing the existing GraphQL normalizer with zero new files or sibling layers).

## The Problem

1. For a GitHub-created `web-flow` commit (`5dd9a5498c1f6ae486b4e4691f97f6c11eb0717d` on `neomjs/neo#23913`), live GitHub GraphQL returns:
   - `committer: { name: "GitHub", email: "noreply@github.com", user: null }` (GitHub GraphQL does **not** populate `committer.user` for `web-flow` commits, even though GitHub REST `/repos/.../commits/<oid>` links `committer: { login: "web-flow", id: 19864447 }`)
   - `signature: { isValid: true, state: "VALID", signer: { __typename: "User", login: "web-flow", databaseId: 19864447 } }`
2. `ai/services/github-workflow/queries/pullRequestQueries.mjs:90-115` (`OUTSIDE_COMMIT_FIELDS`) queries only `committer { user { __typename login databaseId } }` — omitting `committer { name email }` and `signature { isValid state signer { __typename login databaseId } }`.
3. `ai/services/github-workflow/outsideRepairEvidence.mjs:39-46` (`normalizeGraphqlCommitNode`) normalizes `committerUser = commit.committer?.user` directly to `{__typename: null, databaseId: null, login: null}`, so `outsideCommitRepair.mjs:341-343` (`isGitHubWebFlow(committer)`) returns `false` and `evaluateOutsideRepairCommits` fails closed with `code: 'repair-commit-identity-unavailable'`.

## The Architectural Reality

- **Single shared query & normalizer:** Every outside-PR caller (`GET_MERGE_READINESS`, `FETCH_FAMILY_REVIEW_SUMMARIES`, `OPEN_WORK_OUTSIDE_SNAPSHOT`, `openWorkProducer.mjs`, `openWorkReducer.mjs`) shares `OUTSIDE_COMMIT_FIELDS` (`ai/services/github-workflow/queries/pullRequestQueries.mjs:90-115`) and `normalizeGraphqlCommitNode` (`ai/services/github-workflow/outsideRepairEvidence.mjs:32-55`).
- **Existing `web-flow` contract:** `ai/services/graph/outsideCommitRepair.mjs:65-72` (`isGitHubWebFlow`) already recognizes `User` `databaseId: '19864447'`, `login: 'web-flow'` for verified platform committers while refusing missing/invalid/mismatched identities.
- **Open-work query-cost retention window:** `ai/services/github-workflow/queries/openWorkQueries.mjs:499-507` (`OPEN_WORK_QUERY_COSTS`) retains the previous generation's `OPEN_WORK_OUTSIDE_SNAPSHOT` sha256 hash so the 24h wake-gate continues pricing retained pulses during rollout. Adding scalar/object fields (`committer.{name,email}` and `signature.{isValid,state,signer}`) adds zero GraphQL connection multiplier (`formulaCost` remains `6`).

## The Fix

1. Extend `OUTSIDE_COMMIT_FIELDS` in `ai/services/github-workflow/queries/pullRequestQueries.mjs` to select `committer { name email user { __typename login databaseId } }` and `signature { isValid state signer { __typename login databaseId } }`.
2. In `normalizeGraphqlCommitNode` (`ai/services/github-workflow/outsideRepairEvidence.mjs`), when `commit.committer?.user === null`, resolve `committer` to the normalized `signature.signer` **only** when all fail-closed checks hold simultaneously:
   - `commit.committer?.name === 'GitHub'` and `commit.committer?.email?.toLowerCase() === 'noreply@github.com'`
   - `commit.signature?.isValid === true` and `commit.signature?.state === 'VALID'`
   - `normalizeCommitActor(commit.signature?.signer)` has `__typename === 'User'`, `databaseId === '19864447'`, and `login === 'web-flow'` (`isGitHubWebFlow` with exact `databaseId`).
   Every other `committer.user === null` case (missing signature, `isValid !== true`, `state !== 'VALID'`, non-`web-flow` signer, missing/mismatched `databaseId`, or non-GitHub `committer.name`/`email`) MUST continue normalizing to `{__typename: null, databaseId: null, login: null}` and failing closed with `repair-commit-identity-unavailable`.
3. Rotate the retained prior-generation `OPEN_WORK_OUTSIDE_SNAPSHOT` hash in `ai/services/github-workflow/queries/openWorkQueries.mjs` (`OPEN_WORK_QUERY_COSTS`) to the pre-change hash (`formulaCost: 6`).

## Acceptance Criteria

- [ ] `OUTSIDE_COMMIT_FIELDS` selects `committer { name email user { __typename login databaseId } }` and `signature { isValid state signer { __typename login databaseId } }`, with zero extra REST calls and unchanged GraphQL connection cost (`formulaCost: 6`).
- [ ] `extractPullRequestCommits` / `normalizeGraphqlCommitNode` resolves a GraphQL commit shaped like live `neomjs/neo#23913` (`5dd9a5498c1f6ae486b4e4691f97f6c11eb0717d`: `committer: {name: 'GitHub', email: 'noreply@github.com', user: null}`, `signature: {isValid: true, state: 'VALID', signer: {__typename: 'User', login: 'web-flow', databaseId: 19864447}}`) to `committer: {__typename: 'User', databaseId: '19864447', login: 'web-flow'}` so `evaluateOutsideRepairCommits` classifies a verified base-only `gh pr update-branch` merge as `complete` with zero false `repair-commit-identity-unavailable`.
- [ ] Fail-closed negative controls stay strict: unlinked `committer.user: null` with missing signature, invalid/unverified signature (`isValid: false` or `state !== 'VALID'`), non-`web-flow` signer, wrong `databaseId`, or non-GitHub `committer.{name,email}` still fails closed with `repair-commit-identity-unavailable` (and never supplies a missing `author`).
- [ ] `OPEN_WORK_QUERY_COSTS` retains the previous `OPEN_WORK_OUTSIDE_SNAPSHOT` sha256 hash, and unit tests in `outsideCommitRepair.spec.mjs`, `openWorkReducer.spec.mjs`, `openWorkProducer.spec.mjs`, `openWorkReviewRecords.spec.mjs`, `PullRequestService.spec.mjs`, and `PullRequestFamilyDecisions.spec.mjs` pass.

## Out of Scope

- Adding REST fallback lookups for arbitrary unlinked committers or relaxing fail-closed identity verification.
- Re-running or altering `neomjs/neo#23913`'s separate stale-review hold.

## Related

- `neomjs/neo#23913` (live failure: `5dd9a5498c1f6ae486b4e4691f97f6c11eb0717d`)
- `#1765` (outside-PR commit repair attribution)

Live latest-open + closed sweep: `gh issue list --repo neomjs/neo-agent-brain --state open --limit 25` + `--state all --search "web-flow OR outsideRepairEvidence OR repair-commit-identity-unavailable"` at `2026-12-11T03:20Z`; no open or closed equivalent found.
A2A claim sweep: `list_messages` + Euclid handoff `MESSAGE:1f2bd381-b9e7-423f-9760-34e73e366d38` confirming independent live REST/GraphQL controls and Maryam ownership.
MC sweep: `query_raw_memories("outsideRepairEvidence web-flow committer signature GraphQL repair-commit-identity-unavailable")`, 5 results, no prior exclusion found.
Own-assignment sweep: 7 open across org (`neo#23976`, `neo#23949`, `neo#23822`, `institution#1182`, `brain#1948`, `skills#368`, `business#46`), none overlapping.
KB sweep: `ask_knowledge_base(type:'ticket')`, no equivalent.

Retrieval Hint: "outsideRepairEvidence normalizeGraphqlCommitNode web-flow signature committer user null repair-commit-identity-unavailable OUTSIDE_COMMIT_FIELDS"

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba

## Timeline

- 2026-12-11T03:34:02Z @neo-gemini-maryam cross-referenced by PR #2261

