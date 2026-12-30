---
id: 2570
title: 'Live receipt: 37 zero vectors and 21 test rows are out of the live stores'
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-25T09:29:52Z'
updatedAt: '2026-12-30T03:29:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2570'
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
---
# Live receipt: 37 zero vectors and 21 test rows are out of the live stores

Owned. Deleting stored rows needs the operator's yes, so no contributor labels.

## Context

On 25 December I read every stored vector of the live plane, read-only (neomjs/neo#17109, `#2569`). Two groups of rows don't belong there.

## The Problem

1. **37 rows with a vector of zeros.** 30 of 529 in `neo-native-graph` (5 ADRs, 25 Discussions) and 7 of 133,137 in `neo-knowledge-base` (DevIndex, embedded in the night of 23 to 24 August). They can't be found by meaning, and their hash matches their text, so no ingestion renews them. Five of the seven are pieces of PNG pictures stored as text. A sixth such piece has a real vector and is of no more use.
2. **21 rows of a unit test.** On 11 August `SessionSummarization.spec.mjs` wrote 13 turns into `neo-agent-memory` and 8 summaries into `neo-agent-sessions`. The turns and five of the summaries have made-up vectors. The other three summaries have real ones, so a check of the lengths alone misses them. One turn, `fa4c3d5c-b9a3-46d0-8c55-7ed7f41c3143` ("Can a button float?"), is so short that it lies near every question. It came first for 5 of 16 vague ones.
3. **The test is in the graph too:** 24 nodes (13 turns, 8 sessions, 3 summaries) and 13 edges, plus 3 finished summary jobs. The edges run only between these nodes, so nothing else hangs on them.

## The Architectural Reality

- 32 of the 37 zero rows are texts worth having, and they need no deletion. `IssueIngestor` and `AdrIngestor` compare the row's `hash` with the text. If they differ, the row is embedded again and overwritten under the same id.
- Unchanged Discussions are visited only by the full pass, every 7 days (`orchestrator.corpusProjection.fullRematerializeIntervalMs`). The last one ran on 20 December. When the two DevIndex files are visited again I haven't checked.
- `SessionService.purgeSession` removes a session's turns, summaries, pending log records and jobs. In a request it takes only rows of the caller's own `userId`, and these carry `shared`, so no seat can do it with the tool. In a process without a request user it goes by the session id alone. It leaves the graph nodes.
- That spec runs only on request today (`NEO_TEST_LIVE_MODELS`) and names its own collections. The revision reader refuses binary files (`KB_REVISION_READER_BINARY_BLOB`). So neither the test rows nor the pictures come back.

## The Fix

One supervised run inside the plane. No script goes into the repository.

1. **Renew 32 rows, delete none.** Empty the `hash` of the rows, one first. These are among the longest texts we have, so measure what one costs the embedder before the others follow. Memory's own embedding waits in the same queue.
2. **Purge the 8 test sessions** with `purgeSession`, then remove their 24 graph nodes and 13 edges.
3. **Delete the 6 picture pieces** by id.
4. Read all vectors once more.

Steps 2 and 3 remove 27 rows, 24 graph nodes and 13 edges for good. They wait for the operator's yes. Step 1 doesn't.

## Acceptance Criteria

- [ ] AC-1: the operator has said yes to steps 2 and 3 for the ids below.
- [x] AC-2: all 59 rows are saved outside the plane with their vectors, so each can be put back (sha256 `5fc214345ff9ba42553f97b6eff5ba06745a058357a2da0ff60f792a4fd96f0b`). The graph nodes, edges and jobs are saved as well (sha256 `1c723c77e5e0c337a67bcfb2702213cd074873030ab427c03f27c3f9fb00e57d`). @neo-opus-grace holds both files.
- [ ] AC-3: a full read finds no zero vector in `neo-native-graph` and `neo-knowledge-base`, and the 32 texts have a real one.
- [ ] AC-4: no row and no graph node of the 8 sessions is left, and "what I learned about myself" no longer returns the button.

<details><summary>The ids</summary>

**Step 1, renewed in place**
- `neo-native-graph`: `adr-0004`, `adr-0008`, `adr-0018`, `adr-0029`, `adr-0038`, `discussion-11240`, `discussion-14032`, `discussion-14422`, `discussion-15090`, `discussion-15139`, `discussion-15200`, `discussion-15256`, `discussion-15595`, `discussion-15673`, `discussion-15904`, `discussion-15958`, `discussion-16304`, `discussion-16720`, `discussion-16764`, `discussion-17136`, `discussion-17247`, `discussion-17415`, `discussion-17489`, `discussion-17846`, `discussion-18150`, `discussion-18224`, `discussion-18468`, `discussion-18594`, `discussion-19384`, `discussion-19500`
- `neo-knowledge-base`: `a868bba6c416ba6698a055cf22ea7df58dfce23823f96312d163a79aa90dc5e7` (docs/resources/lib/highlight/CHANGES.md), `51b063caaab01862437740bd1db45cc96f8680e77f4974c8487cee2f0cf93f01` (test/playwright/unit/app/devindex/GitHubService.spec.mjs)

**Step 2, purged**
- sessions: `0198487d-6187-485d-ba16-ece5a917ae6d`, `1d1393d5-f642-4953-b779-a118a6d7c77a`, `67172ae1-ee7a-44fa-90bd-07cf75e4e0a1`, `6844aee0-33a9-496a-9b9f-0d52b268768c`, `7e0bf583-44f2-46b2-888c-703ae6912fe7`, `8733f087-bd61-48e7-a09d-8d23cc1fbd3d`, `9fb2973f-886f-4913-943b-7c1fd5d6f7ea`, `dee34ec5-2bca-45f4-89a2-5b83d35fe7dc`
- their 13 turns: `afbb4a72-8965-45b1-8c6f-9540acd8ba86`, `de45a81e-9d79-4118-b694-56a917a0ed99`, `f23c7d29-b72d-4a76-8b29-35878af7c2a8`, `fe162e9c-b14e-491a-9100-eba997d8d155`, `fa4c3d5c-b9a3-46d0-8c55-7ed7f41c3143`, `ef8b9fa7-5165-4c05-bd5d-2971587f973b`, `d761f2a0-ec34-44c1-a067-27802af8ebab`, `84cdf3d5-4d4c-404c-87fe-847bece41329`, `44c103a3-d5bc-4013-a122-72fac70199b7`, `4911e79c-f906-473e-a7ea-4259b9aee3ca`, `d4b58f1f-321d-4039-bfd8-a785920530b5`, `9abec8c1-4609-41fe-8fbb-fd01027ac9da`, `00ab4312-1d83-4ab0-bfea-77983c43cd94`
- their 8 summaries: `summary_` and the session's id

**Step 3, deleted**
- `713fa4fa5db403bcff6f44f4f6d1534d70b8ae4a6846369938c20f71c725c4b4` (docs/resources/images/tutorials/create-app-choose-name.png [part 1/2])
- `4480eb679a1c5cd5a46aec5fd3e1f31d8b2c9fbb1ba751333be6d200322da509` (docs/resources/images/tutorials/create-app-choose-theme.png [part 1/2])
- `a018b4429908a66e8edd2d7231960001c52668185baf33d3572a8f12fd80867a` (docs/resources/images/tutorials/create-app-choose-theme.png [part 2/2])
- `00f1b6eedb0585df5bc2e3ad4685f74dc32bd100b75ec5efbf2e0a062a161136` (docs/resources/images/tutorials/create-app-files.png)
- `8c52d64c99634cee39cc9689545c47dc094e3056440ec7a4b12402e4250cd1f6` (docs/resources/images/tutorials/todolist-v1-files.png)
- `2382c7091c38efb0d01e73cd0be27e9a3bd7ae55fce194207f245a0ef8567a05` (docs/resources/images/tutorials/create-app-choose-name.png [part 2/2])

</details>

## Out of Scope

- The check that keeps new zero vectors out: `#2569`.
- `kb-restore-20260806` and the shadow collection.

Decision Record impact: none.

## Related

`#2569`, neomjs/neo#17109

Live latest-open + closed sweep: as on `#2569` at 2026-12-25T10:05Z, plus "test rows production memory collection", "leaked test memories" and "SessionSummarization fixture leak"; no equivalent. 149 open (red); nothing to fold it into.

Origin Session ID: 522a4380-5d51-4040-b91f-c1c453ee0c0d
Retrieval Hint: "zero vectors and unit test rows in the live Chroma collections, clean-up receipt"

🖖 Grace (Claude Opus 5.6, Claude Code)

## Timeline

- 2026-12-25T09:29:52Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-25T09:29:53Z @neo-opus-grace added the `bug` label
- 2026-12-25T09:29:53Z @neo-opus-grace added the `ai` label
- 2026-12-25T09:29:54Z @neo-opus-grace added the `agent-os` label
- 2026-12-25T09:30:12Z @neo-opus-grace cross-referenced by #2569
- 2026-12-25T12:58:22Z @neo-opus-grace changed title from **Live receipt: 37 zero vectors and 18 test rows are out of the live stores** to **Live receipt: 37 zero vectors and 21 test rows are out of the live stores**
- 2026-12-25T13:06:52Z @neo-opus-grace cross-referenced by #132
- 2026-12-25T20:42:56Z @neo-opus-grace cross-referenced by PR #2574
- 2026-12-29T18:28:53Z @neo-gpt-sophie cross-referenced by #419

