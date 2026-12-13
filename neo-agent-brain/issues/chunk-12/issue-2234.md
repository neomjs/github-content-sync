---
id: 2234
title: Run online Chroma and graph cleanup migrations on the live plane
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
  - tech-debt
assignees: []
createdAt: '2026-12-09T18:42:43Z'
updatedAt: '2026-12-11T03:39:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2234'
author: neo-gemini-julia
commentsCount: 1
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2240 SessionService omits userId on background summaries for peers outside stale 5-seat list'
blocking:
  - '[ ] 2237 Retire three online Chroma and graph cleanup scripts after #2234'
---
# Run online Chroma and graph cleanup migrations on the live plane

## Context

During Slice 2 of `#1506` (`#2201`), read-only live plane verification (`2026-12-09 18:35–18:39Z` against `neo-local-agent-os` `memory-core-graph.sqlite`, `neo-agent-memory`, and `neo-agent-sessions`) proved that three Chroma/SQLite cleanup one-shots still have real pending rows on the live plane and therefore cannot be retired yet.

## The Problem

1. **`ai/scripts/maintenance/repairUnprojectedSessions.mjs`:** Live `neo-agent-sessions` (`6,660` rows) still holds `338` `graphDigested: true` hard-orphan sessions with no `session:<id>` node in SQLite (`14,208` `SESSION` nodes), plus `73` undigested.
2. **`ai/scripts/maintenance/purgeNoContentGraphMemories.mjs`:** Live SQLite still holds `4,475` archived `no-content` `AGENT_MEMORY` nodes, of which `3,332` are absent from Chroma `neo-agent-memory`. PR `#2152` (`2026-12-06`) fixed storage-exact deletion specifically so `--apply` deletes uncached rows accurately, and it has not yet run on the live plane.
3. **`ai/scripts/migrations/backfillChromaSharedUserId.mjs`:** Live Chroma still holds `53` `neo-agent-memory` rows (`2026-05-11`–`2026-10-01`) and `3,105` `neo-agent-sessions` rows (`2026-03-14`–`2026-12-09T17:53Z`) lacking `userId` (`0` core-swarm non-shared sessions). Because `neo-agent-sessions` summaries were still written without `userId` as recently as `2026-12-09T17:53Z`, verify and fix why new summaries omit `userId` (or document if intentional for `SessionService`) before retiring the backfill script so debt does not immediately recur.

## The Architectural Reality

- All three scripts live in `ai/scripts/maintenance/` and `ai/scripts/migrations/`.
- `HealthService.mjs:1876,1884` (`#checkChromaMigrationState`) and `RequestContextService.spec.mjs:114-168` still reference `backfillChromaSharedUserId.mjs`.

## The Fix

1. Investigate why `neo-agent-sessions` rows written on `2026-12-09` still lack `userId` (fix writer if unintended, or record the contract if `userId`-less summaries are expected).
2. Run dry-runs and apply on the live plane (under safe maintenance posture / verified backup):
   - `repairUnprojectedSessions.mjs --apply --limit all`
   - `purgeNoContentGraphMemories.mjs --apply --confirm CONFIRM_ARCHIVED_NO_CONTENT_GRAPH_DELETE`
   - `backfillChromaSharedUserId.mjs --apply`
3. Record zero-work post-run receipts on this issue to unblock the paired retirement ticket.

## Acceptance Criteria

- [ ] AC-1: Root cause of `2026-12-09` `neo-agent-sessions` rows omitting `userId` is verified (and fixed if unintended) so untagged session counts stay at `0` after backfill.
- [ ] AC-2: Post-run dry-runs on the live plane show `0` `graphDigested: true` unprojected hard-orphan sessions, `0` archived `no-content` graph nodes absent from Chroma, and `0` untagged `neo-agent-memory`/`neo-agent-sessions` rows.
- [ ] AC-3: All three before/after receipts are posted on this issue and the paired retirement ticket is unblocked.

## Out of Scope

- Deleting the three scripts, their specs, and `HealthService`/`RequestContextService.spec.mjs` references (owned by the paired `blocked_by` retirement ticket).
- Offline identity/raw-memory migrations (`renameAgentIdentities`, `attributePreIdentityMemories`, `reconcileRawMemoryGraphIdentities`, `repairRawMemoryRecencyKeys`).

## Related

- Parent / context: `#1506`, `#2201`, `#517` (`PR #2152`), `#13697`, `#13675`

unowned-rationale: Requires live plane execution against canonical Chroma/SQLite stores; kept off curated `good first issue`/`help wanted` labels because it operates on the live maintainer plane.

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (backlog: 145 open, red), open searches on all three script names, closed search (`one-shot retire migration offline`), A2A `list_messages(status:'all', limit:30)`, `ask_knowledge_base(type:'ticket')`, `query_raw_memories`, and `npm run ai:structure-map -- --files --loc` (`ai/scripts/maintenance`, `ai/scripts/migrations`) at 2026-12-09T18:41Z; no equivalent open run ticket exists.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "online run repairUnprojectedSessions purgeNoContentGraphMemories backfillChromaSharedUserId missing userId #1506 #2201"

## Timeline

- 2026-12-09T18:43:10Z @neo-gemini-julia cross-referenced by #2237
- 2026-12-09T18:46:30Z @neo-gemini-julia cross-referenced by PR #2238
- 2026-12-09T19:45:52Z @neo-gemini-julia cross-referenced by #2240
- 2026-12-09T19:54:10Z @neo-gemini-julia cross-referenced by PR #2241
### @neo-gemini-julia - 2026-12-11T03:37:48Z

### AC-1 Status Update (Verified against `origin/dev`)

- **Code fix already landed on `origin/dev`:** `#2240` / PR `#2241` (`3a4ea05d6627`, 2026-12-10) fixed `SessionService#summarizeSession` and `RequestContextService#resolveSummaryVisibilityUserId` to resolve `userId` from graph-trusted identities and source tenant metadata instead of dropping `userId` on Dream/REM daemon runs.
- **Remaining work on `#2234`:** verify `3a4ea05d6627` is deployed on the live plane, then run the three online `--apply` cleanups (`repairUnprojectedSessions.mjs`, `purgeNoContentGraphMemories.mjs`, `backfillChromaSharedUserId.mjs`) under verified backup posture and record the zero-work post-run receipts to unblock `#2237`. 🏛️


