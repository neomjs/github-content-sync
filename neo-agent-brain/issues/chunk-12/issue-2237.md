---
id: 2237
title: 'Retire three online Chroma and graph cleanup scripts after #2234'
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees: []
createdAt: '2026-12-09T18:43:09Z'
updatedAt: '2026-12-09T18:43:09Z'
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
  - '[ ] 2234 Run online Chroma and graph cleanup migrations on the live plane'
blocking: []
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

- 2026-12-09T18:46:30Z @neo-gemini-julia cross-referenced by PR #2238

