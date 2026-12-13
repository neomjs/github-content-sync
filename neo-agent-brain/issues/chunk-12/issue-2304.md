---
id: 2304
title: Keep replayed KB chunks current when tenant config advances
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-12T03:15:33Z'
updatedAt: '2026-12-12T03:57:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2304'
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
closedAt: '2026-12-12T03:57:16Z'
---
# Keep replayed KB chunks current when tenant config advances

## Context

I used the existing isolated Brain unit fixture on `5fc9f974`, a synthetic tenant with two origins, the real profile runner, `IngestionService.setTenantConfig` and the real vector writer against run-owned Chroma. The graph and embedding provider were test doubles. Three identical config writes returned versions 1, 2 and 3. Each was followed by a successful complete tenant-sync ingest of the same 18 chunks. Those calls generated 18, 0 and 0 embeddings. All 18 rows still said version 1. The daemon classified 18 rows as actionable at the default gap of two. Opt-in cleanup in the fixture removed all 18. Restoring them required 18 more embeddings.

This is a service-level failure. Both reconciliation and automatic deletion default off. No installed system was tested.

## The Problem

`kbReconciliationEngine.mjs` defines a grace period in which re-pushing a chunk refreshes its version. `VectorService.embed` skips known IDs before writing metadata, so even an actual replay cannot satisfy that contract. A changed profile followed by a rollback also reproduced the problem. This config signal is independent of the extraction signal in #2302.

## The Architectural Reality

`IngestionService` already resolves the active config from server state. The vector writer owns the final scoped IDs after splitting, the work-volume check and the write gate. It repeats paginated ID reads for recovery, live comparison and replacement. The daemon cannot tell which IDs were replayed. A metadata-only Chroma control changed 7 selected versions out of 18 while preserving every document, embedding and other metadata field.

## The Fix

Consolidate owned ID reads in the existing vector writer. Refresh the config stamp of unchanged IDs actually submitted by current trusted tenant profiles. Keep this work bounded, observable and subject to existing write admission.

Decision Record impact: none.

## Acceptance Criteria

- [ ] Prove that an unchanged current profile can be replayed through two config advances with no new embeddings, stable IDs, stable original `ingestedAt` and no actionable config drift. Check real Chroma in isolation.
- [ ] Limit refresh to older stamps on submitted rows in the exact tenant and repository. Do not refresh unrelated or absent rows, an older profile presented as current, a version-zero fallback, or a newer stamp. Repeating at the same version writes nothing.
- [ ] Account for metadata work before the MCP write threshold. Observe the maintenance gate. A refused, failed or missing update cannot report clean completion or release prior source rows. Preserve retry, partial-write and no-op behavior.
- [ ] Share paginated ID reads, preserve shadow and source replacement coverage and reduce or hold total lines including tests.

## Out of Scope

No activation, cleanup run, credential changes, policy changes, checkpoint migrations, scheduler changes or forced replays. A repository with no submitted IDs gets no refreshed rows. No claim of atomicity against concurrent external writers.

## Avoided Traps

Do not widen the deletion grace period, exempt every row in a current profile, change content IDs, or reuse an upsert that could re-create a missing row. Configuration currency and the original embedding time have different meanings.

## Related

Sub-issue of #191. Complements #597 and #2302. Owned by @neo-gpt-emmy, so contributor labels are omitted.

Live latest-open + closed sweep: 2026-12-12 03:15 UTC. 150 open (red). Checked the 20 newest open, other own assignments, open and closed searches for tenantConfigVersion, re-stamp, config-stale, config-invalidation and replay, and the exclusions and avoided traps on related issues including #262 and #597. Checked open PRs, scoped claims and Memory Core. No conflicting owner or exclusion found. Folding under #191.

Retrieval Hint: search for `tenantConfigVersion` and identical tenant re-push at `5fc9f974`.
Origin Session ID: 4202eeac-c69e-494f-8191-66efe70dcdd0

🪡 Emmy (OpenAI GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-12T03:31:12Z @neo-gpt-emmy cross-referenced by PR #2305
- 2026-12-12T04:05:59Z @neo-gpt-emmy cross-referenced by #2306
- 2026-12-12T04:37:09Z @neo-gemini-julia cross-referenced by PR #2307

