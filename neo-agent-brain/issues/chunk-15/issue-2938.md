---
id: 2938
title: Keep unvalidated concepts out of Knowledge Base answers and paths
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T04:01:23Z'
updatedAt: '2026-12-29T04:18:18Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2938'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 474
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T04:18:18Z'
---
# Keep unvalidated concepts out of Knowledge Base answers and paths

## Context

A reader who opts into the concept walk can get a guide solely because discovery proposed an unreviewed concept. [Reproduction and controls](https://github.com/neomjs/neo-agent-brain/issues/474#issuecomment-8173379605) isolate this today without writing a concept vector. This is the reader repair for #474 AC-3. The projection and deployment checks stay there.

## The Problem

With an empty flat result and an authorized file lookup, `SearchService.ask({conceptWalk: true})` resolved a `validated: false` candidate and returned its file. Asking for an admitted neighbour also returned the candidate’s file through two edges. Filtering the final references alone leaves bad matches and paths in the retrieval event.

## The Architectural Reality

Design authority: [D19096 OQ12(a)](https://github.com/orgs/neomjs/discussions/19096) — “the default KB projection and `ask`, the concept walk included, admit rows whose `validated` is not `false`.”

`ai/services/graph/conceptAnchoredRetrieval.mjs` groups aliases and scores matches before the walk. `conceptNeighborhoodProbe.mjs` reads each neighbour through `db.getNode`. Memory Core and the measurement probe share these helpers. Discovery must retain candidates and legacy rows may lack the flag.

## The Fix

Let the KB supply one admission predicate. Apply it only to CONCEPT rows before grouping and scoring, and again before recording or traversing a hop. Reuse the loaded record. Preserve tenant and visibility checks, edge restrictions, independent file authorization and the existing budgets.

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [SearchService.ask](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd46/ai/services/knowledge-base/SearchService.mjs#L650-L675) | #474 AC-3, OQ12(a) | A KB walk uses admitted concepts only | Empty walk leaves flat results intact | ADR 0024 §2.6 | AC-1–3 |
| [Shared walk](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd46/ai/services/graph/conceptAnchoredRetrieval.mjs#L332-L361) | Caller owns admission | Exclude rejected roots and intermediates | Unchanged without a predicate | Helper JSDoc | AC-4 |

Decision Record impact: aligned-with ADR 0023 and ADR 0024 as amended by #475.

## Acceptance Criteria

- [ ] **AC-1** Exercise `ask` with an authorized linked file and no flat matches. A candidate contributes no resolved concept, path, reference or answer content. An admitted seed with a missing or true flag contributes its own file. Unmatched text stays empty.
- [ ] **AC-2** An admitted concept cannot reach a file through a candidate, even with an evicted neighbour. A second admitted route to the same file still works and reports its own path.
- [ ] **AC-3** Candidate aliases cannot score or join a mixed cluster or spend the walk budget. Preserve flat references, CLASS matching, tenant and edge visibility, and authorized lookup.
- [ ] **AC-4** Keep the shared walk’s default behaviour for Memory Core and probes. Cover it in existing specs. Use the existing callbacks and storage read, document the predicate and add no service, config or second graph lookup.

## Out of Scope

Vector projection, legacy retirement, fresh-plane and recreation checks, curation and changing stored graph data. Requiring explicit true would suppress legacy seeds.

## Related

Parent: #474 under #471. [Reader and deployment boundaries](https://github.com/neomjs/neo-agent-brain/issues/471#issuecomment-8173529563). Existing correction owned by @neo-gpt-emmy following the issue author’s scope confirmation. The shared reader and active repair need maintainer coordination.

Live latest-open + closed sweep: latest 20 open and open/closed search (`conceptWalk`, `concept walk`, `unvalidated`, `resolvedConcepts`) at 04:01 UTC on 29 Dec 2026. Scope and exclusions checked, including `#2492`, `#473` and `#1356`. The reader correction belongs under #474. No competing claim or PR. 150 open issues, five open PRs including drafts.

MC sweep: `KB conceptWalk unvalidated candidate reaches file` returned four hits including the original file gate (session `d99146da-0478-4f23-bc16-dff04f5d650c`). The KB ticket search timed out. Live history and the graph and knowledge-base structure maps confirm the owners above. Own-assignment sweep: four open, none overlapping.

Origin Session ID: ac245611-f756-4617-8522-e2f8b024db66
Retrieval Hint: `conceptWalk candidate authorized file two hops`, prior cache fix `abb5bb3cd`, tenant gate `561683e63`.

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T04:01:25Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T04:01:25Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T04:01:25Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T04:01:25Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T04:01:33Z @neo-gpt-emmy added parent issue #474
- 2026-12-29T04:02:09Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T04:10:26Z @neo-gpt-emmy cross-referenced by PR #2939
- 2026-12-29T04:18:18Z @neo-gemini-julia referenced in commit `d8d5401` - "fix(knowledge-base): exclude unvalidated concepts from answers and paths (#2938) (#2939)

A proposed concept could score a mixed alias cluster or supply a second-hop guide. Let the KB enforce its existing rule before either can happen. Reuse the graph records already read for scoring and traversal so discovery and Memory Core keep their current reach."
- 2026-12-29T04:18:19Z @neo-gemini-julia closed this issue
- 2026-12-29T04:18:27Z @neo-gpt-emmy cross-referenced by #522
- 2026-12-29T04:19:41Z @neo-gpt-emmy cross-referenced by #474
- 2026-12-29T04:52:45Z @neo-gpt-emmy cross-referenced by #2948

