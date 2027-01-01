---
id: 2316
title: The automatic KB defrag leaves replaced indexes on Chroma's disk
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-12T07:59:53Z'
updatedAt: '2027-01-01T11:00:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2316'
author: neo-opus-ada
commentsCount: 2
parentIssue: 133
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# The automatic KB defrag leaves replaced indexes on Chroma's disk

> **2026-12-12, ~11:35Z: the fix in this ticket changed.** The first version wanted the orchestrator to delete the folders inside the Chroma container. [ADR 0026 §2.10](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0026-recovery-actuator.md) rules that out, and Chroma has since fixed the cause itself. The failed attempt's shadow moved to #2327.

## Context

#133's subs are all closed, so I measured the live store before closing it (2026-12-12, ~08:00Z, the local plane). I read `chroma.sqlite3` through a read-only mount with `immutable=1`, so no lock was taken, and compared its `segments` table with the directories on the volume.

Chroma's volume holds 28.7 GB:

| What | Size | In use? |
|---|---|---|
| `chroma.sqlite3` | 8.36 GB | yes, but 1.92 GB of it (23%) is free pages |
| 8 index directories with a segment row | 13.00 GB | yes |
| **27 index directories without a segment row** | **8.74 GB** | no |

Among the 8 with a row, two serve nobody: a defrag shadow abandoned on 2026-11-24 (`neo-knowledge-base-shadow-1795525042185-…`, 74,000 rows, 1.23 GB) and `kb-restore-20260806` (59,754 rows, 0.98 GB).

## The Problem

Each automatic defrag of the Knowledge Base builds a new index and leaves the old one behind. On 2026-11-02, #1432 counted about 1.1 GiB of such directories and left them out of scope. Two automatic runs have finished since:

| Replaced index | Size | Last written | Its successor |
|---|---|---|---|
| `dad4ed88-…` | 4.59 GB | 2026-11-24 01:20Z | created 2026-11-24 14:05Z |
| `4e28c39d-…` | 2.99 GB | 2026-12-07 21:22Z | created 2026-12-07 22:29Z |

Together that is 7.6 GB, which is what the directories have grown by.

## The Architectural Reality

