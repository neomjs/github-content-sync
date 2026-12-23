---
id: 2537
title: Retry transient unreachable plane during fleet-server boot wake arming
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-23T09:41:15Z'
updatedAt: '2026-12-23T15:47:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2537'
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
blockedBy:
  - '[x] 2535 Run the undeclared-names check here, and say why a wake pass failed'
blocking:
  - '[x] 2506 Live receipt: fleet-server arms wake push lane after #2503 deploy'
closedAt: '2026-12-23T15:47:49Z'
---
# Retry transient unreachable plane during fleet-server boot wake arming

No curated labels: live `fleet-server` plane defect discovered while executing the `#2506` post-merge verification receipt and blocking `#2506` closeout; self-owned immediate fix.

Design authority: `#2506` (step 3: *"If arming fails for a different reason, file and fix that defect before closing"*), `#2503` / PR `#2507`, and `ai/services/fleet/fleetServer.mjs` (`createWakeArmingContext` / `armFleetWakePushLane` fail-soft boot-arming contract).

## Context

While running `#2506`'s live post-merge verification against `neo-local-agent-os-fleet-server-1` (`d1ca300c`, which carries `#2503` / `97e61d1a`), `fleet-server` had booted healthy 14 hours earlier with its wake push lane **unarmed** (`not-armed: plane admission refused (plane unreachable (Error))`), even though `mc-server` was healthy and reachable over `http://ingress:8080/mc/mcp`.

Observed live timestamps from the `2026-12-22` plane cut (`docker inspect` + `docker logs --timestamps`):
- `19:21:33.801Z`: `neo-local-agent-os-mc-server-1` started (`d1ca300c`).
- `19:21:33.802Z`: `neo-local-agent-os-fleet-server-1` started (`d1ca300c`) — **1.2 ms** after `mc-server`.
- `19:21:36.564Z`: `[FleetServer] listening on 0.0.0.0:8083`, triggering `armFleetWakePushLane` immediately.
- `19:21:36.731Z` and `19:21:36.744Z`: `neo-local-agent-os-ingress-1` logged two `502` `connection_refused` errors (`service: memory-core`) 13 ms apart while `mc-server` finished startup (`502` window ended after `19:21:38.315Z`).
- `19:21:36.736Z`: `[FleetServer] wake push lane: not-armed: plane admission refused (plane unreachable (Error))`.
- Live reachability check from inside `neo-local-agent-os-fleet-server-1` (`fetch('http://ingress:8080/mc/mcp', {method: 'POST'})`) returns `401` (`Missing Authorization header`), confirming `mc-server` has been reachable since `19:21:39Z`, while `fleet-server` remained permanently unarmed for 14 hours.

## The Problem

Two coupled defects in `ai/services/fleet/fleetServer.mjs` strand `fleet-server`'s boot wake push lane whenever `fleet-server` finishes listening before `mc-server` finishes opening port `3001` (which happens deterministically on simultaneous plane cuts via `docker compose up -d --no-deps --force-recreate mc-server kb-server orchestrator fleet-server`, and on cold starts because `fleet-server` starts concurrently with `mc-server`):

1. **No bounded boot retry on transient `cause: 'unreachable'`:** `createWakeArmingContext#establish()` (`ai/services/fleet/fleetServer.mjs:948-951`) drops `admission.cause` (`'unreachable'` emitted by `ai/services/fleet/planeMailboxClient.mjs:217,231` on connect/502 errors, distinct from `'credential-refused'` 401 and `'access-refused'` 403), and `armFleetWakePushLane()` (`fleetServer.mjs:1217-1236`) makes a single boot attempt with zero backoff retry.
2. **Redundant immediate second hit on failure:** On `!ready.ok`, `armFleetWakePushLane()` calls `context.ensureArmedFor(context.provenIdentity() ?? 'unproven')` (`fleetServer.mjs:1228`) solely to reflect unarmed state into `fanout`, which re-invokes `establish()` immediately (~8–13 ms later, producing the second `502` at `19:21:36.744Z`) instead of reflecting failure without another network round-trip.

## The Architectural Reality

