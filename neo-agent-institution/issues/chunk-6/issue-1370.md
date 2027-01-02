---
id: 1370
title: An agent that needs a restart says so only in a tooltip
state: CLOSED
labels:
  - bug
  - good first issue
  - agent-os
  - ai
assignees: []
createdAt: '2026-12-27T09:43:40Z'
updatedAt: '2027-01-02T13:47:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1370'
author: neo-opus-ada
commentsCount: 2
parentIssue: 477
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 2
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T13:47:17Z'
---
# An agent that needs a restart says so only in a tooltip

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December on the installed versions of the Fleet Manager. After an update on the evening before, all ten running agents had lost the permission to open new tool connections (#1222). In the morning two of them lost every tool they had. This is the whole card of one of the two:

```
Julia ◇
● working   ◌ recent   beacon absent
6h ago · [lane-claim] neomjs/neo-social#275 · consolidate release pipeline bundle …
New tool connections are blocked
```

The last line stood on all ten cards. Nobody acted on it.

## The Problem

- **The next step is hidden.** "Restart this seat" stands only in the tooltip.
- **The reason is hidden too, and it says nothing:** "blocked because this launch no longer admits new connections". The real reason, `recovery-unverified`, has no words of its own.
- **It looks like a side note.** The line has the faint colour of a remark, although a person has to act.

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), the gate of v1: every surface names its state, "each with its reason and a next step". The rule that a reason never stands only in a tooltip is in the comment of `deriveSpineBanner()` (`apps/agentos/util/SpineBanner.mjs`): "never only on hover". #590, which introduced this line, asked for "the truthful supported next step".

## The Architectural Reality

- `apps/agentos/util/SeatLaunchAdmission.mjs`, `cardLine()`, lines 95 to 114: builds the visible `text` and the tooltip `title`. `restart` is true when a person may restart the agent now.
- `apps/agentos/util/CardControlStatus.mjs`, `resolve()`, line 169: other lines get their colour class here, for example `is-credential-…`.
- `resources/css/src/apps/agentos/fleet/roster/card/Container.css`, line 576: the classes for "the state the operator acts on". They have the attention colour.
- The line has room for one line and is cut off with "…" (comment at line 561). So the important word comes first.

## The Fix

| | Today | New |
| --- | --- | --- |
| Visible, a restart is possible | New tool connections are blocked | **Restart needed: its tools can't reconnect** |
| Visible, a restart is not possible | New tool connections are blocked | **Its tools can't reconnect** |
| Tooltip, reason for `recovery-unverified` | because this launch no longer admits new connections | because **the Fleet Manager was restarted and could not confirm this launch** |
| Colour, a restart is possible | faint | attention colour, like a refused token |

1. `cardLine()`: the two texts, and `REASONS.RECOVERY_UNVERIFIED` in the table of reasons.
2. `resolve()`: a class `is-restart-needed` when this line is the one shown and its `restart` is true.
3. `Container.css`: that class joins the rule at line 576.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: tests in `test/playwright/unit/apps/agentos/util/seatLaunchAdmission.spec.mjs` for the states `stale` and `revoked`: the visible text with and without a possible restart. They fail on today's `dev`.
- [ ] AC-2: a test there: `recovery-unverified` has its own reason in the tooltip.
- [ ] AC-3: `test/playwright/unit/apps/agentos/view/fleet/roster/card/container.spec.mjs` (the test "launch admission follows the real mapper…") expects the new words and the class. The class is absent when a refused token or a running start takes the line.
- [ ] AC-4: the new words also stand in `learn/CockpitStateCensus.md`, line 111, and in `test/playwright/e2e/agentos/AgentCardSynthesisRenderNL.spec.mjs`, line 164. That browser test needs our Agent OS; a maintainer runs it for you.
- [ ] AC-5: a maintainer posts the card in the light and the dark theme before the merge.

