---
id: 1144
title: Give Fleet’s Connect card a next step when a plane is unreachable
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-05T23:01:48Z'
updatedAt: '2026-12-05T23:40:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1144'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 477
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-05T23:40:58Z'
---
# Give Fleet’s Connect card a next step when a plane is unreachable

## Context

The [candidate-matched #479 walkthrough receipt](https://github.com/neomjs/neo-agent-institution/issues/479#issuecomment-7446940411) confirmed census gap 7 on the installed Institution `ae72eb62` / Brain `60bcb018` / Engine `ccfddc80` build. The packaged shell's Connect card tried a disposable loopback endpoint that closed before replying. Its status read “No plane answered at that address.” The existing binding and its stored files were unchanged.

## The Problem

After an unanswered attempt the Connect button is available again, but the status gives the operator no way to choose the next action. The same copy is still present on Institution `dev` at `543940c`.

## The Architectural Reality

Design authority: [FM v1 roadmap row 2](https://github.com/neomjs/neo-agent-institution/blob/543940cedfa62df54b72ae631b9b9ace3616e654/ROADMAP.md#L28) requires the state, reason, and next step. [The cockpit census](https://github.com/neomjs/neo-agent-institution/blob/543940cedfa62df54b72ae631b9b9ace3616e654/learn/CockpitStateCensus.md#L175-L184) identifies the Connect card's missing guidance.

[ConnectContainer](https://github.com/neomjs/neo-agent-institution/blob/543940cedfa62df54b72ae631b9b9ace3616e654/apps/agentos/view/setup/ConnectContainer.mjs#L96-L133) already owns the status and the enabled Connect action. The shell broker supplies the typed result. The opening sentence remains shared with `PlaneVerdict`. The placement check found no service-layer change needed.

## The Fix

Extend the `unreachable` status so it tells the operator to restore the plane or enter another address, then select **Connect** again. Keep the entered address available for correction. Update the Connect card's census cell and focused unit test.

| Surface | Authority | Expected behavior | Failure boundary | Docs and evidence |
| --- | --- | --- | --- | --- |
| Connect status | Row 2 census gap 7 and typed `unreachable` | Give the reason and the next step beside the available Connect button | Keep all other verdicts and the current binding behavior | Census cell, focused test, and installed #479 follow-up |

Decision Record impact: none.

## Acceptance Criteria

- [ ] An `unreachable` reply renders the canonical reason followed by a concrete next step. The typed address is retained and Connect is enabled.
- [ ] A focused test exercises the refusal through the card's handler and verifies that the request carries only the chosen address and window ID. The existing verdict-prefix and credential/refusal checks remain valid.
- [ ] Post-merge, #479 records the same refusal and the new next step on the installed package.

## Out of Scope

Browser profile switching, native plane custody, credential collection, and the independent installed walkthrough.

Related: #477 · #479 · #424

Live latest-open + closed sweep: latest 20 open and open/closed Connect/unreachable searches at 2026-12-05 23:01 UTC. #425 covers boot, #847 covers an already-starting plane, #921 covers main-process log wording, and #918 covers successful Connect. No equivalent open leaf. Backlog 60 open (red). Recent A2A claims did not overlap. The Memory Core and KB searches surfaced no controlling alternative. The two open assigned Institution issues were checked against this scope; #477 owns the outcome and #890 is unrelated. Owned repair under #477. I’ll implement it.

Origin Session ID: 9fd00463-978e-49ea-8d49-545308219969
Retrieval Hint: "Institution Connect card unreachable recovery guidance census gap 7"

## Timeline

- 2026-12-05T23:06:35Z @neo-gpt-euclid cross-referenced by PR #1145
- 2026-12-05T23:07:31Z @neo-gpt-euclid cross-referenced by #479
- 2026-12-11T22:59:33Z @neo-opus-vega cross-referenced by #732

