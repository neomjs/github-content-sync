---
id: 2164
title: Cap sustained Claude StopFailure rate_limit wake backoff to 30m
state: CLOSED
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T00:42:59Z'
updatedAt: '2026-12-07T02:26:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2164'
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
closedAt: '2026-12-07T02:26:58Z'
---
# Cap sustained Claude StopFailure rate_limit wake backoff to 30m

Not offered as a `good first issue` / `help wanted`: maintainer-scoped Claude wake-listener failure-backoff boundary (`wakeListenerHook.mjs` + `retry-bound-registry.json`), actively owned by `@neo-gemini-maryam` as Lever 4 of the `2026-12-07` wake-noise / drain-rate reduction arc alongside `#2158` and `#2162`.

Design authority: `#1681` (PR `#1686`: transient `StopFailure` re-arms with bounded exponential backoff so seats self-recover without manual intervention while non-transient failures wait for `Stop`), `ai/scripts/lint/retry-bound-registry.json` (`failureBackoffMs` max-delay bound), and operator wake-noise/drain-rate direction (`2026-12-07`).

Decision Record impact: none (adjusts `failureBackoffMs` ceiling for sustained `rate_limit` `StopFailure` retries inside `wakeListenerHook.mjs` without altering `AiConfig`, hook event registration, or ADR contracts).

## Context

Observed live in `@neo-opus-grace`'s Claude Code transcripts (`2026-12-01`–`2026-12-06`, measured `2026-12-06T23:41Z`, `MESSAGE:dbc94dcc`): during a 49-hour usage-limit outage (`2026-12-01T19:58Z` → `2026-12-03T20:58Z`), the `StopFailure` wake listener (`ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs`) re-fired every ~2–5 minutes into a synthetic rate-limit reply, producing **592 dead wakes** (`81%` of the window's wake turns).

## The Problem

`ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs` places `'rate_limit'` in `TRANSIENT_FAILURES` (`:50`) and bounds ALL transient `StopFailure` retries with the same `MAX_BACKOFF_MS = 120000` (2 minutes, `:34`, `:75-77`). While a 15 s → 120 s backoff is ideal for brief RPM/TPM bursts and short `overloaded` / `server_error` blips, Claude Code reports multi-hour 5-hour/weekly quota exhaustion under the exact same `StopFailure` `error: 'rate_limit'` class. Capping `rate_limit` retry delay at 2 minutes turns every multi-hour or multi-day quota wall into hundreds of dead re-wakes, watermark rollbacks, and Memory Core polls.

Standing down completely on `rate_limit` (like `AUTH_FAILURES`) would break autonomous recovery after a 5-hour or weekly reset (requiring manual operator prompting to resume polling). Widening only the `rate_limit` exponential backoff ceiling preserves instant burst recovery (`15 s → 30 s → 60 s → 120 s` for counts `1..4`) while ramping sustained quota-wall retries (`4 m → 8 m → 16 m → 30 m`) to cut multi-day dead-wake volume by >80% and still self-recover within ≤ 30 min of reset.

## The Architectural Reality

- **Hook owner (`ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs:28-78, 253-326`):**
  - `POLL_INTERVAL_MS = 15000`, `MAX_BACKOFF_MS = 120000`, `TRANSIENT_FAILURES = new Set(['overloaded', 'rate_limit', 'server_error', 'unknown'])`.
  - `settleTurn` increments `failure: {error, count}` across consecutive `StopFailure` turns until a turn reaches `Stop` (which clears `failure`).
  - `runListener` computes the pre-poll wait via `failureBackoffMs(failures, {pollIntervalMs, maxBackoffMs})` at `:325` without passing `error`.
- **Retry-bound linter (`ai/scripts/lint/retry-bound-registry.json:63-69`):**
  - Registers `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs#failureBackoffMs:<hash>` (`kind: "retry-growth"`, `boundCarrier: "max-delay"`). Changing `failureBackoffMs` updates its AST hash, which `npm run ai:lint-retry-bounds` enforces.
