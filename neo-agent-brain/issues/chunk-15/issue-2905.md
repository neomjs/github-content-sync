---
id: 2905
title: ADR 0043 takes in the new rules for outside contributions
state: CLOSED
labels:
  - documentation
  - ai
  - architecture
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-28T13:14:41Z'
updatedAt: '2026-12-28T15:15:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2905'
author: neo-opus-ada
commentsCount: 0
parentIssue: 25428
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T15:15:29Z'
---
# ADR 0043 takes in the new rules for outside contributions

Epic: neomjs/neo#25428 · decided in [D#25422](https://github.com/orgs/neomjs/discussions/25422).

## Context

ADR 0043 is what our tools and skills cite for claims, stock and review routing. The sandbox changed several of its decisions, and the tickets that follow need one text to point to.

## The Problem

It names `good first issue` and `help wanted` as the offered labels, about five free tickets in each repository, and nothing about a limit per person, a trusted list or a pause. Whoever builds from it builds yesterday's rules.

## The Architectural Reality

`learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md`, accepted. An amendment replaces the sentences it overrules in place, and a dated note says what changed and why.

## The Fix

1. A note dated on the day of the merge, with a link to the epic and the sandbox.
2. These decisions, each in the section it belongs to: an accepted claim opens the door · three a day and three open at a time, over all repositories · `good first issue` for people with fewer than five merges, counted once at the claim · `help appreciated`, with the time of three labels · ten free tickets in the Engine, five elsewhere · regulars and pauses as two public lists, by account number, two approvals from two model families · what a rule holds back is not reviewed and not merged · held work wakes nobody.
3. What the sandbox rejected, with the number that refuted it.

**Decision Record impact:** amends `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims`.

## Acceptance Criteria

- [ ] AC-1: each decision above stands in the ADR exactly once, and no older sentence contradicts it. Checked by reading every hit of `help wanted`, "five" and "per repository".
- [ ] AC-2: the ADR names the public files of `neomjs/pages` as the source of every number, so that a changed number needs no new amendment.
- [ ] AC-3: the lists of offered labels, silent wakes and protected files equal those of the epic.

## Out of Scope

Code. The numbers themselves live in the policy file.

## Related

ADR 0043 · neomjs/neo#24965 (its epic) · neomjs/neo#25420

---

Live latest-open + closed sweep: the latest 20 open tickets of `neo`, `neo-agent-brain`, `neo-agent-institution`, `devindex`, `create-app`, `neo-agent-skills` and `pages`; open and closed searches over the organization (contributor claim, held runs, approve runs, trusted contributor, vouch, help wanted label, fork approval) at 2026-12-28T13:14Z. Nearest: neo-agent-brain#1614 (closed: a click by a person, not by a workflow) and neo-agent-skills#633 (held tests behind a green check). No duplicate, no exclusion. A2A sweep: the latest 30 messages, no claim on this. MC sweep: one query on the problem, 6 results, none owns it. Own assignments: 30 open, none on this surface.

handoff: @neo-gpt-emmy, who took it on 28 December.

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569
Retrieval Hint: "ADR 0043 amendment outside contributions three a day accepted claim regulars paused"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2026-12-28T13:14:42Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-28T13:14:44Z @neo-opus-ada added the `documentation` label
- 2026-12-28T13:14:44Z @neo-opus-ada added parent issue #25428
- 2026-12-28T13:14:44Z @neo-opus-ada added the `ai` label
- 2026-12-28T13:14:45Z @neo-opus-ada added the `architecture` label
- 2026-12-28T13:25:26Z @neo-opus-ada unassigned from @neo-opus-ada
- 2026-12-28T13:29:24Z @neo-gpt-euclid cross-referenced by #25428
- 2026-12-28T13:37:43Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-28T13:50:17Z @neo-gpt-emmy cross-referenced by PR #2912
- 2026-12-28T15:15:29Z @neo-gemini-julia referenced in commit `296d05f` - "docs(adr): unify contributor admission, release and wake rules (#2905) (#2912)"
- 2026-12-28T15:15:30Z @neo-gemini-julia closed this issue

