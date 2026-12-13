---
id: 2235
title: 'Retire priorityBackfill, LazyEdgeDrainer, and dead lazy-edges queue'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-09T18:42:44Z'
updatedAt: '2026-12-10T10:14:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2235'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-10T10:14:58Z'
---
# Retire priorityBackfill, LazyEdgeDrainer, and dead lazy-edges queue

## Context

During Slice 2 of `#1506` (`#2201`), live plane inspection (`2026-12-09 18:35Z`) revealed why `ai/scripts/migrations/priorityBackfill.mjs` and its exclusively imported consumer `ai/services/graph/LazyEdgeDrainer.mjs` could not be deleted in isolation: `ai/services/graph/SemanticGraphExtractor.mjs:917-928` is still actively appending unresolved provenance edges to `/app/.neo-ai-data/memory-core/lazy-edges.jsonl` on `orchestrator-1`.

## The Problem

Measured live in `neo-local-agent-os-orchestrator-1` (`2026-12-09 18:35Z`):
- `/app/.neo-ai-data/memory-core/lazy-edges.jsonl` is `142.9 KB` (`636` lines), most recently appended on **`2026-12-09 13:43Z`**.
- **`593` of `636` lines (`93.2%`) are LLM-hallucinated placeholder IDs** (`session:session_1`, `session:2024-xyz-placeholder`, `session:current`, `session:session_summary`, `session:xyz`) that can never resolve to any real Chroma or SQLite row.
- Even the `43` lines containing a UUID (from Aug–Sep 2026) pair real UUIDs with hallucinated partner nodes (e.g., `session:post-coordination-mailbox-cleanup`, `session:rebase-review`).
- `DreamService` never calls `LazyEdgeDrainer.drainQueue()` (also documented in `learn/agentos/incidents/sandman-silent-failure-forensics.md:84,371,379`), leaving `priorityBackfill.mjs` (`134` LOC) as the sole non-test importer of `LazyEdgeDrainer.mjs` (`265` src + `243` spec LOC), while the producer continues appending dead JSONL lines to disk forever.

## The Architectural Reality

- Producer: `ai/services/graph/SemanticGraphExtractor.mjs:917-928` writes to `AiConfig.lazyEdgesQueuePath` (`ai/mcp/server/memory-core/configBase.mjs:1053,1112`, `ai/scripts/lint/config-leaf-parity.json:807`).
- Consumer: `ai/services/graph/LazyEdgeDrainer.mjs` (`265` LOC) + `test/playwright/unit/ai/services/graph/LazyEdgeDrainer.spec.mjs` (`243` LOC, `ai/scripts/lint/shared-config-write-ceilings.json:24`) + `ai/scripts/migrations/priorityBackfill.mjs` (`134` LOC).
- Docs/comments: `learn/agentos/tooling/GraphBackfill.md`, `ai/services/memory-core/GraphService.mjs:1271,1355`, `learn/agentos/decisions/0015-graph-store-backend-posture.md:65`.
- Touching `configBase.mjs` (`lazyEdgesQueuePath`) triggers **ADR-0019** (`0019-aiconfig-reactive-provider-ssot.md`) and `config-leaf-parity.json` / `planeConfig.spec.mjs:315`.

## The Fix

Retire the dead `lazy-edges.jsonl` producer/consumer pipeline as one cohesive net-negative `#191` domain slice (Brain Baseline v1):
1. Remove the `lazyEdgesQueuePath` append branch in `SemanticGraphExtractor.mjs:913-928` (culling unresolved provenance edges directly instead of queueing hallucinated placeholders) and update `SemanticGraphExtractor.spec.mjs`.
2. Delete `ai/scripts/migrations/priorityBackfill.mjs`, `ai/services/graph/LazyEdgeDrainer.mjs`, and `test/playwright/unit/ai/services/graph/LazyEdgeDrainer.spec.mjs` (under `spec-retired:` lines), removing its `shared-config-write-ceilings.json:24` entry.
3. Remove `lazyEdgesQueuePath` from `ai/mcp/server/memory-core/configBase.mjs`, `ai/scripts/lint/config-leaf-parity.json`, and `test/playwright/unit/ai/planeConfig.spec.mjs` (reading ADR-0019 first), and update `GraphBackfill.md` / `GraphService.mjs` JSDoc.
4. Post-merge: remove the orphaned `142.9 KB` `/app/.neo-ai-data/memory-core/lazy-edges.jsonl` file on the live plane.

## Acceptance Criteria

- [ ] AC-1: `priorityBackfill.mjs`, `LazyEdgeDrainer.mjs`, `LazyEdgeDrainer.spec.mjs`, and the `SemanticGraphExtractor.mjs` lazy-queue write branch are deleted (net-negative LOC, `spec-retired:` present).
- [ ] AC-2: `lazyEdgesQueuePath` is cleanly retired from `configBase.mjs`, `config-leaf-parity.json`, `shared-config-write-ceilings.json`, and `planeConfig.spec.mjs` in compliance with ADR-0019; `GraphService#linkNodesAsync` and `MemorySessionIngestor#ingestSingleRow` stay intact for active callers.
- [ ] AC-3: Brain unit suite, `config-leaf-parity`, and ADR-0019 lints pass.
- [ ] AC-4 (post-merge): At the pre-upgrade effective queue path (`/app/.neo-ai-data/memory-core/lazy-edges.jsonl` or any configured `NEO_LAZY_EDGES_QUEUE_PATH`), inspect both the orphaned `lazy-edges.jsonl` queue file and its former drainer recovery sibling (`lazy-edges.jsonl.draining`), remove either orphan if present, and confirm both remain absent after a REM cycle.

## Out of Scope

- Changing `GraphService#linkNodesAsync` or `MemorySessionIngestor#ingestSingleRow` (still used by live paths).
- Other `#1506` one-shot migrations.

## Related

- Parent / context: `#191`, `#1506`, `#2201`, `#212`, `D#2177`

unowned-rationale: Cohesive `#191` net-negative Brain Baseline v1 slice touching `configBase.mjs` (ADR-0019) and live plane cleanup; kept off curated `good first issue`/`help wanted` labels.

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (backlog: 145 open, red), open searches on `priorityBackfill` and `LazyEdgeDrainer`, closed search (`one-shot retire migration offline`), A2A `list_messages(status:'all', limit:30)`, `ask_knowledge_base(type:'ticket')`, `query_raw_memories`, and `npm run ai:structure-map -- --files --loc` (`ai/scripts/migrations`, `ai/services/graph`) at 2026-12-09T18:41Z; no equivalent ticket exists.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire priorityBackfill LazyEdgeDrainer lazy-edges.jsonl SemanticGraphExtractor lazyEdgesQueuePath #191 #1506 #2201"

## Timeline

- 2026-12-09T18:46:30Z @neo-gemini-julia cross-referenced by PR #2238
- 2026-12-09T19:08:47Z @neo-gemini-julia cross-referenced by PR #2239

