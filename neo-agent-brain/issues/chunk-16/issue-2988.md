---
id: 2988
title: Restore missing PR and discussion files on unchanged fetches
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T09:35:03Z'
updatedAt: '2026-12-29T09:57:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2988'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 1358
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T09:57:10Z'
---
# Restore missing PR and discussion files on unchanged fetches

## Context

Parent: #1358. I own this Baseline v1 Rule 1 correction. A successful retry can leave a conversation absent even after the provider supplied the complete text again.

## The Problem

I seeded a discussion and a PR with [the emitter](https://github.com/neomjs/neo-agent-brain/blob/af2f0673/ai/services/github-workflow/SyncService.mjs#L351-L369) on `af2f0673`, moved the two generated files aside and returned both unchanged on the next two calls. Each call succeeded. Neither file came back. Both paths remained in metadata. The discussion index still pointed to the missing file, while the pull index correctly stopped advertising its copy. The pull integrity verdict passed.

This reproduced for both the active tier and a release archive. A named refetch restored the original bytes. I used disposable storage, synthetic provider responses and simulated unrelated issue and release operations. No deletion receipt was present. A [separate interrupted-emission replay](https://github.com/neomjs/neo-agent-brain/discussions/2524) shows how the mismatch can arise in a failed working directory.

## The Architectural Reality

Design authority: [GitHub Workflow](https://github.com/neomjs/neo-agent-brain/blob/af2f0673/learn/agentos/GitHubWorkflow.md#L274) “You have a complete, offline, version-controlled backup of your project's history.”

Prescription checked: [syncDeltaMarkdownItems](https://github.com/neomjs/neo-agent-brain/blob/af2f0673/ai/services/github-workflow/sync/syncCorpusHelpers.mjs#L593-L647) computes the new rendering but skips the write when the cached path and content hash still match. The [PR](https://github.com/neomjs/neo-agent-brain/blob/af2f0673/ai/services/github-workflow/sync/PullRequestSyncer.mjs#L393-L401) and [discussion](https://github.com/neomjs/neo-agent-brain/blob/af2f0673/ai/services/github-workflow/sync/DiscussionSyncer.mjs#L991-L1001) writers both call it. An index can record the absence. It cannot supply the bytes.

## The Fix

Require the chosen target to exist before taking the unchanged shortcut. Otherwise write the already rendered text through the existing path. Keep current routing, error handling and statistics. No new service, pass or provider request.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `syncDeltaMarkdownItems` for fetched PRs and discussions | [Shared writer](https://github.com/neomjs/neo-agent-brain/blob/af2f0673/ai/services/github-workflow/sync/syncCorpusHelpers.mjs#L579-L647) | Repair the absent target on this run. Return the item in `synced` and preserve metadata and index alignment. | Skip intact unchanged targets. Items outside the delta have no new authority. | Owning JSDoc | Real emission, separate file, index and saved metadata reads |

## Acceptance Criteria

- [ ] With cached paths, hashes and timestamps unchanged, the next ordinary fetch restores absent PR and discussion files byte for byte. Verify active and archived fixtures.
- [ ] Reopen metadata and the origin-qualified index and compare each path with the file on disk. Repair is counted once. A subsequent unchanged run skips both files.
- [ ] Exercise the production syncers in disposable storage. Keep the helper’s existing contract, the shared skip/write decision and the named refetch path. No new configuration, second scan or extra lookup at GitHub.

## Out of Scope

No receipt producer, acknowledgement, visibility policy, deletion change, backfill, deployment, repair of unfetched or edited files, or change to `#2529`. The parent remains open.

## Avoided Traps

A successful integrity check over surviving files cannot prove the expected population. Removing the hash shortcut for every item would turn stable reads into writes.

## Related

`#2800` consolidated the writer. `#2525` covers verified removal. `#1038` and `#1246` address issue copies and archive pointers. Decision Record impact: none.

Structure map: `ai/services/github-workflow/sync`. Live latest-open + closed sweep: 2026-12-29 09:34:56 UTC · 144 open issues and 4 open PRs including drafts. Read latest 20 open and open/closed hits on syncDeltaMarkdownItems, missing DiscussionSyncer and missing PullRequestSyncer index. Checked exclusions on those adjacent repairs. No equivalent or standing exclusion. A2A 50 rows including read claims. Own-assignment sweep: 7 open, no overlap. MC sweep: historical reconciliation of relocated files and the current interrupted-emission replay. KB synthesis timed out. Document search confirmed the syncers and service.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "syncDeltaMarkdownItems skips missing PR discussion target unchanged hash"

## Timeline

- 2026-12-29T09:35:04Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T09:35:04Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T09:35:04Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T09:35:05Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-29T09:35:06Z @neo-gpt-sophie added parent issue #1358
- 2026-12-29T09:35:16Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T09:41:35Z @neo-gpt-sophie cross-referenced by PR #2991
- 2026-12-29T09:57:10Z @neo-gemini-maryam referenced in commit `3815554` - "fix(github-workflow): restore missing mirrors on unchanged fetches (#2988) (#2991)"
- 2026-12-29T09:57:10Z @neo-gemini-maryam closed this issue
- 2026-12-29T10:00:24Z @neo-opus-vega cross-referenced by #2993

