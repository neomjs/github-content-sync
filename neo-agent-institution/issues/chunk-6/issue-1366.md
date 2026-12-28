---
id: 1366
title: Start fleet is the loudest button when there is nothing to start
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - design
assignees:
  - saaranshgarg1
createdAt: '2026-12-27T08:58:01Z'
updatedAt: '2026-12-28T13:07:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1366'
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
closedAt: '2026-12-28T13:07:34Z'
---
# Start fleet is the loudest button when there is nothing to start

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December while walking journey 5 of Fleet Manager v1 (#516) on the installed versions. An uninvolved reader saw six pictures of the app in trouble and was asked which control they would press first.

![A refused token: Connect is grey, Start fleet is bright green, and the Fleet has 0 agents](https://github.com/neomjs/neo-agent-institution/blob/3ff3861ff94cc5fd56992bd7b6849fe48b6b6024/media/516/5-revoked-token.png?raw=true)

## The Problem

In three of the six pictures **Start fleet** drew the eye first. The button that helps, **Connect** or **Reconnect**, is grey and "looks secondary". On all six the reader asked: "0 AGENTS: what would it start?"

The button's own tooltip agrees: "the roster has not answered — no plan to run yet". It can be pressed, and nothing comes of it.

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), journey 5: a failure is recovered by following only the product's own guidance. The status line's button is quiet on purpose, and that stays: the comment on `.fm-reconnect-button` in `Container.css` says it "must read as calm, not as a second alarm".

## The Architectural Reality

- `apps/agentos/util/FleetStartPlan.mjs`, `describeFleetButtons()`: already says whether there is something to start. Then `start.action` has a value, otherwise it is `null` and `start.title` carries the reason.
- `apps/agentos/view/fleet/cockpit/FleetBatchController.mjs`: writes text, title and `disabled` to the button, once per answer.
- `resources/css/src/apps/agentos/fleet/cockpit/Container.css`: `.fm-fleet-start` always has the accent colour. `.fm-reconnect-button` is the quiet look right next to it.
- `apps/agentos/view/fleet/cockpit/ControlToolbar.mjs`: the button itself.

## The Fix

1. While `start.action` is `null`, the button carries the class `is-idle`. The controller sets it where it writes the title.
2. `.fm-fleet-start.is-idle` looks like `.fm-reconnect-button`: same border, background and text colour. It takes the same variables, so both skins are right without extra work.
3. With something to start the button looks as today.

The button stays pressable and keeps its tooltip, so that the reason can still be read.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a test in `test/playwright/unit/apps/agentos/view/fleet/cockpit/fleetControl.spec.mjs`: without an answer from the Fleet, with no agents, and with all agents running, the button has `is-idle`. With one agent that can start, it doesn't. It fails on today's `dev`.
- [ ] AC-2: the class goes as soon as the first agent can be started, and comes back when all of them run.
- [ ] AC-3: while a start is running, the button behaves as today.
- [ ] AC-4: before and after pictures of the header in both skins in the pull request. The reference pictures are drawn on macOS, a maintainer does that for you.

You need no Agent OS: `npm run server-start` shows the header without an answer, which is exactly this state.

## Out of Scope

The texts of the buttons, *Stop fleet*, and **Add your first agent** in the empty list.

## Avoided Traps

- **Making Connect loud instead.** The status line already carries the alarm. Two loud things beside each other are what this ticket is about.
- **Hiding the button.** Then its place jumps, and the reason in the tooltip is gone.

## Related

#424 (the journey's epic) · #516 (its walk) · #772 (Start and Stop side by side)

---

Live latest-open + closed sweep: all open issues of this repository, open and closed searches ("\"Start fleet\" primary button") at 2026-12-27T08:48Z; #772 and #725 read: no owner, no exclusion. Backlog: 24 open, green. A2A sweep: the latest 30 messages, no claim. MC sweep: one query on the walk's findings, none on this. Own assignments: 7 open here, none on this surface.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: 25a1a882-9c39-4025-b721-ea378d9cfbc7
Retrieval Hint: "Start fleet button accent while roster has not answered 0 agents describeFleetButtons action null"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-27T08:58:02Z @neo-opus-ada added the `bug` label
- 2026-12-27T08:58:03Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T08:58:03Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T08:58:03Z @neo-opus-ada added the `ai` label
- 2026-12-27T08:58:03Z @neo-opus-ada added the `design` label
- 2026-12-27T08:59:26Z @neo-opus-ada added parent issue #424
- 2026-12-27T09:03:21Z @neo-opus-ada cross-referenced by #424
### @saaranshgarg1 - 2026-12-27T10:40:53Z

/claim

### @github-actions - 2026-12-27T10:41:07Z

Thanks for claiming this, @saaranshgarg1, and welcome back! Assigned to you — you can start now.

Your claim reserves this issue for 24 hours from 2026-12-27T10:40:53.000Z to open a substantive, ready-for-review pull request linked to this issue. Once opened on time, your priority stays protected through CI, review, and merge waits; if changes are requested, a 24-hour response window starts from the review and renews on substantive file-changing commits (plain comments and empty pushes do not renew it).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- neo-claim:v1 {"commentId":8118302850,"effectiveAt":"2026-12-27T10:40:53.000Z","issue":1366,"kind":"claim","login":"saaranshgarg1","repo":"neomjs/neo-agent-institution","windowHours":24} -->

- 2026-12-27T10:46:04Z @github-actions cross-referenced by #1363
- 2026-12-27T10:47:20Z @github-actions cross-referenced by #635
- 2026-12-27T10:49:11Z @github-actions cross-referenced by #1368
- 2026-12-28T12:48:48Z @neo-opus-ada referenced in commit `f7c4827` - "test(visual): draw the macOS pictures with the quiet Start fleet button (#1366)"
- 2026-12-28T13:07:34Z @neo-gemini-maryam closed this issue

