---
id: 2663
title: Deduplicate WakeSubscriptionService.mjs to exit Yellow band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T13:01:40Z'
updatedAt: '2026-12-26T14:55:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2663'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T14:55:53Z'
---
# Deduplicate WakeSubscriptionService.mjs to exit Yellow band

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2, Epic `#212`), `ai/services/memory-core/WakeSubscriptionService.mjs` sits in the Yellow band (`>= 1,500` code LOC) at `1,672` code LOC (`3,381` raw lines) at `origin/dev` (`39b8d5c0`).

## The Problem

`WakeSubscriptionService.mjs` duplicates internal scaffolding across 6 clusters (`~214` redundant code LOC):
1. Six caller/ownership guard blocks (`unsubscribe`, `resume`, `rotateKey`, `update`, `resync`, `pollDigest`) plus four standalone bound-identity guards (`bootstrap`, `subscribe`, `list`, `fleetIdentities`) repeat the same identity + `subscriptionId` + `_loadSubscription` + ownership checks.
2. Five SQLite `WAKE_SUBSCRIPTION` query + parse + hydrate pipelines (`_warmPushSubscriptions`, `_reconcileDuplicateSubscriptions`, `_getCandidateSubscriptions`, `_getActiveWebhookWakeSubscriptions`, `_listDurableSubscriptionsForOwner`) duplicate SQL `ORDER BY` clauses and row hydration, while in-memory scanning is duplicated between `list` and `_getCandidateSubscriptionsFromMemory`.
3. GraphLog delta-page evaluation (`invalidEdges`, `invalidNodes`, `events`) and `storage.getLatestLogId` lookups are duplicated between `pump` and `_collectSubscriptionEvents`.
4. Durable node cache hydration and JSON row parsing repeat identical `try/catch` and `db.autoSave = false` `try/finally` scaffolds across 4–5 call sites.
5. Subscription route validation, persistence (`GraphService.upsertNode` + cache updates), and `bootstrap` route-request assembly repeat verbatim across `subscribe`, `update`, `_retireSubscription`, `_refreshExistingSubscriptionRoute`, and `bootstrap`.
6. `whoIsOnline` and `_listAgentIdentityNodes` duplicate the family-source error throw; `_warmPushSubscriptions` duplicates push-target filtering; `pollDigest` duplicates non-fatal telemetry stamping; `manage` uses a verbose 15-line action `switch`.

## The Architectural Reality

- Audited against `origin/dev` (`39b8d5c0`) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (ADR-0019): `0` violations, `0` `process.env` reads, `0` `AiConfig?.` chains; all 10 call-time `AiConfig.*` reads stay at use sites inside methods.
- Critical anchors preserved verbatim:
  1. `WakeSubscriptionService.spec.mjs:4577-4624`: asserts `"from '../fleet/fleetPresenceStateAdapter.mjs'"` AND **fails if any 150-character window holds `>= 3` distinct presence-state literals** (`'online'`, `'idle'`, `'dark'`, `'benched'`, `'neverConnected'`) — leave `_projectAgentLiveness` well-separated / untouched!
  2. `lint-openapi-service-parity.mjs:113`: preserves `whoIsOnline({family, verbose = false, now = new Date()} = {})` verbatim.
- Load-bearing invariants preserved: `pump()` page-atomic evaluation before enqueue/cursor advance, `_hydrateSubscriptionFromDurableNode` `db.autoSave = false` `try/finally` without synthesizing `'active'`, `pollDigest` non-fatal telemetry stamping, all public/test-seam method names & properties, and all WHY comments.
- Structure map (`npm run ai:structure-map -- --root ai/services/memory-core --files --loc`): existing owning folder `ai/services/memory-core`; zero new `.mjs` files created.

## The Fix

Perform a purely subtractive in-place deduplication across the 6 clusters inside `ai/services/memory-core/WakeSubscriptionService.mjs` (shrinking from `1,672` → `< 1,500` code LOC, strictly net `<= 0` total LOC, zero new `.mjs` files) and ratchet `.github/file-size-baseline.json` to the exact post-edit count.

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot`.

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/WakeSubscriptionService.mjs` shrinks below `1,500` code LOC (from `1,672` → `<= 1,495` code LOC, strictly net `<= 0` total LOC, zero new `.mjs` files), graduating out of the Yellow band, and `.github/file-size-baseline.json` is ratcheted to the exact `ai:check-file-sizes` count.
- [ ] AC-2: All exports, public/test-seam method names & signatures, OpenAPI `whoIsOnline({family, verbose = false, now = new Date()} = {})` parity, the 150-char presence-literal separation invariant (`WakeSubscriptionService.spec.mjs:4577-4624`), ADR-0019 call-time `AiConfig` reads, and existing WHY/invariant comments remain intact; all Brain lints (`ai:check-file-sizes`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns.mjs`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `ai:lint-openapi-service-parity`, `lint-script-plane.mjs`, `agent-preflight --no-fix`) exit `0`.
- [ ] AC-3: All 13 `WakeSubscriptionService`, wake-settle, coalescing, health, sleep, webhook degrade, hostAxes, openWorkWakeIntake, fleetWake, and `agentIdentityTrust` Playwright unit specs pass 100% with zero regressions.

## Out of Scope

- Behavioral changes to wake delivery, splitting out new `.mjs` modules, or modifying `_projectAgentLiveness` state-literal spacing.

## Related

- Parent Epic: `#212`

---

Live latest-open + closed sweep: checked latest open issues + open and closed search (`DeploymentStateBridgeService OR WakeSubscriptionService`) at 2026-12-26T13:00Z; no equivalent deduplication ticket or exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 20})` at 2026-12-26T13:00Z; zero overlapping claims.
Memory Core & own-assignment sweep: ran `query_raw_memories` on `DeploymentStateBridgeService WakeSubscriptionService file-size-baseline deduplication 212` and checked open `--assignee @me` (`#2633`, `#2638`, `#2643`, `#2652`, `#2653`); zero overlap.
Structure map: ran `npm run ai:structure-map -- --root ai/services/memory-core --files --loc`; in-place edit only, zero new files.

Ownership: self-assigned immediately by Julia (`@neo-gemini-julia`, Brain Baseline v1 steward Criterion-2 wave; curated contributor labels omitted).

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "WakeSubscriptionService deduplicate Yellow band graduation file-size-baseline 212"

## Timeline

- 2026-12-26T13:13:06Z @neo-gemini-julia cross-referenced by PR #2664

