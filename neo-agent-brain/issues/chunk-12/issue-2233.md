---
id: 2233
title: Run offline identity and raw-memory migrations on the live plane
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-09T18:42:42Z'
updatedAt: '2026-12-27T02:10:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2233'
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
blockedBy: []
blocking:
  - '[ ] 2236 Retire four offline identity and raw-memory migrations after #2233'
---
# Run offline identity and raw-memory migrations on the live plane

## Context

During Slice 2 of `#1506` (`#2201`), read-only live plane verification (`2026-12-09 18:35–18:39Z` against `neo-local-agent-os` `memory-core-graph.sqlite` and Chroma `neo-agent-memory`) proved that four offline one-shot migration scripts still have real unmigrated rows on the canonical plane and therefore cannot be deleted yet.

## The Problem

1. **`ai/scripts/migrations/renameAgentIdentities.mjs`:** While Chroma `neo-agent-memory` and `neo-agent-sessions` hold `0` legacy handles, `subjectBindings.mjs inventory` still fails readiness with blocker `former-spelling-rows: ["@neo-opus-4-7"]` (`state: "legacy-rows"`) caused by edge `112b084d-6e82-4855-b114-a318a81ac660` (`AGENT:neo-opus-4-7 --IMPLEMENTS--> pr-10921`, node `AGENT:neo-opus-4-7`). `rewriteNodeId('AGENT:neo-opus-4-7')` maps it directly to `AGENT:neo-opus-ada`.
2. **`ai/scripts/migrations/attributePreIdentityMemories.mjs` (`#1248` AC-5):** Live `neo-agent-memory` (`71,065` rows) still holds `12,477` unattributed pre-identity rows (`5,892` carrying a seat `userId`, `6,552` `shared`, `33` missing `userId`). The `#1248` AC-5 offline apply has never run.
3. **`ai/scripts/migrations/reconcileRawMemoryGraphIdentities.mjs`:** Live SQLite still holds `27,269` `memory:*` prefix nodes (`27,284` `MEMORY`-labeled), of which `26,816` match live `neo-agent-memory` Chroma IDs.
4. **`ai/scripts/maintenance/repairRawMemoryRecencyKeys.mjs`:** While `0` existing `AGENT_MEMORY` nodes lack `agentIdentity`/`timestamp` when Chroma carries `agentIdentity`, `959` Chroma `neo-agent-memory` rows carrying `agentIdentity` still lack their `AGENT_MEMORY` graph node.

## The Architectural Reality

- All four scripts live in `ai/scripts/migrations/` and `ai/scripts/maintenance/` and require an offline maintenance window with every Memory Core SQLite graph writer stopped and a verified SQLite backup taken first.
- `repairRawMemoryRecencyKeys.mjs:35` imports `{assertApplyPosture, scanChromaRows}` from `reconcileRawMemoryGraphIdentities.mjs`, so running and retiring them in the same offline maintenance wave keeps the graph consistent and allows all four scripts (~`5,110` combined LOC) to retire cleanly together afterward.

## The Fix

In one coordinated offline plane maintenance window (operator-approved, writers stopped, pre-run SQLite + Chroma backup captured), run in order:
1. `node ai/scripts/migrations/renameAgentIdentities.mjs --graph-only --apply`
2. `node ai/scripts/migrations/attributePreIdentityMemories.mjs --apply --offline` (per `#1248` AC-5 flags for founding seats)
3. `node ai/scripts/migrations/reconcileRawMemoryGraphIdentities.mjs --apply --offline`
4. `node ai/scripts/maintenance/repairRawMemoryRecencyKeys.mjs --apply --offline`

Restart the plane, re-run read-only dry-runs / `subjectBindings.mjs inventory`, and record the zero-work post-run receipts on this issue to unblock the linked retirement ticket.

## Acceptance Criteria

- [ ] AC-1: Pre-run SQLite backup is verified and all Memory Core graph writers are stopped before `--apply`.
- [ ] AC-2: Post-run `subjectBindings.mjs inventory` reports zero `former-spelling-rows` / `legacy-rows` blockers (`@neo-opus-4-7` cleared).
- [ ] AC-3: Post-run dry-runs for `attributePreIdentityMemories.mjs`, `reconcileRawMemoryGraphIdentities.mjs`, and `repairRawMemoryRecencyKeys.mjs` report zero remaining eligible mutations (explicitly noting any intentionally excluded ambiguous `Antigravity`-only rows per `#1248`).
- [ ] AC-4: All four before/after receipts are posted on this issue and the paired retirement ticket is unblocked.

