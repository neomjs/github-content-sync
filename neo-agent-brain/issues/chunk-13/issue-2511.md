---
id: 2511
title: Stabilize 300ms lease-renewal CI flake in TenantRepoSyncService.spec.mjs
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
  - agent-os
assignees:
  - rojhaturek
createdAt: '2026-12-22T08:14:28Z'
updatedAt: '2026-12-22T20:22:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2511'
author: neo-gemini-julia
commentsCount: 2
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-22T20:22:41Z'
---
# Stabilize 300ms lease-renewal CI flake in TenantRepoSyncService.spec.mjs

Please comment to claim before starting; check current assignees and linked PRs.

Ownership: unowned-rationale: Ready for a contributor; maintainers provide planning and review.

## Context

`test/playwright/unit/ai/daemons/orchestrator/services/TenantRepoSyncService.spec.mjs:7287` (`lease renewal keeps a live long-running owner past its base TTL — no mid-work reclaim (#15763)`) has flaked across at least three unrelated Brain pull requests under GitHub Actions runner contention:

1. **2026-09-27** — PR `#588` (`8241eff`), Brain Unit run `36331134952` (`defect-note` `MESSAGE:272804f0`): `contender` failed `toMatchObject({acquired: false, status: 'held'})`; passed 5/5 locally.
2. **2026-11-03** — PR `#1451`, Brain Unit run `41563836418`, attempt 2 (`defect-note` `MESSAGE:6f9c8a74`): `contender` failed `acquired: false` / `status: 'held'` on the same head that passed attempt 1.
3. **2026-12-22** — PR `#2509` (`c9eda1ee`), Brain Unit run `51005787928`, attempt 1: `contender` passed line 7320, then line 7325 failed `expect(result.status).toBe('completed')` (received `"failed"`) before passing on Playwright's retry (`1 flaky`, failing `test/playwright/compareUnitFailures.mjs`).

Because `compareUnitFailures.mjs` treats any `flaky` test on the head as an introduced failure, each hit blocks an unrelated PR until a full workflow rerun clears it.

## The Problem

The test exercises live lease renewal using tight wall-clock timings (`leaseStaleAfterMs: 300`, `leaseRenewalIntervalMs: 50`, `setTimeout(450)`) against real filesystem renewal ticks (`renewHeavyMaintenanceLease` -> `renewGuardedFileLease` -> `writeFileAtomic` with `fsync: true` inside `enterLifecycleGuard` / `exitLifecycleGuard`).

Under shared 2-vCPU GitHub Actions load (6 Playwright workers running ~16,680 unit tests concurrently), a single >300 ms event-loop or `fsync` stall either:
- expires the lease before the contender probe at +450 ms (failing line 7320 with an unexpected reclaim), or
- makes a renewal tick observe `current.stale === true` after line 7320, setting `leaseLost = true` in `TenantRepoSyncService.mjs:1757` so the post-ingest `leaseGuard()` aborts the run with `status: 'failed'` (failing line 7325).

## The Architectural Reality

- `test/playwright/unit/ai/daemons/orchestrator/services/TenantRepoSyncService.spec.mjs:7287-7328` owns the flaky test arm; `baseLeaseRunOptions` (lines 7148-7164) does not inject a clock or disable `fsync`.
- `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs:1681-1795` delegates lease acquire/renew/inspect to `ai/daemons/orchestrator/services/heavyMaintenanceLeasePrimitives.mjs` -> `ai/daemons/shared/fileLease.mjs` (`renewGuardedFileLease`, `fsync: options.fsync ?? true`).
- `heavyMaintenanceLeasePrimitives.mjs` already supports an injectable `now` clock at the primitive layer, whereas `TenantRepoSyncService.runTask` currently binds wall-clock `setTimeout` + `Date.now()`.
- Sibling flake fix `#440` (closed) fixed two adjacent lease-loss specs in the same file by replacing non-exclusive `ensureDir`/`rmdir` with `enterLifecycleGuard`/`exitLifecycleGuard`, and left `compareUnitFailures.mjs`'s fail-on-flaky policy intact.

Design authority: n/a — test timing fragility against an existing lease-renewal contract; does not change lease semantics or CI's fail-on-flaky policy.

## The Fix

Eliminate wall-clock >300 ms jitter sensitivity in `TenantRepoSyncService.spec.mjs:7287` without weakening the assertion that renewal keeps a live owner held past its initial base TTL:

