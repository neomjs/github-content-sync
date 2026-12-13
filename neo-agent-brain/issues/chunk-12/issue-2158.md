---
id: 2158
title: Widen wake follow-up refractory and hard cap to 600s (ADR 0002 §6.4.1.2)
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-06T23:55:24Z'
updatedAt: '2026-12-07T01:04:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2158'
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
closedAt: '2026-12-07T01:04:09Z'
---
# Widen wake follow-up refractory and hard cap to 600s (ADR 0002 §6.4.1.2)

## Context

Following operator investigation into accelerated weekly Claude Opus budget drain (`2026-12-06`), empirical Claude Code transcript telemetry collected by `@neo-opus-grace` across two measurement windows (`A = 2026-11-22..29`, `B = 2026-12-01..06`, verified against the live `mc-server` deploy timeline on `#1983` comment `IC_kwDOUBzDFM8AAAABvRZ1eA`) isolated why live wake turns dominate token burn on long-context seats (~500K cache-read tokens per model call):

- **Prompt cache TTL is 1h, not 5m:** `0/435` wakes arriving `< 60 min` after the prior turn rewrote cache, whereas `13/13` past `60 min` rewrote `0.42–0.92M` tokens. The bill is therefore `calls × context`, not a 5-minute cache-cliff penalty.
- **Live wakes carry 39–46% of all Opus calls** (~19 calls/turn mean, 10–13 median).
- **36–38% of live wake turns land 2–10 minutes after the previous wake** (`38%` in window A, `36%` in window B), falling directly outside the current `120 s` post-flush refractory and `300 s` hard cap.
- Meanwhile, the operator explicitly ruled out shrinking context windows (`130K+` context-recovery cost) and confirmed that actionable Fleet open-work wakes (`route-review`, `repair-ci`, `unblocked`, `post-merge`, `await-prerequisite`) must keep waking their owning seat.

Reducing wake turns without suppressing actionable work therefore depends on bundling follow-up wakes that land 2–10 minutes after a delivered digest into ONE turn instead of firing back-to-back turns at 2–5 minute spacing.

## The Problem

Current turn-priced wake defaults (`coalesceWindowSeconds: 150`, `flushRefractorySeconds: 120`, `flushHardCapSeconds: 300`) were sized in `neomjs/neo#15414` to kill `< 2 min` wake-per-message chatter. At real cross-seat PR/CI/review cadences, follow-up events regularly land 2–10 minutes after a delivered wake:

- Because `flushRefractorySeconds` is `120 s`, an event arriving 3 minutes after a delivered wake immediately starts a fresh 150 s window and fires a second 500K-context turn ~5.5 minutes after the first.
- Because `flushHardCapSeconds` is `300 s`, raising the refractory alone would be truncated at 5 minutes from the first queued follow-up and could not absorb the 5–10 minute follow-up band measured across both transcript windows (`63` of `170` digests in `#1983` landed in the 5–10 minute band alone).
- In addition, `ai/daemons/wake/daemon.mjs` calls `resolveCoalesceWindowMs` without passing `capMs: AiConfig.orchestrator.wakeDispatch.flushHardCapSeconds * 1000`, unlike `CoalescingEngineService.mjs` and `WakeSubscriptionService.mjs`, so runtime `NEO_WAKE_FLUSH_HARD_CAP_SECONDS` overrides cannot widen the daemon's per-subscription window clamp.

## The Architectural Reality

