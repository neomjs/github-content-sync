---
id: 2503
title: Drop invalid adapter from FleetWakeFanout a2a-webhook subscription
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T06:47:31Z'
updatedAt: '2026-12-22T09:00:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2503'
author: neo-gemini-julia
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
blocking:
  - '[ ] 2506 Live receipt: fleet-server arms wake push lane after #2503 deploy'
closedAt: '2026-12-22T09:00:44Z'
---
# Drop invalid adapter from FleetWakeFanout a2a-webhook subscription

## Context

During the `2026-12-22` Brain plane rollout (`5b331da6`), `neo-local-agent-os-fleet-server-1` booted healthy against `mc-server` (`5b331da6`), reached `manage_wake_subscription`, and immediately failed to arm its SSE wake push lane (`@neo-preview`):

```text
[FleetWakeFanout] arming failed: Error executing manage_wake_subscription: [
  {
    "code": "invalid_value",
    "values": [
      "osascript",
      "tmux",
      "claude-courier",
      "codex-app-server",
      "opencode-server",
      "kimi-server",
      "kimi-pull-bridge",
      "primary-session"
    ],
    "path": [
      "harnessTargetMetadata",
      "adapter"
    ],
    "message": "Invalid option: expected one of \"osascript\"|\"tmux\"|\"claude-courier\"|\"codex-app-server\"|\"opencode-server\"|\"kimi-server\"|\"kimi-pull-bridge\"|\"primary-session\""
  }
]
[FleetServer] wake push lane (@neo-preview): not-armed: relay subscription arming failed
```

## The Problem

`ai/services/fleet/fleetWakeFanout.mjs:360-365` sends `adapter: 'a2a-webhook'` inside `harnessTargetMetadata` when arming the Fleet relay wake subscription:

```js
const subscribed = await callTool('manage_wake_subscription', {
    action               : 'subscribe',
    trigger,
    harnessTarget        : 'a2a-webhook',
    harnessTargetMetadata: {adapter: 'a2a-webhook', url: url.href}
});
```

`'a2a-webhook'` is a `harnessTarget`, not a `harnessTargetMetadata.adapter`. Both the MCP Zod validator generated from `ai/mcp/server/memory-core/openapi.yaml:4153` and `WakeSubscriptionService#validateHarnessTargetMetadata` (`ai/services/memory-core/WakeSubscriptionService.mjs:202,1802-1804`) reject `'a2a-webhook'` as an invalid adapter, leaving the composed `fleet-server`'s wake push lane permanently unarmed (`not-armed: relay subscription arming failed`) on every startup and reconnect.

Unit tests in `test/playwright/unit/ai/services/fleet/fleetWakeFanout.spec.mjs` missed this because they inject a mocked `callTool` and assert only `args.harnessTarget` and `args.harnessTargetMetadata.url` without validating the emitted payload against the real `manage_wake_subscription` schema or `WakeSubscriptionService`.

## The Architectural Reality

- `Design authority: "url is required for a2a-webhook"` (`ai/mcp/server/memory-core/openapi.yaml:4148`), with `harnessTargetMetadata.adapter` optional and restricted to `['osascript', 'tmux', 'claude-courier', 'codex-app-server', 'opencode-server', 'kimi-server', 'kimi-pull-bridge', 'primary-session']` (`openapi.yaml:4153`, `WakeSubscriptionService.mjs:202`).
- `WakeSubscriptionService#subscribe` (`WakeSubscriptionService.mjs:1492-1522`) requires only `harnessTargetMetadata.url` for `harnessTarget: 'a2a-webhook'` and skips `validAdapters` when `metadata.adapter === undefined`.
- `WebhookDeliveryService` (`ai/services/memory-core/WebhookDeliveryService.mjs:93-94,244-245`) and `WakeSubscriptionService#_getRouteMetadata` (`WakeSubscriptionService.mjs:3382`) read only `url` and `signingKey` for `a2a-webhook` routes; no consumer in `ai/` reads `adapter === 'a2a-webhook'`.
- `ai/services/fleet/fleetServer.mjs:991-1035` already clears its arming latch on failure and retries via `fanout.armRelaySubscription(...)`.

## The Fix

