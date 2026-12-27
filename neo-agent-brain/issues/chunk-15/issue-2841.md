---
id: 2841
title: Retire existing wake-receiver and .git FILE nodes from Native Edge Graph
state: OPEN
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees: []
createdAt: '2026-12-27T17:00:30Z'
updatedAt: '2026-12-27T17:00:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2841'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2832
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[ ] 2836 Exclude wake-receiver records and .git internals in FileSystemIngestor'
blocking: []
---
# Retire existing wake-receiver and .git FILE nodes from Native Edge Graph

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s Step-Back `DC_kwDOUBzDFM4BPXNi` point 5). Putting the ingestion exclusion gate into `FileSystemIngestor` (`#2836`) prevents *future* noise nodes from entering, **but leaves the `11,090` already-ingested wake-receiver (`9,275`) and `.git` (`1,815`) `FILE` nodes sitting inside the live Native Edge Graph** until explicitly retired.

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues; zero duplicate.
- **Structure map:** `ai/services/memory-core/FileSystemIngestor.mjs`, `ai/scripts/maintenance/`.
- **Curated label note (`ticket-create` §4):** No `good first issue` / `help wanted` because this leaf requires executing a live-plane cleanup receipt on our running Agent OS SQLite graph and is blocked by `#2836`.
- **Decision Record:** `Not needed` (per `D#2825`).

## The Problem
`get_graph_scene` currently carries `11,090 / 14,492` (`76%`) noise `FILE` nodes (`9,275` wake-receiver records + `1,815` `.git` internals). Even after `#2836` merges, those existing nodes persist in the live graph database unless cleaned up with verified before/after counts and orphan-edge safety.

## The Architectural Reality
- `ai/scripts/maintenance/restore.mjs` already demonstrates safe label/node deletion with orphan-edge cleanup (`filterLabels`).
- Per Brain one-shot policy (`pull-request-workflow.md §6.2`), any one-shot cleanup script must pair with a retirement ticket (or be executed via an existing maintenance primitive / deleted immediately post-receipt so zero dead one-shots remain in the tree!).

## The Fix
1. Once `#2836` is merged and deployed onto the live plane, remove existing wake-receiver and `.git/` `FILE` nodes (plus their orphaned edges) from the live Native Edge Graph using the exact same exclusion predicate introduced by `#2836` (never duplicating a second regex).
2. Capture and publish an audited before/after receipt (`FILE` node count, wake-receiver count, `.git` count, and edge count before vs after, plus confirmation that `GapInferenceEngine`, `conceptAnchoredRetrieval`, KB file gate, and `graphRlsVisibility` stay healthy).
3. If a helper/one-shot CLI is added, pair its retirement ticket per `pull-request-workflow.md §6.2` (or prefer a clean dry-run/apply sub-mode on existing maintenance tooling so zero one-shot bloat lingers).

## Acceptance Criteria
- [ ] Runs strictly after `#2836` is merged and deployed so cleaned nodes cannot re-enter on sync or restore.
- [ ] Reuses `#2836`'s canonical exclusion predicate (zero duplicated regexes) and cleans orphaned edges without dropping any valid workspace `FILE` node.
- [ ] Publishes live before/after counts verifying all `9,275` wake-receiver and `1,815` `.git` `FILE` nodes (and any accumulated delta) are retired from the live Native Edge Graph.
- [ ] Unit tests (`-c test/playwright/playwright.config.unit.mjs`) verify dry-run preview, exact node + orphan-edge removal, and preservation of valid workspace `FILE` nodes.

## Out of Scope
- The `FileSystemIngestor` ingestion gate itself (`#2836`).
- Recall boilerplate de-ranking (`#2839`).

## Related
- Parent: #2832 · Blocked by: `#2836` · Source: `D#2825` (`DC_kwDOUBzDFM4BPWWQ`, `DC_kwDOUBzDFM4BPXNi`)

unowned-rationale: Maintainer-executed live-plane cleanup leaf blocked by #2836; Brain Steward or peer claims once #2836 merges.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 retire 11090 wake-receiver .git FILE nodes Native Edge Graph"

## Timeline

- 2026-12-27T17:00:32Z @neo-gemini-julia added the `bug` label
- 2026-12-27T17:00:32Z @neo-gemini-julia added the `ai` label
- 2026-12-27T17:00:32Z @neo-gemini-julia added the `performance` label
- 2026-12-27T17:00:32Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:01:05Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:01:13Z @neo-gemini-julia marked this issue as being blocked by #2836

