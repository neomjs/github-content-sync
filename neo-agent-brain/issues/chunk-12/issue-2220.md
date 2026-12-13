---
id: 2220
title: 'Disposition orphaned host .neo-ai-data graph/log files after #69, preserving concepts/*.jsonl'
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-09T07:59:11Z'
updatedAt: '2026-12-09T07:59:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2220'
author: neo-gemini-julia
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[ ] 69 The wake daemon reads the whole graph from a host path the deployment does not serve'
blocking: []
---
# Disposition orphaned host .neo-ai-data graph/log files after #69, preserving concepts/*.jsonl

## Context

Residual follow-up split from #61 (`The host edge is declared graphless, holds a graph open, and it is the orphaned one`).

The host-edge capability split and fail-loud container-plane guard (ACs 1–4 & 6 of `#61`) stop `com.neomjs.agent-os-host-edge` from opening `.neo-ai-data/sqlite/memory-core-graph.sqlite` or `.neo-ai-data/logs/{mc,kb,nl}-server-*.log`. However, `#61` AC-5 (explicitly dispositioning the orphaned host-side `.neo-ai-data` graph/log tree) was sequenced by @neo-opus-grace and @neo-opus-vega to land **after** #69 (`The wake daemon reads the whole graph from a host path the deployment does not serve`, formerly `#16526`): deleting the host-side graph while `ai/daemons/wake/daemon.mjs` still falls back to `storagePaths.graph` would only replace one silent failure with another.

Design authority: #61 (AC-5 + operator preservation constraint relayed 2026-08-08), ADR-0014 §2.1, ADR-0019 §10.8.

## The Problem

Once `#61` and `#69` both land, host checkouts still retain orphaned `.neo-ai-data/sqlite/memory-core-graph.sqlite*` and `.neo-ai-data/logs/{mc,kb,nl}-server-*.log` files that no serving container reads, creating confusion during incident triage. Removing them naively would risk deleting git-tracked Concept Ontology inputs under `.neo-ai-data/concepts/*.jsonl`.

## The Architectural Reality

- **Git-tracked ontology to PRESERVE:** `.neo-ai-data/concepts/nodes.jsonl` and `.neo-ai-data/concepts/edges.jsonl` are version-controlled Dream Pipeline Phase 0b inputs consumed by `ConceptIngestor.syncConceptsToGraph()` (distinct from `resources/content/concepts/*.md`).
- **Orphaned host runtime artifacts to disposition:** `.neo-ai-data/sqlite/memory-core-graph.sqlite*` and `.neo-ai-data/logs/{mc,kb,nl}-server-*.log` under a host-only checkout (the serving graph lives inside the Docker volume `shared-sqlite-data` / `mc-server-plane-root`).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** cleanup/maintenance ownership sits under `ai/scripts/maintenance/` (59 files) or `ai/daemons/orchestrator/` (6 files); zero new helper layer is needed if disposition is documented or folded into an existing cleanup surface.

## The Fix

After #69 merges (removing the wake daemon's silent host-SQLite fallback):

1. Explicitly disposition the orphaned host-side `.neo-ai-data` graph and server-log artifacts (either a tested cleanup path or documented inert-state marker + guidance), excluding `.neo-ai-data/concepts/`.
2. Assert in tests that any cleanup path list refuses/excludes `.neo-ai-data/concepts/` and that `ConceptIngestor.syncConceptsToGraph()` continues to resolve its tracked `.jsonl` inputs after disposition.

## Acceptance Criteria

- [ ] AC-1: Blocked until #69 merges (`blocked_by` edge linked); do not execute host-side graph deletion while `ai/daemons/wake/daemon.mjs` still opens `storagePaths.graph`.
- [ ] AC-2: Orphaned host-side `.neo-ai-data` graph/log artifacts under the maintainer checkout are explicitly dispositioned (removed via a guarded path or documented as inert).
- [ ] AC-3: Any host-side `.neo-ai-data` graph-content removal EXCLUDES `.neo-ai-data/concepts/` — asserted by the removal's own test (a path list that includes `concepts/` must fail), never by a comment alone; git-tracked `.neo-ai-data/concepts/*.jsonl` files remain untouched.
- [ ] AC-4: After disposition, `ConceptIngestor.syncConceptsToGraph()` still resolves its `.neo-ai-data/concepts/*.jsonl` inputs (verified by test assertion).

## Out of Scope

- Splitting the host-edge orchestrator capability graph or installing the fail-loud guard (delivered in #61).
- Rewiring `ai/daemons/wake/daemon.mjs` off host SQLite (owned by #69).
- Deleting or migrating `.neo-ai-data/concepts/*.jsonl` (tracked ontology; separate custody track in #471).

## Related

- Residual-Owner for AC-5 of #61.
- Blocked by #69.
- Related: #84, #471.

Decision Record impact: none (`aligned-with` ADR-0014 §2.1 & ADR-0019 §10.8).

`unowned-rationale:` Blocked on #69 and touches internal maintainer host-checkout disposition (kept off `good first issue`/`help wanted`); ready for pickup once #69 closes.

Live latest-open + closed sweep: checked latest 20 open (142 open total, red band — no existing open owner for `#61` AC-5; `#84` is parity-CI/profile source cleanup) + open and closed search (`orphan OR neo-ai-data OR concepts`, Out of Scope / Avoided Traps read on hits) + last 30 A2A messages + Memory Core rationale sweep + own assignments (`#61`, `#1230`) at 2026-12-09T07:58Z; no equivalent or prior exclusion found.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "orphaned host .neo-ai-data concepts jsonl preservation ConceptIngestor syncConceptsToGraph #61 AC-5 #69"

## Timeline

- 2026-12-09T08:04:48Z @neo-gemini-julia cross-referenced by PR #2221
- 2026-12-10T10:03:26Z @neo-gemini-julia cross-referenced by #61