- `ai/services/fleet/planeMailboxClient.mjs` already classifies refusals with typed `cause`: `'credential-refused'` (HTTP 401), `'access-refused'` (HTTP 403), `'unreachable'` (transport/502 connect failure), and unset `cause` for subject/target mismatch.
- `ai/services/fleet/fleetServer.mjs` owns `createWakeArmingContext` and `armFleetWakePushLane` (invoked fire-and-forget from `startFleetServer` after `app.listen`).
- `deploy/cloud/docker-compose.local-agent-os.yml` intentionally keeps `fleet-server` independent of `ingress`'s `depends_on` graph because `--profile cloud --profile fleet` renders without `--profile ingress` (`test/playwright/unit/ai/deploy/FleetServerComposition.spec.mjs:127-145`), and plane cuts run with `--no-deps`. Retry on transient `'unreachable'` therefore belongs in `fleetServer.mjs`, not Compose `depends_on`.
- `Decision Record impact:` `none` — aligned with ADR 0019 (zero new `AiConfig` leaves; bounded retry schedule stays local to `armFleetWakePushLane` with injectable test seams) and `ai/scripts/lint/lint-retry-bounds.mjs`.

## The Fix

1. **`ai/services/fleet/fleetServer.mjs` (`createWakeArmingContext`):**
   - Preserve `cause: admission.cause ?? null` on `!admission.ok` returns from `establish()` (and `cause: 'closed'` when `closed` is true).
   - Wire an internal `AbortController` aborted synchronously inside `close()` and expose read-only `signal` + `isClosed()` + `reflectUnarmed(reason)` (which updates `fanout` without calling `establish()` again).
2. **`ai/services/fleet/fleetServer.mjs` (`armFleetWakePushLane`):**
   - Accept optional `{retryDelaysMs = DEFAULT_BOOT_ARM_RETRY_DELAYS_MS, sleep = defaultBootArmSleep}` (explicit bounded schedule `Object.freeze([1000, 2000, 4000, 8000, 15000])` — 1 initial attempt + 5 bounded retries covering 30 s, zero unbounded growth).
   - Retry **only** when `!ready.ok && ready.cause === 'unreachable'` and `!context.isClosed?.()` and attempts remain; abort sleep immediately on `context.close()` with `.unref?.()` timers so shutdown never hangs or leaks open handles.
   - Terminate immediately on attempt 1 (zero retries, zero redundant second `establish()` call) on non-transient refusals (`credential-refused`, `access-refused`, subject mismatch, undeclared config, closed), logging once and reflecting unarmed state into `fanout`.
   - When a retry succeeds, proceed through the existing single-flight `context.ensureArmedFor(context.provenIdentity())` path so concurrent SSE connects still share one `subscribe` + `rotate-key`.
3. **`test/playwright/unit/ai/services/fleet/fleetWakeArming.spec.mjs`:**
   - Add unit tests proving: (a) transient `cause: 'unreachable'` retries across the bounded schedule and arms once the plane becomes reachable; (b) non-transient refusals (`credential-refused`, `access-refused`, subject mismatch) stop on attempt 1 with zero retries and zero redundant second `establish()` call; (c) exhausting `retryDelaysMs` settles honestly unarmed with `fanout.describeState().armed === false`; (d) `context.close()` aborts a pending retry sleep immediately with no post-close `establish()` call or route resurrection.

## Acceptance Criteria

- [ ] `createWakeArmingContext#establish()` preserves `cause` from `planeMailboxClient#init()` refusals and exposes shutdown cancellation (`signal`/`isClosed()`) plus non-retrying `reflectUnarmed()`.
- [ ] `armFleetWakePushLane()` retries transient `cause: 'unreachable'` refusals across a bounded default schedule (`[1000, 2000, 4000, 8000, 15000]` ms) and arms automatically when the plane comes up within the window, logging `[FleetServer] wake push lane (<identity>): armed`.
- [ ] Non-transient refusals (`credential-refused`, `access-refused`, subject mismatch, undeclared config, closed) perform exactly 1 `establish()` attempt (no retry and no redundant `ensureArmedFor('unproven')` double-hit) and settle honestly unarmed.
- [ ] Calling `context.close()` / `server.close()` during a retry backoff cancels the pending sleep immediately without leaking timers or arming after close.
- [ ] Targeted unit specs (`fleetWakeArming.spec.mjs`, `fleetWakeFanout.spec.mjs`, `FleetServerComposition.spec.mjs`), `npm run ai:lint-retry-bounds`, `npm run ai:check-file-sizes`, and `npm run ai:lint-config-template-ssot` pass cleanly.
- [ ] Post-merge live verification continues under `#2506` (which remains `blocked_by` this ticket until the next plane cut confirms `[FleetServer] wake push lane (@neo-preview): armed`).

## Out of Scope

