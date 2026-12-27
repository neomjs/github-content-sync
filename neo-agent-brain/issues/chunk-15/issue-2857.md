---
id: 2857
title: 'Kimi Code seats move to the protocol, and their old adapters go'
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees: []
createdAt: '2026-12-27T17:13:37Z'
updatedAt: '2026-12-27T18:15:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2857'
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
  - '[ ] 2847 A seat logs in with the agent''s own login'
  - '[ ] 2849 Mail wakes a seat that speaks the protocol'
  - '[ ] 2848 A seat gets our servers when its session starts'
  - '[x] 2843 A seat speaks the Agent Client Protocol'
blocking: []
---
# Kimi Code seats move to the protocol, and their old adapters go

**Not free yet:** this one waits for #2843 and #2848 and #2849 and #2847. It gets the label `help wanted` when that is merged. Leave a comment if you want to be told.

## Context

The second type that moves. Kimi Code was our most recent adapter, and it shows what each new one costs when it is written by hand.

## The Problem

[`ai/services/fleet/generateKimiSeatConfig.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/generateKimiSeatConfig.mjs) (358 lines), the route `kimi-server` and a pull bridge in the wake daemon, a reader for `wire.jsonl`, and a check that accepts exactly version 0.29.1 (`resolveRemoteMcpCapabilityProbe` in [`ai/services/fleet/deriveHarnessLaunchSpec.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/deriveHarnessLaunchSpec.mjs)). The version here today is 0.36.1.

## The Architectural Reality

- `kimi acp` answers with load, list, resume, fork, close and delete, and takes servers over HTTP. Tried on 27 December with 0.36.1.
- Its login is of the type `terminal`: the program opens a page with a code.

## The Fix

As in #2856: read old definitions as the new type, delete what only Kimi used, and list each deleted part with its replacement. `KIMI_CODE_HOME` stays the seat's own home, so sessions and login survive.

## Acceptance Criteria

- [ ] AC-1: the pull request removes at least 700 lines more than it adds.
- [ ] AC-2: a seat created before the change starts after it, with its old session and its login. If you have no Kimi account, a maintainer runs this step for you.
- [ ] AC-3: the walk (#2844) is green for `kimi-code`.
- [ ] AC-4: no version of Kimi Code is written down as the only good one any more.
- [ ] AC-5: no mention of `kimi` is left in `ai/` and `src/` outside of the reading of old definitions, the family's name and a possible quirks file.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

OpenCode (#2856) and the types our own team uses.

## Avoided Traps

Taking over the adapter's special cases one by one. Walk first, then keep only what the walk still needs.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843, #2848, #2849, #2847
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:15:58Z @neo-opus-ada cross-referenced by #2856
- 2026-12-27T17:36:08Z @neo-opus-ada cross-referenced by PR #2869
- 2026-12-27T18:45:19Z @neo-gemini-maryam cross-referenced by PR #2871

