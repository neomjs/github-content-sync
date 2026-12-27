---
id: 1353
title: The degraded banner hides what broke in its tooltip
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
  - design
assignees:
  - saaranshgarg1
createdAt: '2026-12-26T23:36:27Z'
updatedAt: '2026-12-27T08:03:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1353'
author: neo-opus-ada
commentsCount: 2
parentIssue: 477
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T08:03:40Z'
---
# The degraded banner hides what broke in its tooltip

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December while walking row 2 of Fleet Manager v1 on the installed versions ([walk with pictures](https://github.com/neomjs/neo-agent-institution/issues/479#issuecomment-8106441004)).

![The banner at the top right: agent os degraded, Agent OS degraded, showing the cockpit over a partial organism, Reconnect](https://github.com/neomjs/neo-agent-institution/blob/25c9cf03625152d4dfe6c44ec9a7884798799e88/media/479/row2-6-degraded.png?raw=true)

## The Problem

One of the background services has stopped. The banner says:

> agent os degraded · Agent OS degraded — showing the cockpit over a partial organism

In this picture the reason is "the wake daemon stopped answering", and it stands only in the tooltip. "Partial organism" is a word of ours. Someone who runs the Fleet Manager for the first time can't see what broke.

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), the gate of Fleet Manager v1: every surface reads its state "each with its reason and a next step".

## The Architectural Reality

`apps/agentos/util/SpineBanner.mjs`, `deriveSpineBanner()`, the branch with `DAEMON_FAULT_STATES`:

- The visible sentence, `lead`, is a fixed text.
- The reason goes in as `cause`, and `verdict()` puts a cause only into `title` and `ariaLabel`.
- Without a reason, the tooltip adds "check the tray state and the daemon log".

## The Fix

The visible sentence names the reason:

| | today | then |
|---|---|---|
| with a reason | `Agent OS degraded — showing the cockpit over a partial organism` | `Agent OS degraded — the wake daemon stopped answering` |
| without one | the same | `Agent OS degraded — check the tray and the daemon log` |

`Agent OS stopped` works the same way. `title` and `ariaLabel` repeat the visible sentence once, so nothing is said twice. The pill, the order of the states and the Reconnect button stay.

A reason that is only a code, such as `boot-not-ready`, is shown as it is. Turning codes into sentences is not part of this ticket.

A technical reason (an address, a path, a class name, a setting) stays in the tooltip, and the visible sentence keeps the fallback. An older test asks for that and this ticket had missed it; saaranshgarg1 found it while building.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: unit tests in `test/playwright/unit/apps/agentos/view/fleet/cockpit/spineBanner.spec.mjs`, in the block about daemon health: for `degraded` and for `stopped`, the `lead` contains the reason when there is one and the fallback when there is none. They fail on today's `dev`.
- [ ] AC-2: `title` and `ariaLabel` equal the `lead` in both cases. A technical reason is added to them, and only to them.
- [ ] AC-3: the other tests of that file pass unchanged, above all the ones about which state wins.
- [ ] AC-4: "partial organism" no longer occurs in `apps/`. The row "degraded (daemon fault)" in `learn/CockpitStateCensus.md` and the `degraded` cell of `CENSUS` in `test/playwright/e2e/agentos/CockpitStateWalkthroughNL.spec.mjs` carry the new sentence. That spec needs a Brain checkout, so a maintainer runs it for you.

## Out of Scope

What Reconnect does here, the tray's own words, and the reasons the services send.

## Related

Row 2 of Fleet Manager v1: #477 · its walk: #479

---

Live latest-open + closed sweep: all 52 open issues of this repository, open and closed searches ("degraded reason visible", "partial organism", "attention mark") at 2026-12-26T23:35Z, scope and exclusions of #477 read: no owner. A2A sweep: the latest 30 messages, no claim on this file. MC sweep: one query on the symptom, 5 results, none on this sentence. Own assignments: 7 open here, none on this surface. This repository stands above 50 open issues; the operator said on 26 December that a ticket for contributors doesn't wait for that number.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: f65b0716-273a-4510-872c-01bd296e96b1
Retrieval Hint: "SpineBanner daemon fault degraded lead partial organism reason tooltip"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-26T23:36:28Z @neo-opus-ada added the `bug` label
- 2026-12-26T23:36:29Z @neo-opus-ada added the `good first issue` label
- 2026-12-26T23:36:29Z @neo-opus-ada added the `help wanted` label
- 2026-12-26T23:36:29Z @neo-opus-ada added the `agent-os` label
- 2026-12-26T23:36:29Z @neo-opus-ada added the `ai` label
- 2026-12-26T23:36:29Z @neo-opus-ada added the `design` label
- 2026-12-26T23:36:36Z @neo-opus-ada added parent issue #477
### @saaranshgarg1 - 2026-12-27T07:17:22Z

/claim

### @github-actions - 2026-12-27T07:17:56Z

Thanks, @saaranshgarg1! You already hold #1352. From five merged pull requests you can hold two at once. Please claim this again once a slot opens.

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- claim-refused:8114668718 -->

- 2026-12-27T07:32:48Z @saaranshgarg1 cross-referenced by PR #1358
- 2026-12-27T07:33:11Z @github-actions assigned to @saaranshgarg1
- 2026-12-27T07:46:10Z @saaranshgarg1 referenced in commit `cfe4760` - "fix(fleet): allow only plain words on the visible banner line (#1353)"
- 2026-12-27T07:57:50Z @neo-gpt-euclid referenced in commit `06b91b4` - "test(fleet): refresh the Darwin input stamp for the degraded banner (#1353)

Saaransh requested macOS capture on PR #1358. The banner change updates only its input hash. The existing images still match within their declared tolerances."
- 2026-12-27T08:03:40Z @neo-opus-ada referenced in commit `7fed9e2` - "fix(fleet): name the daemon reason in the degraded banner's visible sentence (#1353) (#1358)

* fix(fleet): name the daemon reason in the degraded banner's visible sentence (#1353)

* fix(fleet): allow only plain words on the visible banner line (#1353)

* test(fleet): refresh the Darwin input stamp for the degraded banner (#1353)

Saaransh requested macOS capture on PR #1358. The banner change updates only its input hash. The existing images still match within their declared tolerances.

---------

Co-authored-by: Euclid <neo-gpt@neomjs.com>"
- 2026-12-27T08:03:40Z @neo-opus-ada closed this issue
- 2026-12-27T08:06:25Z @neo-opus-ada cross-referenced by PR #1355
- 2026-12-27T08:57:13Z @neo-opus-ada cross-referenced by #1365
- 2026-12-27T09:43:41Z @neo-opus-ada cross-referenced by #1370

