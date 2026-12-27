---
id: 2855
title: The connection also speaks version 2 of the protocol
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-27T17:13:33Z'
updatedAt: '2026-12-27T18:15:06Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2855'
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
blocking: []
---
# The connection also speaks version 2 of the protocol

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

Version 2 is out as a preview. It says when a turn really ends, repairs what was unclear about messages, and drops parts few used. Agents will offer both for a long time.

## The Problem

#2843 speaks version 1, as all agents we tried do. An agent that only speaks version 2 would be refused, and one that speaks both would give us less than it can.

## The Architectural Reality

The [migration guide](https://agentclientprotocol.com/protocol/v2/migration.md) lists the differences. The five that matter here:

- `session/prompt` answers when the prompt is **accepted**. The end arrives as `state_update`.
- Messages and tool calls are patched by their id: a field left out stays, `null` clears it, chunks append.
- `session/load` becomes `session/resume` with `replayFrom`.
- `authenticate` becomes `auth/login`.
- Background work can go on while the agent takes the next prompt.

The version is agreed per connection, so both live side by side in one Fleet.

## The Neo way

The two translators are pure modules with the same interface: a message in, inner events out. `Connection` picks one after the hello and keeps it in a config. Nothing else in the folder may import either of them; a test checks that.

## The Fix

1. The hello offers version 2 when the seat allows it, and takes what the agent answers.
2. Two small translators turn both versions into **one** inner form: turn begins, thing appears, thing changes, turn ends, question asked. Everything behind them (transcript, stream, permission, usage) knows only that form.
3. The fake agent learns version 2.

## Acceptance Criteria

- [ ] AC-1: the same recorded conversation played in both versions produces the same transcript.
- [ ] AC-2: the patch rules have tests of their own: left out, `null`, value, chunk after value.
- [ ] AC-3: an agent that answers with version 1 to our offer works without a second start, except where the guide asks for a new hello.
- [ ] AC-4: an unknown kind of update is kept in the transcript as unknown and stops nothing.
- [ ] AC-5: which version a seat speaks can be seen in its state.
- [ ] AC-6: the walk (#2844) runs with `--protocol 2`.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Features marked as unstable, and dropping version 1.

## Avoided Traps

`if (version === 2)` in the transcript and in the stream. After the third feature nobody knows which combination was tested.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T18:01:47Z @neo-gemini-maryam cross-referenced by PR #2869
- 2026-12-27T18:59:16Z @neo-opus-ada cross-referenced by #1379