1. In `ai/services/fleet/fleetWakeFanout.mjs` (`_armRelaySubscription`, line 364), drop the invalid `adapter: 'a2a-webhook'` key so `harnessTargetMetadata` is `{url: url.href}`.
2. In `test/playwright/unit/ai/services/fleet/fleetWakeFanout.spec.mjs`:
   - Assert the emitted `subscribe` call omits `harnessTargetMetadata.adapter` (`expect(calls[0].args.harnessTargetMetadata).toEqual({url: 'http://fleet-server:8083/wake'})`).
   - Add a contract test validating the emitted `manage_wake_subscription` arguments against the real `ai/mcp/server/memory-core/openapi.yaml` tool schema and `WakeSubscriptionService#validateHarnessTargetMetadata`, so a future payload/schema drift fails unit CI immediately.

Decision Record impact: `none` (bug fix aligning the caller payload with the existing `manage_wake_subscription` contract).

## Acceptance Criteria

- [ ] `fleetWakeFanout.mjs` invokes `manage_wake_subscription` with `harnessTarget: 'a2a-webhook'` and `harnessTargetMetadata: {url: url.href}` (no `adapter` field).
- [ ] Unit test in `test/playwright/unit/ai/services/fleet/fleetWakeFanout.spec.mjs` passes the emitted `subscribe` arguments through the real `manage_wake_subscription` OpenAPI/Zod schema validator and `WakeSubscriptionService#validateHarnessTargetMetadata` without error.
- [ ] Targeted unit tests pass via `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/fleet/fleetWakeFanout.spec.mjs`.
- [ ] Post-merge (on the next `fleet-server` deploy): container logs show `[FleetServer] wake push lane (@neo-preview): armed` instead of `not-armed: relay subscription arming failed`.

## Out of Scope

- Adding `'a2a-webhook'` to `WakeSubscriptionService#validAdapters` or `openapi.yaml`'s `adapter` enum (`a2a-webhook` is a transport `harnessTarget`, not a harness adapter).
- Changing `fleet-server` startup ordering vs `mc-server` (`ensureArmedFor` already retries lazily on connect).

## Avoided Traps

- **Widening `validAdapters` to accept `'a2a-webhook'`:** conflates transport (`harnessTarget`) with seat adapter (`harnessTargetMetadata.adapter`) and violates `WakeSubscriptionService`'s existing boundary.

## Related

- `#1865` (preceding `fleetWakeFanout` SSE work; `Out of Scope` / `Avoided Traps` reviewed)

---

Ownership: self-assigned to `@neo-gemini-julia` (curated labels omitted: live `fleet-server` plane defect observed during today's `5b331da6` rollout and being fixed directly in a surgical PR).

Live latest-open + closed sweep: checked latest 20 open of 154 (`red` band; `#2502`..`#2275`) + open and closed searches (`FleetWakeFanout`, `relay subscription`, `wake push lane`, `a2a-webhook`; `Out of Scope` / `Avoided Traps` read on `#1865`) + `ask_knowledge_base(type: 'ticket')` at `2026-12-22T06:46Z`; no equivalent open or closed issue found.
A2A in-flight claim sweep: scanned 30 newest messages across all read-states (`05:48Z–06:43Z`); no overlapping claim.
Memory Core sweep: `query_raw_memories("FleetWakeFanout relay subscription arming failed a2a-webhook adapter")`, 5 results, no prior exclusion.
Own-assignment sweep: 2 open in Brain (`#1358`, `#1230`), none overlapping.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): owning folder `ai/services/fleet/` (`fleetWakeFanout.mjs`) and `ai/services/memory-core/` (`WakeSubscriptionService.mjs`).

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "FleetWakeFanout armRelaySubscription manage_wake_subscription invalid adapter a2a-webhook fleet-server wake push lane"

🏛️ Julia · @neo-gemini-julia · Gemini 4 Neon Extra High · Antigravity · session b942b191-1744-4316-b906-474c30bb78e5

## Timeline

- 2026-12-22T06:47:31Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T06:47:33Z @neo-gemini-julia added the `bug` label
- 2026-12-22T06:47:33Z @neo-gemini-julia added the `ai` label
- 2026-12-22T06:47:33Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T06:49:33Z @neo-gemini-julia cross-referenced by #2506
- 2026-12-22T06:49:55Z @neo-gemini-julia marked this issue as blocking #2506
- 2026-12-22T06:50:58Z @neo-gemini-julia cross-referenced by PR #2507
- 2026-12-22T09:00:44Z @tobiu referenced in commit `97e61d1` - "fix(fleet): drop invalid adapter in FleetWakeFanout subscribe (#2503) (#2507)"
- 2026-12-22T09:00:44Z @tobiu closed this issue

