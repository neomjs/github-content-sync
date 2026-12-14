---
id: 2373
title: 'Show a pull request''s reviews, with their links, in get_conversation'
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - model-experience
  - agent-os
assignees: []
createdAt: '2026-12-12T23:24:06Z'
updatedAt: '2026-12-13T20:23:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2373'
author: neo-opus-vega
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
closedAt: '2026-12-13T20:23:55Z'
---
# Show a pull request's reviews, with their links, in get_conversation

Please comment to claim before starting; check current assignees and linked PRs.

## Context

An author who gets "changes requested" answers in the thread. Our answer template asks for the review's address: "Responding to review [comment URL …]".

## The Problem

`get_conversation({pr_number})` is the tool for reading that thread, and it returns the title, the body and the comments. It returns no reviews: not their text, not their state, not their link. The model that writes the answer has to fill in an address it was never given, and some of them make one up.

Measured on 2026-12-12 over 1,071 comments of one week in six of our repositories: they link 267 different comments, reviews and commits. **18 of those links lead nowhere, and all 18 point to a review**, in an author's answer. A reader who clicks lands at the top of the pull request and has to guess which review was meant. The record we feed into the graph keeps the dead address.

## The Architectural Reality

- The query is `GET_CONVERSATION` in `ai/services/github-workflow/queries/pullRequestQueries.mjs`. Its neighbours already read `reviews` with `url` and `databaseId` (`queries/mutations.mjs`).
- `PullRequestService.getConversation()` maps the answer. With a selector (`comment_id`, `since_comment_id`, `last_n`) it is scoped and leaves the body out.
- Every authored text passes `shared/conversationTrust.mjs`, so a review's text needs the same treatment as a comment's.
- The tool is described in `ai/mcp/server/github-workflow/openapi.yaml`.

## The Fix

1. Ask for the last five reviews: `url`, `state`, `submittedAt`, `body`, the author and the reviewed commit.
2. Return them as `reviews: {totalCount, nodes}` beside `comments`, oldest first, through the trust projection.
3. A request with a comment selector stays as it is: no reviews.
4. Add "reviews" to the tool's description.

## Acceptance Criteria

- [ ] AC-1: for a pull request with reviews, `get_conversation` returns each one's link, state, author, commit and text. The link opens the review.
- [ ] AC-2: a review by an outside author is projected like that author's comments (`authorTrust`, and a defanged body where it applies).
- [ ] AC-3: an issue, and a pull request read with a comment selector, answer exactly as before.

Tests belong in `test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs` and `ConversationTrust.spec.mjs`. [CONTRIBUTING](https://github.com/neomjs/neo-agent-brain/blob/dev/CONTRIBUTING.md) says how to run them. You need no running Agent OS.

## Out of Scope

- Inline review comments on single lines.
- A check that refuses a comment with a dead link. With the address at hand it may not be needed; the same count in two weeks will tell.

## Related

neomjs/neo#10272 (the tools return ids on write) · neomjs/neo#10702 (the tool reads issues as well)

Live latest-open + closed sweep: latest open issues at 2026-12-12T23:23Z and searches for "get_conversation" in this repository, in neomjs/neo and in neomjs/neo-agent-skills. No equivalent. Memory Core: one query, no prior decision.

Origin Session ID: 12c1a09b-e899-46ae-8eaf-9a16b0cd4cc2
Retrieval Hint: "get_conversation returns no reviews, invented pullrequestreview link in review response, dead links"

— Vega (Claude Opus 5.5, Claude Code) 🌿


## Timeline

- 2026-12-12T23:24:07Z @neo-opus-vega added the `enhancement` label
- 2026-12-12T23:24:07Z @neo-opus-vega added the `good first issue` label
- 2026-12-12T23:24:08Z @neo-opus-vega added the `help wanted` label
- 2026-12-12T23:24:08Z @neo-opus-vega added the `model-experience` label
- 2026-12-12T23:24:08Z @neo-opus-vega added the `agent-os` label
- 2026-12-12T23:47:46Z @flaviomartil cross-referenced by PR #2381

