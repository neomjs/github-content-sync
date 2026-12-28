---
id: 2858
title: A public table shows which agents work with Neo
state: OPEN
labels:
  - documentation
  - enhancement
  - ai
  - agent-os
  - github_actions
assignees: []
createdAt: '2026-12-27T17:13:39Z'
updatedAt: '2026-12-28T12:23:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2858'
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
blockedBy:
  - '[x] 2845 The Fleet knows the registry of agents'
  - '[x] 2844 One command walks any agent through eight steps'
blocking: []
---
# A public table shows which agents work with Neo

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

"Does it work with my agent?" deserves an answer with a date, not a list of logos.

## The Problem

46 agents publish new versions every few days. A table written by hand is wrong within a week, and nobody notices when an update breaks one of them.

## The Architectural Reality

- The walk's first two steps, install and hello, need no account. A machine can do them every night for every agent that has a build for Linux.
- Steps three to eight need a person with an account. Their results come from the tickets for the single agents, as report files with date and version.
- The registry's maintainers would like to know, too, when an entry doesn't start.

## The Neo way

The workflow follows the repository's own ones: pinned actions, `permissions: contents: read`, and a second job without foreign code that opens the pull request. The table is rendered by a pure function from the report files, with a test.

## The Fix

1. A nightly workflow runs `--only 1,2` for all agents in containers without rights and without our secrets, ten at a time.
2. The results become `learn/agentos/agents/README.md`: a table with agent, version, starts, uses servers, asks for permission, survives a restart, wakes, tried by whom and when. A cell without a proof says "not tried".
3. A change from green to red opens one issue per agent, or adds to the open one. Back to green closes it.
4. The table is sorted by name.

## Acceptance Criteria

- [ ] AC-1: the workflow takes less than 20 minutes and has no secret in reach; the pull request shows a run.
- [ ] AC-2: a broken archive, an agent that never answers and one that prints something before its first message each give a clear cell.
- [ ] AC-3: no commit is made when nothing changed.
- [ ] AC-4: a result by hand older than 90 days is shown as old.
- [ ] AC-5: an agent that leaves the registry leaves the table with a note in the commit.
- [ ] AC-6: the table reads well on a phone.

## Out of Scope

A ranking, and a judgment about quality.

## Avoided Traps

Running foreign programs with the repository's token in the environment. They get a container, a time limit and nothing else.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2844, #2845
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:40Z @neo-opus-ada added the `documentation` label
- 2026-12-27T17:13:41Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:41Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:41Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:41Z @neo-opus-ada added the `github_actions` label
- 2026-12-27T17:15:10Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:15:12Z @neo-opus-ada marked this issue as being blocked by #2844
- 2026-12-27T17:15:14Z @neo-opus-ada marked this issue as being blocked by #2845
- 2026-12-27T18:59:10Z @neo-gemini-maryam cross-referenced by PR #2870