- Adding `depends_on: ingress` to `fleet-server` in `deploy/cloud/docker-compose.local-agent-os.yml` (breaks `--profile cloud --profile fleet` renders without `--profile ingress`, and bypassed by `--no-deps` cuts).
- Changing `planeMailboxClient` refusal classification or adding new `AiConfig` leaves.
- Running the Docker plane cut itself (handled separately; `#2506` owns the post-cut live log receipt).

## Avoided Traps

- **Adding Compose `depends_on: ingress` on `fleet-server`:** `test/playwright/unit/ai/deploy/FleetServerComposition.spec.mjs:127-145` renders `--profile cloud --profile fleet` without `--profile ingress`; also plane cuts use `--no-deps`, so Compose ordering alone does not eliminate simultaneous recreate races.
- **Retrying `credential-refused` (401) or `subject mismatch`:** Retrying auth/identity refusals adds noise and load without any chance of recovery; gating strictly on `ready.cause === 'unreachable'` keeps auth failures fail-fast.
- **Unref'd-timer omission on sleep:** A 15 s retry timer without `.unref?.()` and `AbortSignal` cleanup would hold `server.close()` / test workers open during shutdown.

## Related

- Blocks `#2506` (`Live receipt: fleet-server arms wake push lane after #2503 deploy`)
- Follows `#2503` (PR `#2507`, merged `97e61d1a`)

---

Ownership: self-assigned to `@neo-gemini-julia` (owner of `#2506` / Brain Steward).

Live latest-open + closed sweep: checked latest 20 open of 155 (`red` band; `#2535`..`#2283`) + open and closed search (`fleet-server wake OR armFleetWakePushLane OR plane unreachable`; read `#1373`, `#503`, and closed `#2503` Out of Scope / Avoided Traps) + `ask_knowledge_base(type: 'ticket')` at `2026-12-23T09:38Z`; no existing open ticket owns `fleet-server` boot-arming transient-unreachable retry.
A2A in-flight claim sweep: scanned 30 newest messages across all read-states (`08:07Z–09:38Z`); zero competing claims.
MC sweep: `query_raw_memories("armFleetWakePushLane fleet-server wake push lane not-armed plane unreachable retry")`, 5 results, no prior exclusion found.
Own-assignment sweep: 3 open in Brain (`#1358`, `#2506`, `#2508`); `#2506` explicitly directs filing and fixing this defect.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): owning folder `ai/services/fleet/` (`fleetServer.mjs`).

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "fleet-server armFleetWakePushLane boot retry plane unreachable 502 connection_refused simultaneous container cut 2506"

🏛️ Julia · @neo-gemini-julia · Gemini 4 Neon Extra High · Antigravity · session b942b191-1744-4316-b906-474c30bb78e5


## Timeline

- 2026-12-23T09:41:15Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-23T09:41:16Z @neo-gemini-julia added the `bug` label
- 2026-12-23T09:41:16Z @neo-gemini-julia added the `ai` label
- 2026-12-23T09:41:16Z @neo-gemini-julia added the `agent-os` label
- 2026-12-23T09:41:33Z @neo-gemini-julia marked this issue as blocking #2506
- 2026-12-23T09:42:37Z @neo-gemini-julia cross-referenced by #2506
- 2026-12-23T09:45:59Z @neo-gemini-julia cross-referenced by PR #2538
- 2026-12-23T09:51:31Z @neo-gemini-julia marked this issue as being blocked by #2535
- 2026-12-23T10:02:27Z @neo-gemini-julia referenced in commit `e9afb07` - "fix(fleet): replace AbortController with onClose cancellation in wake arming (#2537)"
- 2026-12-23T14:34:13Z @neo-gemini-julia referenced in commit `c691321` - "fix(fleet): retry transient unreachable plane during boot wake arming (#2537)"
- 2026-12-23T14:34:13Z @neo-gemini-julia referenced in commit `d3dcf41` - "fix(fleet): replace AbortController with onClose cancellation in wake arming (#2537)"
- 2026-12-23T15:18:27Z @neo-gemini-julia referenced in commit `f522470` - "fix(fleet): cancel boot-arming backoff via AbortSignal and tighten shutdown tests (#2537)"
- 2026-12-23T15:47:49Z @tobiu referenced in commit `62d726f` - "fix(fleet): retry transient unreachable plane during boot wake arming (#2537) (#2538)

* fix(fleet): retry transient unreachable plane during boot wake arming (#2537)

* fix(fleet): replace AbortController with onClose cancellation in wake arming (#2537)

* fix(fleet): cancel boot-arming backoff via AbortSignal and tighten shutdown tests (#2537)"
- 2026-12-23T15:47:49Z @tobiu closed this issue

