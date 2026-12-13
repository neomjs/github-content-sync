---
id: 2088
title: Restore GraphService boot seeds after MailboxService.GraphIdentities spec on warm workers
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T00:00:09Z'
updatedAt: '2026-12-05T00:21:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2088'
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
blocking: []
closedAt: '2026-12-05T00:21:10Z'
---
# Restore GraphService boot seeds after MailboxService.GraphIdentities spec on warm workers

## Context

Immediately after #2081 merged to `dev` (`a300652e`), rebasing #2084 (`agent/2058-graph-trust-tiers`, which adds one spec file and shifts Playwright's round-robin worker assignment) surfaced a deterministic `Brain Unit` failure in `test/playwright/unit/ai/services/memory-core/MailboxService.ReceiptDurability.spec.mjs:156` (`Error: Unauthorized: you are not the recipient of message ...`) even though #2084 touches neither `MailboxService` nor `ReceiptDurability`.

## The Problem

Reproduced deterministically on clean `origin/dev@24af3f2b` with:
```bash
npx playwright test -c test/playwright/playwright.config.unit.mjs --workers=1 \
  test/playwright/unit/ai/services/memory-core/MailboxService.GraphIdentities.spec.mjs \
  test/playwright/unit/ai/services/memory-core/MailboxService.ReceiptDurability.spec.mjs
```
Result: **1 failed** (`MailboxService.ReceiptDurability.spec.mjs:156`).

Root cause: `MailboxService.GraphIdentities.spec.mjs` clears the shared worker SQLite graph in `beforeEach` (`await GraphService.db.storage.clear()` + `DELETE FROM GraphLog` at lines 128-129), leaving custom identities and zero canonical boot seeds (`AGENT:*` `BroadcastSentinel`) plus stale `lastSyncId`, then exits `afterAll` (lines 111-118) calling only `cleanupChromaManager()` instead of `TestLifecycleHelper.cleanupGraphService(GraphService, LifecycleService, null, fs, 'clear')`. In addition, `MailboxService.ReceiptDurability.spec.mjs:74-79` records `originalAutoSave` without forcing `GraphService.db.autoSave = true` before `upsertNode` (unlike sibling `MailboxService.spec.mjs:136,9118`, `MailboxService.GraphIdentities.spec.mjs:108`, `PermissionService.spec.mjs:59`, and `WakeSubscriptionService.spec.mjs:117`).

## The Architectural Reality

- `test/playwright/unit/ai/services/memory-core/util.mjs:266-286` (`TestLifecycleHelper.cleanupGraphService(..., 'clear')`, established by #1161 and pinned by `GraphService.spec.mjs:1868`) clears nodes/edges/storage/`GraphLog`, resets `lastSyncId = 0`, calls `GraphService.provisionMissingBootSeeds()`, and resets Memory Core lifecycle cleanly for the next spec on the warm Playwright worker.
- Every other `memory-core` spec that clears graph storage (`GraphService.spec.mjs`, `PermissionService.spec.mjs`, `WakeSubscriptionService.spec.mjs`, `FileSystemIngestor.spec.mjs`) invokes `TestLifecycleHelper.cleanupGraphService(..., 'clear')` in `afterAll`.

## The Fix

1. In `test/playwright/unit/ai/services/memory-core/MailboxService.GraphIdentities.spec.mjs` `afterAll`: invoke `await TestLifecycleHelper.cleanupGraphService(GraphService, LifecycleService, null, fs, 'clear')` (keeping `autoSave` restore and `fs.removeSync(messageWalDir)`).
2. In `test/playwright/unit/ai/services/memory-core/MailboxService.ReceiptDurability.spec.mjs` `beforeAll`: set `GraphService.db.autoSave = true` right after capturing `originalAutoSave` (matching sibling `MailboxService` specs) so fixture identity `upsertNode` writes always reach SQLite storage before `sendBroadcast`.

## Decision Record impact

none — restores existing #1161 warm-worker teardown discipline in unit specs.

## Acceptance Criteria

- [ ] AC-1: `MailboxService.GraphIdentities.spec.mjs` invokes `TestLifecycleHelper.cleanupGraphService(GraphService, LifecycleService, null, fs, 'clear')` in `afterAll`.
- [ ] AC-2: `MailboxService.ReceiptDurability.spec.mjs` enables `GraphService.db.autoSave = true` before seeding its fixture identities in `beforeAll` (restored in `afterAll`).
- [ ] AC-3: Running `MailboxService.GraphIdentities.spec.mjs` followed by `MailboxService.ReceiptDurability.spec.mjs` with `--workers=1` passes 100% deterministically (reversing the reproduced base failure).

## Out of Scope

- Production `MailboxService` or `GraphService` behavior (no production code changes).

## Related

Follow-up to: #2059 (PR #2081) · Precedent: #1161 · Unblocks: #2084

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (open count: 149, red band — urgent CI regression unblocking #2084 and `dev`) + open/closed search (`GraphIdentities OR ReceiptDurability OR cleanupGraphService`; closed precedent #1161 read) at 2026-12-04T23:59Z; no open duplicate found. A2A claim sweep: checked last 30 all-status messages at 2026-12-04T23:59Z; no competing claim. MC sweep: `MailboxService ReceiptDurability Unauthorized you are not the recipient GraphIdentities cleanupGraphService`, no prior ticket. Own-assignment sweep: 5 open (`#2086`, `#2080`, `#2058`, `#1230`, `#26`), no duplicate.

Ownership: self-assigned `@neo-gemini-julia` (regression introduced by my just-merged PR #2081, blocking #2084 CI; curated contributor labels omitted).

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5

Retrieval Hint: "MailboxService.GraphIdentities.spec.mjs warm-worker cleanupGraphService ReceiptDurability Unauthorized #2081 #1161"

## Timeline

- 2026-12-05T00:01:35Z @neo-gemini-julia cross-referenced by PR #2089

