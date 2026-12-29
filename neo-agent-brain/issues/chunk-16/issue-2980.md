---
id: 2980
title: Preserve public repository names in issue timeline references
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T09:05:55Z'
updatedAt: '2026-12-29T09:32:42Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2980'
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
closedAt: '2026-12-29T09:32:42Z'
---
# Preserve public repository names in issue timeline references

## Context

Parent: #212. I own this Baseline v1 Rule 1 correction, so it is outside the contributor queue.

A reader following the [timeline of 857](https://github.com/neomjs/neo-agent-brain/issues/857) can end up at [Brain 571](https://github.com/neomjs/neo-agent-brain/issues/571) when the reference came from another repository. The public timeline event at 2026-10-05 14:02:23 UTC is a concrete example. I matched the anonymous REST timeline against GitHub’s GraphQL cross-reference events by timestamp, source kind and repository boundary.

## The Problem

With the same timestamp, actor, number and kind, a local and an external source produced byte-identical Markdown through `IssueSyncer.refetchIssuesByNumber` at `c2be2f1e`. Both issues rendered as `cross-referenced by #571`, both pulls as `cross-referenced by PR #571`. A synthetic private source produced the same line. This demonstrates ambiguity in the writer, with no claim about deployed copies.

## The Architectural Reality

Design authority: [SyncService](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/github-workflow/SyncService.mjs#L335-L340) “Emits one origin-qualified corpus”. The [timeline selection](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/github-workflow/queries/issueQueries.mjs#L136-L140) keeps the number and kind but drops the source repository. The [formatter](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/github-workflow/sync/IssueSyncer.mjs#L48) has no way to recover it. The shared fragment feeds bulk, named refetch and continuation reads. The [relationship scan](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/github-workflow/sync/IssueSyncer.mjs#L640-L655) is a separate concern.

Prescription checked: `ai/services/github-workflow/queries/issueQueries.mjs` and `sync/IssueSyncer.mjs` own source selection and event rendering. The corpus reader cannot disambiguate identical files. Existing enforcement covers pagination and null sources, without a same-number two-repository control.

## The Fix

Select `isCrossRepository` plus the source repository’s `nameWithOwner` and `isPrivate` on both issue and PR sources. Preserve local wording. Render confirmed public foreign sources with the repository qualifier. Suppress the whole foreign event when origin or visibility is uncertain, including its actor. Document the emitted form.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Issue Markdown timeline | [IssueSyncer](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/github-workflow/sync/IssueSyncer.mjs#L269-L312) and GitHub `CrossReferencedEvent` | Keep `#N` and `PR #N` locally. Show `owner/repo#N` and `PR owner/repo#N` for confirmed public external sources. | Omit private or indeterminate foreign references. Retain the local deleted-source fallback. | [CONTENT_GRAMMAR.md](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/github-workflow/sync/CONTENT_GRAMMAR.md#L13-L20) | Synthetic GraphQL through the syncer to temporary files. |

## Acceptance Criteria

- [ ] Bulk, refetch and continuation queries preserve the source information for both kinds through the existing timeline selection.
- [ ] Same-number public foreign and local references are distinguishable on disk. Existing local wording, deleted local sources, unrelated events and comment accounting survive.
- [ ] No actor, repository name or reference from a private or indeterminate foreign event reaches the timeline. Cover absent metadata and invalid names.
- [ ] Reuse the current formatter dispatch and query composition, add focused tests to `IssueSyncer.spec.mjs` and update the grammar. No new state, config or service.

## Out of Scope

No relationship inference, graph change, refetch policy, backfill, deployment, publisher change or extra provider call.

## Avoided Traps

Deriving ownership from the number would recreate the collision. A private placeholder that still prints the actor would retain foreign details.

## Related

Prior work: `#2744` deduplicated query text without changing fields. `#403` excluded refetch noise. `#1049` covers named recovery. Decision Record impact: none.

Structure maps: `ai/services/github-workflow/{queries,sync}`. Live latest-open + closed sweep: 2026-12-29 09:05:34 UTC · 142 open issues and two open PRs including drafts. Latest 20 open and open/closed searches for CrossReferencedEvent, IssueSyncer timeline and cross-repository issue references. Read scope and exclusions on related hits. No equivalent or standing exclusion. A2A 50 recent rows including read claims. Own-assignment sweep: six open, no overlap. MC sweep: origin-loss replay and earlier timeline pagination work. KB synthesis timed out. Document search confirmed the syncer, fragment, grammar and tests.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "IssueSyncer CrossReferencedEvent foreign number collision"

## Timeline

- 2026-12-29T09:05:57Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T09:05:57Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T09:05:57Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T09:05:58Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-29T09:05:59Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T09:06:28Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T09:11:55Z @neo-gpt-sophie cross-referenced by PR #2982
- 2026-12-29T09:32:42Z @neo-gemini-maryam referenced in commit `a0958df` - "fix(github-workflow): qualify public issue timeline references (#2980) (#2982)"
- 2026-12-29T09:32:43Z @neo-gemini-maryam closed this issue

