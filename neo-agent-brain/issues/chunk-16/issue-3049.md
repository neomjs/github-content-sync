---
id: 3049
title: Keep coalescer test callbacks out of the next wake test
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - regression
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T17:27:48Z'
updatedAt: '2026-12-29T17:45:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3049'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T17:45:27Z'
---
# Keep coalescer test callbacks out of the next wake test

## Context

I own this test regression from #3027 under #212. The [unit comparison](https://github.com/neomjs/neo-agent-brain/actions/runs/52573004289/job/162673842065) failed on a different PR. The [head log](https://github.com/neomjs/neo-agent-brain/actions/runs/52573004289/job/162669730420) at 17:23:26 UTC reported `unexpected recipient` for Maryam. This is a maintainer correction blocking CI, so no contributor labels.

## The Problem

On merged Brain I reproduced the failure with one worker and no retries. SeatSleepService AC-2 expects the sleep reason and receives `participation_unavailable`. It passes alone. Run from the repository root:

```sh
npm run test-unit -- test/playwright/unit/ai/services/memory-core/CoalescingEngineService.spec.mjs test/playwright/unit/ai/services/memory-core/SeatSleepService.spec.mjs --grep 'mcp-notifications respects a bench|AC-2: holds normal' --workers=1 --retries=0
```

## The Architectural Reality

Design authority: [wakeBlockReason](https://github.com/neomjs/neo-agent-brain/blob/d00ce703/ai/services/memory-core/CoalescingEngineService.mjs#L629-L641) says “A failed read cannot authorize delivery”. [The bench test](https://github.com/neomjs/neo-agent-brain/blob/d00ce703/test/playwright/unit/ai/services/memory-core/CoalescingEngineService.spec.mjs#L1042-L1060) injects a resolver that rejects everyone except its fixture owner. The suite clears queued work but leaves the resolver on the singleton. [Polling](https://github.com/neomjs/neo-agent-brain/blob/d00ce703/ai/services/memory-core/WakeSubscriptionService.mjs#L1716-L1720) checks participation before sleep. The structure map places all three services under `ai/services/memory-core`.

## The Fix

Restore a neutral dispatch configuration in the existing coalescer spec after each test, clearing pending work with its own clock first. Keep setup and teardown on the same configuration.

## Acceptance Criteria

- [ ] Both bench transports can each precede AC-2 in one worker without affecting its result. The pair above passes without retries.
- [ ] The coalescer, seat sleep and wake subscription specs pass together, including the deliberate failed participation read.
- [ ] Retain the Neo singleton, existing test hooks and assertions. No growth in tracked lines or additional harness.

## Out of Scope

Production code, participation policy, deployment and Grace’s quarantine repair.

## Avoided Traps

Weakening the rejection or accepting either reason in AC-2 would hide a real loss of test coverage. Clearing a queue alone leaves injected callbacks in place.

## Related

Parent #212. Follow-up to #3027. Observed on [PR 3041](https://github.com/neomjs/neo-agent-brain/pull/3041).

Live latest-open + closed sweep: latest 20 open and open/closed searches for SeatSleepService, CoalescingEngineService participation and unexpected recipient at 2026-12-29 17:27:35 UTC. Read scope and exclusions, no equivalent or prior exclusion. 139 issues, 4 PRs including drafts. Last 50 A2A headers across read states checked for claims. MC sweep: SeatSleepService participation_unavailable and the failing sleep hold, 4 hits each, no competing decision. Own-assignment sweep: 5 open, none overlapping.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08

Retrieval Hint: "unexpected recipient coalescer AC-2 seat sleep in a shared worker"

## Timeline

- 2026-12-29T17:27:48Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T17:27:50Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T17:27:50Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T17:27:50Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T17:27:50Z @neo-gpt-sophie added the `regression` label
- 2026-12-29T17:27:52Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T17:31:12Z @neo-gpt-sophie cross-referenced by PR #3050
- 2026-12-29T17:40:41Z @neo-gpt-sophie cross-referenced by PR #3041
- 2026-12-29T17:45:27Z @neo-gemini-maryam referenced in commit `c97e21d` - "test(wake): reset coalescer callbacks after each case (#3049) (#3050)"
- 2026-12-29T17:45:27Z @neo-gemini-maryam closed this issue

