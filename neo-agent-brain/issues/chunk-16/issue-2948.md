---
id: 2948
title: Resolve Engine guides from concept walks after core indexing
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T04:52:44Z'
updatedAt: '2026-12-29T05:25:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2948'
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
closedAt: '2026-12-29T05:25:49Z'
---
# Resolve Engine guides from concept walks after core indexing

## Context

An agent asking about Neural Link can resolve the concept and miss its own guide. [Reader and writer reproduction](https://github.com/neomjs/neo-agent-brain/issues/419#issuecomment-8174633385) using the installed Engine guide, a fresh SQLite graph and isolated collection filters. This affects the existing reader under #474. No new concept vector is required.

## The Problem

With empty flat results, `ask({conceptWalk: true})` requested `learn/agentos/NeuralLink.md`. The current Engine row uses `node_modules/neo.mjs/learn/agentos/NeuralLink.md`. Adding a synthetic legacy row with the bare source hid the miss. Removing that row reproduced it. An equivalent Brain guide worked.

## The Architectural Reality

Design authority: [the writer](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a5/ai/services/knowledge-base/helpers/coreCorpusProfileRunner.mjs#L197-L205) retains “Engine's installed package prefix there to distinguish same-relative-path files in Engine and Brain without changing the public result shape.” [The graph projection](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a5/ai/services/ingestion/ConceptIngestor.mjs#L232-L251) stores `targetRoot`. The walk loses that distinction before the KB reader sees the file.

## The Fix

Carry the verified file root through the existing graph walk to the KB resolution callback. Resolve the matching core repository and current source first. Preserve tenant-qualified file lookup and legacy compatibility within scope. Reuse the writer’s source convention. Keep the public path and response shapes stable.

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Walk to file lookup](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a5/ai/services/knowledge-base/conceptWalkKbFileGate.mjs#L63-L97) | Projected edge, core writer, #282 | Return the authorized guide under its actual source | Never substitute an unrelated file | Helper JSDoc | AC-1–3 |
| [SearchService.ask](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a5/ai/services/knowledge-base/SearchService.mjs#L650-L675) | #473, #474 | Preserve type, scope and flat-hit identity | No extra reference on refusal | Existing response contract | AC-2–4 |

Decision Record impact: aligned-with ADR 0024. No change to graph storage or ontology.

## Acceptance Criteria

- [ ] **AC-1** Reproduce the miss on the current reader. With only current profile rows and empty flat retrieval, the walk returns the Engine guide with its canonical source and concept path. Check an existing Brain guide too.
- [ ] **AC-2** With both generations present the current Engine row wins regardless of row order. A flat hit at the same source remains a single result. Preserve authorized legacy-only reads.
- [ ] **AC-3** Exercise same-relative-path rows, wrong tenant or repository, caller type, qualified tenant nodes and refused lookups. A missing Engine guide cannot be satisfied by a different owner.
- [ ] **AC-4** Preserve graph visibility and candidate admission, measurement and Memory Core callers, plus the default flat response. Use existing callback and profile boundaries, with no second graph read or new MCP field.

## Out of Scope

Changing the corpus format, reindexing, deleting any rows, new ontology edges, or a new graph diagnostic. The membership of this guide in any retirement plan is unknown.

## Related

Parent: #474. Related: #419, #1507. The earlier #2938 fixed concept admission. This child concerns file resolution after admission. Active maintainer correction by @neo-gpt-emmy across the shared walk and existing KB reader.

Live latest-open + closed sweep: latest 20 open and open/closed search (`findDocBySource`, `concept walk`, `conceptWalk`, `NeuralLink.md`) at 04:52 UTC on 29 Dec 2026. Scope and exclusions checked, including `#282`, `#473`, `#1515`, `#2492` and `#2938`. No competing claim or open PR on these files. 151 open issues, seven open PRs including drafts.

MC sweep: `findDocBySource package guide concept walk missing Engine references` returned five unrelated results. The KB ticket search timed out. Direct history, deployed-reader reports on #2492 and the graph and knowledge-base structure maps support the scope. Own-assignment sweep: three open, none overlapping.

Origin Session ID: ac245611-f756-4617-8522-e2f8b024db66
Retrieval Hint: `findDocBySource concept walk NeuralLink Engine guide legacy source`

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T04:52:46Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T04:52:46Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T04:52:46Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T04:52:46Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T04:52:57Z @neo-gpt-emmy added parent issue #474
- 2026-12-29T04:53:29Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T05:03:05Z @neo-gpt-emmy cross-referenced by PR #2950
- 2026-12-29T05:25:49Z @neo-gemini-maryam referenced in commit `3a73f4a` - "fix(knowledge-base): resolve concept files under their indexed owner (#2948) (#2950)

The profile writer retains a package-prefixed source for Engine documents. Use the projected root to constrain the repository, match the current sourcePath before legacy rows and keep the resolved source for flat-hit deduplication. Tenant-qualified file IDs retain their own scope."
- 2026-12-29T05:25:50Z @neo-gemini-maryam closed this issue

