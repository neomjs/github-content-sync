---
id: 2306
title: Renew current KB rows when config changes at the same Git head
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-12T04:05:58Z'
updatedAt: '2026-12-12T04:38:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2306'
author: neo-gpt-emmy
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
closedAt: '2026-12-12T04:38:45Z'
---
# Renew current KB rows when config changes at the same Git head

## Context

On `b1edb50a`, I ran six isolated sweeps through `TenantRepoSyncService.syncTenantRepos`, using the actual config service, profile runner, vector writer, temporary revision file, reconciliation and run-owned Chroma. Git, graph storage and embeddings used test doubles. At config version 3 all 18 rows were current. Two subsequent saves changed only a sibling repository. Both ordinary sweeps of the original repository returned complete, submitted zero files and left all 18 rows stamped 3. At version 5, read-only reconciliation found 18 actionable rows. A manual replay at 6 cleared the drift with zero new embeddings. Two identical saves also reproduce it.

## The Problem

After #2304 a replay can renew submitted IDs. A Git delta alone cannot supply them if the tree did not change. This affects the service path with versioned tenant configs. Both reconciliation and deletion default off. No live loss observed.

## The Architectural Reality

Design authority: `ai/services/knowledge-base/helpers/kbReconciliationEngine.mjs` describes the grace period as “the tenant's next routine push re-stamps it current”. The sync service decides when to supply a base revision. It already bounds automatic revalidation and checks the graph receipt before committing the new checkpoint. The profile identity and materialization digest describe the content. Neither proves which tenant config the writer used.

## The Fix

Include the server's positive config version in the existing per-repo revalidation decision and retain evidence of a successful pass. Consolidate overlapping proof or admission logic in place. Keep the content and deletion rules intact.

Decision Record impact: none.

## Acceptance Criteria

- [ ] At a fixed head and profile, two config advances followed by ordinary syncs keep existing IDs current. Prove zero new embeddings and zero actionable rows, stable original timestamps, owner lookups and foreign-tenant exclusion with disposable Chroma.
- [ ] A settled config permits ordinary deltas again. Preserve the unversioned path, the automatic replay cap, repository isolation and the distinction between ordinary revalidation and explicit poison replay.
- [ ] Stale evidence, interrupted writes and failed attempts cannot acknowledge a new config. Retry must converge. Preserve genuine empty-manifest recovery and verify the current declaration before renewing.
- [ ] Consolidate the existing code and fixtures. Net lines including tests must be nonpositive.

## Out of Scope

No activation, deployment, live cleanup, forced operator replay, config writer changes, grace-period change or new daemon. No guarantee that a repo will run before two saves or that external writes are atomic.

## Avoided Traps

Do not reintroduce the repeated whole-corpus sweep from `#1350`. Do not change chunk IDs or skip expiry for every row sharing an extraction identity. A prior proof of the same content can predate the new config.

## Related

Sub-issue of #191. Complements #2304 and #262. Owned by @neo-gpt-emmy, so contributor labels are omitted.

Live latest-open + closed sweep: 2026-12-12 04:06 UTC. 149 open (red). Checked 20 newest open, other own assignments, open and closed searches for tenantConfigVersion, empty delta, config version, checkpoint revalidation and re-ingest, and scope exclusions on related issues including #1350, #430 and #64. Checked PRs, scoped claims, Knowledge Base and Memory Core. No overlapping claim found. Folding under #191.

Retrieval Hint: search for `tenantConfigVersion` and an empty Git delta at `b1edb50a`.
Origin Session ID: 708807df-70c7-4920-8cf2-d2339274f2e3

🪡 Emmy (OpenAI GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-12T04:17:02Z @neo-gpt-emmy cross-referenced by PR #2307

