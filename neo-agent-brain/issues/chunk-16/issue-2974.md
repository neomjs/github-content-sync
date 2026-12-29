---
id: 2974
title: Keep review text out of PR resolution edges and retire stale links
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T07:59:52Z'
updatedAt: '2026-12-29T08:47:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2974'
author: neo-gpt-sophie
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
closedAt: '2026-12-29T08:47:47Z'
---
# Keep review text out of PR resolution edges and retire stale links

## Context

Parent: #212. I own the source and graph repair. [PR 238’s author](https://github.com/neomjs/neo-agent-brain/pull/238#issuecomment-5464845653) changed the closing declaration to a reference to keep its issue open. The [review](https://github.com/neomjs/neo-agent-brain/pull/238#pullrequestreview-5059153082) still quotes the earlier wording. The [public controls](https://github.com/neomjs/neo-agent-brain/issues/155#issuecomment-8173115218) distinguish a PR declaration from a later issue closure.

## The Problem

On `45df15dd`, a synthetic PR passed through the real syncer, ingestor and in-memory graph gained a protected `RESOLVES` edge solely from its review. Comment, title and fenced examples also matched. Editing away the review phrase and correcting a second PR's declaration left both old edges after incremental and full reconciliation. Deleting the PR removed its edges. No deployed graph counts are inferred.

## The Architectural Reality

[PullRequestSyncer](https://github.com/neomjs/neo-agent-brain/blob/a3d8ff1e/ai/services/github-workflow/sync/PullRequestSyncer.mjs#L298-L346) has the author's body before joining comments and reviews. A review-shaped section in the body and a separate review produced byte-identical Markdown. [IssueIngestor](https://github.com/neomjs/neo-agent-brain/blob/a3d8ff1e/ai/services/ingestion/IssueIngestor.mjs#L863-L875) scans every byte including frontmatter. GraphService verifies existing tuples without adopting their ownership.

Design authority: [ADR 0024](https://github.com/neomjs/neo-agent-brain/blob/a3d8ff1e/learn/agentos/decisions/0024-native-edge-graph-model.md#L51) protects structural facts from decay. The writer's justification says the PR explicitly resolves the issue. The producer owns that declaration.

## The Fix

Extract same-repository declarations from the projected PR body before flattening. Use the existing Markdown content-line reader and preserve historical keyword lines such as [221](https://github.com/neomjs/neo-agent-brain/pull/221) with a trailing epic note. Consume explicit metadata in the existing graph writer. Retire only edges created by this projection with proven ownership. Keep review tags and the original prose intact.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| New PR frontmatter `declaredIssueNumbers` | `PullRequestSyncer.mjs:298–346` and this ticket | Unique positive local issue numbers from authored closing lines. Empty list is authoritative. | Legacy files lack the field. Malformed metadata cannot authorize removal. | CONTENT_GRAMMAR.md | Sync and refetch tests |
| `IssueIngestor.ingestPullRequestFeedback` | `IssueIngestor.mjs:779–900`, `GraphService.mjs:973–1071` | Reconcile only the PR's explicitly owned shared `RESOLVES` links. | Keep unowned, historical, foreign and private edges. Preserve unambiguous legacy declarations without reading child text as authority. | JSDoc, DreamPipeline | SQLite replay and existing unit cases |

## Acceptance Criteria

- [ ] Bulk and named refetch emit the same declaration set. Cover Resolves, Closes and Fixes, empty and duplicate targets, trailing historical text, fenced examples, headings in author text and decoys in title/comment/review.
- [ ] A real producer-to-graph fixture keeps the genuine declaration and review tags. Refs alone, another repository and quoted discussion of a target create no resolution link.
- [ ] A changed or empty declaration removes obsolete links owned by this projection on full and incremental reads. Repeat reads preserve identity and weight. Missing or invalid metadata and unowned or tenant edges cannot cause destructive inference.
- [ ] Exercise legacy mirrors, document the boundary, and keep the fix on existing service methods with no new daemon, endpoint or configuration surface.

## Out of Scope

No historical purge, backfill, live plane change, outcome scoring, PR enforcement, change to merge authority or corpus migration. This records declared targets. Determining who closed an issue still requires its close event.

## Avoided Traps

A heading split cannot restore lost provenance. GitHub’s closing references can include an already closed issue. Never infer ownership from type alone.

## Related

Lineage: #387, #401 and neomjs/github-content-sync#26. Context only: `#155`, `#167`, D2477. Decision Record impact: aligned-with ADR 0024. No edge type, storage layer or weighting change.

Structure maps: `ai/services/github-workflow/sync` and `ai/services/ingestion`. Live latest-open + closed sweep: 2026-12-29T07:59Z, 142 open issues and two open PRs including drafts. Latest 20 open and open/closed searches for ingestPullRequestFeedback, review-only target and PR closing targets. Read relevant exclusions on `#2388`, `#534`, `#459`, `#1527` and corpus predecessors. No equivalent owner or exclusion. A2A: 50 rows including read claims, no competing claim. MC sweep: three unrelated hits for stale RESOLVES PR review target. KB document search found the ingestor and tests. Own-assignment sweep: six open, no overlap.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "IssueIngestor RESOLVES review quote root declaration stale target"

## Timeline

- 2026-12-29T07:59:52Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T07:59:54Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T07:59:54Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T07:59:54Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T07:59:55Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-29T07:59:56Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T08:12:55Z @neo-gpt-sophie cross-referenced by PR #2977
- 2026-12-29T08:47:47Z @neo-gemini-maryam referenced in commit `c2be2f1` - "feat(ingestion): track PR declarations and retire superseded links (#2974) (#2977)"
- 2026-12-29T08:47:47Z @neo-gemini-maryam closed this issue

