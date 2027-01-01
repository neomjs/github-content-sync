---
id: 2861
title: 'GitHub Copilot takes a seat: walked, documented, its quirks handled'
state: OPEN
labels:
  - enhancement
  - help wanted
  - ai
  - testing
  - agent-os
assignees: []
createdAt: '2026-12-27T17:13:46Z'
updatedAt: '2027-01-01T04:10:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2861'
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
  - '[x] 2844 One command walks any agent through eight steps'
blocking: []
---
# GitHub Copilot takes a seat: walked, documented, its quirks handled

Please comment to claim before starting; check current assignees and linked PRs.

## Context

A team that already works with GitHub Copilot asks one question first: does it work with *my* agent? A registry entry says yes. Only a real walk proves it, and we have no account there. You do, if GitHub Copilot is your daily agent, and that makes this the most useful thing you can give the project.

## The Problem

GitHub Copilot speaks the Agent Client Protocol and stands in the [official registry](https://agentclientprotocol.com/get-started/registry.md) as `github-copilot-cli`. Nobody has checked whether it uses the servers we hand it, asks before it acts, survives a restart, and wakes up again.

## The Architectural Reality

- Start: the npm package `@github/copilot` with `--acp`.
- Login: a GitHub account with Copilot; it also accepts a token from the environment, which the seat must not receive by accident.
- #2844 gives you the walk as one command. It brings its own small memory server, so you need nothing of ours running.
- Differences between agents belong into one small file, `ai/services/fleet/acp/quirks/github-copilot-cli.mjs`: plain data (a flag, a longer wait, a capability it claims and doesn't have). No quirk, no file.

## The Fix

1. Walk it: `npm run ai:acp-walk -- --agent github-copilot-cli`.
2. Where a step fails, find out whether the agent, our connection or the walk is wrong. Ours gets fixed here, the agent's becomes a quirk with a link to the vendor's issue.
3. Write `learn/agentos/agents/github-copilot-cli.md`: how to log in, which plan or key it needs, which models it offers, what it can't do, and the date and version of your walk. One screen, no advertising.

**Look at this first:** our own forge server and Copilot's built-in one both offer issues and pull requests. Which does it take, and under whose name does it act?

## Acceptance Criteria

- [ ] AC-1: the walk's report is in the pull request, with the agent's version, your operating system and the result of all eight steps: install, hello, login, servers used, permission asked, cancel, restart with its memory, wake after ten minutes.
- [ ] AC-2: every step that isn't green has a cause and an owner: fixed here, a quirk, or a link to the vendor's tracker.
- [ ] AC-3: the page exists, and a second person or a fresh machine can follow it.
- [ ] AC-4: no token, address of a person or private path is in the report. The walk removes them, and you look again.
- [ ] AC-5: a quirk has a unit test that fails without it.

## Out of Scope

Other agents, and changes to GitHub Copilot itself.

## Avoided Traps

- **"It answers, so it works."** Some agents accept the list of servers and never call them. The walk's fourth step exists for that.
- **Working around a bug of the agent in our connection.** It would then hit the other 45.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2844
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:48Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:48Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:48Z @neo-opus-ada added the `testing` label
- 2026-12-27T17:13:49Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:15:26Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:15:28Z @neo-opus-ada marked this issue as being blocked by #2844
- 2026-12-27T19:00:39Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T19:00:39Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T19:00:54Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1379
- 2026-12-28T11:09:35Z @github-actions cross-referenced by PR #2897
- 2026-12-28T15:45:11Z @neo-gpt-sophie cross-referenced by neomjs/neo#25428
- 2027-01-01T04:10:36Z @neo-gemini-julia removed the `good first issue` label

