---
id: 1364
title: 'Connect again opens with the wrong address, and sometimes on the wrong side'
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
assignees:
  - saaranshgarg1
createdAt: '2026-12-27T08:56:41Z'
updatedAt: '2026-12-27T11:40:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1364'
author: neo-opus-ada
commentsCount: 2
parentIssue: 424
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T11:40:57Z'
---
# Connect again opens with the wrong address, and sometimes on the wrong side

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December while walking journey 5 of Fleet Manager v1 (#516) on the installed versions. When the Agent OS refuses a token, the status line says "Connect again with a current one" and offers **Connect**. This is where it leads:

![The header says 127.0.0.1:63289, the form says http://127.0.0.1:3102](https://github.com/neomjs/neo-agent-institution/blob/3ff3861ff94cc5fd56992bd7b6849fe48b6b6024/media/516/8-connect-prefill.png?raw=true)

The app is connected to `127.0.0.1:63289`, as the header says. The form offers `http://127.0.0.1:3102`.

## The Problem

Someone who follows the app's own advice meets three faults:

1. **The address is always `http://127.0.0.1:3102`.** Whoever runs their Agent OS on another port or another machine gets "No plane answered at that address". Our own machine uses exactly this address, so nobody here has ever seen it.
2. **The form can open on *Create*.** If it was on *Create* before, **Connect** opens it there. The large button then reads **Enter your token** and starts a new setup.
3. **Nothing happens** when the form is already open. The button was pressed and the screen stays the same.

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), journey 5: an ordinary supported failure is recovered by following only the product's own guidance.

## The Architectural Reality

- `apps/agentos/view/setup/ConnectContainer.mjs`: the field `plane-base-field` has the fixed `value: 'http://127.0.0.1:3102'`.
- `apps/agentos/view/ViewportController.mjs`, `syncShellBinding()`: writes the address the app is connected to into the state provider as `shellPlaneBase`. The switcher in the header reads it from there.
- `apps/agentos/view/ViewportController.mjs`, `showPlaneSetup({door})`: opens the form. Without a `door` an existing form keeps its side.
- Two callers leave the `door` out although they mean *Connect*: `apps/agentos/util/SpineAction.mjs`, `run()`, and `onAttachPlane()` in the `ViewportController`. `onConnectInstitution()` shows how it is meant.

## The Fix

1. Bind the field's `value` to `shellPlaneBase`. While that is empty, today's address stays the default. What someone typed stays until the app is connected somewhere else.
2. Both callers pass `{door: 'connect'}`.
3. After opening *Connect*, the address field gets the focus. So a press shows an effect even when the form is already open, and the keyboard lands in the right place.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a test in `test/playwright/unit/apps/agentos/view/setup/connectContainer.spec.mjs`: with `shellPlaneBase: 'https://team.example:8443'` the field shows that address, without it `http://127.0.0.1:3102`. It fails on today's `dev`.
- [ ] AC-2: with the form hidden on *Create*, the status line's **Connect** and the switcher's **Connect a plane…** both open it on *Connect*. Tests in `ViewportController.spec.mjs` and `spineBanner.spec.mjs`.
- [ ] AC-3: after either of them the address field has the focus.
- [ ] AC-4: Home's two doors and the first start open the form as today.

You need no Agent OS for this: `npm run test-unit -- test/playwright/unit/apps/agentos`.

## Out of Scope

The words of the form and of the status line. The address field's checks.

## Avoided Traps

- **Setting the field once when the form is created.** The form lives on while hidden, and the app can connect elsewhere in the meantime. A binding follows, a value set once doesn't.

## Related

#424 (the journey's epic) · #516 (its walk)

---

Live latest-open + closed sweep: all open issues of this repository, open and closed searches ("plane address", "plane-base-field", "Connect card address prefilled plane") at 2026-12-27T08:48Z: no owner, no exclusion. Backlog: 22 open, green. A2A sweep: the latest 30 messages, no claim. MC sweep: one query on the walk's findings, none on this. Own assignments: 7 open here, none on this surface.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: 25a1a882-9c39-4025-b721-ea378d9cfbc7
Retrieval Hint: "connect card plane-base-field default 127.0.0.1:3102 shellPlaneBase door connect"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-27T08:56:42Z @neo-opus-ada added the `bug` label
- 2026-12-27T08:56:42Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T08:56:42Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T08:56:43Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T08:56:43Z @neo-opus-ada added the `ai` label
- 2026-12-27T08:57:11Z @neo-opus-ada added parent issue #424
- 2026-12-27T09:03:21Z @neo-opus-ada cross-referenced by #424
### @saaranshgarg1 - 2026-12-27T10:45:22Z

/claim

- 2026-12-27T10:45:40Z @github-actions cross-referenced by #1370
- 2026-12-27T10:45:50Z @github-actions assigned to @saaranshgarg1
### @github-actions - 2026-12-27T10:45:51Z

Thanks for claiming this, @saaranshgarg1, and welcome back! Assigned to you — you can start now.

Your claim reserves this issue for 24 hours from 2026-12-27T10:45:22.000Z to open a substantive, ready-for-review pull request linked to this issue. Once opened on time, your priority stays protected through CI, review, and merge waits; if changes are requested, a 24-hour response window starts from the review and renews on substantive file-changing commits (plain comments and empty pushes do not renew it).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- neo-claim:v1 {"commentId":8118382406,"effectiveAt":"2026-12-27T10:45:22.000Z","issue":1364,"kind":"claim","login":"saaranshgarg1","repo":"neomjs/neo-agent-institution","windowHours":24} -->

- 2026-12-27T10:46:04Z @github-actions cross-referenced by #1363
- 2026-12-27T10:47:20Z @github-actions cross-referenced by #635
- 2026-12-27T10:49:11Z @github-actions cross-referenced by #1368
- 2026-12-27T11:26:47Z @saaranshgarg1 cross-referenced by PR #1375
- 2026-12-27T11:40:57Z @neo-gemini-maryam referenced in commit `8f0b163` - "fix(setup): prefill Connect with the connected address and open it on Connect (#1364) (#1375)"
- 2026-12-27T11:40:57Z @neo-gemini-maryam closed this issue

