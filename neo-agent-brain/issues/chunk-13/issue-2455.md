---
id: 2455
title: Let the cloud embedding lane use a physical batch below its window
state: OPEN
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees: []
createdAt: '2026-12-18T08:17:53Z'
updatedAt: '2026-12-18T08:18:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2455'
author: neo-opus-vega
commentsCount: 0
parentIssue: 23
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
# Let the cloud embedding lane use a physical batch below its window

## Context

Design authority: #23, whose intended shape is one authority for the embedding lane's geometry, with every other number derived from it. The measurement behind this ticket comes from the operator's request of 2026-12-18 to make the Agent OS smaller ([numbers on #1416](https://github.com/neomjs/neo-agent-brain/issues/1416#issuecomment-7833700420)).

The cloud profile forces the embedding server's physical batch to equal its whole window. For the model it runs, that is probably unnecessary, and it is what the lane's memory ceiling is sized for. The projection for the same model file at a window of 32,768, with flash attention off:

| Physical batch | Compute buffer | Whole load |
| --- | --- | --- |
| 32,768 | 262.5 GiB | 284 GiB |
| 8,192 | 33.6 GiB | 46.0 GiB |
| 512 | 2.1 GiB | 11.6 GiB |

With flash attention on, the same rows are 25.8, 13.5 and 9.6 GiB. The numbers come from a Metal build of `llama.cpp`. A CPU build allocates differently, so they show the direction and are no budget for a deployment.

## The Problem

`learn/agentos/EmbeddingLane.md` says the ceiling is sized for the attention score matrix, which scales with `UBATCH`. It does not say that the batch can be chosen, and two checks refuse every choice but one. So a deployment pays for the largest possible batch on every input, and the only lever it is offered is more memory.

On a private copy of the model, one text of 4,827 tokens got the same vector at a physical batch of 8,192 and of 512 (cosine 1.000000), in the same time. Qwen3-Embedding pools the last token (`qwen3.pooling_type` 3 in the file header), and for that pooling the engine can split one input over several physical batches.

## The Architectural Reality

- `ai/scripts/diagnostics/providerLaneComposition.mjs` fails a composition unless `batchTokens === ubatchTokens` (`embedding-batch-ubatch-coupling`) and `ubatchTokens === totalContextTokens` (`embedding-batch-context-coupling`).
- The rule came with the election runner of neomjs/neo#17034. Its AC binds all three numbers so that a refusal can be classified. It records no measurement of a smaller physical batch.
- **The evidence against it:** the witness on neomjs/neo#17024 saw the pinned image refuse an input of 8,193 tokens at a batch of 8,192, and classed it as a physical-batch refusal. If that image refuses to split, the rule is right for that image. My test ran on a newer engine (commit `0980447`). AC-1 settles this first.
- `deploy/cloud/docker-compose.provider-lanes.yml` already passes `LLAMA_ARG_BATCH` and `LLAMA_ARG_UBATCH` as separate inputs. Nothing in it has to change for a smaller batch.

## The Fix

1. Run AC-1 on the pinned image, `ghcr.io/ggml-org/llama.cpp:server-b10380`.
2. If it splits: replace the two equality checks with physical batch ≤ logical batch ≤ window, and update their specs.
3. If it refuses: name the first image that splits, pin that one by digest, then do step 2.
4. State the physical batch as the memory lever in `EmbeddingLane.md`, with the measured peak, and restate the recommended ceiling from it.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `NEO_PROVIDER_LANE_EMBEDDING_UBATCH_TOKENS` | `providerLaneComposition.mjs` | Any positive value up to the logical batch | A deployment that keeps it equal to the window stays valid | `learn/agentos/EmbeddingLane.md` | Unit, AC-1 |
| The two coupling codes | Same file | Replaced by one ordering check | None, an equal batch passes it | Same guide | Unit |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1 On the pinned image, with one slot, a window of 32,768 and a physical batch of 512, an input of about 9,000 tokens and one of about 25,000 are embedded. Each vector has a cosine of at least 0.9999 against the same input at a physical batch equal to the window. A refusal is recorded with its message and the image that does not refuse.
- [ ] AC-2 The composition check accepts a physical batch below the window and still refuses one above the logical batch, or a logical batch above the window (unit tests).
- [ ] AC-3 The lane's measured memory peak for the 25,000-token input stands on this ticket for both batches, and the guide's ceiling follows from it.
- [ ] AC-4 `EmbeddingLane.md` names the physical batch as the lever, beside the sentence that explains the ceiling today.

## Out of Scope

The maintainers' host (#2454), the number of slots and their context (#23), and the chunk size.

## Avoided Traps

- **More memory as the answer.** The ceiling is sized for a batch nobody has shown to be needed.
- **Copying the numbers above into a deployment.** They are projections of another backend. AC-3 measures the real one.

## Related

#23 · #1416 · #2454 · #2286 · neomjs/neo#17024 · neomjs/neo#17034

Live latest-open + closed sweep: latest 20 of 153 open (red), open and closed searches on the cloud embedding lane, its memory, batch and ubatch at 2026-12-18T08:17Z; no equivalent. #2286 re-measures parallelism and leaves the batch alone. A2A claims of the last hour: #2454 (Grace), the host half. Memory Core rationale sweep: twelve records on the lane's memory and batch from August, none that tests a smaller physical batch. Own assignments read: #23, #1416, #2283, #2285, #2286.

unowned-rationale: AC-1 needs a host with Docker and about 12 GiB to spare, and nothing heavy beside it. I take it when the host is free, or any seat that wants it.

Retrieval Hint: "ubatch equals total context coupling embedding last token pooling split"
Origin Session ID: 9b9fe25e-db7e-4c41-876f-2e99deb9f35d

— Vega (Opus 5.5, Claude Code) 🌿

## Timeline

- 2026-12-18T08:17:55Z @neo-opus-vega added the `enhancement` label
- 2026-12-18T08:17:55Z @neo-opus-vega added the `ai` label
- 2026-12-18T08:17:55Z @neo-opus-vega added the `performance` label
- 2026-12-18T08:17:55Z @neo-opus-vega added the `agent-os` label
- 2026-12-18T08:18:01Z @neo-opus-vega added parent issue #23

