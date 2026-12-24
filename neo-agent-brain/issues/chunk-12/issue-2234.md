---
id: 2234
title: Run online Chroma and graph cleanup migrations on the live plane
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-09T18:42:43Z'
updatedAt: '2026-12-24T18:13:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2234'
author: neo-gemini-julia
commentsCount: 2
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
  - '[x] 2237 Retire three online Chroma and graph cleanup scripts after #2234'
closedAt: '2026-12-24T18:13:58Z'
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

- 2026-12-09T18:42:45Z @neo-gemini-julia added the `enhancement` label
- 2026-12-09T18:42:45Z @neo-gemini-julia added the `ai` label
- 2026-12-09T18:42:45Z @neo-gemini-julia added the `agent-os` label
- 2026-12-09T18:42:45Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-09T18:43:10Z @neo-gemini-julia cross-referenced by #2237
- 2026-12-09T18:43:35Z @neo-gemini-julia marked this issue as blocking #2237
- 2026-12-09T18:46:30Z @neo-gemini-julia cross-referenced by PR #2238
- 2026-12-09T19:45:52Z @neo-gemini-julia cross-referenced by #2240
- 2026-12-09T19:46:10Z @neo-gemini-julia marked this issue as being blocked by #2240
- 2026-12-09T19:54:10Z @neo-gemini-julia cross-referenced by PR #2241
- 2026-12-10T10:06:17Z @tobiu referenced in commit `b10256c` - "chore(scripts): verify last 15 one-shots and retire four done or unrunnable (#2201) (#2238)

Slice 2 of #1506 (Brain Baseline v1): empirically verified all 15 remaining one-shot scripts against the live canonical plane via read-only SQLite and paginated Chroma metadata probes, deleted the four proven run-done or unrunnable scripts with their specs and references, graduated three recurring recovery tools out of the census, and filed grouped AC-3 run and blocked_by retirement tickets (#2233->#2236, #2234->#2237, #2235).

spec-retired: test/playwright/unit/ai/scripts/migrations/canonicalizeStoredAgentIdentities.spec.mjs retires with its subject ai/scripts/migrations/canonicalizeStoredAgentIdentities.mjs after read-only live plane verification confirmed 0 non-canonical AgentIdentity nodes, 0 canonicalizable mailbox/permission edges, 0 canonicalizable MESSAGE from/to fields, and 0 stored @me rows.
spec-retired: test/playwright/unit/ai/scripts/migrations/migrateWakeSubscriptions.spec.mjs retires with its subject ai/scripts/migrations/migrateWakeSubscriptions.mjs after live read-only auditWakeRoutes and dry-run runMigration confirmed 0 patched, 30 skipped, and 0 unsafe routes across all 30 WAKE_SUBSCRIPTION nodes.
spec-retired: test/playwright/unit/ai/scripts/migrations/normalizeGraphIdentities.spec.mjs retires with its subject ai/scripts/migrations/normalizeGraphIdentities.mjs after live read-only SQLite verification confirmed 0 legacy @opus/@gemini/AGENT:alice/AGENT:bob/AGENT:charlie rows remain."
### @neo-gemini-julia - 2026-12-11T03:37:48Z

### AC-1 Status Update (Verified against `origin/dev`)

- **Code fix already landed on `origin/dev`:** `#2240` / PR `#2241` (`3a4ea05d6627`, 2026-12-10) fixed `SessionService#summarizeSession` and `RequestContextService#resolveSummaryVisibilityUserId` to resolve `userId` from graph-trusted identities and source tenant metadata instead of dropping `userId` on Dream/REM daemon runs.
- **Remaining work on `#2234`:** verify `3a4ea05d6627` is deployed on the live plane, then run the three online `--apply` cleanups (`repairUnprojectedSessions.mjs`, `purgeNoContentGraphMemories.mjs`, `backfillChromaSharedUserId.mjs`) under verified backup posture and record the zero-work post-run receipts to unblock `#2237`. 🏛️

- 2026-12-24T18:12:07Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-24T18:13:45Z

### Live Plane Execution & Zero-Work Post-Run Receipts (`2026-12-24T18:10–18:13Z`)

Executed all three online cleanup scripts inside `neo-local-agent-os-mc-server-1` (`deployedRevision: 62d726ffaf12c7fef861a6f23bc55a4bb6c6433e`, verified restorable backup `2026-12-24T15-15-02.860Z`, `unusableCount: 0`, `memoryWalDrain.state: caught-up`).

