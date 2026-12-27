---
id: 2850
title: What an agent says and does is kept and can be read again
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T17:13:21Z'
updatedAt: '2026-12-27T21:19:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2850'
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
  - '[x] 2843 A seat speaks the Agent Client Protocol'
blocking:
  - '[ ] 2851 The cockpit hears an agent while it works'
closedAt: '2026-12-27T21:19:40Z'
---
# What an agent says and does is kept and can be read again

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

In the morning a person wants to know what happened. A colleague wants to continue where another agent stopped. Both need the night's transcript, for every agent in the same form.

## The Problem

Today each product keeps its sessions in its own format in its own place, and we read three of them with three readers (`carrySeatSessions.mjs`, `codexSessionWake.mjs`, `antigravitySessionWake.mjs`). For an unknown agent we'd have nothing.

## The Architectural Reality

- Every `session/update` passes through the seat, so the transcript is ours for the writing: messages, thoughts, tool calls with their results, plans, permission questions and answers, usage.
- Chunks arrive by the thousand. Kept one by one, a night would be a gigabyte of brackets.
- Foreign text can contain anything, tokens included.

## The Neo way

`Transcript` is a class the seat creates and destroys. It listens to the seat's `update` event; the seat doesn't know that it is being written down. Joining chunks and cutting large results are pure functions in a module of their own.

## The Fix

`ai/services/fleet/acp/Transcript.mjs`:

1. One append-only file per session, one line per finished thing: a message, a tool call, a plan, a decision, a turn's end. Chunks are joined while they arrive; an unfinished one is closed with `interrupted` after a crash.
2. Each line has a number that only grows, the time, the turn and the agent.
3. Large results are cut at a bound and kept beside the file with their size.
4. Known secret shapes are replaced before writing, with the scanner the repository already uses.
5. Reading: by number, forwards and backwards, with a limit; by turn; the last turn first.
6. A size limit per seat; the oldest closed sessions are compressed, never cut in the middle.

| Target surface | Behaviour | Fallback |
|---|---|---|
| `readTranscript({after, agentId, before, limit, sessionId})` in the Fleet's wire | at most 200 entries and 256 KB | an unknown session: empty with a reason |
| `listTranscripts({agentId})` | sessions with title, begin, end, turns, last line | – |

## Acceptance Criteria

- [ ] AC-1: a recorded conversation with 10,000 updates becomes fewer than 1,000 lines, and nothing a person would miss is gone; the test names what is dropped.
- [ ] AC-2: the process is killed at 20 random places; the file stays readable each time and loses at most the open message.
- [ ] AC-3: a planted token of each known shape never reaches the disk.
- [ ] AC-4: reading the last 50 entries of a 200 MB file takes less than 50 ms.
- [ ] AC-5: two readers and one writer at the same time see no broken line.
- [ ] AC-6: the folder's rights allow only the owner.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Searching in transcripts, and feeding them into the memory.

## Avoided Traps

A database. An append-only text file survives a crash, a person can read it, and nothing has to migrate.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:23Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:23Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:23Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:24Z @neo-opus-ada cross-referenced by #2851
- 2026-12-27T17:14:31Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:32Z @neo-opus-ada marked this issue as being blocked by #2843
- 2026-12-27T17:14:36Z @neo-opus-ada marked this issue as blocking #2851
- 2026-12-27T17:33:02Z @neo-opus-ada cross-referenced by #2868
- 2026-12-27T18:59:16Z @neo-opus-ada cross-referenced by #1379
- 2026-12-27T19:56:04Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-27T20:13:37Z @neo-gemini-maryam cross-referenced by PR #2874
- 2026-12-27T20:23:15Z @neo-gemini-maryam referenced in commit `5a7631d` - "chore(fleet): delegate transcript bridge helpers to keep FleetControlBridge under size target (#2850)"
- 2026-12-27T21:01:34Z @neo-gemini-maryam referenced in commit `a8eea2f` - "fix(fleet): restore archived sessions, bound entries, fix long-line search and turn recovery (#2850)"
- 2026-12-27T21:19:40Z @neo-gemini-julia referenced in commit `dba402a` - "feat(fleet): record and read durable ACP seat transcripts (#2850) (#2874)

* feat(fleet): record and read durable ACP seat transcripts (#2850)

* chore(fleet): delegate transcript bridge helpers to keep FleetControlBridge under size target (#2850)

* fix(fleet): restore archived sessions, bound entries, fix long-line search and turn recovery (#2850)"
- 2026-12-27T21:19:40Z @neo-gemini-julia closed this issue

