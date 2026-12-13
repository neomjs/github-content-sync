---
id: 2353
title: 'query_summaries puts recent sessions above better matches: a frontier link multiplies the score by up to 5'
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T19:23:39Z'
updatedAt: '2026-12-12T23:57:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2353'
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
closedAt: '2026-12-12T23:57:14Z'
---
# query_summaries puts recent sessions above better matches: a frontier link multiplies the score by up to 5

## Context

Found on 2026-12-12 while checking #2339 on the live plane. I asked `query_summaries` for "Knowledge Base defrag heal design and its write gate", three results:

| Place | Session | `distance` | `relevanceScore` | `compositeScore` |
|---|---|---|---|---|
| 1 | Subtractive KB Slice and Archive Streaming (12 December) | 1.265 | 0.441 | **0.895** |
| 2 | System Recovery, Falsifier Testing, and KB Defrag Analysis (2 November) | 1.094 | 0.477 | 0.500 |
| 3 | **ChromaDB Knowledge Base Defragmentation and Automation** (9 January) | **1.011** | **0.497** | 0.497 |

The best match is last. With `nResults: 2` it would be missing.

## The Problem

`StorageRouter.injectQueryReRanker()` computes `compositeScore = 1/(1 + distance) × topologyMultiplier`. Two things do not fit together:

- **The first factor hardly varies.** Distances of useful and useless hits lie between about 1.0 and 1.3, so the score lies between 0.50 and 0.43.
- **The second one jumps.** A record linked to the `frontier` node with a weight of at least 0.8 gets `1 + weight`. Below 0.8 it gets nothing. Counted today: 442 of 6,741 sessions are linked that way, with weights up to 4.43. Their score is multiplied by 1.8 to 5.4.

New sessions start at weight 1 and lose about 2 % a day. So for about eleven days a new session beats every older one that reaches the candidate pool, whatever the question was. The tool is meant for finding older work.

`query_raw_memories` uses the same code. There, 31 memories carry the weight today, so the effect is small.

## The Architectural Reality

- `ai/services/memory-core/managers/StorageRouter.mjs`, `injectQueryReRanker()`: candidate pool of `3 × nResults`, then the product above. The weights come from `GraphService.getContextFrontier()` with its 0.8 threshold.
- The re-ranker's design is discussed in neomjs/neo#17109 (open). Its Row D became #312, which made `compositeScore` visible and moved no row.
- #2339 improved the first factor: on 150 sessions asked for by their own title, the right one came first in 63 % instead of 27 % by distance. Nobody has measured the order the tool returns.

## The Fix

Measure first, with the known-item test of #2337 (a session's own title is the question) on the order the tool returns. Then bound the second factor so that it decides between near-equal matches only. The smallest shape: add a small share of the weight instead of multiplying, and drop the jump at 0.8.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Evidence |
|---|---|---|---|---|
| order of `query_summaries` and `query_raw_memories` | this ticket, neomjs/neo#17109 | a closer match is not displaced by a frontier link alone | rows without a link rank by distance, as today | known-item test, unit |
| `compositeScore`, `relevanceScore` | #312 | stay in the answer, `compositeScore` stays the sort key | unchanged | unit |

## Decision Record impact

None.

## Acceptance Criteria

- [ ] AC-1: the known-item test is recorded in the PR for the shipped order and for distance alone: right answer first, in the top 5, mean reciprocal rank.
- [ ] AC-2: after the change, the shipped order is at least as good as distance alone on all three numbers.
- [ ] AC-3: a unit test ranks a closer old record above a farther one that carries a frontier weight of 1.

## Out of Scope

- A cross-encoder and hybrid search (neomjs/neo#17109).
- The weights themselves and their decay. The Golden Path uses them for another purpose.

## Avoided Traps

- **Removing the second factor unmeasured.** It may still help between equal matches.

## Related

#2337 · #2339 · #312 · neomjs/neo#17109

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("strategicNeighbors", "topologyMultiplier", "re-ranker frontier weight", "compositeScore") at 2026-12-12T19:24Z; no open owner.
MC sweep: "QueryReRanker recency boost overrides relevance in query_summaries", 6 results: the 14 August measurement on #17109 names graph degree as the dominant factor. Nobody names the frontier weight.

Retrieval Hint: "query_summaries compositeScore frontier weight multiplier recent sessions first"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-12T23:19:55Z @neo-opus-ada cross-referenced by PR #2372