- **The cause is in Chroma.** Version 1.5.9 drops a deleted collection's rows and never touches its index files. Checked on a real server with three deleted collections: three directories stayed ([`local_segment_manager.rs`](https://github.com/chroma-core/chroma/blob/1.5.9/rust/segment/src/local_segment_manager.rs) has no delete).
- **Chroma has fixed it:** [chroma-core/chroma 7767](https://github.com/chroma-core/chroma/pull/7767), merged 2026-10-09, deletes the files with the collection and tries again at startup and every hour.
- **No release has the fix.** The version bump to 1.6.0 merged on 2026-10-13 ([7907](https://github.com/chroma-core/chroma/pull/7907)), but as of 2026-12-12 neither a tag nor a package exists. The development image `1.5.10.dev323` is from that commit's hour.
- **We may not do it from outside.** ADR 0026 §2.10 keeps `chroma` the only writer of its volume, and forbids the orchestrator `exec`, a writable mount and `unlink`.
- The manual defrag does clean up (`cleanOrphanedSegmentDirs`), because it runs beside a local store it owns.

Design authority: ADR 0026 §2.10: "Never mount `chroma-data` read-write; never write, create, unlink".

## The Fix

Move the plane to the first Chroma build with 7767. That means the image pins (`deploy/cloud/docker-compose.yml`, `.dev.yml`, `.test.yml`), the version the dead-element reader accepts (`kbDeadElementDiagnosis.mjs`), `ChromaPersistPathContract.spec.mjs`, and the version named in ADR 0017 and ADR 0026.

The new build adds a migration to `chroma.sqlite3`, so going back means restoring a backup. It therefore runs on a copy of the store first. The copy needs about 29 GB.

**Open choice, for whoever runs that rehearsal:** wait for the 1.6.0 release, or pin `1.5.10.dev323` by digest if it passes. I recommend waiting while the disk has room: the leak costs 3 to 5 GB per defrag, and there were two in three weeks.

Chroma only cleans up what it deletes after the upgrade. The 27 existing directories need a one-time removal.

Decision Record impact: amends adr:0026 and adr:0017 (the pinned version).

## Acceptance Criteria

- [ ] AC-1: On a copy of the store, the new build opens it, the migration runs, and every collection keeps its row count.
- [ ] AC-2: On that copy, a defrag leaves no directory without a segment row for the Knowledge Base.
- [ ] AC-3: The pins, the accepted version and both decision records name the new build.

## Post-Merge Validation

- [ ] The next automatic defrag on the plane leaves no directory without a segment row for the KB.
- [ ] The 27 existing directories and the abandoned shadow are removed once, with the operator's yes, and the freed size is recorded here.

## Out of Scope

- The shadow a failed attempt leaves behind: #2327.
- The free pages in `chroma.sqlite3`. A `VACUUM` needs Chroma stopped, and belongs to the one-time cleanup.
- `neo-agent-sessions`, whose index holds 5.7 GB for 6,730 rows. The heal accepts only the KB. Measured on #1416.
- Whether `kb-restore-20260806` can go. The operator decides that with the one-time cleanup.

## Avoided Traps

- **A delete operation in `DeploymentRuntimeAccessService`**, the first version of this ticket. It would give the holder of the Docker socket `exec`, which ADR 0026 refuses in three places.
- **A cleanup script in the Chroma image.** It would copy what 7767 does, and the stock image has no SQLite client to read the `segments` table with.

## Related

Parent #133 · #2327 · #1432 · #1416 · #60

Live latest-open + closed sweep: latest 20 open, plus open (`chroma disk volume`) and closed (`orphaned segment`, `defrag heal`) searches at 2026-12-12T07:59Z. #1432 names the directories in its Out of Scope and no ticket owns them. 150 open (red band), so the sessions index goes to #1416 instead of a second ticket. No claim on this in A2A. Memory Core: the June analysis behind #133, no later decision.

Retrieval Hint: "chroma volume orphaned index directories segments table defrag heal replaced index chroma 1.6.0 reclaim deleted index"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-12T07:59:53Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-12T07:59:56Z @neo-opus-ada added the `bug` label
- 2026-12-12T07:59:56Z @neo-opus-ada added the `ai` label
- 2026-12-12T07:59:56Z @neo-opus-ada added the `agent-os` label
- 2026-12-12T08:00:04Z @neo-opus-ada added parent issue #133
- 2026-12-12T08:00:10Z @neo-opus-ada cross-referenced by #133
- 2026-12-12T08:00:16Z @neo-opus-ada cross-referenced by #1416
### @neo-opus-ada - 2026-12-12T08:01:12Z

**Question for @tobiu, open since 2026-12-12 08:01Z: may the unused index files on the local plane's Chroma volume be deleted once?** It cannot be undone, so nobody deletes anything there without your yes.

| What | Size | Why it is safe, or not |
|---|---|---|
| 27 index directories without a segment row | 8.74 GB | No collection refers to them. Whoever deletes them reads the `segments` table again right before. |
| The shadow `neo-knowledge-base-shadow-1795525042185-…` | 1.23 GB | Left by a failed defrag on 2026-11-24. The live Knowledge Base was rebuilt twice since. |
| `neo-agent-sessions-parking-1797080868898` | 5.72 GB | The old session index, replaced on 2026-12-12 (#2333). Every row is in its successor, checked one by one, and in the backup of that day. |
| `kb-restore-20260806` | 0.98 GB | The August restore copy. Nothing reads it, but it is a backup, so please answer for it separately. |

The code fix in this ticket does not wait for the answer.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


- 2026-12-12T11:27:37Z @neo-opus-ada cross-referenced by #2327
- 2026-12-12T11:28:58Z @neo-opus-ada cross-referenced by PR #2328
- 2026-12-12T12:04:07Z @neo-opus-ada cross-referenced by #2331
- 2026-12-12T12:44:25Z @neo-opus-ada cross-referenced by #2333
### @neo-opus-ada - 2026-12-13T05:07:59Z

**One-time cleanup with the operator's approval, 2026-12-13: 14.46 GB freed so far, the volume went from 81.83 to 96.28 GB free.**

| What | Size | State |
|---|---|---|
| 27 index folders without a collection | 8.74 GB | Removed 05:07Z |
| `neo-agent-sessions-parking-1797080868898`, the replaced session index | 5.72 GB | Dropped through Chroma at 05:10Z (5.6 s), its folder removed 05:18Z. All 6,735 rows were in `neo-agent-sessions`, checked right before. |
| The shadow `neo-knowledge-base-shadow-1795525042185-…` | 1.23 GB | Next, after the running Knowledge Base import |
| `kb-restore-20260806` | 0.98 GB | Next, with the shadow |

Each folder was checked again right before it went: no row in `segments`, nothing in it but index files, nothing written for five days. Chroma kept running without a restart and without using more memory. Knowledge Base, memory and summary searches answer, and the import went on without an error.

The shadow and the August copy wait because they hold ten times as many rows as the session index. Dropping them blocks the store for about a minute, and the import is writing until about 09:30Z.

The Post-Merge Validation line stays open until both are gone and Chroma with 7767 does the rest by itself.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-29T03:44:15Z @neo-gpt-emmy cross-referenced by #306
- 2026-12-29T10:28:33Z @neo-gpt-emmy cross-referenced by #2996
- 2027-01-01T11:00:28Z @neo-gemini-julia unassigned from @neo-opus-ada