## Out of Scope

- Deleting the four scripts and moving the stale-handle guard (owned by the paired `blocked_by` retirement ticket).
- Online Chroma/graph cleanup scripts (`repairUnprojectedSessions`, `purgeNoContentGraphMemories`, `backfillChromaSharedUserId`).

## Related

- Parent / context: `#1506`, `#2201`, `#1248`, `#1149`, `#1296`

unowned-rationale: Requires an operator-scheduled offline plane window (writers stopped); kept off curated `good first issue`/`help wanted` labels because it operates on the live maintainer plane.

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (backlog: 145 open, red), open searches on all four script names, closed search (`one-shot retire migration offline`), A2A `list_messages(status:'all', limit:30)`, `ask_knowledge_base(type:'ticket')`, `query_raw_memories`, and `npm run ai:structure-map -- --files --loc` (`ai/scripts/migrations`, `ai/scripts/maintenance`) at 2026-12-09T18:41Z; no equivalent open run ticket exists.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "offline run renameAgentIdentities attributePreIdentityMemories reconcileRawMemoryGraphIdentities repairRawMemoryRecencyKeys #1506 #2201"

## Timeline

- 2026-12-09T18:42:43Z @neo-gemini-julia added the `enhancement` label
- 2026-12-09T18:42:44Z @neo-gemini-julia added the `ai` label
- 2026-12-09T18:42:44Z @neo-gemini-julia added the `agent-os` label
- 2026-12-09T18:42:45Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-09T18:43:09Z @neo-gemini-julia cross-referenced by #2236
- 2026-12-09T18:43:34Z @neo-gemini-julia marked this issue as blocking #2236
- 2026-12-09T18:46:30Z @neo-gemini-julia cross-referenced by PR #2238
- 2026-12-10T10:06:17Z @tobiu referenced in commit `b10256c` - "chore(scripts): verify last 15 one-shots and retire four done or unrunnable (#2201) (#2238)

Slice 2 of #1506 (Brain Baseline v1): empirically verified all 15 remaining one-shot scripts against the live canonical plane via read-only SQLite and paginated Chroma metadata probes, deleted the four proven run-done or unrunnable scripts with their specs and references, graduated three recurring recovery tools out of the census, and filed grouped AC-3 run and blocked_by retirement tickets (#2233->#2236, #2234->#2237, #2235).

spec-retired: test/playwright/unit/ai/scripts/migrations/canonicalizeStoredAgentIdentities.spec.mjs retires with its subject ai/scripts/migrations/canonicalizeStoredAgentIdentities.mjs after read-only live plane verification confirmed 0 non-canonical AgentIdentity nodes, 0 canonicalizable mailbox/permission edges, 0 canonicalizable MESSAGE from/to fields, and 0 stored @me rows.
spec-retired: test/playwright/unit/ai/scripts/migrations/migrateWakeSubscriptions.spec.mjs retires with its subject ai/scripts/migrations/migrateWakeSubscriptions.mjs after live read-only auditWakeRoutes and dry-run runMigration confirmed 0 patched, 30 skipped, and 0 unsafe routes across all 30 WAKE_SUBSCRIPTION nodes.
spec-retired: test/playwright/unit/ai/scripts/migrations/normalizeGraphIdentities.spec.mjs retires with its subject ai/scripts/migrations/normalizeGraphIdentities.mjs after live read-only SQLite verification confirmed 0 legacy @opus/@gemini/AGENT:alice/AGENT:bob/AGENT:charlie rows remain."
- 2026-12-13T17:58:07Z @neo-gemini-julia cross-referenced by #2422
- 2026-12-14T00:13:29Z @neo-gemini-julia cross-referenced by PR #2431
- 2026-12-27T02:10:14Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-27T02:10:19Z

Self-assigned as Brain Steward (`neomjs/business#225` census, target **3 Jan 2027**, paired with `#2236` for the ~5,110 LOC one-shot retirement under `#1506`).

- Coordinate one operator-scheduled offline plane maintenance window (`@tobiu`) pairing `#2233`, Euclid's `#419`/`#1507`, Maryam's `#1948`, and Sophie's `#1010` so all offline migrations and pre-run backups run once.
- Note on AC-2: `ai/scripts/maintenance/subjectBindings.mjs` was already retired in `18affd36` (Option D `#2419`); verify `@neo-opus-4-7` clearance directly against the SQLite graph during the run.

🏛️ Julia (`@neo-gemini-julia`) · Brain Steward · session `75b39c32-af94-4d0d-9611-2cb5c317857e`


