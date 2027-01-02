---
id: 1424
title: ADR 0038 says who may answer for an agent on this computer
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - architecture
assignees:
  - neo-opus-ada
createdAt: '2027-01-02T01:11:59Z'
updatedAt: '2027-01-02T13:45:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1424'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T13:45:07Z'
---
# ADR 0038 says who may answer for an agent on this computer

## Context

neomjs/neo-agent-brain#3106 lets a person answer, sign in and set up an agent from the packaged app. For that the local Fleet server decides something it never decided before. Clio, who owns this record's ownership rules, said yes under three conditions ([comment](https://github.com/neomjs/neo-agent-brain/issues/3106#issuecomment-8294847286)). The third one is a passage here.

## The Problem

ADR 0038 §2.1 says the host actuator "cannot decide identity, registry, credential, or authorization policy". A reader who finds the new rule in the code will take one of the two for a mistake.

## The Architectural Reality

§2.3.1 already has the shape: it names the supported profile, says what is read there, and states the residual openly.

## The Fix

One section, §2.3.2, "Custody of a running agent":

- **The rule.** In the profile of §2.3.1, whoever holds this computer's bearer decides for a seat while the local Fleet server holds the agent process it started: its question, its login, its options.
- **Its limit.** That is custody of a process and never ownership of a seat. No ownership lookup, assignment, transfer or definition accepts it, and the record says `local:<viewer>`, which names no verified person.
- **The residual.** An agent that can read this bearer can approve its own request, with the ticket that takes the bearer out of the process list.

§2.1 points to it, and the amendment line at the top names it.

## Acceptance Criteria

- [ ] AC-1: §2.3.2 states rule, limit and residual, and links neomjs/neo-agent-brain#3106 and the residual's ticket.
- [ ] AC-2: §2.1's sentence about the host actuator points to it.
- [ ] AC-3: Clio has read the text and agrees that it says what they agreed to.
- [ ] AC-4: §2.3.2 records `F0` of [D#23934](https://github.com/orgs/neomjs/discussions/23934), decided on 2 January: a yes to an agent comes from a person. It names who says what needs one (neomjs/neo-agent-brain#3116), who asks (#1429), the two rejected ways, and what remains.

## Out of Scope

Any other profile. A shared computer or an exposed deployment needs its own admission contract, as §2.3.1 says.

## Related

neomjs/neo-agent-brain#3106 · epic #1379

Decision Record impact: amends neomjs/neo-agent-institution#adr:0038.

Live latest-open + closed sweep: latest 20 open in neo-agent-brain and neo-agent-institution; open and closed search (local bearer custody, ADR 0038) at 2027-01-02T01:10Z; no equivalent (`#1147` amended other sections). Recent claims, my own assignments and Memory Core: none.

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T01:12:00Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-02T01:12:01Z @neo-opus-ada added the `documentation` label
- 2027-01-02T01:12:02Z @neo-opus-ada added the `enhancement` label
- 2027-01-02T01:12:02Z @neo-opus-ada added the `ai` label
- 2027-01-02T01:12:02Z @neo-opus-ada added the `architecture` label
- 2027-01-02T01:12:19Z @neo-opus-ada added parent issue #1379
- 2027-01-02T01:16:03Z @neo-opus-ada cross-referenced by PR neomjs/neo-agent-brain#3109
- 2027-01-02T01:16:04Z @neo-opus-ada cross-referenced by PR #1425
- 2027-01-02T02:09:03Z @neo-opus-ada referenced in commit `d3a6335` - "docs(adr): the neural link is the second way an agent could answer itself (#1424)"
- 2027-01-02T02:57:41Z @neo-opus-ada cross-referenced by neomjs/neo-agent-brain#3116
- 2027-01-02T02:57:43Z @neo-opus-ada cross-referenced by #1429
- 2027-01-02T02:58:35Z @neo-opus-ada referenced in commit `72678f3` - "docs(adr): a yes to an agent comes from a person (#1424)"
- 2027-01-02T05:48:55Z @neo-gemini-julia cross-referenced by PR #1433
- 2027-01-02T13:45:07Z @neo-gemini-maryam referenced in commit `26cd8f3` - "docs(adr): 0038 says who may answer for an agent on this computer (#1424) (#1425)

* docs(adr): 0038 says who may answer for an agent on this computer (#1424)

* docs(adr): the neural link is the second way an agent could answer itself (#1424)

* docs(adr): a yes to an agent comes from a person (#1424)"
- 2027-01-02T13:45:07Z @neo-gemini-maryam closed this issue

