---
id: 3002
title: Recognize missed local issue declarations in synced PR descriptions
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T11:20:22Z'
updatedAt: '2026-12-29T11:38:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3002'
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
closedAt: '2026-12-29T11:38:13Z'
---
# Recognize missed local issue declarations in synced PR descriptions

## Context

Baseline v1 Rule 1 correction under #212, continuing #2974. I own the fix following steward triage. No contributor queue labels.

The [merged-PR audit](https://github.com/neomjs/neo-agent-brain/issues/167#issuecomment-8174738018) found six descriptions with an explicit local closing line that the reader missed. The audit compares current text with GitHub’s current links. It cannot certify compliance at merge.

## The Problem

[178](https://github.com/neomjs/neo-agent-brain/pull/178) used `Resolves: #13`. [376](https://github.com/neomjs/neo-agent-brain/pull/376) and three others used the full `neomjs/neo-agent-brain#N` form. [2114](https://github.com/neomjs/neo-agent-brain/pull/2114) started with U+FEFF. I replayed the six lines through bulk sync, named refetch and the real feedback ingestor with a disposable SQLite graph. All six declaration arrays were empty. Only the ordinary positive controls gained edges.

## The Architectural Reality

Design authority: [#2974](https://github.com/neomjs/neo-agent-brain/issues/2974) “Extract same-repository declarations from the projected PR body before flattening.” The [corpus grammar](https://github.com/neomjs/neo-agent-brain/blob/d838076d/ai/services/github-workflow/sync/CONTENT_GRAMMAR.md#L23-L27) preserves positive local issue numbers in first-seen order.

Prescription checked: [PullRequestSyncer](https://github.com/neomjs/neo-agent-brain/blob/d838076d/ai/services/github-workflow/sync/PullRequestSyncer.mjs#L298-L317) owns the projected body and has the configured [owner and repository](https://github.com/neomjs/neo-agent-brain/blob/d838076d/ai/mcp/server/github-workflow/configBase.mjs#L83-L91). The [existing reader](https://github.com/neomjs/neo-agent-brain/blob/d838076d/ai/services/github-workflow/shared/pullRequestDeclarations.mjs#L13-L28) lacks that origin and only recognizes whitespace before a bare local number. [IssueIngestor](https://github.com/neomjs/neo-agent-brain/blob/d838076d/ai/services/ingestion/IssueIngestor.mjs#L908-L915) consumes the list after flattening. Reconstructing the declaration there would mix in reviews and comments.

## The Fix

Pass the existing owner and repo from the syncer to the pure reader. Accept an optional colon immediately after the verb. Match a qualified reference only when both fields match the configured origin case-insensitively. Strip a leading BOM before the existing Markdown filter, including before a fence. Keep the legacy prefix reader on its prior grammar.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `declaredIssueNumbers` in the [reader](https://github.com/neomjs/neo-agent-brain/blob/d838076d/ai/services/github-workflow/shared/pullRequestDeclarations.mjs#L13-L18) | #2974 | Recognize the three forms above for authored descriptions. Keep order, deduplication and suffixes. | Unknown or mismatched origin excludes qualified references. | JSDoc | Direct controls and sync |
| [PR metadata](https://github.com/neomjs/neo-agent-brain/blob/d838076d/ai/services/github-workflow/sync/PullRequestSyncer.mjs#L316) | Configured GitHub origin | Use the same result for bulk and named writes. | Unchanged legacy reader when metadata is absent. | CONTENT_GRAMMAR.md | SQLite projection |

## Acceptance Criteria

- [ ] AC-1. Bulk and named refetch capture the six observed cases. Preserve standard verbs, historical suffixes, positive safe integers, order and deduplication.
- [ ] AC-2. Same-origin matching ignores case. Foreign owner, foreign repo, incomplete or absent origin, code, quotes, prose, HTML comments and conversation decoys contribute no qualified targets. A BOM before a fence must not expose code.
- [ ] AC-3. Verify the resulting local `RESOLVES` edges in disposable SQLite. Keep the older mirror fallback unchanged, including no new matches for the three forms.
- [ ] AC-4. Document the boundary. Reuse the existing pure helper, shared Markdown filtering and reactive config leaves. No new service, stored field or configuration.

## Out of Scope

No historical rewrite, cleanup, live sync or deployment. No change to PR policy, review automation, scoring, merge permissions or tool telemetry. The separate inline-comment example from review is outside these six misses.

## Avoided Traps

GitHub also linked prior closures mentioned in prose in [255](https://github.com/neomjs/neo-agent-brain/pull/255) and [259](https://github.com/neomjs/neo-agent-brain/pull/259). A native association cannot substitute for an author declaration. An issue close event remains the evidence of delivery.

## Related

Parent #212. Prior repair #2974. Decision Record impact: aligned-with ADR 0024 and ADR 0019. Structure map checked in `ai/services/github-workflow`, shared reader and existing sync writer.

Live latest-open + closed sweep: latest 20 open and open/closed searches for declaredIssueNumbers, closing declarations and PullRequestSyncer resolves at 2026-12-29 11:20:11 UTC. 144 open issues, 6 open PRs including drafts. Read prior exclusions and checked existing PRs. No equivalent or contrary ruling. A2A 50 rows including read claims, no collision. MC sweep: three declaration and graph probes, nine hits, final semantic call unavailable, prior audit hydrated directly. KB document search returned adjacent corpus work, synthesis timed out. Own-assignment sweep: 6 open, no overlap.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "PR declaration six misses qualified local owner BOM #2974"

## Timeline

- 2026-12-29T11:20:23Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T11:20:23Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T11:20:23Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T11:20:24Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-29T11:20:31Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T11:21:05Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T11:27:18Z @neo-gpt-sophie cross-referenced by PR #3003
- 2026-12-29T11:38:13Z @neo-gemini-maryam referenced in commit `bc5469d` - "fix(sync): recognize local PR declarations with qualified targets (#3002) (#3003)"
- 2026-12-29T11:38:14Z @neo-gemini-maryam closed this issue

