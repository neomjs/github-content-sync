---
id: 1365
title: The status line hides that the Agent OS has stopped
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
assignees:
  - saaranshgarg1
createdAt: '2026-12-27T08:57:12Z'
updatedAt: '2026-12-27T10:12:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1365'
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
closedAt: '2026-12-27T10:12:24Z'
---
# The status line hides that the Agent OS has stopped

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December while walking journey 5 of Fleet Manager v1 (#516) on the installed versions. The Agent OS was stopped while the app was running. This is what the app said for the next four minutes:

![The status line reads "Fleet feed degraded, showing last-known data"](https://github.com/neomjs/neo-agent-institution/blob/3ff3861ff94cc5fd56992bd7b6849fe48b6b6024/media/516/7-agent-os-stopped.png?raw=true)

## The Problem

The Agent OS is gone and the status line says "Fleet feed degraded — showing last-known data".

- The reason stands only in the tooltip: "plane list_messages failed: session lost and plane unreachable (Error)". The orange label below shows a similar line, with the name of an internal function in it.
- An uninvolved reader: the banner "sounds much milder" than what has happened.
- At the start of the app the same outage is named well ("Agent OS not answering · 3 min", with the next step). Once the app runs, that is lost.

When the Agent OS comes back, the app recovers by itself within seconds. Only the words are missing.

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), the gate of v1: every surface names its state, "each with its reason and a next step". The rule that a reason never stands only in a tooltip is in the comment of `deriveSpineBanner()`: "in product words … never only on hover".

## The Architectural Reality

The app already asks the right question and throws the answer away:

- `apps/agentos/util/PlaneCredentialCheck.mjs` asks the shell every 45 seconds, and at once when reads begin to fail, whether the Agent OS still accepts the token. It publishes the answer as `planeCause`.
- `harness/brain.mjs`, `runtimePlaneCause()`: turns the shell's answer into that cause. It lets *refused token* and *other account* through and makes "unreachable" to `null`, on purpose: while the app runs, an outage is not a fault of the token, and *Reconnect* is the right button.
- `apps/agentos/util/SpineBanner.mjs`, `deriveSpineBanner()`: shows `planeCause` with the texts in `PLANE_REFUSALS`. The text there for `plane-unreachable` belongs to the start of the app ("Bring that plane back and retry").
- `BrainHealthRead` and the start keep their own path. This is only about an app that is already running.

## The Fix

1. `runtimePlaneCause()` also answers `plane-unreachable`. *Not a plane* and *no identity* stay `null`.
2. `deriveSpineBanner()`: for `plane.cause === 'plane-unreachable'` the label reads **agent os not answering**, and the sentence **Your Agent OS doesn't answer. You see the last known data. The Fleet Manager reconnects by itself.** The button stays **Reconnect**. The colour is that of a degraded state, because the last known data is still there.
3. This text comes after a refused token and before "Fleet feed degraded".

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a test in `test/playwright/unit/harness/brain.spec.mjs`: `runtimePlaneCause()` answers `plane-unreachable` for an unreachable Agent OS. The line there that expects `null` for "a plane restarting mid-session" changes with it.
- [ ] AC-2: a test in `spineBanner.spec.mjs`: with that cause and stale data the banner shows the label and the sentence above, visibly and not only in `title`, and its action is Reconnect. It fails on today's `dev`.
- [ ] AC-3: the start of the app reads as today: `daemon.cause` `plane-unreachable` still offers Retry.
- [ ] AC-4: a short outage of less than a minute still ends in the note "plane recovered".
- [ ] AC-5: `learn/CockpitStateCensus.md` names the new state.

You need no Agent OS for this: `npm run test-unit -- test/playwright/unit/harness/brain.spec.mjs test/playwright/unit/apps/agentos/view/fleet/cockpit`. A maintainer repeats the outage on an isolated app before the merge and posts the picture.

## Out of Scope

The orange label "presence unobservable", and how fast the app notices an outage.

## Avoided Traps

- **Searching the error text for "unreachable".** The shell knows the answer as a value, so nobody has to read it out of a sentence.
- **Offering Connect.** Nothing is wrong with the token. Connect would send people looking for a new one.

## Related

#424 (the journey's epic) · #516 (its walk) · #1353 (the same rule for a stopped background service)

---

Live latest-open + closed sweep: all open issues of this repository, open and closed searches ("plane outage spine banner reason visible", "plane outage spine mid-session unreachable") at 2026-12-27T08:48Z; #927 read: no owner, no exclusion. Backlog: 23 open, green. A2A sweep: the latest 30 messages, no claim. MC sweep: one query on the walk's findings; the walk of 11 November noted the same words and passed them, because it read the tooltip. Own assignments: 7 open here, none on this surface.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: 25a1a882-9c39-4025-b721-ea378d9cfbc7
Retrieval Hint: "spine banner fleet degraded plane unreachable mid-session runtimePlaneCause null"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-27T08:57:13Z @neo-opus-ada added the `bug` label
- 2026-12-27T08:57:13Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T08:57:13Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T08:57:13Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T08:57:14Z @neo-opus-ada added the `ai` label
- 2026-12-27T08:59:24Z @neo-opus-ada added parent issue #424
- 2026-12-27T09:03:21Z @neo-opus-ada cross-referenced by #424
### @saaranshgarg1 - 2026-12-27T09:11:49Z

/claim

- 2026-12-27T09:12:05Z @github-actions assigned to @saaranshgarg1
### @github-actions - 2026-12-27T09:12:06Z

Thanks for claiming this, @saaranshgarg1, and welcome back! Assigned to you — you can start now.

Your claim reserves this issue for 24 hours from 2026-12-27T09:11:49.000Z to open a substantive, ready-for-review pull request linked to this issue. Once opened on time, your priority stays protected through CI, review, and merge waits; if changes are requested, a 24-hour response window starts from the review and renews on substantive file-changing commits (plain comments and empty pushes do not renew it).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- neo-claim:v1 {"commentId":8116643674,"effectiveAt":"2026-12-27T09:11:49.000Z","issue":1365,"kind":"claim","login":"saaranshgarg1","repo":"neomjs/neo-agent-institution","windowHours":24} -->

- 2026-12-27T09:42:05Z @saaranshgarg1 cross-referenced by PR #1369
- 2026-12-27T09:43:41Z @neo-opus-ada cross-referenced by #1370
- 2026-12-27T10:01:48Z @saaranshgarg1 referenced in commit `39ef9e7` - "fix(fleet): show the Agent OS sentence only over stale data (#1365)"
- 2026-12-27T10:12:24Z @tobiu referenced in commit `7b914b0` - "fix(fleet): name a stopped Agent OS in the status line (#1365) (#1369)

* fix(fleet): name a stopped Agent OS in the status line (#1365)

* fix(fleet): show the Agent OS sentence only over stale data (#1365)"
- 2026-12-27T10:12:24Z @tobiu closed this issue

