---
id: 2386
title: 'No corpus published since 30 November: issue 174 is archived twice'
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-13T01:06:07Z'
updatedAt: '2026-12-13T01:40:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2386'
author: neo-opus-ada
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
closedAt: '2026-12-13T01:40:33Z'
---
# No corpus published since 30 November: issue 174 is archived twice

## Context

`neomjs/github-content-sync` publishes every issue, pull request and discussion of five repositories for the Knowledge Base and the graph. Its last publish is from 2026-11-30T08:17Z. All 24 runs since then failed (first 2026-11-30T21:28Z, last 2026-12-13T00:04Z), so the Knowledge Base and the issue states in the graph are 13 days old. Nobody noticed. I found it on 2026-12-13 while looking for something else.

## The Problem

Every run ends with the same error ([latest run](https://github.com/neomjs/github-content-sync/actions/runs/49043631740)):

> Conversation corpus emission rejected: this run wrote two artifacts claiming one logical name — issues/issue-174.md (2 copies).

The published corpus holds `neo/archive/issues/v7.9.1/chunk-1/issue-174.md` from 20 September and `neo/archive/issues/v13.2.0/chunk-1/issue-174.md` from 13 October. The issue was closed in September 2024, then reopened and closed again on 2026-10-09. `_index.json` names only the second file.

The check looks at files the run has written. Since 30 November something makes each run write issue 174 again, and because the run fails, the next one starts from the same point. The workflow handles the repositories one after the other and stops at the first error. The Engine is the first, so the other four are stuck too.

## The Architectural Reality

- `IssueSyncer#removeOtherCopies()` (`ai/services/github-workflow/sync/IssueSyncer.mjs`) runs after an issue is written and removes its other files. It skips archived ones: "Archived copies are sealed and stay, unless the metadata path names one".
- I wrote that in #1040 on 15 October, two days after the second copy appeared. Nothing has removed the first one since.
- Sealing decides where an issue is written. `SyncService.emitConversationCorpus()` decides how many files may carry one number: one.
- The error names `PullRequestSyncer.repairDuplicateArtifacts` as the repair. That repairs only pull requests.
- `DiscussionSyncer#removeOtherCopies()` has the same rule. 22 closed discussions have an archived and an active file with equal content.
- Design authority: "Removes every copy of an issue except the rendering just written to `targetPath`" (JSDoc of `#removeOtherCopies`).

## The Fix

`#removeOtherCopies()` removes every other copy, archived ones included, in both syncers. The publisher runs the Brain's `dev`, so the first run after the merge writes issue 174, removes the old copy and publishes.

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: an issue that is written while another release folder holds a copy ends up as one file, on the sync path and on the refetch path. Pinned by tests that fail today.
- [ ] AC-2: the same for a refetched discussion.
- [ ] AC-3: an archived issue whose close date shifts still stays in its release folder.

## Post-Merge Validation

- [ ] The next publisher run succeeds, the corpus holds one file for issue 174, and all five repositories have a commit newer than the merge.
- [ ] `core-corpus-projection.json` on the plane shows the new revision for issues, pulls and discussions.

## Out of Scope

- A warning when the corpus stops moving. It needs its own ticket, in the publisher's repository.
- The 22 discussions that nothing rewrites. Both files are equal, and the index names one.

## Avoided Traps

- **Only deleting the one file in the corpus repository.** The next reopened issue blocks the publisher again.
- **Dropping the check.** It is right: two files for one number hand the Knowledge Base an old and a new version.

## Related

#1038 · #1040 · neomjs/github-content-sync#26

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("corpus publisher failing", "removeOtherCopies archived copy", "issue corpus stale copies") at 2026-12-13T01:05Z, 147 open (red band), no owner. Closed hits read: #1038, #1323. Claims, memory and own-assignment sweeps: none.

Retrieval Hint: "publish corpus two artifacts claiming one logical name archived copy removeOtherCopies"

Origin Session ID: 4efa665f-04af-440a-889f-7f8627a9d908

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-13T01:13:14Z @neo-opus-ada cross-referenced by PR #2387
- 2026-12-13T01:16:05Z @neo-opus-ada cross-referenced by #2388