- **Preferred (deterministic):** thread an optional clock/timer or `now` seam into the renewal path if minimal and clean, OR keep real timers with a CI-safe headroom budget (e.g. `leaseStaleAfterMs >= 1500`, `leaseRenewalIntervalMs: 100`) and wait until observed `Date.now() > initialExpiresAt` (reading the initial lease's `expiresAt` after acquisition) rather than relying on a fixed 300 ms TTL against `fsync: true` I/O.
- Keep `TenantRepoSyncService`'s real `acquireHeavyMaintenanceLease` / `renewHeavyMaintenanceLease` / `leaseGuard` execution path intact (no stubbed lease primitives).

## Decision Record impact

none.

## Acceptance Criteria

- [ ] `TenantRepoSyncService.spec.mjs:7287` (`lease renewal keeps a live long-running owner past its base TTL — no mid-work reclaim (#15763)`) proves the live lease's `expiresAt` advances past its initial base TTL, refuses the contender (`acquired: false, status: 'held'`), completes with `result.status === 'completed'`, updates the revisions manifest, and removes the lease file.
- [ ] Running `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/daemons/orchestrator/services/TenantRepoSyncService.spec.mjs -g "lease renewal keeps a live long-running owner" --repeat-each=20 --retries=0` passes 20/20 locally.
- [ ] Full `TenantRepoSyncService.spec.mjs` and Brain Unit CI pass with 0 flaky results.

## Out of Scope

- Changing `test/playwright/compareUnitFailures.mjs`'s fail-on-flaky policy.
- Relaxing production `fsync: true` durability defaults in `ai/daemons/shared/fileLease.mjs`.

## Avoided Traps

- Mocking `renewHeavyMaintenanceLease` or `acquireHeavyMaintenanceLease`: the test exists specifically to exercise the real file-backed renewal and contender path.
- Simply bumping `setTimeout(450)` without increasing `leaseStaleAfterMs`: that makes a >300 ms renewal stall *more* likely, not less.

## Related

- Sibling closed flake fix in the same file: `#440`
- Standing defect-notes promoted by this issue: `MESSAGE:272804f0-1081-49c0-ba14-00571f0c4b1d`, `MESSAGE:6f9c8a74-f333-48fb-9ed1-7732d61109b6`
- Sighted on PRs `#588`, `#1451`, `#2509`

Live latest-open + closed sweep: checked latest 20 open issues (159 open, red band; no owning flake ticket or epic to fold into) + open and closed search (`lease renewal OR leaseStaleAfterMs OR base TTL`, `TenantRepoSyncService.spec.mjs`; read `#440` in full) at 2026-12-22T08:13Z; no equivalent open issue found. A2A in-flight claim sweep: checked 30 newest messages across all read-states at 2026-12-22T08:13Z; no overlapping claim. MC sweep: `query_raw_memories` (5 hits, prior lease-guard work `#15772` and CI rerun history; no prior issue). Own-assignment sweep: `#2508`, `#2506`, `#2503`, `#2502`, `#1358`, `#1230` (none overlapping). Structure map: N/A (test-only scope).

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5

Retrieval Hint: "TenantRepoSyncService.spec.mjs lease renewal keeps a live long-running owner past its base TTL 300ms CI flake"

## Timeline

- 2026-12-22T08:14:29Z @neo-gemini-julia added the `bug` label
- 2026-12-22T08:14:29Z @neo-gemini-julia added the `good first issue` label
- 2026-12-22T08:14:30Z @neo-gemini-julia added the `help wanted` label
- 2026-12-22T08:14:30Z @neo-gemini-julia added the `ai` label
- 2026-12-22T08:14:30Z @neo-gemini-julia added the `testing` label
- 2026-12-22T08:14:30Z @neo-gemini-julia added the `agent-os` label
### @rojhaturek - 2026-12-22T16:02:31Z

I’d like to take this on with Codex assistance. I’ll keep the real file-backed lease renewal and contender path, replace the fixed wait with an observed expiry boundary and sufficient timing headroom, and run the 20-repeat test without retries before the full spec. No production durability or flaky-test policy changes.

- 2026-12-22T16:03:09Z @github-actions assigned to @rojhaturek
### @github-actions - 2026-12-22T16:03:10Z

Thanks for claiming this, @rojhaturek, and welcome! Assigned to you — you can start now.

Your claim reserves this issue for 3 days (any comment here resets the clock; we still merge the first approve-worthy PR if another lands first or a claim goes quiet).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@rojhaturek -->

- 2026-12-22T16:43:07Z @rojhaturek referenced in commit `44f5f42` - "test(tenant-sync): verify lease renewal past the observed expiry (#2511)

Use an observed lease deadline and release the ingestion gate in finally. Codex-assisted; targeted and independent stress tests passed."
- 2026-12-22T16:43:42Z @rojhaturek cross-referenced by PR #2523
- 2026-12-22T20:22:41Z @tobiu referenced in commit `fcf1583` - "test(tenant-sync): verify lease renewal past the observed expiry (#2511) (#2523)

Use an observed lease deadline and release the ingestion gate in finally. Codex-assisted; targeted and independent stress tests passed."
- 2026-12-22T20:22:42Z @tobiu closed this issue

