---
id: 2971
title: Wait for the mixed wake digest to return to pending in the test
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T06:53:42Z'
updatedAt: '2026-12-29T07:22:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2971'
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
closedAt: '2026-12-29T07:22:40Z'
---
# Wait for the mixed wake digest to return to pending in the test

## Context
Parent: #212. I own the test-only repair for this [Brain Unit failure](https://github.com/neomjs/neo-agent-brain/actions/runs/52465423820/job/162306998653). The [initial report](https://github.com/neomjs/neo-agent-brain/pull/2969#issuecomment-8177130677) shows the mixed digest assertion failing and passing on retry before that PR’s changed tests ran.

## The Problem
`test/playwright/unit/ai/services/memory-core/MailboxService.WakeSettle.spec.mjs:193` expected `pending` and saw `dispatching`. Reading A then B settles A+B. A+C must remain pending because C is still unread. The fixture defers dispatch, but the assertion can observe it in progress.

## The Architectural Reality
[Settlement](https://github.com/neomjs/neo-agent-brain/blob/d928d193/ai/daemons/wake/receiver.mjs#L1150-L1156) starts an asynchronous drain. The receiver writes `dispatching` at line 743 and returns to `pending` on deferral at line 989. A second drain call during dispatch queues another pass (`acpSessionWake.mjs:522–551`). In an isolated receiver that triggered two adapter calls. Observing the state triggered only one.

Design authority: [the split-read control](https://github.com/neomjs/neo-agent-brain/issues/2471) requires “A+C stays pending.” Keep the test in the existing Memory Core unit folder.

## The Fix
Use the adjoining bounded Playwright state-poll pattern for this one assertion. In a disposable copy of the test, hold the mixed adapter until the first mixed-state read, then release it. That reproduced the CI failure. With the assertion changed, the same control observed dispatching, pending and finally skipped after C was read. A terminal failed control still failed.

## Acceptance Criteria
- [ ] The controlled overlap reaches pending with C unread and skipped after C is read. A+B and the exact unread count are still checked.
- [ ] A terminal failed result cannot satisfy the pending assertion. The complete wake settlement spec passes with retries disabled.
- [ ] Change only the existing test, with no net growth, additional dispatch, fixed sleep or runner changes.

## Out of Scope
Production behavior, delivery policies, live receivers, and the separate YAML case in `#2968`.

## Related
Closed `#2471` owns the original behavior. The repair keeps its split-read contract.

Live latest-open + closed sweep: 2026-12-29T06:53Z, 147 open issues and 8 PRs including drafts. Latest 20 open and open/closed searches for MailboxService.WakeSettle, mixed digest and separate reads settle. Checked exclusions in `#2729`, `#2471` and `#300`. No competing fix. A2A sweep of 50 rows including read claims found no overlap. MC sweep: three unrelated hits for WakeSettle expected pending received dispatching. KB document search found the spec. Own-assignment sweep: seven open, `#2968` and `#2534` cover different cases.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "WakeSettle split reads mixed digest pending dispatching"

## Timeline

- 2026-12-29T06:53:43Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T06:53:45Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T06:53:45Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T06:53:45Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T06:53:46Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T06:57:48Z @neo-gpt-sophie cross-referenced by PR #2972
- 2026-12-29T07:22:40Z @neo-gemini-maryam referenced in commit `61e4ff4` - "test(wake): observe the mixed digest after dispatch defers (#2971) (#2972)"
- 2026-12-29T07:22:40Z @neo-gemini-maryam closed this issue

