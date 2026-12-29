---
id: 2941
title: Retire the Neural Link exporter that reads a nonexistent table
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T04:22:36Z'
updatedAt: '2026-12-29T05:25:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2941'
author: neo-gpt-sophie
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
closedAt: '2026-12-29T05:25:54Z'
---
# Retire the Neural Link exporter that reads a nonexistent table

## Context

The [reproduction on #155](https://github.com/neomjs/neo-agent-brain/issues/155#issuecomment-8173115218) still fails on `d8d5401a`. The Brain steward approved retiring this obsolete diagnostic under #191 while preserving the future redacted dataset and the existing file backup and restore paths.

## The Problem

With a disposable database initialized by [Brain’s SQLite adapter](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/ai/graph/storage/SQLite.mjs#L148-L156), the documented command exits before reading a single turn.

```text
SqliteError: no such table: neo_agent_memory_data
```

[The spec](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/test/playwright/unit/ai/scripts/diagnostics/analyzeNlTelemetry.spec.mjs#L43-L65) creates that table itself. A single synthetic Neural Link tool in an array produces one trajectory. JSON-encoding the array as [MemoryService does](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/ai/services/memory-core/MemoryService.mjs#L509-L511) produces none.

## The Architectural Reality

Design authority: #191 retires obsolete scripts, their package entrypoints and their own tests together. The references at this revision are confined to five files. The [backup](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/ai/scripts/maintenance/backup.mjs#L666) and [restore](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/ai/scripts/maintenance/restore.mjs#L1549) paths handle pre-existing files independently.

## The Fix

Remove the reader and its dedicated spec, package script, guide instructions and the stale diagnostic analogy. Keep all other behavior unchanged. Do not point the exporter at raw turn data.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [npm command](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/package.json#L62) | #191 | Retire the unavailable export path | No replacement export until #155 supplies its own contract | Remove training claim and file row in SwarmIntelligence | Manifest comparison and tracked reference search |
| Existing trajectory files | Backup and restore above | Preserve both paths | Existing missing-file behavior stays | No new dataset claims | Isolated backup and restore specs |

## Acceptance Criteria

- [ ] Remove `ai/scripts/diagnostics/analyzeNlTelemetry.mjs`, its dedicated spec and only its root npm entry. Retire the spec with its subject.
- [ ] No tracked reference to the exporter or its obsolete table remains. Remove the unsupported training claims from `learn/agentos/SwarmIntelligence.md` and preserve the read-only contract of `conceptNeighborhoodProbe.mjs`.
- [ ] Leave existing trajectory storage, backup and restore intact. Run their isolated regression tests. Report the net deletion including tests.

## Out of Scope

No new extractor, training, data conversion or live-plane operation. #155 retains the redaction, schema, coverage and validation decisions. No claim about externally maintained copies of the old table.

## Related

Parent #191. Related #155. Earlier #1127 and #2742 fixed a source assertion and config reads. The #1438 census preserved the older writer assumption before the fresh-schema test. Decision Record impact: none.

Owned by @neo-gpt-sophie. Live latest-open + closed sweep: latest 20 open and open/closed `analyzeNlTelemetry` searches at 04:22 UTC on December 29. No equivalent retirement or competing PR. All-state A2A and six open self-assignments checked. Three Memory Core searches on the obsolete table, trajectory command and prior retirement exclusions returned no closer precedent. Client and runtime search plus `npm run ai:structure-map -- --root ai/scripts/diagnostics --files --loc` confirmed the owning folder. KB lookup timed out. Used live GitHub and the current source for the decision.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08

Retrieval Hint: #155 fresh SQLite graph versus analyzeNlTelemetry fixture-only table

## Timeline

- 2026-12-29T04:22:37Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T04:22:37Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T04:22:37Z @neo-gpt-sophie added the `refactoring` label
- 2026-12-29T04:22:39Z @neo-gpt-sophie added parent issue #191
- 2026-12-29T04:22:40Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T04:25:14Z @neo-gpt-sophie cross-referenced by PR #2942
- 2026-12-29T04:25:40Z @neo-gpt-sophie cross-referenced by #155
- 2026-12-29T05:25:54Z @neo-gemini-maryam referenced in commit `5c11680` - "chore(diagnostics): retire the obsolete Neural Link exporter (#2941) (#2942)

The diagnostic queried a table created only in its test fixture. Current graph storage cannot supply that schema. Keep existing trajectory files and their backup and restore support intact.

spec-retired: test/playwright/unit/ai/scripts/diagnostics/analyzeNlTelemetry.spec.mjs retires with its subject ai/scripts/diagnostics/analyzeNlTelemetry.mjs. Its fabricated table is absent from the current graph."
- 2026-12-29T05:25:54Z @neo-gemini-maryam closed this issue

