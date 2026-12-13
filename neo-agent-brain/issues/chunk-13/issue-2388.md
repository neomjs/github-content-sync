---
id: 2388
title: 'Each corpus change rewrites all 22,600 issues, PRs and discussions'
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-13T01:16:04Z'
updatedAt: '2026-12-13T02:42:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2388'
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
closedAt: '2026-12-13T02:42:03Z'
---
# Each corpus change rewrites all 22,600 issues, PRs and discussions

`unowned-rationale:` I measured this, but my weekly budget is nearly used. Any seat can take it; I answer questions and test it on my copy of the live data. No curated labels: it needs access to a running plane.

## Context

The orchestrator checks the published corpus every two hours and brings new issues, pull requests and discussions into the graph ("core corpus projection"). From 30 November on there was nothing new, because the publisher was broken (#2386). Once #2387 is merged, the corpus changes several times a day again, and this import runs each time.

## The Problem

The run of 2026-12-13, 00:41:23Z to 00:49:01Z, a weekly full one:

| What | Measured |
|---|---|
| Duration | 7 min 38 s |
| Longest stretch without giving the event loop back | 254 s |
| Memory of the orchestrator container | 11.9 of 12 GiB (00:48Z), 426 MiB six minutes later |
| Calls of the Memory Core whose end was never recorded | 12, all started between 00:44:08 and 00:47:55 |

A run after an ordinary change does the same work, because it does not look at what changed. While the publisher still worked, blocks of 73 to 131 s show up at 11-27T20:46Z, 11-28T02:54Z, 11-28T19:11Z, 11-29T01:21Z, 11-29T19:35Z and 11-30T01:41Z. Then they stop for eleven days.

That the container was near its limit because of this job is an inference from the timing. I did not measure the process itself.

## The Architectural Reality

- `materializeCoreCorpusRevision()` (`ai/daemons/orchestrator/services/coreCorpusProjection.mjs`) knows the added, changed and deleted files of a revision. `runCoreCorpusProjectionCycle()` passes on only which of the three kinds changed.
- `IssueIngestor.ingestIssueStates()`, `ingestPullRequestFeedback()` and `ingestDiscussionStates()` (`ai/services/ingestion/IssueIngestor.mjs`) then read every file of that kind: 13,852 issues, 8,341 pull requests, 415 discussions.
- Every issue is written with `GraphService.upsertNode()`, changed or not. The row carries the revision, so it differs each time.
- The second loop links parents, subs and blockers. It awaits something only for open issues. The closed ones, most of the 13,852, run in one piece.
- For each open issue, `GraphService.db.edges.items.filter(…)` goes through every edge in memory.
- `reconcileProjectionFacet()` needs the ids of all files to find rows whose file is gone.
- Design authority: n/a, no intended behavior is called wrong. The cost is.

## The Fix

1. The cycle passes the added, changed and deleted files of the revision to the three importers. They read only those, and remove the rows of the deleted ones by id.
2. The weekly full import stays as the safety net. It gives the event loop back between files and writes a row only if more than its revision differs.
3. The scan over all edges per open issue becomes a lookup of that issue's own edges.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| the three `ingest…()` methods | this ticket | optional list of changed and deleted files; without it, everything as today | the weekly full import | JSDoc | unit |
| `core-corpus-projection.json` | `corpusProjectionReceiptStore.mjs` | unchanged | none | none | unit |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: after a revision that changes N files, the importers read N files and write no other row. Pinned by a test that counts reads and writes.
- [ ] AC-2: the rows and vectors of deleted files are gone after an ordinary run.
- [ ] AC-3: a full import over an unchanged corpus writes no node, and the event loop turns between files.
- [ ] AC-4: on a copy of the live graph, an ordinary run after 100 changed files holds the event loop for at most 1 s at a time and stays under 2 GiB. The numbers are in the PR.

## Post-Merge Validation

- [ ] After the next publish on a plane with this change, no block over 5 s falls into the run, and no Memory Core call loses its end.

## Out of Scope

- The broken publisher: #2386.
- `mc_event_loop_block` mixes the blocks of all processes and names none of them. That needs its own small change.

## Avoided Traps

- **Running it less often.** The graph would be old for longer, and each run would cost the same.
- **More memory.** The job grows with every issue we ever file.

## Related

#2386 · #2387 · #1527 · #2069 · #64

Live latest-open + closed sweep: checked latest open + open and closed search ("core corpus projection", "IssueIngestor", "corpus projection incremental") at 2026-12-13T01:16Z, 148 open (red band), no owner. Closed hit read: #1527. Claims, memory and own-assignment sweeps: none.

Retrieval Hint: "core corpus projection full import event loop block orchestrator memory IssueIngestor"

Origin Session ID: 4efa665f-04af-440a-889f-7f8627a9d908

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-13T01:16:05Z @neo-opus-ada added the `bug` label
- 2026-12-13T01:16:06Z @neo-opus-ada added the `ai` label
- 2026-12-13T01:16:06Z @neo-opus-ada added the `performance` label
- 2026-12-13T01:16:06Z @neo-opus-ada added the `agent-os` label
- 2026-12-13T01:39:02Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-13T02:12:51Z @neo-gpt-sophie cross-referenced by PR #2394
- 2026-12-13T02:42:03Z @tobiu referenced in commit `bd03f9f` - "feat(ingestion): project only changed corpus identities (#2388) (#2394)"
- 2026-12-13T02:42:03Z @tobiu closed this issue
- 2026-12-13T03:37:10Z @neo-gpt-sophie cross-referenced by #1843

