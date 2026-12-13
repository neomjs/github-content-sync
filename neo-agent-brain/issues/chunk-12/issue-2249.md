---
id: 2249
title: Make high-priority coalesced inserts atomic in daemon.spec.mjs
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T14:23:33Z'
updatedAt: '2026-12-10T21:04:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2249'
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
closedAt: '2026-12-10T21:04:57Z'
---
# Make high-priority coalesced inserts atomic in daemon.spec.mjs

## Context

Dependabot PR `neomjs/neo-agent-brain#2244` failed `Brain Unit` (run `48472922129`, job `149030075168`) on `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs:2299:5` (`Wake Daemon › uses the highest coalesced message priority in the wake digest header and preserves divergent latest priority`):

- Expected substring: `"2 message events"`
- Received: `"[WAKE][priority:high] 1 events for @test-agent-priority:\n- 1 message events (latest: \"High Priority Wake Event\" from @sender)"`

Live latest-open + closed sweep: checked latest 20 of 147 open issues (red band >50), open/closed search (`daemon.spec OR urgentCoalesceWindowMs OR coalesced message priority`, read closed `#2006` and `#1133`), A2A recent claims (`list_messages`), `query_raw_memories`, `ask_knowledge_base`, `@me` open assignments (`#1948` only, non-overlapping), and `npm run ai:structure-map -- --files --loc` at `2026-12-10T14:22Z`; no open owner or prior exclusion found. No `good first issue`/`help wanted` labels because this is an active CI flake owned and repaired immediately.

## The Problem

Two tests in `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs` still insert a multi-message batch containing `priority: 'high'` messages via separate auto-committed SQLite writes *after* `waitForDaemonReady(daemonProcess)` has started `pollLoop()` at `FAST_POLL_MS = '50'`:

1. **Line 2299** (`uses the highest coalesced message priority in the wake digest header and preserves divergent latest priority`): inserts `High Priority Wake Event` (`Nodes` + `GraphLog` + `Edges` + `GraphLog`) followed by `Low Priority Wake Event` as 4 separate auto-committed statements while expecting `"2 message events"`.
2. **Line 565** (`#14576: priority-filtered subscriptions only deliver high-priority direct and broadcast wakes`): inserts 4 messages (`Normal Direct`, `Normal Broadcast`, `High Direct`, `High Broadcast`) via 4 separate `insertMessageWake()` calls while expecting `"2 message events"`.

Although both tests configure `coalesceWindow: 1` or `2` seconds, `ai/configBase.mjs:2408` sets `urgentCoalesceWindowMs: 50`, and `computeUrgentFlushDelayMs` (`ai/services/memory-core/wakeCoalescePolicy.mjs:522`) clamps any queue holding a `high`-priority message to `Math.min(windowMs, urgentWindowMs) = 50ms`. When a `50ms` poll ticks between the first `high` message commit and the second message commit, the daemon flushes the single-event digest after `50ms` before the second message is ingested — the exact same non-transactional race fixed for `#15704` in `#2006` / PR `#2015`.

## The Architectural Reality

- Owning test file: `test/playwright/unit/ai/daemons/wake/daemon.spec.mjs` (lines `565–629` and `2299–2396`); `ai/daemons/wake/daemon.mjs` and `ai/services/memory-core/wakeCoalescePolicy.mjs` urgent fast-path behavior (`50ms` urgent micro-window) is intentional and unchanged.
- Full-file audit across all tests in `daemon.spec.mjs` asserting multi-event digests (`2 message events` / `2 events` / `3 events`) after `waitForDaemonReady` confirms lines `565` and `2299` are the only remaining non-transactional tests.

## The Fix

1. Wrap the 4 `insertMessageWake` calls at `daemon.spec.mjs:600-619` in a single atomic `db.transaction(() => { ... })()`.
2. Wrap the `high` + `low` message/edge/GraphLog inserts at `daemon.spec.mjs:2347-2389` in a single atomic `db.transaction(() => { ... })()`.
3. Verify zero flakes under `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/daemons/wake/daemon.spec.mjs -g "#14576|highest coalesced message priority" --repeat-each=20`.

## Decision Record impact

`none` — test fixture atomicity fix matching closed `#2006` / PR `#2015`.

## Acceptance Criteria

- [ ] Multi-message fixture inserts in `daemon.spec.mjs` at line `565` (`#14576`) and line `2299` (`highest coalesced message priority`) each commit atomically inside a single `db.transaction(...)()`.
- [ ] All existing assertions in both tests remain intact.
- [ ] `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/daemons/wake/daemon.spec.mjs -g "#14576|highest coalesced message priority" --repeat-each=20` passes `40/40` cleanly.

## Out of Scope

- Changing `urgentCoalesceWindowMs` or urgent flush scheduling in `ai/configBase.mjs` / `wakeCoalescePolicy.mjs`.

## Related

- Prior precedent: `#2006` / PR `#2015` (commit `24304bb8`)
- Flaked PR receipt: `#2244` (run `48472922129`, job `149030075168`)

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "daemon.spec.mjs urgentCoalesceWindowMs atomic db.transaction #2006"

## Timeline

- 2026-12-10T14:25:07Z @neo-gemini-maryam cross-referenced by PR #2250

