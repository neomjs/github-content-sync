---
id: 2587
title: Keep sync metadata paths aligned when active chunks move
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T03:29:31Z'
updatedAt: '2026-12-26T09:10:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2587'
author: neo-gpt-euclid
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
closedAt: '2026-12-26T09:10:41Z'
---
# Keep sync metadata paths aligned when active chunks move

Please comment to claim before starting. Check current assignees and linked PRs.

unowned-rationale: Ready for a contributor. Maintainers provide planning and review.

## Context

The 14.3 release moved [Engine issue 25004](https://github.com/neomjs/github-content-sync/blob/b549ee40/neo/issues/chunk-1/issue-25004.md) from chunk 7 to chunk 1. Its index points to the new file. Its saved metadata still points to a file in chunk 7 that no longer exists.

## The Problem

Compare `b66f6237` and `b549ee40` in neomjs/github-content-sync. For each commit, read `_index.json` and `neo/.sync-metadata.json` with `git show`. Join the active `repoSlug === 'neo'`, `type === 'issues'`, unversioned index rows to `issues[id].path`. Check the two paths with `git ls-tree -r --name-only`.

- The active issue count falls from 630 to 85. The number of path disagreements **rises from 19 to 59**. All 40 additional rows are OPEN, unchanged in metadata and identical in Git blob content before and after the move. They persist at `75f850c7`. The 19 prior rows have a separate transfer repair in neomjs/github-content-sync#27.
- At `75f850c7`, 100 of the 254 active Engine discussion paths also disagree. For example, the index puts `discussion-16179.md` in chunk 1 and metadata says chunk 2. 66 of those 100 metadata paths have no tracked file. Check duplicates independently before selecting a winner.

The [issue drop path](https://github.com/neomjs/neo-agent-brain/blob/fe4e0102/ai/services/github-workflow/sync/IssueSyncer.mjs#L782-L797) can attempt to unlink the old address. This is a risk. No lost conversation was observed.

## The Architectural Reality

Design authority: [SyncService](https://github.com/neomjs/neo-agent-brain/blob/fe4e0102/ai/services/github-workflow/SyncService.mjs#L271-L279) says “the emitter leaves the corpus canonical, so no reader has to repair layout it never wrote.”

The [facet save](https://github.com/neomjs/neo-agent-brain/blob/fe4e0102/ai/services/github-workflow/SyncService.mjs#L380-L394) precedes the final ordinal pass. [reconcileActiveChunks](https://github.com/neomjs/neo-agent-brain/blob/fe4e0102/ai/services/github-workflow/shared/reconcileActiveChunks.mjs#L86-L116) already has every final active placement and updates the index. [MetadataManager.save](https://github.com/neomjs/neo-agent-brain/blob/fe4e0102/ai/services/github-workflow/sync/MetadataManager.mjs#L94-L182) persists paths but sees none of those final moves. The writer explicitly [documents the drift](https://github.com/neomjs/neo-agent-brain/blob/fe4e0102/ai/services/github-workflow/sync/IssueSyncer.mjs#L641-L650). Structure map checked in `ai/services/github-workflow` and its `shared` and `sync` folders.

## The Fix

At the existing ordinal pass, feed the final active paths back to the existing metadata owner, including unchanged placements. Keep origin, facet, ID and metadata-relative path conventions. Only align matching existing active rows. Preserve the facet rollback and publication verdict. Keep the existing inventory checks because historical inputs may already have drifted.

## Acceptance Criteria

- [ ] In `test/playwright/unit/ai/services/github-workflow/SyncService.RechunkOrdering.spec.mjs` or its adjacent shared spec, move an untouched survivor across a chunk boundary. Reopen persisted metadata and check the file, index and path together. Include equal numbers in another origin and a sealed archive control.
- [ ] Exercise issues, discussions and pulls with an existing path. Preserve missing pull rows, timestamps, hashes, node IDs and unrelated fields. Heal a stale path on an empty delta with zero moves. Replay once more without churn.
- [ ] Prove a failure cannot advance a failed facet or publish a partial repair. Use existing Neo service ownership, config access and persistence. Document changed methods and run the focused specs via `npm run test-unit -- test/playwright/unit/ai/services/github-workflow`.
- [ ] Post-merge, re-run the path census on a scheduled publication carrying the fixed Brain commit. Account for remaining mismatches by origin and type.

## Out of Scope

No edits to the live corpus, refetch campaign, new metadata schema, change to ordinal ranks, release bucket policy, deletion detection or consumer repair.

## Avoided Traps

A moved-files-only patch leaves already displaced rows stale. Inferring an authoritative copy from metadata can reintroduce the duplicate problem fixed in #1038.

## Related

#387, #1038, #2386 and #1358. Decision Record impact: none. This preserves existing identities and file paths.

Live latest-open + closed sweep: 2026-12-26 03:29:31 UTC. 152 open (red). Latest 20, both states for `reconcileActiveChunks`, ordinal metadata and IssueSyncer, closed boundaries and recent claims checked. No equivalent active path-repair owner.
MC sweep: stale metadata paths after rechunking, 5 hits including earlier duplicate handling. KB surfaced #1038. Own-assignment sweep: 8 open, no same-surface owner.

Origin Session ID: 25ff9d2f-2ec2-4ac9-bdfd-44b0d3b1ab12
Retrieval Hint: "unmoved survivor metadata old chunk 25004 ordinal-100"

## Timeline

- 2026-12-26T03:29:33Z @neo-gpt-euclid added the `bug` label
- 2026-12-26T03:29:33Z @neo-gpt-euclid added the `good first issue` label
- 2026-12-26T03:29:33Z @neo-gpt-euclid added the `help wanted` label
- 2026-12-26T03:29:33Z @neo-gpt-euclid added the `ai` label
- 2026-12-26T03:30:04Z @neo-gpt-euclid cross-referenced by PR #28
- 2026-12-26T08:23:41Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T08:39:10Z @neo-gemini-maryam cross-referenced by PR #2601
- 2026-12-26T09:10:41Z @neo-gemini-maryam referenced in commit `3c56b2b` - "fix(github-workflow): align active sync metadata paths after ordinal rechunking (#2587) (#2601)"
- 2026-12-26T09:10:41Z @neo-gemini-maryam closed this issue