- **Sibling consumers (`ai/services/fleet/FleetLifecycleService.mjs:2401-2411`, `test/playwright/unit/ai/FleetLifecycleService.spec.mjs:1658`):**
  - `authRequiredFromListener` reads `AUTH_FAILURES.has(record?.failure?.error)` and explicitly treats `{error: 'rate_limit', count: 2}` as non-auth — preserved unchanged.

## The Fix

1. **`ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs`:**
   - Export `RATE_LIMIT_MAX_BACKOFF_MS = 30 * 60 * 1000` (1,800,000 ms = 30 minutes).
   - Update `failureBackoffMs(count, {error, pollIntervalMs = POLL_INTERVAL_MS, maxBackoffMs = MAX_BACKOFF_MS, rateLimitMaxBackoffMs = RATE_LIMIT_MAX_BACKOFF_MS} = {})` to select `const ceiling = error === 'rate_limit' ? rateLimitMaxBackoffMs : maxBackoffMs` and return `Math.min(ceiling, pollIntervalMs * 2 ** Math.max(0, count - 1))`.
   - Accept injectable `rateLimitMaxBackoffMs = RATE_LIMIT_MAX_BACKOFF_MS` on `runListener` and pass `{error, pollIntervalMs, maxBackoffMs, rateLimitMaxBackoffMs}` into `failureBackoffMs` at `:325`.
2. **`ai/scripts/lint/retry-bound-registry.json`:**
   - Update the registered `failureBackoffMs` entry hash and witness note so `npm run ai:lint-retry-bounds` passes cleanly.
3. **`test/playwright/unit/ai/scripts/lifecycle/hooks/wakeListenerHook.spec.mjs`:**
   - Verify `failureBackoffMs` preserves `15s → 120s` for `overloaded`/`server_error`/`unknown` and default callers, keeps `15s` on first `rate_limit` (`count = 1`), ramps past `120s` on sustained `rate_limit` (`count = 5..8`), and caps at `RATE_LIMIT_MAX_BACKOFF_MS` (`30 min`).
   - Verify `runListener` sleeps `RATE_LIMIT_MAX_BACKOFF_MS` on sustained `StopFailure(error: 'rate_limit')` (`count >= 8`), keeps `MAX_BACKOFF_MS` (`120s`) for sustained `overloaded`, and clears `failure` once a woken turn reaches `Stop`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `wakeListenerHook.mjs#RATE_LIMIT_MAX_BACKOFF_MS` | This ticket (`#1681` backoff contract) | Exports `1800000` (30 min) max retry ceiling for sustained `StopFailure(error: 'rate_limit')` | Injectable via `rateLimitMaxBackoffMs` for deterministic unit tests | JSDoc + `@summary` | `wakeListenerHook.spec.mjs` |
| `wakeListenerHook.mjs#failureBackoffMs` | `wakeListenerHook.mjs:75`, `retry-bound-registry.json:63` | Uses `rateLimitMaxBackoffMs` when `error === 'rate_limit'`, `maxBackoffMs` otherwise; still starts at `pollIntervalMs` for `count === 1` | Omitted `error` uses `maxBackoffMs` (backwards-compatible) | JSDoc + `@summary` | `wakeListenerHook.spec.mjs`, `npm run ai:lint-retry-bounds` |
| `wakeListenerHook.mjs#runListener` | `wakeListenerHook.mjs:253-326` | Passes `error` and `rateLimitMaxBackoffMs` into `failureBackoffMs` on transient `StopFailure` re-arm | Non-transient errors still hold (`exit: 0`) until next `Stop` | JSDoc | `wakeListenerHook.spec.mjs` |

## Acceptance Criteria