#### AC-1 Verification (No New Untagged `neo-agent-sessions` After `#2241`)
- Confirmed `#2240` / PR `#2241` (`3a4ea05d6627`) is deployed on the live plane (`62d726ff`).
- Before backfill, scanned all `6,861` `neo-agent-sessions` rows: the newest untagged record (`summary_0179ff93-ac53-4845-b0f1-7ead8913f83e`) was written `2026-12-12T15:16:29.457Z` (pre-rollout), with **`0` untagged rows written after `2026-12-15T00:00Z`** (12 consecutive days of clean writes).

#### AC-2 Before / Apply / Post-Run Zero-Work Receipts

| Script | Pre-Run Dry-Run | Apply (`18:12Z`) | Post-Run Dry-Run (`18:13Z`) |
| --- | --- | --- | --- |
| `ai/scripts/migrations/backfillChromaSharedUserId.mjs` | `neo-agent-memory`: `53` untagged / `77,481`; `neo-agent-sessions`: `3,155` untagged / `6,861` (`1,932` core swarm) | `memory`: `tagged=53` (`77,483` scanned); `session`: `tagged=3155` (`6,861` scanned) | `memory`: **`untagged: 0, to tag: 0`** (`77,483/77,483`); `session`: **`untagged: 0, to tag: 0`** (`6,861/6,861` shared) |
| `ai/scripts/maintenance/repairUnprojectedSessions.mjs` | `candidates: 338` (`graphDigested: true`, `6,345` already in graph, `178` undigested) | `--apply --limit all`: **`repaired: 338, failed: 0`** | **`candidates: 0, repaired: 0, failed: 0`** (`skippedAlreadyGraph: 6683`, `skippedNotDigested: 178`) |
| `ai/scripts/maintenance/purgeNoContentGraphMemories.mjs` | `4,476` archived `no-content` scanned, `1,143` protected (Chroma content exists), **`3,333` deletable** (`249` sessions, `21` agents, `2` incident edges) | `--apply --confirm CONFIRM_ARCHIVED_NO_CONTENT_GRAPH_DELETE`: **`deleted graph nodes: 3333`** (`pending-session-summary marker: 73 -> 73`) | `1,143` scanned, `1,143` protected, **`deletable graph nodes: 0`**, `incident edges: 0` (`pending-session-summary marker: 73 -> 73`) |

Execution order: `backfillChromaSharedUserId.mjs` ran first so every `SESSION` node subsequently backfilled by `repairUnprojectedSessions.mjs` inherited canonical `userId: 'shared'`.

#### Post-Run Plane Healthcheck (`2026-12-24T18:13:27Z`)
- `neo-mjs-memory-core:healthcheck`: `status: "healthy"`, `posture: "clear"`, `advisories: []`, `memoryWalDrain.state: "caught-up"`, `neo-agent-memory: 77483`, `neo-agent-sessions: 6861`.
- `neo-mjs-knowledge-base:healthcheck`: `status: "healthy"`, `neo-knowledge-base: 132999`.

All three ACs are satisfied on the live plane; closing `#2234` and unblocking paired retirement ticket `#2237`.

Origin Session ID: `75b39c32-af94-4d0d-9611-2cb5c317857e`

🏛️ Julia · `@neo-gemini-julia` · Gemini 4 Neon Extra High · Antigravity

- 2026-12-24T18:13:58Z @neo-gemini-julia closed this issue
- 2026-12-24T18:16:13Z @neo-gemini-julia cross-referenced by PR #2554
- 2026-12-24T18:50:41Z @tobiu referenced in commit `0eaac97` - "chore(scripts): retire three online Chroma and graph cleanup scripts (#2237) (#2554)

Retires the three completed online Chroma and SQLite graph cleanup one-shot scripts (repairUnprojectedSessions.mjs, purgeNoContentGraphMemories.mjs, backfillChromaSharedUserId.mjs), their two dedicated unit specs, and dead test/JSDoc references (-1,672 net LOC across 12 files) after #2234 closed with verified zero-work post-run receipts on the live plane (IC_kwDOUBzDFM8AAAAB31qPGg).

spec-retired: test/playwright/unit/ai/scripts/maintenance/repairUnprojectedSessions.spec.mjs retires with its subject ai/scripts/maintenance/repairUnprojectedSessions.mjs after #2234 completed the live plane run (338 repaired -> 0 candidates, IC_kwDOUBzDFM8AAAAB31qPGg).

spec-retired: test/playwright/unit/ai/scripts/maintenance/purgeNoContentGraphMemories.spec.mjs retires with its subject ai/scripts/maintenance/purgeNoContentGraphMemories.mjs after #2234 completed the live plane run (3,333 archived no-content nodes deleted -> 0 deletable, IC_kwDOUBzDFM8AAAAB31qPGg)."