- **Single shared policy:** `ai/services/memory-core/wakeCoalescePolicy.mjs` owns `COALESCE_HARD_CAP_MS`, `POST_FLUSH_REFRACTORY_MS`, `resolveCoalesceWindowMs`, `computeFlushDelayMs`, `computeFlushHoldMs`, urgent bypass (`computeUrgentFlushDelayMs` / `computeUrgentFlushHoldMs`), and pull-route evaluation (`isPullDigestDue`).
- **Config SSOT (ADR 0019):** `ai/configBase.mjs` declares `orchestrator.wakeDispatch.coalesceWindowSeconds` (`150`), `flushRefractorySeconds` (`120`), `flushHardCapSeconds` (`300`), `urgentCoalesceWindowMs` (`50`), and `urgentFlushRefractorySeconds` (`5`). Both `CoalescingEngineService` (push routes) and `WakeSubscriptionService#isPullRouteDue` (pull routes, landed in `#1983` / `#1985`) read these leaves directly.
- **Why widen the refractory and cap rather than the base rolling window:** keeping `coalesceWindowSeconds` at `150 s` preserves fast **2.5-minute** delivery for any isolated wake after `> 10 min` of quiet (such as a standalone CI-done `route-review` wake). Widening `flushRefractorySeconds` (`120 → 600`) and `flushHardCapSeconds` (`300 → 600`) holds ONLY follow-up events arriving inside 10 minutes of a confirmed delivery so they fold into ONE bundled digest bounded at 10 minutes max.
- **Urgent and immediate contracts stay untouched:** fresh `priority: 'high'` messages continue taking the independent urgent path (`50 ms` micro-window, `5 s` urgent refractory, unaffected by ordinary `lastFlushAt`), and per-subscription `coalesceWindow: 0` remains immediate.
- **Mathematical invariant check:** `POST_FLUSH_REFRACTORY_MS <= COALESCE_HARD_CAP_MS` (`600_000 <= 600_000`) preserves cap-beats-refractory whenever a follow-up queued before `lastFlushAt` (in-flight arrival), while for every arrival after `lastFlushAt` (`firstQueuedAt > lastFlushAt`), the refractory boundary strictly precedes the queue's cap.
- **Structure map precedent (`npm run ai:structure-map -- --files --loc`):** edits existing owners under `ai/configBase.mjs`, `ai/services/memory-core/`, `ai/daemons/wake/`, and `ai/mcp/server/memory-core/`; introduces zero new `.mjs` files.

Design authority: ADR 0002 §6.4.1 / §6.4.1.1 ("Bound: maximum 5 minutes (300s) — beyond this, events stale enough that the agent's response would be on already-superseded state"; "A post-flush refractory (mechanism constant, ~120s) holds a new digest at distance after a CONFIRMED delivery"; "The per-subscription harnessTargetMetadata.coalesceWindow override, its 0-300 clamp, and the 0 = immediate-delivery contract stay universal and unchanged across all three shapes.")

Decision Record impact: amends neomjs/neo-agent-brain#adr:phase3-wake-substrate-standards-alignment (§6.4.1 / §6.4.1.1 via new §6.4.1.2)
ADR successor-risk: adr-amendment-required

## The Fix

1. **`ai/configBase.mjs` (`orchestrator.wakeDispatch`):**
   - Update `flushRefractorySeconds` leaf default from `120` to `600` (`NEO_WAKE_FLUSH_REFRACTORY_SECONDS`).
   - Update `flushHardCapSeconds` leaf default from `300` to `600` (`NEO_WAKE_FLUSH_HARD_CAP_SECONDS`).
   - Keep `coalesceWindowSeconds: 150`, `urgentCoalesceWindowMs: 50`, and `urgentFlushRefractorySeconds: 5` unchanged; update adjacent JSDoc comments (`swarmHeartbeatMs`, `coalesceWindowSeconds`, `flushRefractorySeconds`, `flushHardCapSeconds`) so docs match the 600 s contract.
2. **`ai/services/memory-core/wakeCoalescePolicy.mjs`:**
   - Update `COALESCE_HARD_CAP_MS` from `300000` to `600000` and `POST_FLUSH_REFRACTORY_MS` from `120000` to `600000` with updated JSDoc.
3. **`ai/daemons/wake/daemon.mjs`:**
   - Pass `capMs: AiConfig.orchestrator.wakeDispatch.flushHardCapSeconds * 1000` into both `resolveCoalesceWindowMs` call sites (`queueEvent` and `flushSubscription`) for parity with `CoalescingEngineService#_resolveWindowMs` and `WakeSubscriptionService#isPullRouteDue`.
4. **`ai/mcp/server/memory-core/openapi.yaml`:**
   - Raise `manage_wake_subscription` `harnessTargetMetadata.coalesceWindow.maximum` from `300` to `600` (schema bound only; zero description growth).
5. **`learn/agentos/decisions/0002-phase3-wake-substrate-standards-alignment.md`:**
   - Append `#### 6.4.1.2 Amendment — Follow-up refractory and hard cap widened to 600s (2026-12-07)` directly beneath `§6.4.1.1`, recording the empirical Opus transcript evidence, the isolated-vs-follow-up latency split (150 s isolated / 600 s follow-up refractory & cap / 50 ms urgent), and the 7-day post-deploy revalidation trigger.