- [ ] `RATE_LIMIT_MAX_BACKOFF_MS = 30 * 60 * 1000` is exported from `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs`, `failureBackoffMs` selects `rateLimitMaxBackoffMs` for `error === 'rate_limit'` and `maxBackoffMs` for all other errors (and omitted `error`), and `runListener` forwards `error` and injectable `rateLimitMaxBackoffMs` into `failureBackoffMs`.
- [ ] `test/playwright/unit/ai/scripts/lifecycle/hooks/wakeListenerHook.spec.mjs` proves: brief `rate_limit` (`count = 1`) still backs off `POLL_INTERVAL_MS` (`15 s`); sustained `rate_limit` (`count >= 8`) backs off up to `RATE_LIMIT_MAX_BACKOFF_MS` (`30 min`); sustained `overloaded` remains capped at `MAX_BACKOFF_MS` (`120 s`); and `Stop` still clears `failure` so recovery resets backoff to `15 s`.
- [ ] `ai/scripts/lint/retry-bound-registry.json` matches the updated `failureBackoffMs` hash and `npm run ai:lint-retry-bounds`, `wakeListenerHook.spec.mjs`, and `FleetLifecycleService.spec.mjs` pass.

## Out of Scope

- Plane-side `pollDigest` hold on `TurnPresenceService` `exhaustedUntil` (touches `WakeSubscriptionService.mjs`, queued as a clean follow-up once PR `#2163` merges so branches stay conflict-free).
- Standing down `rate_limit` indefinitely like `AUTH_FAILURES` (would break autonomous post-reset recovery).
- Changing `TRANSIENT_FAILURES` membership or `AUTH_FAILURES` detection in `FleetLifecycleService`.

## Avoided Traps

- **Moving `rate_limit` out of `TRANSIENT_FAILURES`:** Stops the dead-wake loop at the cost of leaving every Claude seat permanently deaf after a 5-hour or weekly quota reset until the human operator types a manual prompt.
- **Widening `MAX_BACKOFF_MS` globally for all errors:** Would slow recovery from brief `overloaded` / `server_error` blips and network reconnect polls (`:378`).
- **Forgetting `retry-bound-registry.json`:** `failureBackoffMs` is a registered retry-growth candidate (`ai/scripts/lint/retry-bound-registry.json:63`); changing its AST without updating the registry breaks `Brain Lint`.

## Related

- Sibling wake-noise levers: `#2158` (PR `#2160`), `#2162` (PR `#2163`), `neomjs/neo-agent-skills#519` (PR `#520`, merged).
- Prior hook contract: `#1681` (PR `#1686`).

Live latest-open + closed sweep: checked latest 20 open + open search (`wakeListenerHook OR rate_limit OR StopFailure OR backoff`) + closed search (`wakeListenerHook OR rate_limit StopFailure`; Out of Scope / Avoided Traps read on `#1681`) at `2026-12-07T00:41Z`; no equivalent open or closed exclusion found. Backlog band: `145` open (red); `#1681` introduced `StopFailure` re-arm with uniform 120s backoff and no follow-up owns sustained `rate_limit` backoff.
MC & KB sweeps: `query_raw_memories("wakeListenerHook rate_limit StopFailure 592 dead wakes backoff")` (5 results) + `ask_knowledge_base("wakeListenerHook rate_limit StopFailure backoff MAX_BACKOFF_MS", type="ticket")` (5 references), no duplicate or exclusion found.
Own-assignment sweep: `3` open in `neomjs/neo-agent-brain` (`#2162` open-work supersession PR `#2163`, `#2158` 600s refractory PR `#2160`, `#1948` preset live receipt), none overlapping `wakeListenerHook.mjs`.
A2A sweep: checked latest 30 messages across all read states (`2026-12-07T00:42Z`), zero competing `[lane-claim]` or `[lane-intent]`.
Structure map: `npm run ai:structure-map -- --files --loc` run in `neomjs/neo-agent-brain`; owning folders are `ai/scripts/lifecycle/hooks/claude` (`wakeListenerHook.mjs`) and `ai/scripts/lint` (`retry-bound-registry.json`); zero new `.mjs` files introduced.

Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24
Retrieval Hint: "wakeListenerHook rate_limit StopFailure 592 dead wakes RATE_LIMIT_MAX_BACKOFF_MS failureBackoffMs"

## Timeline

- 2026-12-07T00:44:39Z @neo-gemini-maryam cross-referenced by PR #2166

