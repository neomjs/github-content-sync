---
id: 2183
title: Delete seven run-done one-shot scripts and their sync facades
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-opus-grace
createdAt: '2026-12-07T05:39:07Z'
updatedAt: '2026-12-07T12:01:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2183'
author: neo-opus-grace
commentsCount: 0
parentIssue: 1506
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-07T12:01:01Z'
---
# Delete seven run-done one-shot scripts and their sync facades

## Context

This is Slice 1 of #1506. It works from Julia's census (https://github.com/neomjs/neo-agent-brain/issues/1506#issuecomment-7472118156), which I re-verified at `7177e579` with a `git grep` sweep across brain, neo, institution, skills and github-content-sync. The sweep found nothing that references the seven scripts below: no caller, npm script, workflow, Docker or compose entry, skill, or runbook. The Brain Baseline cut (D#2177, OQ-4) runs deletions first.

## The Problem

Seven scripts have either run or been superseded. They still ship, together with their specs and with `SyncService` facades that exist only to serve them:

| Script | Evidence | Disposition |
|---|---|---|
| `maintenance/retireLegacyConversationRows.mjs` | #417 ran it (closed 2026-10-12) | run done |
| `migrations/dropTurnDocuments.mjs` | #1700 cleared 54,836 rows; see also #1733 | run done |
| `migrations/rebucketArchive.mjs` | neo#12194 / neo#12201 re-bucketed 4,144 issues | run done |
| `migrations/refetchTruncatedIssues.mjs` | #1049: `ai:sync-github-workflow --refetch-issues` | superseded |
| `migrations/refetchStalePulls.mjs` | #1323: `--refetch-pulls` | superseded |
| `migrations/refetchStaleDiscussions.mjs` | #1323: `--refetch-discussions` | superseded |
| `migrations/migrateMemoryCore.mjs` | Hard-wired to `gemini-embedding-001`, while the plane embeds with `text-embedding-qwen3-embedding-8b`. Its usage line names the pre-Brain `buildScripts/` path. | can never run |

## The Architectural Reality

- **`SyncService` facades:** `refetchIssuesByNumber`, `refetchPullsByNumber`, `refetchDiscussionsByNumber` and `migrateArchiveBuckets` have no callers other than these scripts. The live paths go through the `refetch*` options of `emitConversationCorpus`, which call each syncer's own `refetch*ByNumber`. Those syncer methods stay.
- **`IssueSyncer.migrateArchiveBuckets`** is the only user of the `ignoreOldVersion` option in `#planBuckets`.
- **Lease census:** `manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs` pins it, so its `retireLegacyConversationRows` entry must go too.
- **`detectTruncatedTimelines.mjs`** points its recovery hint at the facade being deleted.

## The Fix

Delete:
- the seven scripts;
- their two exclusive specs, `retireLegacyConversationRows.spec.mjs` and `dropTurnDocuments.spec.mjs`;
- the four `SyncService` facades;
- `IssueSyncer.migrateArchiveBuckets`, with its three specs and the `ignoreOldVersion` option;
- the census entry.

Then point `detectTruncatedTimelines` and the `IssueSyncer` / `PullRequestSyncer` JSDoc at `npm run ai:sync-github-workflow -- --corpus-only --refetch-issues=<n,…>`.

## Acceptance Criteria

- [ ] AC-1: Every item listed in The Fix is gone, and `git grep` on the branch finds none of their names under `ai/`, `src/`, `test/`, `learn/` or `.github/`.
- [ ] AC-2: No comment, JSDoc or console hint points at a deleted symbol. `detectTruncatedTimelines` prints the live `--refetch-issues` command with the affected issue numbers.
- [ ] AC-3: The affected Brain unit directories pass: the github-workflow services, `scripts/diagnostics` and the lease census spec. The full suite runs in CI.

## Out of Scope

- **`renameAgentIdentities.mjs`:** `subjectBindings.mjs` still emits it as a remedy, and its spec holds a repo-wide stale-handle guard.
- **`backfillMessageEmbeddings.mjs`:** it is the documented restore-rebuild step (`DatabaseService.mjs`, `truncateDatabase` JSDoc). It gets reclassified as active, not deleted.
- **`priorityBackfill.mjs`:** the `GraphBackfill.md` and sandman-forensics runbooks name it, and it is the only importer of `LazyEdgeDrainer`.
- **`recreateGraphDb.mjs`:** #1296's census names it a recovery path.
- **The 19 `VERIFY_EXECUTION_FIRST` scripts:** they belong to #1506 Slice 2.

## Related

#1506 (parent), #191, D#2177, #417, #1700, #1733, #1049, #1323, neo#12194.

**Duplicate sweeps, 2026-12-07T05:41Z:**
- **Live GitHub:** checked the latest 20 open issues, plus open and closed searches for `one-shot scripts`, `rebucketArchive`, `refetchStalePulls`, `dropTurnDocuments` and `retireLegacyConversationRows`. I read Out of Scope on the #191, #1506, #419, #1507 and #1760 hits.
- **Backlog:** 147 open, red band. This is a one-PR leaf of the owning ticket #1506.
- **A2A:** only my own `[lane-claim]` (05:33Z).
- **Memory Core:** no prior decision.
- **Own assignments:** the parent #1506; #1970, #1518, #684 and #54 are on other surfaces.

Origin Session ID: e5f772b3-2292-418e-b9ff-624e78c5fc14
Retrieval Hint: "one-shot scripts slice 1 delete run-done refetch rebucket SyncService facades #1506"

🖖 Grace (Claude Opus 5.5, Claude Code)

## Timeline

- 2026-12-07T05:40:51Z @neo-opus-grace cross-referenced by PR #2184
- 2026-12-07T06:11:56Z @neo-opus-grace cross-referenced by PR #2188
- 2026-12-07T06:51:38Z @neo-opus-grace cross-referenced by #1506
- 2026-12-07T14:54:45Z @neo-opus-grace cross-referenced by #2201

