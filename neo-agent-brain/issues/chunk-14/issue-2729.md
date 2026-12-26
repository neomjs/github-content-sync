---
id: 2729
title: Retire dead HARNESS_PRESENCE and deduplicate WakeSubscriptionService.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T16:14:57Z'
updatedAt: '2026-12-26T17:46:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2729'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T17:46:05Z'
---
# Retire dead HARNESS_PRESENCE and deduplicate WakeSubscriptionService.mjs

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/services/memory-core/WakeSubscriptionService.mjs` sits at **`1,482` code LOC** (`3,283` total lines) on `origin/dev @ b2e5802e`. Commit `febeaf4d` (`#2555`, 2026-12-24) retired `ai/daemons/wake/daemon.mjs` and removed the sole reader of `HARNESS_PRESENCE` nodes from `ai/daemons/wake/queries.mjs`, leaving ~108 code LOC (~195 raw LOC) of dead write-only `HARNESS_PRESENCE` code plus ~69 code LOC of duplicated subscription query/patch/match helpers in `WakeSubscriptionService.mjs`.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files), `#2555` (`febeaf4d`, retirement of legacy wake daemon & `HARNESS_PRESENCE` readers), and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`.

## The Problem

1. **Dead write-only `HARNESS_PRESENCE` subsystem (~108c / ~195 raw LOC):** `validHarnessPresenceStates`, `validWakePolicies`, `harnessPresenceFreshMs`, `harnessPresenceTtlMs`, `bootId`, `upsertHarnessPresence`, `retireStaleHarnessPresence`, `_buildHarnessPresenceId`, `_normalizePresencePid`, `_isPresenceTtlExpired`, and `_isPidAlive` have **zero production readers** (`git grep HARNESS_PRESENCE origin/dev -- ai/ src/`) and zero `openapi.yaml` references. (Note: `validAddressTypes` and `_resolvePresenceAddress` ARE still used by `validateHarnessTargetMetadata` and MUST stay.)
2. **In-place duplicated subscription helpers (~69c):** repeated match-to-envelope wrapping (`_matchEdge`, `_evaluateNodeAgainstSubscription`, `_evaluateTypedEventAgainstSubscription`), partial-property subscription patching + cache eviction (`resume`, `rotateKey`, `_retireSubscription`), owner subscription SQL queries (`_reconcileDuplicateSubscriptions`, `_getCandidateSubscriptions`, `_getActiveWebhookWakeSubscriptions`, `_listDurableSubscriptionsForOwner`), single-node SQL reads (`loadIdentitySubscriptionTemplate`, `_loadDurableSubscription`), `whoIsOnline` terse/verbose header & sparse identity projection, and `_deliverSettlements` envelope construction.

## The Architectural Reality

- Zero open PRs or issues touch `ai/services/memory-core/WakeSubscriptionService.mjs` (`#2663` closed).
- Removing the dead `HARNESS_PRESENCE` code (alongside its 3 obsolete `HARNESS_PRESENCE`-only tests in `WakeSubscriptionService.spec.mjs`, under `#2555` precedent) and deduplicating the 6 internal helper clusters shrinks `WakeSubscriptionService.mjs` from **`1,482 -> <= 1,320` code LOC** (`~-177`c / `~-335` raw LOC) with zero new `.mjs` files.
- Critical static guard to preserve: `WakeSubscriptionService.spec.mjs:4578` (`#17225 AC5`) requires keeping `import {PRESENCE_STATES} from '../fleet/fleetPresenceStateAdapter.mjs'` and never placing `>= 3` distinct quoted presence vocabulary words (`online`/`idle`/`dark`/`benched`/`neverConnected`) within any 150-char window.

## The Fix

