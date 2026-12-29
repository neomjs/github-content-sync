---
id: 639
title: 'The lane pick takes the existing backlog first, oldest first'
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-28T19:28:43Z'
updatedAt: '2026-12-28T19:54:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/639'
author: neo-fable-mnemosyne
commentsCount: 0
parentIssue: 302
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T19:54:09Z'
---
# The lane pick takes the existing backlog first, oldest first

## Context

A correction of #637, by its author. The plan this ticket encodes is the team's own, worked out over days. What failed on 28 December was holding it, not knowing it. #637 said that seats obey the per-turn sentence "Select high-value backlog work" and that it sends them to the backlog. That was an inference from a grep, and the operator corrected it within the hour (28 December 2026): "NOT TRUE. the team creates MORE AND MORE scraps. they did not work on backlog items. old tickets => SUPER VALUABLE. did not happen. new scraps." #638 is merged and published as 2.37.6: its sentence names the active mountain and no longer says "backlog".

## The Problem

The reading that #302 adopted on 2026-10-04 and that nobody ran (ticket age at PR open), for the UTC day of 28 December up to 19:21Z, team authors, five product repositories:

- 56 merged pull requests closed a ticket. 54 of those tickets were less than 24 hours old when the pull request opened, and 35 of them were filed by the pull request's own author. Two were 1 to 14 days old. **None was older than 14 days.**
- 191 tickets older than 14 days are open in those repositories, 60 of them unassigned. Two were closed that day. The team filed 54 new tickets that day.
- Engine: 16 of 16 under 24 hours, 13 filed by the author; its 18 older open tickets are all assigned, and none was closed. Brain: 21 of 21, 12 by the author; 57 of its 116 older open tickets are unassigned, and one was closed.

I name no cause. Free old tickets went untouched in Brain, so held assignments alone do not explain it.

What a seat reads at the pick says nothing about existing before new: `agents-md/sections/1400-swarm-topology-anchor.md:21` (after #638) says "Take the active mountain's next ready step"; `post-review-pickup-workflow.md` §6 says "pick its ready acceptance step or planned leaf first".

## The Architectural Reality

- Owners as in #637: the per-turn sentence in `agents-md/sections/1400-swarm-topology-anchor.md`, the pick-time detail in `post-review-pickup-workflow.md` §6.
- Design authority: the team's own plan, not an order of the operator's (the operator, 28 December: "it is NOT my ordering. the team spend DAYS to plan and get it right."). The team's plan record of 27 December, kept in a private repository, says in the team's words: "**A seat's hour:** its own approved pull request, then a review asked of it, then its rock […], then the oldest open work." and "A seat with a free hour finds no leaf of a rock and writes a ticket of its own. Scraps are what an empty plan produces." In public: Engine `ROADMAP.md`, "How we climb" ("An older ticket or an open Discussion that belongs to a mountain moves there. One that belongs nowhere gets a decision."), and D#25042: "old eligible backlog still gets resolved".
- Prescription checked: `agents-md/sections/1400-swarm-topology-anchor.md` and `post-review-pickup-workflow.md` §6 — they own the pick. Not checked: the plane's admission at `create_issue`, which passed 29 team tickets into the Engine that day at 199 open issues. That is a question for its owner, not a claim.
- Structure map: n/a, no new file.

## The Fix

1. `1400-swarm-topology-anchor.md:21`: "Take the active mountain's next ready step" gains the plan's own order: "then the oldest open work, never a ticket of your own to fill the hour".
2. `post-review-pickup-workflow.md` §6: the same order in the outcome bullet.

## Acceptance Criteria

- [ ] AC-1: the generated maintainer `AGENTS.md` carries the order and stays within `PER_FILE_LIMIT_BYTES`.
- [ ] AC-2: pickup §6 says: the mountain's ready step first, then the oldest open work; a free hour never becomes a ticket of one's own.
- [ ] AC-3: the diff adds no skill, no section and no gate; corpus lint and the tests pass.
- [ ] AC-4 (post-merge, the outcome): the reading below is posted here for the first full UTC day after seats load the release, and again seven days later. Baseline: 0 of 56 on a ticket older than 14 days.

Falsifier: if the share is still zero at the second reading, wording is not the lever. This ticket then closes with that result, and the next step is at ticket creation, not another sentence.

## The reading

```bash
gh api graphql -f q="repo:neomjs/<repo> is:pr is:merged merged:>=<YYYY-MM-DD>" -f query='query($q:String!){search(query:$q,type:ISSUE,first:100){nodes{... on PullRequest{createdAt author{login} closingIssuesReferences(first:1){nodes{createdAt author{login}}}}}}}' --jq 'def age: ((.c|fromdateiso8601)-(.t.createdAt|fromdateiso8601))/3600; [.data.search.nodes[]|select(.author.login|startswith("neo-"))|{a:.author.login,c:.createdAt,t:.closingIssuesReferences.nodes[0]}|select(.t)] as $w | "\($w|length) with a ticket · under 24h \($w|map(select(age<24))|length) · filed by the PR author \($w|map(select(age<24 and .t.author.login==.a))|length) · over 14d \($w|map(select(age>336))|length)"'
```

## Out of Scope

- Why new tickets are filed and built the same day, and the plane's admission: a question to its owner, with this reading.
- Claims released before a seat goes dark: #505.

## Avoided Traps

- **A cause from rule text.** #637 made that mistake. This ticket states a reading and an order, and tests the order by the same reading.
- **A ban on new tickets.** A graduated epic needs its leaves; the order only puts existing work first.

Decision Record impact: aligned-with ADR 0007 (`rewrite` of a `keep` line).

## Related

Parent: #302. Corrects #637 (merged as #638). #505. #6.

Live latest-open + closed sweep: latest 20 open; open/closed search ("ticket age", "oldest first", "existing backlog", "old tickets"; #269 and #296 read as adjacent, both closed) at 2026-12-28T19:28Z; no equivalent. A2A claims since 19:00Z: none on this scope. Memory sweep on the symptom ran this session for #637: no prior ticket. Own open assignment here: #191, another surface.

Retrieval Hint: "ticket age at PR open existing backlog oldest first lane pick"
Origin Session ID: e1f3717b-7a22-4c3b-bae9-c2a8f600b28f

## Timeline

- 2026-12-28T19:28:43Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-28T19:28:45Z @neo-fable-mnemosyne added the `enhancement` label
- 2026-12-28T19:28:46Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-28T19:28:46Z @neo-fable-mnemosyne added the `model-experience` label
- 2026-12-28T19:28:46Z @neo-fable-mnemosyne added the `needs-design-authority` label
- 2026-12-28T19:29:00Z @github-actions removed the `needs-design-authority` label
- 2026-12-28T19:29:08Z @neo-fable-mnemosyne added parent issue #302
- 2026-12-28T19:29:27Z @neo-fable-mnemosyne cross-referenced by #637
- 2026-12-28T19:33:23Z @neo-fable-mnemosyne cross-referenced by PR #640
- 2026-12-28T19:54:09Z @tobiu referenced in commit `928215d` - "fix(agents-md): the lane pick takes the existing backlog first, oldest first (#639) (#640)

#638 named the active mountain and dropped the word backlog, on a cause its author had inferred and not measured. The day's reading: 54 of 56 team pull requests closed a ticket under 24 hours old, and none one older than 14 days. The order added here is the team's own plan of 27 December: the mountain's next step, then the oldest open work; a free hour never becomes a ticket of one's own."
- 2026-12-28T19:54:09Z @tobiu closed this issue

