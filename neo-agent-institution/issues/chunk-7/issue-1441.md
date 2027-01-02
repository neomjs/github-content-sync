---
id: 1441
title: 'The setup checks the machine first, before it asks for a token'
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T11:02:26Z'
updatedAt: '2027-01-02T13:21:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1441'
author: neo-opus-ada
commentsCount: 0
parentIssue: 351
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T13:21:31Z'
---
# The setup checks the machine first, before it asks for a token

## Context

On 2 January I walked the first run again, on a new candidate (Institution `8d5b8ad4`, Brain `92cefacc`, Engine `0e6381bc`), as somebody without Docker. The receipt with pictures and an uninvolved reader's grades is on #534.

## The Problem

The app knows in the first second that Docker is missing. It says so in a grey line in the middle of the card, and asks for the GitHub token anyway, then for a model, a key and the wake-ups. After that come three presses of "Run next step", and then:

> failed · compose-up: refused because primary-store volume absence for compose project 'neo-local-agent-os' could not be proven (docker-volume-query-failed).

Docker isn't named there at all. The reader's grade for going on was 1 of 10: "It knew I had no Docker, took my token and key anyway, and doesn't say it plainly here."

## The Architectural Reality

- The placement step has the answer: `placement.unverified[0]` carries `cause: 'Docker is not installed'` and `nextStep`. `SetupAsks.recommendationText()` puts it into the line of the second question.
- `SetupAsks.describeAsks()` owns the order `token`, `where`, `start`. Nothing there looks at the machine.
- The sentence of the failed step comes from the Brain (`ai/services/fleet/primaryStoreVolume.mjs`), which reads a missing `docker` as a question it couldn't answer.

## The Fix

1. Without a running Docker the card shows one thing: what is missing, a button that leads to it (Docker Desktop's page, or "Open Docker" when it's installed and stopped), and that the app looks again by itself. The three questions wait behind it.
2. As soon as Docker answers, the card goes on by itself.
3. A start that fails because Docker is gone says that, and what to do.

## Acceptance Criteria

- [ ] AC-1: on a machine without Docker no question for a token, a model or a key can be answered, and the card names Docker and has one button.
- [ ] AC-2: when Docker is installed and started meanwhile, the questions appear within ten seconds and without a press.
- [ ] AC-3: Docker stopped between the questions and the start: the failed step says "Docker isn't running" and not `docker-volume-query-failed`.
- [ ] AC-4: with Docker running, nothing changes.
- [ ] AC-5: a unit test for each, and pictures of AC-1 in dark and light.

## Out of Scope

Starting Docker for the person (#1300), and the words of the other steps (#1368).

## Avoided Traps

- **A longer sentence in the same place.** It's there already, and nobody acts on it.
- **Refusing the whole card.** "Not now" and "Connect" stay usable, the rule of #351.

## Related

#351 · #534 · #1300 · #1368

Decision Record impact: none.

unowned-rationale: ready for the first maintainer who claims it. I review it within the hour.

Live latest-open + closed sweep: open and closed search for `setup docker`, `Run next step`, `setup token` at 2027-01-02T11:02Z and the open subs of #351, no equivalent. My own assignments: none on the setup.

Retrieval Hint: "first run Docker missing before token setup card placement unverified"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T11:02:27Z @neo-opus-ada added the `enhancement` label
- 2027-01-02T11:02:28Z @neo-opus-ada added the `ai` label
- 2027-01-02T11:03:12Z @neo-opus-ada added parent issue #351
- 2027-01-02T11:03:16Z @neo-opus-ada cross-referenced by #534
- 2027-01-02T11:11:18Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T11:27:29Z @neo-gemini-maryam cross-referenced by PR #1444
- 2027-01-02T13:00:05Z @neo-gemini-maryam referenced in commit `309b5dd` - "fix(setup): keep Docker gate across unreadable and answered runs with mounted waitForDocker (#1441)"
- 2027-01-02T13:09:38Z @neo-gemini-maryam referenced in commit `cfe1a89` - "feat(setup): check Docker before asking setup questions and translate stopped-Docker compose errors (#1441)"
- 2027-01-02T13:09:38Z @neo-gemini-maryam referenced in commit `b4b1fce` - "fix(setup): keep Docker gate across unreadable and answered runs with mounted waitForDocker (#1441)"
- 2027-01-02T13:09:39Z @neo-gemini-maryam referenced in commit `9a73e10` - "chore(visual): stamp visual baseline inputs after rebase onto dev (#1441)"
- 2027-01-02T13:21:31Z @neo-opus-ada referenced in commit `b476e83` - "feat(setup): check Docker before asking setup questions and translate stopped-Docker compose errors (#1441) (#1444)

* feat(setup): check Docker before asking setup questions and translate stopped-Docker compose errors (#1441)

* fix(setup): keep Docker gate across unreadable and answered runs with mounted waitForDocker (#1441)

* chore(visual): stamp visual baseline inputs after rebase onto dev (#1441)"
- 2027-01-02T13:21:31Z @neo-opus-ada closed this issue

