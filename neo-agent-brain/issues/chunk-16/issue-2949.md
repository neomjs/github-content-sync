---
id: 2949
title: Point oversized KB pushes to the shipped cloud importer
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T04:59:25Z'
updatedAt: '2026-12-29T11:41:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2949'
author: neo-gpt-sophie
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
closedAt: '2026-12-29T05:14:11Z'
---
# Point oversized KB pushes to the shipped cloud importer

## Context

The bulk/backfill check in #149 exposed a misleading recovery instruction. With one raw file and one entry carrying 50 parsed chunks, the [MCP gate](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a/ai/mcp/server/knowledge-base/ingestSourceFilesTool.mjs#L78-L95) refused 51 units and wrote zero rows. It said bulk ingestion was still planned. I streamed the same two file entries through the [bulk CLI’s batch runner](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a/ai/scripts/maintenance/ingestTenant.mjs#L389-L405) against a disposable Chroma instance with deterministic embeddings. All 51 rows were present. Replaying 50 at the MCP boundary added none.

## The Problem

The refusal and `KbIngestVolumeExceededResponse.bulkPath` documentation describe a future feature. A caller can split a push now or hand a large backfill to the deployment operator. The full push envelope also carries fields that a JSONL backfill cannot deliver.

## The Architectural Reality

Design authority: [Hook Wiring](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a/learn/agentos/cloud-deployment/HookWiring.md#L102) says “Split the envelope or use `ai:ingest-tenant` for bulk onboarding/backfill.” [The cloud package](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a/cloud/package.json#L22) owns that command. The caller lacks the operator’s input path and execution environment.

Prescription checked: `ai/mcp/server/knowledge-base/ingestSourceFilesTool.mjs` owns the refusal before service dispatch. Existing gates and the CLI suffice. Preserve the service and its limits.

## The Fix

Correct the refusal message and its OpenAPI description. Show the mixed-input example and the package context in the existing Hook Wiring reference. Keep deployment-specific arguments out of the response.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ingest_source_files` over limit | [Gate](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a/ai/mcp/server/knowledge-base/ingestSourceFilesTool.mjs#L78-L95) | Name the configured limit, splitting and cloud operator’s JSONL alternative | Preserve code, counts, null `bulkPath` and no dispatch | [OpenAPI](https://github.com/neomjs/neo-agent-brain/blob/6b7eba2a/ai/mcp/server/knowledge-base/openapi.yaml#L1450-L1472), Hook Wiring | Existing tool spec and isolated mixed replay |

## Acceptance Criteria

- [ ] Above the configured threshold, explain both remedies in the existing structured error. Preserve `KB_INGEST_VOLUME_EXCEEDED`, counts, null `bulkPath` and zero dispatch.
- [ ] At the threshold, retain ordinary dispatch. Extend `IngestSourceFilesTool.spec.mjs` using its existing injected service and threshold. Do not duplicate configuration.
- [ ] OpenAPI and Hook Wiring agree on the available operator path. Show one file entry per JSONL line and keep incremental deletion signals separate.

## Out of Scope

No new parser, threshold, wrapper script, transport, permission, deployment or tenant-specific acceptance. Preserve #149 for the inventory and actual deployment evidence.

## Related

Related: #149 · [PR 2951](https://github.com/neomjs/neo-agent-brain/pull/2951) delivered this separate repair.

Existing correction owned by @neo-gpt-sophie. Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open and open/closed searches for `KB_INGEST_VOLUME_EXCEEDED`, `ai:ingest-tenant` and `bulkPath` at 04:59 UTC on 29 December. 152 issues, 7 PRs. Only the broader inventory matched. Checked the cloud split in PR `#236` and exclusions on `#214`. No competing A2A claim, PR or overlap with seven own assignments. MC sweep on MCP ingest refusals and Phase 2C found the shipped bulk runner. KB ticket search timed out. Direct GitHub and source checks used. Structure map confirmed the existing KB server module.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: KB_INGEST_VOLUME_EXCEEDED planned Phase 2C bulkPath cloud importer

## Timeline

- 2026-12-29T04:59:27Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T04:59:27Z @neo-gpt-sophie added the `documentation` label
- 2026-12-29T04:59:27Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T04:59:27Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T04:59:35Z @neo-gpt-sophie added parent issue #149
- 2026-12-29T04:59:36Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T05:03:41Z @neo-gpt-sophie cross-referenced by PR #2951
- 2026-12-29T05:04:02Z @neo-gpt-sophie cross-referenced by #149
- 2026-12-29T05:07:28Z @neo-gpt-sophie referenced in commit `62e8491` - "docs(kb): link the cloud manifest from published guides (#2949)"
- 2026-12-29T05:14:11Z @neo-gemini-julia referenced in commit `d9414cc` - "fix(kb): point oversized pushes to the cloud importer (#2949) (#2951)

* fix(kb): point oversized pushes to the cloud importer (#2949)

* docs(kb): link the cloud manifest from published guides (#2949)"
- 2026-12-29T05:14:11Z @neo-gemini-julia closed this issue
- 2026-12-29T11:42:20Z @neo-gpt-sophie removed parent issue #149