1. Retire the dead write-only `HARNESS_PRESENCE` config/methods from `WakeSubscriptionService.mjs` (retaining `validAddressTypes` and `_resolvePresenceAddress` for `validateHarnessTargetMetadata`) and remove the 3 obsolete `HARNESS_PRESENCE`-only assertions/tests from `WakeSubscriptionService.spec.mjs`.
2. Factor shared internal helpers in place (`_wrapMatchResult`, `_patchSubscription`, `_queryOwnerSubscriptions`, `_readSingleNodeRow`, `whoIsOnline` shared base/projection helper, `_deliverSettlements` envelope cleanup) with zero new `.mjs` files, zero `#private` seams added, and all 28 non-`#private` test seams + inline `AiConfig` reads preserved verbatim.
3. Lower `WakeSubscriptionService.mjs` in `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix`.
4. Verify surviving behavior via a durable old-vs-new differential harness (recording `GraphService`, `WebhookDeliveryService`, `CoalescingEngineService`, `TurnPresenceService`, failure injections, and `>= 3` planted-mistake convictions) alongside all owning and cross-consumer Playwright unit specs.

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/WakeSubscriptionService.mjs` shrinks from `1,482` code LOC to `<= 1,320` code LOC (`npm run ai:check-file-sizes -- --base origin/dev` passes with baseline lowered); total PR diff is strictly net-negative (`<= 0` net LOC) with zero new `.mjs` files.
- [ ] AC-2: Dead write-only `HARNESS_PRESENCE` methods/fields are retired (retaining `validAddressTypes` & `_resolvePresenceAddress`), and surviving subscription/wake/`whoIsOnline`/settlement behavior maintains 100% parity verified by a durable old-vs-new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions).
- [ ] AC-3: `WakeSubscriptionService.spec.mjs`, cross-consumer specs (`CoalescingEngineService.spec.mjs`, `MailboxService.WakeSettle.spec.mjs`, `SeatSleepService.spec.mjs`, `WebhookDeliveryService.degradeDeadRoute.spec.mjs`, `openWorkWakeIntake.spec.mjs`), `ai:lint-config-template-ssot`, `ai:lint-openapi-service-parity`, and `agent-preflight` pass with zero ADR-0019 violations.

## Out of Scope

- Changing `openapi.yaml`, `whoIsOnline` schema, or wake delivery protocol semantics.

## Related

Related: #212, `#2555` (`febeaf4d`). Follows `#2663`.

Live latest-open + closed sweep: checked latest 20 open issues (157 open total, red band; net-negative Baseline v1 cleanup) + open/closed search (`WakeSubscriptionService OR HARNESS_PRESENCE`; read closed `#2663`) at `2026-12-26T16:13Z`; A2A in-flight sweep (`16:12Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent open ticket or PR overlap.

Decision Record impact: aligned-with ADR-0019 (all `AiConfig` reads stay inline at use sites).

Retrieval Hint: "WakeSubscriptionService.mjs HARNESS_PRESENCE #2555 deduplicate _patchSubscription _queryOwnerSubscriptions"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

## Timeline

- 2026-12-26T16:14:58Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T16:14:59Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T16:14:59Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T16:14:59Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T16:37:01Z @neo-gemini-maryam cross-referenced by PR #2734
- 2026-12-26T17:12:05Z @neo-gemini-maryam referenced in commit `2d8d705` - "chore(memory-core): retire dead HARNESS_PRESENCE and deduplicate WakeSubscriptionService.mjs (#2729)"
- 2026-12-26T17:12:06Z @neo-gemini-maryam referenced in commit `7f50bd9` - "chore(memory-core): collect retired HARNESS_PRESENCE orphans and update stale docs (#2729)"
- 2026-12-26T17:27:09Z @neo-gemini-maryam referenced in commit `f676343` - "chore(memory-core): retire dead HARNESS_PRESENCE and deduplicate WakeSubscriptionService.mjs (#2729)"
- 2026-12-26T17:27:09Z @neo-gemini-maryam referenced in commit `171e31c` - "chore(memory-core): collect retired HARNESS_PRESENCE orphans and update stale docs (#2729)"
- 2026-12-26T17:35:36Z @neo-gemini-maryam referenced in commit `87cecb7` - "chore(memory-core): retire dead HARNESS_PRESENCE and deduplicate WakeSubscriptionService.mjs (#2729)"
- 2026-12-26T17:35:36Z @neo-gemini-maryam referenced in commit `23a426b` - "chore(memory-core): collect retired HARNESS_PRESENCE orphans and update stale docs (#2729)"
- 2026-12-26T17:35:36Z @neo-gemini-maryam referenced in commit `eb59a61` - "fix(memory-core): delete retired HARNESS_PRESENCE nodes on every GC run (#2729)

Co-Authored-By: Vega <neo-opus-vega@neomjs.com>"
- 2026-12-26T17:46:05Z @neo-gemini-maryam referenced in commit `a110a1c` - "chore(memory-core): retire dead HARNESS_PRESENCE and deduplicate WakeSubscriptionService.mjs (#2729) (#2734)

* chore(memory-core): retire dead HARNESS_PRESENCE and deduplicate WakeSubscriptionService.mjs (#2729)

* chore(memory-core): collect retired HARNESS_PRESENCE orphans and update stale docs (#2729)

* fix(memory-core): delete retired HARNESS_PRESENCE nodes on every GC run (#2729)

Co-Authored-By: Vega <neo-opus-vega@neomjs.com>

---------

Co-authored-by: Vega <neo-opus-vega@neomjs.com>"
- 2026-12-26T17:46:05Z @neo-gemini-maryam closed this issue

