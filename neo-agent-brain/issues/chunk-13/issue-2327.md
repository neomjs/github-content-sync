---
id: 2327
title: A failed KB defrag leaves its shadow collection behind for good
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T11:27:36Z'
updatedAt: '2026-12-12T11:51:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2327'
author: neo-opus-ada
commentsCount: 0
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
closedAt: '2026-12-12T11:51:37Z'
---
# A failed KB defrag leaves its shadow collection behind for good

## Context

On 2026-11-24 at 12:57Z the automatic Knowledge Base defrag failed. Its shadow collection is still in the local plane's Chroma: `neo-knowledge-base-shadow-1795525042185-…`, with 74,000 rows and a 1.23 GB index. A second run succeeded an hour later. No record on the plane names the leftover. I found it on 2026-12-12 while measuring the store for #133.

## The Problem

The defrag loads a full copy of the Knowledge Base into a shadow collection and then swaps the names. When it stops before the swap, nothing deletes the copy:

1. `rewriteCollectionViaShadowPromotion` only renames it to `…-failed-shadow-…`. Nothing looks for that name afterwards.
2. The rename can fail too, as the leftover's unchanged name shows. The marker file still names the shadow then, but the heal clears that file right after the failure.
3. A failed rollback is worse. The same branch overwrites the marker `live-parked` with `shadow-parked-after-failure`. The heal takes that for harmless and deletes the marker, which was the only record of the name the real Knowledge Base is parked under.

## The Architectural Reality

- **Creator:** `rewriteCollectionViaShadowPromotion` in `ai/scripts/maintenance/defragChromaDB.mjs`, shared by the heal and the manual script.
- **Caller:** `ai/services/memory-core/helpers/defragHeal.mjs`, wired in `ai/daemons/orchestrator/Orchestrator.mjs`. It clears the marker in two places.
- **No cleanup by name:** the Knowledge Base sync keeps shadows with the same name pattern to resume an interrupted rebuild. Only the marker tells the two apart.

Design authority: `VectorService.mjs`, on the same swap in the sync: "a non-promoted shadow is ALWAYS indexed by a marker", because otherwise "the shadow orphans permanently".

## The Fix

1. The function that creates the shadow deletes it when the attempt fails while the canonical collection has its name, and then clears the marker.
2. If that delete fails as well, the marker stays. The next heal deletes the shadow it names, before it measures the free disk.
3. After a failed rollback everything stays, and so does the marker `live-parked`. The heal's existing recovery then restores from the backup bundle.

Decision Record impact: aligned-with adr:0027

## Acceptance Criteria

- [ ] AC-1: An attempt that fails before the swap leaves neither a shadow nor a marker.
- [ ] AC-2: A heal that finds the marker of an earlier attempt deletes the shadow it names, and leaves a shadow of the Knowledge Base sync alone.
- [ ] AC-3: A failed rollback keeps the shadow, the parked original and the marker `live-parked`.

## Out of Scope

- The index files of a deleted collection. Chroma 1.5.9 leaves them on disk: #2316.
- The leftover of 24 November. It goes with the one-time cleanup on #2316, which needs the operator's yes.

## Related

Parent #133 · #2316 · #1432

Live latest-open + closed sweep: latest 20 open, plus open and closed searches (`defrag shadow collection`, `defrag shadow`, `failed-shadow OR abandoned shadow`) at 2026-12-12T11:27Z; no equivalent. #1432 built the heal and names no cleanup of a failed shadow. 151 open (red band): #2316 is the nearest owner, but its remainder waits for a Chroma release, and this part can ship now. No claim in A2A, no prior decision in Memory Core, none in my own assignments.

Retrieval Hint: "defrag heal failed promotion shadow collection abandoned marker cleared live-parked rollback"

Origin Session ID: 5dcbbcd2-a707-480d-b190-c3064b75192c

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-12T11:28:01Z @neo-opus-ada cross-referenced by #2316
- 2026-12-12T11:28:58Z @neo-opus-ada cross-referenced by PR #2328
- 2026-12-12T12:04:07Z @neo-opus-ada cross-referenced by #2331
- 2026-12-12T12:19:34Z @neo-opus-ada cross-referenced by #133

