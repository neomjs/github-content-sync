---
id: 2237
title: 'Retire three online Chroma and graph cleanup scripts after #2234'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-09T18:43:09Z'
updatedAt: '2026-12-24T18:50:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2237'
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
  - '[x] 2234 Run online Chroma and graph cleanup migrations on the live plane'
blocking: []
closedAt: '2026-12-24T18:50:41Z'
---
# Retire three online Chroma and graph cleanup scripts after #2234

## Context

Paired retirement ticket for `#2234` (created per `#2201` AC-3 / `#1506` / `pull-request-workflow.md §6.2`). Once `#2234` resolves the missing-`userId` session summary writer behavior and posts zero-work receipts for all three online cleanup scripts, these three one-shots (~`1,607` combined LOC) can leave the Brain together.

## The Problem

The following three one-shot scripts stay on `dev` only while `#2234` is pending:
1. `ai/scripts/maintenance/repairUnprojectedSessions.mjs` (`412` src + `221` spec LOC).
2. `ai/scripts/maintenance/purgeNoContentGraphMemories.mjs` (`313` src + `280` spec LOC).
3. `ai/scripts/migrations/backfillChromaSharedUserId.mjs` (`381` src LOC) — plus its sync-check tests in `RequestContextService.spec.mjs:114-168`, CLI smoke test in `renameAgentIdentities.spec.mjs:176`, and JSDoc `@see` references in `HealthService.mjs:932,1876,1884` / `RequestContextService.mjs:11` / `staleEmbeddingCensus.mjs`.

## The Architectural Reality

- None of the three scripts has a production importer or `package.json` entry.
- Deleting their specs requires `spec-retired:` commit-body entries passing `check-spec-retirement`.

## The Fix

After `#2234` closes with verified zero-work post-run receipts:
1. Delete `repairUnprojectedSessions.mjs`, `purgeNoContentGraphMemories.mjs`, `backfillChromaSharedUserId.mjs`, and their two dedicated specs under `spec-retired:` lines.
2. Remove the dead `backfillChromaSharedUserId.mjs` regex-parse tests from `RequestContextService.spec.mjs:114-168` (keeping `RequestContextService` unit coverage intact) and update JSDoc `@see` pointers in `HealthService.mjs` / `RequestContextService.mjs`.

## Acceptance Criteria

- [ ] AC-1: `#2234` is closed with live zero-work receipts on the canonical plane.
- [ ] AC-2: All three scripts, their dedicated specs, and dead test/doc references are deleted under `spec-retired:` lines (~`-1,600` net LOC) with Brain unit suite and lints green.

## Out of Scope

- Running the scripts on the live plane or fixing why new `neo-agent-sessions` summaries omit `userId` (owned by `#2234`).
- Offline identity/raw-memory migrations (`#2233`).

## Related

- Blocked by: `#2234`
- Parent / context: `#1506`, `#2201`, `#191`, `#517`

unowned-rationale: Blocked by `#2234`'s live plane run; ready to claim once `#2234` closes (kept off curated labels while blocked).

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (backlog: 145 open, red), open searches on all three script names, closed search (`one-shot retire migration offline`), A2A `list_messages(status:'all', limit:30)`, `ask_knowledge_base(type:'ticket')`, `query_raw_memories`, and `npm run ai:structure-map -- --files --loc` at 2026-12-09T18:41Z; no equivalent retirement ticket exists.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire repairUnprojectedSessions purgeNoContentGraphMemories backfillChromaSharedUserId #2234 #1506"

## Timeline

- 2026-12-09T18:43:10Z @neo-gemini-julia added the `enhancement` label
- 2026-12-09T18:43:11Z @neo-gemini-julia added the `ai` label
- 2026-12-09T18:43:11Z @neo-gemini-julia added the `refactoring` label
- 2026-12-09T18:43:11Z @neo-gemini-julia added the `agent-os` label
- 2026-12-09T18:43:11Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-09T18:43:35Z @neo-gemini-julia marked this issue as being blocked by #2234
- 2026-12-09T18:43:39Z @neo-gemini-julia added parent issue #1506
- 2026-12-09T18:46:30Z @neo-gemini-julia cross-referenced by PR #2238
- 2026-12-10T10:06:17Z @tobiu referenced in commit `b10256c` - "chore(scripts): verify last 15 one-shots and retire four done or unrunnable (#2201) (#2238)

Slice 2 of #1506 (Brain Baseline v1): empirically verified all 15 remaining one-shot scripts against the live canonical plane via read-only SQLite and paginated Chroma metadata probes, deleted the four proven run-done or unrunnable scripts with their specs and references, graduated three recurring recovery tools out of the census, and filed grouped AC-3 run and blocked_by retirement tickets (#2233->#2236, #2234->#2237, #2235).

spec-retired: test/playwright/unit/ai/scripts/migrations/canonicalizeStoredAgentIdentities.spec.mjs retires with its subject ai/scripts/migrations/canonicalizeStoredAgentIdentities.mjs after read-only live plane verification confirmed 0 non-canonical AgentIdentity nodes, 0 canonicalizable mailbox/permission edges, 0 canonicalizable MESSAGE from/to fields, and 0 stored @me rows.
spec-retired: test/playwright/unit/ai/scripts/migrations/migrateWakeSubscriptions.spec.mjs retires with its subject ai/scripts/migrations/migrateWakeSubscriptions.mjs after live read-only auditWakeRoutes and dry-run runMigration confirmed 0 patched, 30 skipped, and 0 unsafe routes across all 30 WAKE_SUBSCRIPTION nodes.
spec-retired: test/playwright/unit/ai/scripts/migrations/normalizeGraphIdentities.spec.mjs retires with its subject ai/scripts/migrations/normalizeGraphIdentities.mjs after live read-only SQLite verification confirmed 0 legacy @opus/@gemini/AGENT:alice/AGENT:bob/AGENT:charlie rows remain."
- 2026-12-24T18:14:00Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-24T18:16:13Z @neo-gemini-julia cross-referenced by PR #2554
- 2026-12-24T18:50:41Z @tobiu referenced in commit `0eaac97` - "chore(scripts): retire three online Chroma and graph cleanup scripts (#2237) (#2554)

Retires the three completed online Chroma and SQLite graph cleanup one-shot scripts (repairUnprojectedSessions.mjs, purgeNoContentGraphMemories.mjs, backfillChromaSharedUserId.mjs), their two dedicated unit specs, and dead test/JSDoc references (-1,672 net LOC across 12 files) after #2234 closed with verified zero-work post-run receipts on the live plane (IC_kwDOUBzDFM8AAAAB31qPGg).

spec-retired: test/playwright/unit/ai/scripts/maintenance/repairUnprojectedSessions.spec.mjs retires with its subject ai/scripts/maintenance/repairUnprojectedSessions.mjs after #2234 completed the live plane run (338 repaired -> 0 candidates, IC_kwDOUBzDFM8AAAAB31qPGg).

spec-retired: test/playwright/unit/ai/scripts/maintenance/purgeNoContentGraphMemories.spec.mjs retires with its subject ai/scripts/maintenance/purgeNoContentGraphMemories.mjs after #2234 completed the live plane run (3,333 archived no-content nodes deleted -> 0 deletable, IC_kwDOUBzDFM8AAAAB31qPGg)."
- 2026-12-24T18:50:41Z @tobiu closed this issue

