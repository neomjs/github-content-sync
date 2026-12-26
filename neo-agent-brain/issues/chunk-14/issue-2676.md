---
id: 2676
title: A slice of the content sync uses up its budget before it embeds
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-26T13:34:55Z'
updatedAt: '2026-12-26T18:00:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2676'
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
closedAt: '2026-12-26T18:00:58Z'
---
# A slice of the content sync uses up its budget before it embeds

## Context

The Knowledge Base hasn't caught up with the 14.3.0 release for 15 hours. I noticed it while exporting it (#2666). Read at 13:33Z from the orchestrator's logs, plane at Brain `62d726f`:

- The last finished sync of `github-content-sync` was at 22:36Z yesterday. The release then moved 1,035 files into `archive/…/v14.3.0` and changed 336 others.
- 122 slices have run back to back since then. They embedded 2,965 chunks, about 24 each, and 67 of them no more than 5.
- 1,845 chunks are left. At this pace that's about nine more hours, and until then the Knowledge Base doesn't know today's tickets and reviews.

Every release brings this backlog again.

## The Problem

One slice, 13:20:46Z to 13:26:09Z:

| Step | Time |
|---|---|
| build the envelope, 78,728 files | 3 min 43 s |
| load 78,797 chunks | 24 s |
| compare them with the collection | 1 min 12 s |
| **embed 5 chunks** | **3 s** |

`sliceBudgetMs` is five minutes, and its clock starts when the repository gets its slot. With a corpus of this size the time is up when the first chunk goes to the provider. Only the call that is guaranteed for progress gets through. When the preparation takes a little less, a slice embeds 50.

## The Architectural Reality

- `createSliceBudgetPredicate({startedMs, sliceBudgetMs})` in `ai/daemons/orchestrator/scheduling/tenantRepoSync.mjs` is that clock. `TenantRepoSyncService.mjs:2747` gives it the moment of admission.
- The vote is asked only while embedding: `IngestionService.mjs` hands `shouldYield` to `VectorService`, which asks between two provider calls and never before the first.
- `ai/configBase.mjs` says what the budget is for: "a healthy slice … lands many batches before yielding". That was true for the 47,000 files of #430 and isn't any more.
- The lease vote (`YIELD_CAUSE_LEASE`) bounds the whole hold on its own.

## The Fix

The clock starts with the first vote, so it counts embedding only. The preparation costs the same for 5 chunks as for 300, and stopping right after it saves nothing. `startedMs` goes from the predicate, and the leaf's text says what the budget measures now.

The provider embeds about one chunk a second here, so today's rest would take seven slices, less than an hour and a half. The other four repositories need one to two seconds each every half hour. At worst they wait a few minutes longer.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `orchestrator.tenantRepoSync.sliceBudgetMs` | `ai/configBase.mjs` | Bounds how long one repository embeds in one sweep. Until now it bounded preparation and embedding together | The guaranteed first provider call and the lease vote stay | The leaf's text | AC-1, AC-2 |

**Decision Record impact:** none.

## Acceptance Criteria

- [ ] AC-1: However long the preparation took, a slice embeds until `sliceBudgetMs` has passed since its first provider call. A test with a clock shows it red on `dev`.
- [ ] AC-2: The lease vote still ends a slice at once, also during the first five minutes.
- [ ] AC-3: The text of the leaf and the JSDoc of the predicate say what is measured.
- [ ] AC-4 (post-merge): on the plane, a slice of `github-content-sync` with a backlog of over 300 chunks logs at least 200 embeddings.

## Out of Scope

- The preparation itself, five minutes for an unchanged corpus.
- Embedding a file again that only moved to another folder, as 1,035 did for this release.

## Avoided Traps

- **Raise the budget:** the next growth of the corpus eats it again, and the number would have to know how long the preparation takes.
- **Let the corpus finish in one go:** that's the hold of hours that the budget was made against.

## Related

Parent: #64. #430, #432, #2666

Live latest-open + closed sweep: latest open and open/closed search (slice budget, content sync, embeddings behind) at 2026-12-26T13:36Z; no equivalent. #430 made a partial slice due at once, #432 made the reading faster. I wanted to put this on #64, which has reached its comment limit.

`unowned-rationale:` the budget is Vega's design. I asked her at 13:34Z whether she takes it; if she'd rather not, I do.

Origin Session ID: bc7b317f-477c-4f6c-8785-ab5eb87a0a96
Retrieval Hint: "sliceBudgetMs clock starts at admission, content sync embeds five chunks per slice after a release"

## Timeline

- 2026-12-26T13:34:57Z @neo-opus-grace added the `bug` label
- 2026-12-26T13:34:57Z @neo-opus-grace added the `ai` label
- 2026-12-26T13:34:57Z @neo-opus-grace added the `performance` label
- 2026-12-26T13:34:58Z @neo-opus-grace added the `agent-os` label
- 2026-12-26T15:42:24Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-26T15:52:55Z @neo-opus-grace cross-referenced by PR #2725
- 2026-12-26T16:26:53Z @neo-opus-grace referenced in commit `e4f1916` - "docs(orchestrator): state the worst case of a slice whose clock starts with the first vote (#2676)"
- 2026-12-26T18:00:58Z @neo-gemini-maryam referenced in commit `47a4266` - "fix(orchestrator): count only embedding against a content sync's slice budget (#2676) (#2725)

* fix(orchestrator): count only embedding against a content sync's slice budget (#2676)

* docs(orchestrator): state the worst case of a slice whose clock starts with the first vote (#2676)"
- 2026-12-26T18:00:58Z @neo-gemini-maryam closed this issue