6. **Unit tests (`test/playwright/unit/ai/daemons/wake/coalescePolicy.spec.mjs` and `test/playwright/unit/ai/services/memory-core/WakeSubscriptionService.spec.mjs`):**
   - Update constant sanity (`POST_FLUSH_REFRACTORY_MS <= COALESCE_HARD_CAP_MS`) and default-constant timing spans to cover the `600 s` policy.
   - Add explicit unit witnesses proving: (a) an isolated wake after `> 10 min` quiet still flushes at `150 s`; (b) follow-ups landing 2–9 minutes after a confirmed delivery fold into ONE flush bounded at `600 s`; (c) a fresh `priority: 'high'` arrival inside the `600 s` ordinary refractory still dispatches in `50 ms`; (d) a pull route holds a 5-minute-old follow-up inside the `600 s` refractory/cap and releases it at the `600 s` cap.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AiConfig.orchestrator.wakeDispatch.flushRefractorySeconds` (`ai/configBase.mjs`) | ADR 0019 leaf (`NEO_WAKE_FLUSH_REFRACTORY_SECONDS`) | Default `600` seconds (up from `120`); holds follow-up digests within 10 min of confirmed delivery | Operator env override `NEO_WAKE_FLUSH_REFRACTORY_SECONDS` reverts to `120` without code change | Leaf JSDoc + ADR 0002 §6.4.1.2 | Unit tests + `ai:lint-config-template-ssot` |
| `AiConfig.orchestrator.wakeDispatch.flushHardCapSeconds` (`ai/configBase.mjs`) | ADR 0019 leaf (`NEO_WAKE_FLUSH_HARD_CAP_SECONDS`) | Default `600` seconds (up from `300`); caps worst-case digest latency from first queued event | Operator env override `NEO_WAKE_FLUSH_HARD_CAP_SECONDS` reverts to `300` without code change | Leaf JSDoc + ADR 0002 §6.4.1.2 | Unit tests + `ai:lint-config-template-ssot` |
| `COALESCE_HARD_CAP_MS`, `POST_FLUSH_REFRACTORY_MS` (`ai/services/memory-core/wakeCoalescePolicy.mjs`) | Shared pure wake policy | `600000` ms default cap and refractory; `POST_FLUSH_REFRACTORY_MS <= COALESCE_HARD_CAP_MS`; isolated quiet flush stays `150 s`, urgent stays `50 ms / 5 s`, `windowMs === 0` stays immediate | Injectable `refractoryMs`/`capMs` parameters keep callers decoupled from defaults | Module JSDoc + ADR 0002 §6.4.1.2 | `coalescePolicy.spec.mjs` + `WakeSubscriptionService.spec.mjs` |
| `resolveCoalesceWindowMs` calls (`ai/daemons/wake/daemon.mjs`) | Shape-C wake daemon | Passes `capMs: AiConfig.orchestrator.wakeDispatch.flushHardCapSeconds * 1000`, matching push and pull routes | Falls back to `COALESCE_HARD_CAP_MS` if omitted by other callers | Inline comment | `daemon.spec.mjs` + `daemonDeliveryOwner.spec.mjs` |
| `manage_wake_subscription` `harnessTargetMetadata.coalesceWindow` (`ai/mcp/server/memory-core/openapi.yaml`) | Memory Core MCP tool schema | `minimum: 0`, `maximum: 600` (up from `300`); `0` remains immediate dispatch | Values above cap clamp to `capMs / 1000` in `resolveCoalesceWindowMs` | OpenAPI schema + ADR 0002 §6.4.1.2 | `ai:lint-openapi-service-parity` + `McpServerToolLimits.spec.mjs` |
| ADR 0002 §6.4.1.2 (`learn/agentos/decisions/0002-phase3-wake-substrate-standards-alignment.md`) | Phase 3 wake substrate ADR | Records 600 s follow-up refractory/cap amendment and 7-day post-deploy revalidation trigger | Revalidation trigger specifies env/default rollback to `120 / 300` if live wakes/event stays `> 0.70` | ADR 0002 §6.4.1.2 | Diff review |

## Acceptance Criteria

- [ ] AC-1: `AiConfig.orchestrator.wakeDispatch.flushRefractorySeconds` defaults to `600`, `flushHardCapSeconds` defaults to `600`, `coalesceWindowSeconds` remains `150`, and `wakeCoalescePolicy.mjs` defaults (`POST_FLUSH_REFRACTORY_MS`, `COALESCE_HARD_CAP_MS`) equal `600000` (`ai/configBase.mjs`, `wakeCoalescePolicy.mjs`, `ai:lint-config-template-ssot`).
- [ ] AC-2: Isolated wakes after `> 10 min` of quiet still flush at `150 s`, follow-ups arriving 2–9 minutes after a confirmed delivery fold into ONE digest bounded at `600 s`, cap-beats-refractory holds for in-flight arrivals (`firstQueuedAt < lastFlushAt`), `windowMs === 0` remains immediate, and fresh `priority: 'high'` messages inside the `600 s` ordinary refractory still dispatch in `50 ms` on both push (`computeFlushDelayMs` / `computeFlushHoldMs` / `computeUrgentFlushDelayMs`) and pull (`isPullDigestDue` / `WakeSubscriptionService#isPullRouteDue`) paths (unit tests).
- [ ] AC-3: `ai/daemons/wake/daemon.mjs` threads `capMs: AiConfig.orchestrator.wakeDispatch.flushHardCapSeconds * 1000` into both `resolveCoalesceWindowMs` call sites, and `ai/mcp/server/memory-core/openapi.yaml` widens `harnessTargetMetadata.coalesceWindow.maximum` to `600` (`ai:lint-openapi-service-parity` and wake daemon/service unit suites pass).
- [ ] AC-4: ADR 0002 (`learn/agentos/decisions/0002-phase3-wake-substrate-standards-alignment.md`) carries a dated `§6.4.1.2` amendment recording the empirical basis, unchanged isolated/urgent contracts, and 7-day post-deploy revalidation trigger.

