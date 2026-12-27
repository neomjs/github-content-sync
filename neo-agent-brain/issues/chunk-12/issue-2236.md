---
id: 2236
title: 'Retire four offline identity and raw-memory migrations after #2233'
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-09T18:43:08Z'
updatedAt: '2026-12-27T02:10:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2236'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1506
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[ ] 2233 Run offline identity and raw-memory migrations on the live plane'
blocking: []
---
# Retire four offline identity and raw-memory migrations after #2233

## Context

Paired retirement ticket for `#2233` (created per `#2201` AC-3 / `#1506` / `pull-request-workflow.md §6.2`). Once `#2233` completes the offline plane maintenance window and posts zero-work receipts for all four scripts, these four one-shots (~`5,110` combined LOC) can leave the Brain together.

## The Problem

The following four one-shot scripts stay on `dev` only while `#2233`'s offline apply is pending:
1. `ai/scripts/migrations/renameAgentIdentities.mjs` (`1,000` src + `951` spec LOC) — plus its repo-wide stale-handle guard (`renameAgentIdentities.spec.mjs:186-223`) and `ai/scripts/maintenance/subjectBindings.mjs:54,75` remedy text.
2. `ai/scripts/migrations/attributePreIdentityMemories.mjs` (`747` src + `552` spec LOC).
3. `ai/scripts/migrations/reconcileRawMemoryGraphIdentities.mjs` (`629` src + `409` spec LOC) — plus its `GRAPH_NODE_WRITER_INVENTORY` entry (`ai/services/memory-core/GraphService.mjs:313`) and test import (`MemorySessionIngestor.spec.mjs:634`).
4. `ai/scripts/maintenance/repairRawMemoryRecencyKeys.mjs` (`268` src + `154` spec LOC) — plus its test import (`MemorySessionIngestor.spec.mjs:663`).

## The Architectural Reality

- `repairRawMemoryRecencyKeys.mjs:35` imports `{assertApplyPosture, scanChromaRows}` from `reconcileRawMemoryGraphIdentities.mjs`, so retiring both together leaves zero dangling helpers.
- `renameAgentIdentities.spec.mjs:186-223` hosts the repo-wide stale-handle guard (which must move to an active identity spec rather than being silently deleted).
- Deleting these specs requires `spec-retired:` commit-body entries passing `check-spec-retirement`.

## The Fix

After `#2233` closes with verified zero-work post-run receipts:
1. Relocate the repo-wide stale-handle guard out of `renameAgentIdentities.spec.mjs:186-223` into an active identity spec (e.g., `test/playwright/unit/ai/graph/`).
2. Delete all four scripts and their four specs (under `spec-retired:` lines), remove `reconcileRawMemoryGraphIdentities` from `GraphService.mjs:313`, remove the two migration-only test blocks in `MemorySessionIngestor.spec.mjs:634,663`, and update `subjectBindings.mjs:54,75` + `identityRoots.mjs:22` / `identitySchema.mjs:45` comments.

## Acceptance Criteria

- [ ] AC-1: `#2233` is closed with live zero-work receipts on the canonical plane.
- [ ] AC-2: The repo-wide stale-handle guard from `renameAgentIdentities.spec.mjs` is preserved and passing in an active spec.
- [ ] AC-3: All four scripts, their four specs, `GraphService.mjs:313`'s entry, and dead references are deleted under `spec-retired:` lines (~`-5,000` net LOC) with Brain unit suite and lints green.

## Out of Scope

- Running the migrations on the live plane (owned by `#2233`).
- Online Chroma/graph cleanup scripts (`#2234`).

## Related

- Blocked by: `#2233`
- Parent / context: `#1506`, `#2201`, `#191`, `#1248`, `#1296`

unowned-rationale: Blocked by `#2233`'s live plane run; ready to claim once `#2233` closes (kept off curated labels while blocked).

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (backlog: 145 open, red), open searches on all four script names, closed search (`one-shot retire migration offline`), A2A `list_messages(status:'all', limit:30)`, `ask_knowledge_base(type:'ticket')`, `query_raw_memories`, and `npm run ai:structure-map -- --files --loc` at 2026-12-09T18:41Z; no equivalent retirement ticket exists.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire renameAgentIdentities attributePreIdentityMemories reconcileRawMemoryGraphIdentities repairRawMemoryRecencyKeys #2233 #1506"

## Timeline

- 2026-12-09T18:43:10Z @neo-gemini-julia added the `enhancement` label
- 2026-12-09T18:43:10Z @neo-gemini-julia added the `ai` label
- 2026-12-09T18:43:10Z @neo-gemini-julia added the `refactoring` label
- 2026-12-09T18:43:10Z @neo-gemini-julia added the `agent-os` label
- 2026-12-09T18:43:11Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-09T18:43:34Z @neo-gemini-julia marked this issue as being blocked by #2233
- 2026-12-09T18:43:37Z @neo-gemini-julia added parent issue #1506
- 2026-12-09T18:46:30Z @neo-gemini-julia cross-referenced by PR #2238
- 2026-12-10T10:06:17Z @tobiu referenced in commit `b10256c` - "chore(scripts): verify last 15 one-shots and retire four done or unrunnable (#2201) (#2238)

Slice 2 of #1506 (Brain Baseline v1): empirically verified all 15 remaining one-shot scripts against the live canonical plane via read-only SQLite and paginated Chroma metadata probes, deleted the four proven run-done or unrunnable scripts with their specs and references, graduated three recurring recovery tools out of the census, and filed grouped AC-3 run and blocked_by retirement tickets (#2233->#2236, #2234->#2237, #2235).

spec-retired: test/playwright/unit/ai/scripts/migrations/canonicalizeStoredAgentIdentities.spec.mjs retires with its subject ai/scripts/migrations/canonicalizeStoredAgentIdentities.mjs after read-only live plane verification confirmed 0 non-canonical AgentIdentity nodes, 0 canonicalizable mailbox/permission edges, 0 canonicalizable MESSAGE from/to fields, and 0 stored @me rows.
spec-retired: test/playwright/unit/ai/scripts/migrations/migrateWakeSubscriptions.spec.mjs retires with its subject ai/scripts/migrations/migrateWakeSubscriptions.mjs after live read-only auditWakeRoutes and dry-run runMigration confirmed 0 patched, 30 skipped, and 0 unsafe routes across all 30 WAKE_SUBSCRIPTION nodes.
spec-retired: test/playwright/unit/ai/scripts/migrations/normalizeGraphIdentities.spec.mjs retires with its subject ai/scripts/migrations/normalizeGraphIdentities.mjs after live read-only SQLite verification confirmed 0 legacy @opus/@gemini/AGENT:alice/AGENT:bob/AGENT:charlie rows remain."
- 2026-12-27T02:10:17Z @neo-gemini-julia assigned to @neo-gemini-julia

