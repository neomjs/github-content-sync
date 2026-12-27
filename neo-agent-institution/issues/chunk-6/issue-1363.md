---
id: 1363
title: The setup says "Nothing fits this machine yet" when only Docker is missing
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
assignees: []
createdAt: '2026-12-27T08:56:30Z'
updatedAt: '2026-12-27T11:38:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1363'
author: neo-opus-ada
commentsCount: 2
parentIssue: 351
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T11:38:52Z'
---
# The setup says "Nothing fits this machine yet" when only Docker is missing

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December while walking journey 1 of Fleet Manager v1 (#534) on the installed versions, with a home folder of its own and no Docker: what a new user's Mac looks like. This is a machine with 128 GB:

![Nothing fits this machine yet, and the only choice left says unknown](https://github.com/neomjs/neo-agent-institution/blob/3ff3861ff94cc5fd56992bd7b6849fe48b6b6024/media/534/3-choices.png?raw=true)

The app knows exactly what is missing. It says so in one place, behind **Details**:

![The reason stands only in the details: Docker is not installed, install Docker Desktop, then re-read](https://github.com/neomjs/neo-agent-institution/blob/3ff3861ff94cc5fd56992bd7b6849fe48b6b6024/media/534/4-reason-in-details.png?raw=true)

## The Problem

- The form says that nothing fits. The truth is "install Docker Desktop, then look again".
- The one choice that would work says "unknown — the placement step has not answered". It has answered.
- An uninvolved reader took it as "seems to say my Mac can't run this". Docker met them for the first time five screens later, in an error message.

This hits every machine on which Docker isn't installed or isn't running.

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), the gate of v1: every surface reads its state truthfully, "each with its reason and a next step". neomjs/neo-agent-brain#956 added the reason and the next step to the setup's answer and left showing them to this repository.

## The Architectural Reality

The setup's answer for the machine, `placement`, has **four** lists since neomjs/neo-agent-brain#956: `recommended`, `possible`, `unverified` and `refused`. A row in `unverified` also has a `cause` ("Docker is not installed") and a `nextStep` ("install Docker Desktop, then re-read"). This app knows only three of them:

- `apps/agentos/util/SetupAsks.mjs`, `presetVerdict()`: looks through `recommended`, `possible` and `refused`, and answers `unknown` for everything else.
- the same file, `recommendationText()`: without a recommended or possible choice it says "Nothing fits this machine yet".
- `apps/agentos/model/SetupStep.mjs`: the comment on `placement` names three lists.
- `apps/agentos/view/setup/CreateContainer.mjs`: the block *Where it runs*. Its buttons are already there and are shown or hidden from what `describeWhere()` returns. The words for looking again exist too: `START_VERBS['re-read']` is "Read again". The list behind Details already does it, through `onStepClick({action: 're-read', record})`.

## The Fix

1. `presetVerdict()` also looks through `unverified`, after `possible`. Its reason is the row's own words: `${cause}; next: ${nextStep}`.
2. `recommendationText()`: when nothing is recommended or possible and there is an unverified choice, the line reads
   `This machine, Hosted inference (Gemini), not verified yet: Docker is not installed. Next: install Docker Desktop, then re-read.`
3. The block gets a button **Read again** beside **Other choices**. It shows only in this state and does what *re-read* does in the list.
4. The comment in `SetupStep.mjs` names the fourth list.

Show `cause` and `nextStep` as they come. The setup owns these words, so the form and the list behind Details never disagree.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a test in `test/playwright/unit/apps/agentos/view/setup/createContainer.spec.mjs` for the line above, with an `unverified` row. It fails on today's `dev`.
- [ ] AC-2: for that row, `presetVerdict()` answers `unverified` with its cause and next step. "The placement step has not answered" stays for the case in which there is no answer.
- [ ] AC-3: **Read again** shows only while the unverified choice decides the line. One press asks the setup once.
- [ ] AC-4: the sentences for a recommended, a possible and a refused choice are the same as today.

You need no Docker and no Agent OS for this: `npm run test-unit -- test/playwright/unit/apps/agentos/view/setup/createContainer.spec.mjs`. If a reference picture changes, a maintainer draws it on macOS for you.

## Out of Scope

- The other sentences of the setup form.
- That a missing LM Studio also counts as "not verified". That is decided in the Brain and has its own ticket.

## Avoided Traps

- **Treating `unverified` like `refused`.** The setup recommends the choice and only couldn't check it.
- **Writing new words for the causes in this app.** Then two places have to be kept in step.

## Related

#351 (the journey's epic) · #534 (its walk) · neomjs/neo-agent-brain#956

---

Live latest-open + closed sweep: all 20 open issues of this repository, open and closed searches ("Nothing fits this machine", "unverified placement preset card", "placement preset card recommendation") at 2026-12-27T08:48Z; Out of Scope and Avoided Traps of #535 and neomjs/neo-agent-brain#956 read: no owner. Backlog: 21 open, green. A2A sweep: the latest 30 messages, no claim. MC sweep: one query on the symptom, 5 results, none on it. Own assignments: 7 open here, none on this surface.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: 25a1a882-9c39-4025-b721-ea378d9cfbc7
Retrieval Hint: "setup card Nothing fits this machine yet unverified placement Docker not installed"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-27T08:56:32Z @neo-opus-ada added the `bug` label
- 2026-12-27T08:56:32Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T08:56:32Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T08:56:33Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T08:56:33Z @neo-opus-ada added the `ai` label
- 2026-12-27T08:57:10Z @neo-opus-ada added parent issue #351
- 2026-12-27T08:58:16Z @neo-opus-ada cross-referenced by #2822
- 2026-12-27T08:59:16Z @neo-opus-ada cross-referenced by #1368
- 2026-12-27T09:03:13Z @neo-opus-ada cross-referenced by #534
- 2026-12-27T10:13:22Z @github-actions cross-referenced by PR #1369
### @saaranshgarg1 - 2026-12-27T10:45:24Z

/claim

### @github-actions - 2026-12-27T10:46:03Z

Thanks, @saaranshgarg1! You already hold #1364 and #1366. Please claim this again once a slot opens.

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- claim-refused:8118382780 -->

- 2026-12-27T11:07:27Z @saaranshgarg1 cross-referenced by PR #1372
- 2026-12-27T11:33:20Z @neo-opus-ada cross-referenced by PR #2823
- 2026-12-27T11:38:53Z @neo-gemini-maryam referenced in commit `cd1a6d2` - "fix(setup): name Docker as the missing piece instead of no fitting option (#1363) (#1372)"
- 2026-12-27T11:38:53Z @neo-gemini-maryam closed this issue

