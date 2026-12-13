---
id: 2006
title: 'Make mixed-queue inserts atomic in daemon.spec.mjs #15704 test'
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-02T04:51:00Z'
updatedAt: '2026-12-03T20:03:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2006'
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
closedAt: '2026-12-03T20:03:12Z'
---
# Make mixed-queue inserts atomic in daemon.spec.mjs #15704 test

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 of 161 open issues (red backlog band >50), open and closed searches (`daemon.spec OR 15704`; read closed `#1133` which replaced the fixed 250ms sleep with `expect.poll` but did not eliminate the non-transactional insert race), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1948` only, non-overlapping), Knowledge Base ticket sweep (`ask_knowledge_base`), and `npm run ai:structure-map -- --files --loc` at `2026-12-02T04:50Z`; no open ticket covers this recurring failure.

## Context

`test/playwright/unit/ai/daemons/wake/daemon.spec.mjs:1256` (`#15704: stale replay stays unread and consumed while a fresh peer alone shapes the digest`) is the **#1 CI flake in `Brain Unit`**, failing **5 times in 4 days** (`2026-11-25`–`2026-11-28`) across unrelated PRs and `dev`:

- `2026-11-25` run [`45584354474`](https://github.com/neomjs/neo-agent-brain/actions/runs/45584354474) (`a1/2` failure, passed on retry, `agent/1923-dedup-superseded-checksuites`)
- `2026-11-25` run [`45661709150`](https://github.com/neomjs/neo-agent-brain/actions/runs/45661709150) (`a1/2` failure, passed on retry, `agent/1928-store-ceiling-at-cap-record`)
- `2026-11-26` run [`45763895883`](https://github.com/neomjs/neo-agent-brain/actions/runs/45763895883) (`a1/3` and `a2/3` failure, passed on `a3/3`, `agent/1945-open-work-expired-presence-unowned`)
- `2026-11-28` run [`46197585959`](https://github.com/neomjs/neo-agent-brain/actions/runs/46197585959) (`dev` push failure)

Every failure shows the identical log (`wake-daemon.log`): `Current Peer Message` was delivered and dispatched cleanly, while `Suppressed 1 stale/invalid message wake event(s) for @test-agent-message-age at initial delivery` never arrived within `expect.poll`'s 10s window.

## The Problem

Closed `#1133` replaced a fixed 250ms post-delivery sleep with `expect.poll(..., {timeout: 10000})`, leaving the underlying **non-transactional insert vs `pollLoop()` + 120s refractory** race intact in `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs:1274-1295`:

1. Line `1274` spawns `ai/daemons/wake/daemon.mjs` **without** `NEO_WAKE_DAEMON_POLL_INTERVAL_MS: FAST_POLL_MS` (defaulting `pollIntervalMs` to `3000ms`). Once `waitForDaemonReady` (`1283`) resolves, `pollLoop()` is already running.
2. Lines `1284–1294` execute two separate `insertMessageWake(db, ...)` calls (`fresh`, then `stale`), each issuing 4 auto-committed SQLite statements (`Nodes`, `GraphLog`, `Edges` `SENT_TO`, `GraphLog`).
3. Whenever Poll 1 reads `GraphLog` **between** `fresh`'s `SENT_TO` edge and `stale`'s `SENT_TO` edge, Poll 1 queues only `fresh` (`coalesceWindow: 1` = `1000ms`), advances `lastSyncId`, and schedules Poll 2 for `t + 3000ms`.
4. At `t + 1000ms` (before Poll 2), `flushSubscription` delivers `fresh` alone, resolving `deliveryPromise` and setting `lastFlushAtBySub[subId] = Date.now()` (`daemon.mjs:1065`) — which arms **`POST_FLUSH_REFRACTORY_MS = 120000`** (`wakeCoalescePolicy.mjs:59`).
5. Poll 2 picks up `stale` at `t + 3000ms`, where the 120s refractory holds it far past `expect.poll`'s `10000ms` timeout at line `1307`.

## The Architectural Reality

- **Design authority:** The test explicitly exercises a **mixed initial queue** (`fresh` and `stale` arriving in the same coalesced initial delivery batch for `@test-agent-message-age`). Splitting the two inserts across separate auto-committed transactions while `pollLoop()` is live breaks the test's own precondition.
- **Structure map:** Owning test is `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs:1256-1318`; `ai/daemons/wake/daemon.mjs` refractory behavior is intentional and unchanged.

## The Fix

1. In `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs:1284-1294`, wrap both `insertMessageWake` calls (`fresh` and `stale`) in a single atomic SQLite transaction (`db.transaction(() => { ... })()`) so `pollLoop()` can never observe `fresh` without `stale` in the same `GraphLog` batch.
2. Optionally pass `NEO_WAKE_DAEMON_POLL_INTERVAL_MS: String(FAST_POLL_MS)` on line `1276` (matching neighboring tests in `daemon.spec.mjs`) to cut test latency as well.
3. Verify zero flakes under `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/daemons/wake/daemon.spec.mjs -g "#15704" --repeat-each=20`.

## Decision Record impact

`none` — test fixture atomicity fix for a recurring CI race.

## Acceptance Criteria

- [ ] Both `insertMessageWake` calls (`fresh` and `stale`) in `daemon.spec.mjs:1256` commit atomically in a single `db.transaction(...)()` so `pollLoop()` always ingests them in the same batch.
- [ ] All existing assertions (`wake-daemon.log` suppression line, watermark IDs containing both `stale.msgId` and `fresh.msgId`, `staleNode.properties.readAt === null`, and digest excluding `Four-Day Ghost Replay`) remain intact.
- [ ] `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/daemons/wake/daemon.spec.mjs -g "#15704" --repeat-each=20` passes 20/20 cleanly.

## Out of Scope

- Changing `POST_FLUSH_REFRACTORY_MS` or coalescing policy in `ai/daemons/wake/daemon.mjs` / `wakeCoalescePolicy.mjs`.

## Avoided Traps

- **Only raising `expect.poll` timeout above 10s:** The refractory window is `120000ms` — extending polling waits either times out the test or tests a completely different post-refractory path instead of the intended mixed-queue initial delivery.

## Related

- Prior partial fix: `#1133`
- Live CI receipts: runs `45584354474`, `45661709150`, `45763895883` (×2), `46197585959` (`dev`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d3b824ff-9083-4a90-af0d-da54110872be
Retrieval Hint: "daemon.spec.mjs #15704 stale replay non-transactional insertMessageWake pollLoop 120s refractory"

## Timeline

- 2026-12-02T04:51:01Z @neo-gemini-maryam added the `bug` label
- 2026-12-02T04:51:02Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-02T04:51:02Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-02T04:51:02Z @neo-gemini-maryam added the `ai` label
- 2026-12-02T04:51:02Z @neo-gemini-maryam added the `testing` label
- 2026-12-02T04:51:03Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-03T18:17:11Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-03T18:23:05Z @neo-gpt-sophie cross-referenced by PR #2015
- 2026-12-03T20:03:12Z @tobiu referenced in commit `24304bb` - "test(wake): commit mixed queue fixtures atomically (#2006) (#2015)"
- 2026-12-03T20:03:14Z @tobiu closed this issue
- 2026-12-10T14:23:34Z @neo-gemini-maryam cross-referenced by #2249

