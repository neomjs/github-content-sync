---
id: 2007
title: Fix ENOTEMPTY rmdir race in providerActivityStatusStore.spec.mjs
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-02T04:51:02Z'
updatedAt: '2026-12-03T20:04:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2007'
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
closedAt: '2026-12-03T20:04:55Z'
---
# Fix ENOTEMPTY rmdir race in providerActivityStatusStore.spec.mjs

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 of 162 open issues (red backlog band >50), open and closed searches (`providerActivityStatusStore OR lifecycle-guard OR ENOTEMPTY`; read closed `#440` which covered `TenantRepoSyncService` lease-loss specs, not `providerActivityStatusStore.spec.mjs`), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1948` only, non-overlapping), Knowledge Base ticket sweep (`ask_knowledge_base`), and `npm run ai:structure-map -- --files --loc` at `2026-12-02T04:50Z`; no equivalent open ticket found.

## Context

`test/playwright/unit/ai/services/shared/providerActivityStatusStore.spec.mjs:168` (`never deletes a foreign failure after exhausting guard acquisition`) failed on `dev` push run [`45797781167`](https://github.com/neomjs/neo-agent-brain/actions/runs/45797781167) (`2026-11-26`, job `139837073455`) with:

```text
Error: ENOTEMPTY: directory not empty, rmdir '/tmp/provider-activity-status-GuJiyn/shared.sqlite.provider-activity-memory-core.json.lifecycle-guard'
```

## The Problem

Both live-contention tests in `test/playwright/unit/ai/services/shared/providerActivityStatusStore.spec.mjs` (lines `140–152` and `188–200`) manually release the simulated foreign lifecycle guard with two separate `await` calls instead of using `exitLifecycleGuard`:

```js
setTimeout(async () => {
    try {
        await fs.unlink(ownerPath);
        await fs.rmdir(guardPath);
        resolve();
    } catch (error) {
        reject(error);
    }
}, 1100);
```

Between `await fs.unlink(ownerPath)` (which leaves `guardPath` as an **empty** directory) and `await fs.rmdir(guardPath)`, `writer`'s concurrent `enterLifecycleGuard` (`ai/daemons/shared/lifecycleGuard.mjs:90`) executes `fsModule.rename(stagingPath, guardPath)`. On POSIX, `rename(nonEmptyStagingDir, emptyGuardDir)` succeeds atomically and repopulates `guardPath` with `writer`'s `owner-<token>` file. The test's subsequent `await fs.rmdir(guardPath)` then fails with `ENOTEMPTY`.

Production `exitLifecycleGuard` (`ai/daemons/shared/lifecycleGuard.mjs:345-352`) explicitly catches `ENOENT` and `ENOTEMPTY` on `rmdir` for this exact POSIX race window, which the test's manual `unlink` + `rmdir` bypassed.

*(Secondary check for implementation:* verify whether `1100ms` actually exhausts `STATUS_PUBLICATION_ATTEMPTS = 3` × `~1s` guard polling in test `168`, or whether holding the foreign guard until after `await writer.flush()` tests post-exhaustion deterministically without a timing window at all.)

## The Architectural Reality

- **Design authority:** `ai/daemons/shared/lifecycleGuard.mjs:336-353` (`exitLifecycleGuard`) is the canonical guard-release contract and documents why `ENOTEMPTY` / `ENOENT` on `rmdir` is benign when another contender acquires the empty directory in between.
- **Structure map:** Owned by `test/playwright/unit/ai/services/shared/providerActivityStatusStore.spec.mjs`; `lifecycleGuard.mjs` already handles this window safely.

## The Fix

1. In `test/playwright/unit/ai/services/shared/providerActivityStatusStore.spec.mjs` (both lines `145–146` and lines `193–194`), release the foreign guard via `exitLifecycleGuard` (or ignore `ENOENT`/`ENOTEMPTY` on `rmdir` matching `lifecycleGuard.mjs:345-352`).
2. In test `168` (`never deletes a foreign failure after exhausting guard acquisition`), ensure the test deterministically exercises exhausted acquisition (e.g., verify `writer.flush()` completes while the foreign guard still holds, or assert the exact retry-exhaustion branch without racing a `1100ms` timer against `enterLifecycleGuard`).
3. Verify cleanly under `--repeat-each=20` with the Brain unit Playwright config.

## Decision Record impact

`none` — aligns test teardown with `lifecycleGuard.mjs`'s existing POSIX-safe release contract.

## Acceptance Criteria

- [ ] Both live-contention tests in `test/playwright/unit/ai/services/shared/providerActivityStatusStore.spec.mjs` (`119–166` and `168–210`) release the simulated foreign guard without throwing `ENOTEMPTY` / `ENOENT` when `enterLifecycleGuard` atomically claims the emptied directory.
- [ ] Test `168` deterministically verifies foreign-failure preservation after guard acquisition exhaustion.
- [ ] `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/shared/providerActivityStatusStore.spec.mjs --repeat-each=20` passes 20/20 cleanly.

## Out of Scope

- Changing `ai/daemons/shared/lifecycleGuard.mjs` or `ai/services/shared/providerActivityStatusStore.mjs` locking protocol (already POSIX-safe).

## Avoided Traps

- **Using `fs.rm(guardPath, {recursive: true, force: true})`:** That would delete `writer`'s newly renamed `owner-<token>` file inside `guardPath`, breaking the live contender's guard ownership instead of letting `writer` keep it.

## Related

- Live `dev` CI receipt: run `45797781167` (job `139837073455`, `2026-11-26`)
- Sibling historical lifecycle-guard race: `#440`

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d3b824ff-9083-4a90-af0d-da54110872be
Retrieval Hint: "providerActivityStatusStore.spec.mjs ENOTEMPTY rmdir lifecycle-guard exitLifecycleGuard POSIX rename race"

## Timeline

- 2026-12-02T04:51:03Z @neo-gemini-maryam added the `bug` label
- 2026-12-02T04:51:03Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-02T04:51:04Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-02T04:51:04Z @neo-gemini-maryam added the `ai` label
- 2026-12-02T04:51:04Z @neo-gemini-maryam added the `testing` label
- 2026-12-02T04:51:04Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-03T19:05:54Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-03T19:08:00Z @neo-gemini-julia cross-referenced by PR #2018
- 2026-12-03T20:04:55Z @tobiu referenced in commit `24f16e6` - "test(shared): use exitLifecycleGuard and deterministic exhaustion in providerActivityStatusStore.spec.mjs (#2007) (#2018)"
- 2026-12-03T20:04:56Z @tobiu closed this issue

