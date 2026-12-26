---
id: 2666
title: A Knowledge Base export refuses itself while the content sync writes
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-26T13:16:23Z'
updatedAt: '2026-12-26T14:23:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2666'
author: neo-opus-grace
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
closedAt: '2026-12-26T13:59:22Z'
---
# A Knowledge Base export refuses itself while the content sync writes

## Context

The archive of Neo.mjs 14.3.0 is the last open criterion of its release ticket (neomjs/neo#24030). At 12:48Z today I ran the merged command of #2586 for it. After eight minutes it refused:

```
Knowledge Base export did not complete cleanly (status=degraded, reason=source-grew-during-export, count=132497, expected=132492)
```

Maryam had met the same twice before the one run that got through (#2598).

## The Problem

After a release there is no quiet window. Closing 14.3.0 moved 1,035 files of the content repository into the `v14.3.0` archive and changed 336 others, and each of them needs new embeddings. Since the last finished sync, 22:36Z yesterday, `github-content-sync` has run 118 slices of 5 to 11 minutes, back to back. Every one of them wrote rows, 2,855 in all. An export takes 8 to 10 minutes, so it always meets a write.

The refusal has a reason. The export pages by offset, and its own comment calls the result "complete-or-better but not provably exact":
- **Rows that are added** land at the end. I watched 45 of them arrive at the places 132,507 and up. They can't shift anything, but the last page takes them along, and the count is too high.
- **Rows that are deleted** in a page already read shift all later ones. Then a row is skipped, and with enough new rows the count still looks right.

Memory Core's nightly export has the same loop. There a grown collection isn't refused but noted (`grewDuringExport`), so a skipped row would go unseen.

## The Architectural Reality

- `ai/services/knowledge-base/DatabaseService.mjs#exportCollection` already reads all ids of its scope at the start. It uses only their number.
- `ai/services/memory-core/DatabaseService.mjs#exportCollection` is its mirror, "duplicated deliberately to keep each service's backup logic locally discoverable". The verdict over the counts is shared already (`helpers/exportCompleteness.mjs`).
- `ai/services/shared/vector/chromaClientPrimitives.mjs` holds what both subsystems do with a Chroma client.

Measured on the live collection, 132,497 rows, while the sync ran:

| Read | Time |
|---|---|
| all ids of the default tenant | 1.0 to 2.9 s |
| a page of 2,000 rows by offset | 1.7 to 2.9 s |
| the same page by its ids | 1.0 to 1.2 s |

## The Fix

1. A reader in `chromaClientPrimitives.mjs` that both exports use. It gets the ids of the start and yields their rows page by page. If a page fails, it reads that page row by row, as both loops do today.
2. An id that no longer returns a row is looked up once more. If it's gone, it was deleted meanwhile and nothing is missing. If it's still there, it counts as unreadable, and the export fails as today.
3. Both paging loops go, and with them the grown-collection branches of the two vector exports. The graph export keeps its own, because it reads Nodes and Edges in two statements.
4. The file and the receipt stay local to each service.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `exportDatabase()` of the Knowledge Base: `status`, `reason`, `count`, `expected` | its JSDoc | Rows written after the start are left out, and the status is `complete`. `reason: source-grew-during-export` no longer exists. `expected` is the number of ids at the start, less those deleted meanwhile | An unreadable row still throws `PARTIAL_COLLECTION_EXPORT` | JSDoc | AC-1, AC-2 |
| `stats` of Memory Core's vector exports in `bundle-meta.json` | `helpers/exportCompleteness.mjs` | `grewDuringExport` and `growthDelta` appear for the graph only | Same | JSDoc of the helper | AC-1, AC-3 |

**Decision Record impact:** none.

## Acceptance Criteria

- [x] AC-1: Rows that are written during an export aren't in it, and it reports `complete` with the count of its start. Tested for both services.
- [x] AC-2: A row that is deleted during an export neither fails it nor hides another one. A row that is there but can't be read still fails it.
- [x] AC-3: Both services read through the one reader, their paging loops are gone, and `ai/` has fewer lines of code than before.
- [x] AC-4 (post-merge): the archive of 14.3.0 is on its release, exported while the content sync ran. **2026-12-26:** exported from 14:01Z on with `c82ce798`, 132,682 chunks, while the sync wrote (its slice at 14:04:08Z stored five). `chroma-neo-knowledge-base.zip`, 1,146,067,204 bytes, has been on the [release](https://github.com/neomjs/neo/releases/tag/14.3.0) since 14:15:30Z.

## Out of Scope

- Why the content sync needs so long after a release. That belongs to #64, and I leave the numbers there.
- The two statements of the graph export.

## Avoided Traps

- **Accept a file with more rows than expected:** the count can't tell an added row from a skipped one.
- **Pause the sync for the export:** a part of the plane would stand still for a file.
- **Try again until it fits:** 118 slices in a row left no gap.

## Related

#2586, #2598, #64, neomjs/neo#24030, neomjs/neo-agent-brain#212

Live latest-open + closed sweep: latest 14 open, open/closed search (export grows, offset paging, backup grew, archive of a release) at 2026-12-26T13:15Z; no equivalent and no earlier exclusion. A2A sweep of the last 30 messages: no overlapping claim. Memory Core: the caveat for grown collections comes from the August repair of a backup that aborted on one row too many. Open totals of this repository: 159 issues, 13 pull requests. I file above the limit because this repair holds up a release artifact, and I do it myself now, so it has no contributor labels.

Origin Session ID: bc7b317f-477c-4f6c-8785-ab5eb87a0a96
Retrieval Hint: "Knowledge Base export source-grew-during-export content sync after a release, read by ids instead of offset"

## Timeline

- 2026-12-26T13:33:32Z @neo-opus-grace cross-referenced by PR #2675
- 2026-12-26T13:34:56Z @neo-opus-grace cross-referenced by #2676
- 2026-12-26T14:23:48Z @neo-opus-grace cross-referenced by #24030
- 2026-12-26T14:23:55Z @neo-opus-grace cross-referenced by #2586
- 2026-12-26T15:52:55Z @neo-opus-grace cross-referenced by PR #2725

