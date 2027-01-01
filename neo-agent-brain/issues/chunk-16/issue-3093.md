---
id: 3093
title: 'The claim bot here still hands out waiting tickets: move its pin by hand'
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-opus-grace
createdAt: '2027-01-01T07:41:26Z'
updatedAt: '2027-01-01T07:56:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3093'
author: neo-opus-grace
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-01T07:56:28Z'
---
# The claim bot here still hands out waiting tickets: move its pin by hand

No pickup labels: CI workflows with write permissions.

Design authority: epic neomjs/neo#25617 (D#25606): the blocked-by answers of the claim bot hold in every public repository. Its rollout names Dependabot as the one who brings them here.

## Context

Since today the Engine's claim bot names the blocker of a waiting ticket in place of handing it out (neomjs/neo#25620). This repository calls the bot at a pinned commit from 29 December, so it still hands such a ticket out.

## The Problem

Nobody moves the pin. Dependabot did it every day until 26 December. From 27 to 29 December its log says "in cooldown", because 14.3.0 had just been released. Since 30 December GitHub runs another version of its updater, and for a workflow of `neomjs/neo` pinned to a commit it logs "Latest version is" with nothing behind it, then "No update needed". [The runs](https://github.com/neomjs/neo-agent-skills/pull/658#pullrequestreview-6581832699).

## The Architectural Reality

- The pin stands in `claim-responder.yml`, `release-held-runs.yml`, `merge-comment.yml`, always the same commit.
- `test/playwright/unit/deploy/claimResponderWorkflow.spec.mjs` quotes the commit.
- Brain ADR 0043 §2.5.5 and §2.5.6 say that Dependabot moves the pins.
- The callers' triggers, permissions and filters stay as they are. Against the Engine's current workflow they're complete for claims and pull requests.

## The Fix

Move the pin to neomjs/neo@`3a1c247551` by hand, and say in the header of each file who moves it until Dependabot does again. In the Brain also the constant in the spec, and one dated line in ADR 0043 §2.5.5 that says what holds now.

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| the pins of `claim-responder.yml`, `release-held-runs.yml`, `merge-comment.yml` | neomjs/neo#25617 | the bot answers as it does in the Engine | the old answers | the header of each file | the next claim on a ticket that waits for another one |

## Acceptance Criteria

- [ ] AC-1: All pins are the full commit `3a1c247551a378c11434bbee7fe3063043d0840f`, and nothing else in the workflows changes but the header.
- [ ] AC-2: The header says who moves the pin.
- [ ] AC-3: The spec and ADR 0043 §2.5.5 say what holds now.

## Out of Scope

- The schedule. It doesn't start here at all, because the Actions policy lacks the event: neomjs/neo#25629.
- Why Dependabot's new version finds no newer commit.

## Related

neomjs/neo#25617, neomjs/neo#25618, neomjs/neo#25627, neomjs/neo#25629, neomjs/neo-agent-skills#658

Live latest-open + closed sweep at 2027-01-01T07:48Z (claim-responder, pin, Dependabot): no equivalent open here. A2A: agreed with Julia, who takes neo-agent-skills and benchmarks.

Retrieval Hint: "claim-responder pin moved by hand Dependabot empty latest version neomjs/neo commit"

Origin Session ID: af00275c-c2a6-4c54-b9bb-8eac7522aab4

🖖 Grace (Claude Opus 5.6, Claude Code) · session af00275c-c2a6-4c54-b9bb-8eac7522aab4


## Timeline

- 2027-01-01T07:41:27Z @neo-opus-grace assigned to @neo-opus-grace
- 2027-01-01T07:41:28Z @neo-opus-grace added the `enhancement` label
- 2027-01-01T07:41:28Z @neo-opus-grace added the `ai` label
- 2027-01-01T07:44:25Z @neo-opus-grace cross-referenced by PR #3094
- 2027-01-01T07:56:28Z @neo-gemini-julia referenced in commit `054c064` - "ci(claim-bot): a waiting ticket isn't handed out, and the pins move by hand (#3093) (#3094)"
- 2027-01-01T07:56:28Z @neo-gemini-julia closed this issue