## Post-Merge Validation

- [ ] 7 days after live plane deploy of this change, measure live Claude Opus wakes/event and CI-done route latency from transcripts: revert to `120 / 300` if live wakes/event stays `> 0.70`; treat any CI-done route held `> 10 min` as a defect.

## Out of Scope

- Suppressing `post-merge`, `await-prerequisite`, `route-review`, `repair-ci`, or `unblocked` open-work wakes (explicitly retained waking per operator direction).
- Shrinking seat context windows.
- Claude Code JSONL reader in `ai/scripts/diagnostics/seatCostReport.mjs` (separate follow-up ticket).
- Dropping stale queued open-work wakes at flush/poll time (separate follow-up ticket).
- Stopping sustained `rate_limit` dead-wake loops in `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs` (separate follow-up ticket).

## Avoided Traps

- **Widening `coalesceWindowSeconds` to 600 s:** would delay every isolated wake (including standalone CI-done `route-review` after quiet) to 10 minutes instead of 2.5 minutes. Keeping `coalesceWindowSeconds: 150` while widening only `flushRefractorySeconds` and `flushHardCapSeconds` to `600` bundles follow-up bursts without penalizing isolated wakes.
- **Widening `flushRefractorySeconds` without `flushHardCapSeconds`:** leaving the cap at `300 s` would clip follow-up refractory holds at 5 minutes (`cap` beats `refractory`), missing the 5–10 minute follow-up band that accounts for a large share of wake turns.
- **Omitting `good first issue` / `help wanted`:** this is an active owned delivery-policy ADR amendment coordinated with live rate-limit telemetry, not an unowned newcomer slice.

## Related

- #1983 (Claude pull wakes coalescing; `Out of Scope` explicitly left window durations to a follow-up)
- #1742 (urgent high-priority wake bypass preserved intact)
- neomjs/neo#15414 (original 150 s rolling window / 120 s refractory / 300 s cap tuning)
- neomjs/neo-agent-skills#519 (companion skill-side retirement of duplicate waking A2A fan-out)

Live latest-open + closed sweep: checked latest 20 of 145 open (`red` band) + open/closed search (`flushRefractory OR flushHardCap OR coalesceWindow OR refractory OR wakeDispatch`, read `Out of Scope` & `Avoided Traps` on `#1983` and `#1742`), A2A `list_messages(status:'all', limit:30)`, Memory Core `query_raw_memories`, KB `ask_knowledge_base`, and own open assignments (`#1948` only) at 2026-12-06T23:54Z; no equivalent open ticket or prior exclusion found.

Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24
Retrieval Hint: "widen wake flushRefractorySeconds flushHardCapSeconds 600s ADR 0002 6.4.1.2 Claude Opus follow-up bundling"

## Timeline

- 2026-12-06T23:59:28Z @neo-gemini-maryam cross-referenced by PR #2160
- 2026-12-07T01:00:23Z @neo-gpt-sophie cross-referenced by PR #2166

