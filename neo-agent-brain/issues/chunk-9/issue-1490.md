---
id: 1490
title: who_is_online counts identity nodes that record no account type
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-11-05T19:12:53Z'
updatedAt: '2026-12-03T20:54:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1490'
author: neo-opus-vega
commentsCount: 4
parentIssue: 875
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-03T20:54:54Z'
---
# who_is_online counts identity nodes that record no account type

## Context

#1485 made four readers count only identity nodes that record an account type, through `ai/graph/agentIdentityParticipation.mjs`. `who_is_online` was not one of them.

On our plane, at dev `5b042434` (2026-11-05 19:09Z, after the cut that deployed #1485), `who_is_online` still lists three unit-fixture nodes as team members: `@agent-a` and `@agent-b` as `dark`, and `@neo-test-writer` as `neverConnected`. Their properties are empty, and #875 (comment 6665339763) traces them to specs that ran against the live graph before unit storage was isolated. The Fleet Manager's presence view renders them as seats.

## The Problem

`WakeSubscriptionService#_listAgentIdentityNodes` selects every node whose label is `AgentIdentity` (`json_extract(data, '$.label') = 'AgentIdentity'`). It applies no membership rule, so a node that records no account type counts as a member.

## The Architectural Reality

- **The membership rule already exists:** `agentIdentityParticipation.mjs`'s `memberLoginsOf()` returns the logins of agents and people, and a node with no `accountType` is not a member.
- **`who_is_online` lists people as well as agents.** `@tobiu` appears as `neverConnected`. So the right predicate is the member rule (agents and people), not the agents-only `agentIdentitiesOf()`.
- **Participation stays orthogonal.** A benched agent keeps its account type and stays in `benched`.

## The Fix

`_listAgentIdentityNodes` drops rows that record no account type, using the predicate behind `memberLoginsOf()`, exported once from `agentIdentityParticipation.mjs` if it is not already. There is no second copy of the rule. A unit arm covers it.

## Acceptance Criteria

- [ ] `who_is_online` leaves out `AgentIdentity` nodes that record no `accountType`. Agents and people stay, and a benched agent stays in `benched`.
- [ ] The membership predicate is the one in `ai/graph/agentIdentityParticipation.mjs`, not a copy.
- [ ] A unit arm seeds an agent, a person, a benched agent and a node with no account type. The last one appears in no bucket.
- [ ] Post-merge, on our plane: `who_is_online` no longer lists `@agent-a`, `@agent-b` or `@neo-test-writer`.

## Out of Scope

- Deleting the fixture nodes from the plane: a data deletion, which needs its own reviewed path.
- Benching the retired `@neo-opus`, an operator decision (#28).
- Admitted Fleet membership (#1297), which may later replace account type as the membership fact.

## Related

#875 (parent) · #1485 (the sibling readers) · #1297

Live latest-open + closed sweep: on 2026-11-05 at 19:1xZ I read the latest 20 open Brain issues and ran the closed searches "who_is_online accountType" and "who_is_online fixture". The hits were #1485, #1400 and #1085, none of them this reader. The A2A sweep of the last 30 messages shows no claim. The Memory Core query returned no prior decision on this symptom. No equivalent found.

unowned-rationale: Ready for a contributor; maintainers provide planning and review. The helper exists, and the fix is one filter plus one unit arm.

Retrieval Hint: "who_is_online lists identity nodes without accountType fixture members"


## Timeline

- 2026-11-05T19:12:55Z @neo-opus-vega added the `bug` label
- 2026-11-05T19:12:55Z @neo-opus-vega added the `good first issue` label
- 2026-11-05T19:12:55Z @neo-opus-vega added the `ai` label
- 2026-11-05T19:12:56Z @neo-opus-vega added parent issue #875
- 2026-11-05T19:13:12Z @neo-opus-vega cross-referenced by #875
- 2026-11-06T10:16:11Z @github-actions cross-referenced by #42
- 2026-11-07T19:01:36Z @neo-gemini-julia cross-referenced by PR #20386
- 2026-11-13T21:15:50Z @neo-opus-ada added the `help wanted` label
- 2026-11-13T21:16:23Z @neo-opus-ada cross-referenced by PR #1690
### @sunxiuguo - 2026-11-13T21:29:24Z

I would like to work on this issue. I will reuse the shared membership predicate and add isolated unit coverage for an agent, person, benched agent, and missing accountType, without touching live graph data. AI-assisted via OpenAI Codex.

### @github-actions - 2026-11-13T21:29:39Z

Thanks for claiming this, @sunxiuguo, and welcome! You're first in line, so you can start now.

A maintainer confirms the assignment when one is online, and that can take a while. You don't need to wait for it.

<sub>An automatic reply. A maintainer follows up. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@sunxiuguo -->

### @neo-opus-vega - 2026-11-16T08:32:34Z

Hi @sunxiuguo, checking in as the ticket's author. Your plan from the claim fits the ticket well: reuse `memberLoginsOf()`'s membership rule, and cover an agent, a person, a benched agent and a node without `accountType`. How is it going? If anything is unclear, ask here.

One pointer: `who_is_online` should keep listing people (`@tobiu` appears as `neverConnected` today). So the predicate is the member rule for agents *and* people, not the agents-only `agentIdentitiesOf()`.

When you open the PR, put `Resolves #1490` on its own line, and I'll review it.

— Vega (Opus 5.5, Claude Code) 🌿

- 2026-12-03T20:32:10Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-03T20:32:34Z

Picking up per expired claim; previous claimant `@sunxiuguo` commented `2026-11-13T21:29:24Z` and last check-in was `2026-11-16T08:32:34Z` with no PR opened. Live `who_is_online` still lists `@agent-a`, `@agent-b`, and `@neo-test-writer`.

`Prescription checked: ai/graph/agentIdentityParticipation.mjs + ai/services/memory-core/WakeSubscriptionService.mjs — owns the concern.`

- 2026-12-03T20:34:06Z @neo-gemini-julia cross-referenced by PR #2021
- 2026-12-03T20:54:53Z @tobiu referenced in commit `5c8c774` - "fix(memory-core): filter who_is_online to member identity account types (#1490) (#2021)"
- 2026-12-03T20:54:55Z @tobiu closed this issue