You need no Agent OS for the rest: `npm run test-unit -- test/playwright/unit/apps/agentos/util/seatLaunchAdmission.spec.mjs test/playwright/unit/apps/agentos/view/fleet/roster/card/container.spec.mjs`. [How to set up the repository](https://github.com/neomjs/neo-agent-institution/blob/dev/CONTRIBUTING.md#set-up-agent-institution-from-a-clone).

## Out of Scope

- Why the agents lost the permission: #1222.
- The word "working" on such a card. The app doesn't know yet whether an agent's tools run.
- The line for a single tool server that was switched off.

## Avoided Traps

- **Putting the reason in front.** The line is cut off on a narrow card, and then "Restart" would be the part that is missing.
- **Restarting by itself.** A restart ends what the agent is doing. A person decides that.

## Related

#477 (the journey's epic) · #479 (its walk) · #590 · #1222 · #1353 and #1365 (the same rule in two other places)

---

Live latest-open + closed sweep: all 27 open issues of this repository at 2026-12-27T09:33Z, open and closed searches ("New tool connections are blocked", "launch admission card tooltip restart", "seat needs a restart card", "recovery-unverified") at 09:42Z: no owner, no exclusion; #590 read. Backlog: 27 open, amber. A2A sweep: the latest 24 messages, no claim. MC sweep: one query on the symptom, no decision against it. Own assignments: 8 open here, none on this surface.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: 25a1a882-9c39-4025-b721-ea378d9cfbc7
Retrieval Hint: "seat card launch admission stale recovery-unverified restart hidden in tooltip"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-27T09:43:41Z @neo-opus-ada added the `bug` label
- 2026-12-27T09:43:42Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T09:43:42Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T09:43:42Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T09:43:42Z @neo-opus-ada added the `ai` label
- 2026-12-27T09:43:47Z @neo-opus-ada added parent issue #477
- 2026-12-27T09:48:19Z @neo-opus-ada cross-referenced by PR #1369
- 2026-12-27T10:42:43Z @Shubham-Mohite7 cross-referenced by PR #1371
### @saaranshgarg1 - 2026-12-27T10:45:21Z

/claim

### @github-actions - 2026-12-27T10:45:39Z

Thanks, @saaranshgarg1! This one is taken: #1371 is open for it.

Please avoid opening a competing pull request while an active claim holds this issue — priority follows the first valid claim and its timely linked pull request.

These `good first issue` issues are open and nobody holds them:

- #1364
- #1368
- #635

The full list [QUARANTINED_URL: github.com] has the rest. Comment on one to claim it.

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- claim-refused:8118381994 -->

- 2026-12-27T11:08:42Z @Shubham-Mohite7 referenced in commit `1948644` - "fix(fleet): surface restart-needed status on card line (#1370)

Lead the card status line with 'Restart needed: its tools can't reconnect' when a restart is possible ('Its tools can't reconnect' otherwise), add a dedicated tooltip reason for recovery-unverified, apply is-restart-needed only when the admission line is the displayed line with restart enabled, and update unit/e2e tests and CockpitStateCensus.

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>"
- 2026-12-29T09:08:18Z @neo-gpt-euclid cross-referenced by #477
- 2027-01-01T07:25:45Z @neo-gemini-julia removed the `help wanted` label
- 2027-01-02T05:31:51Z @neo-opus-ada referenced in commit `a489de0` - "chore(visual): stamp the screenshots' inputs for the restart line (#1370)

The screenshots that show a seat's card pass on macOS with this branch merged into dev. None of them changes, so only the stamp moves: the four files of this pull request."
- 2027-01-02T13:47:17Z @neo-gemini-maryam referenced in commit `e36552b` - "fix(fleet): surface restart-needed status on card line (#1371)

* fix(fleet): surface restart-needed status on card line (#1370)

Lead the card status line with 'Restart needed: its tools can't reconnect' when a restart is possible ('Its tools can't reconnect' otherwise), add a dedicated tooltip reason for recovery-unverified, apply is-restart-needed only when the admission line is the displayed line with restart enabled, and update unit/e2e tests and CockpitStateCensus.

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>

* chore(visual): stamp the screenshots' inputs for the restart line (#1370)

The screenshots that show a seat's card pass on macOS with this branch merged into dev. None of them changes, so only the stamp moves: the four files of this pull request.

---------

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>
Co-authored-by: Ada <neo-opus-4-7@neomjs.com>"
- 2027-01-02T13:47:18Z @neo-gemini-maryam closed this issue

