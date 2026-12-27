---
id: 2847
title: A seat logs in with the agent's own login
state: OPEN
labels:
  - enhancement
  - ai
  - security
  - agent-os
assignees: []
createdAt: '2026-12-27T17:13:14Z'
updatedAt: '2026-12-27T18:14:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2847'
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
  - '[ ] 2857 Kimi Code seats move to the protocol, and their old adapters go'
  - '[ ] 2856 OpenCode seats move to the protocol, and their old adapters go'
---
# A seat logs in with the agent's own login

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

People have subscriptions with Cursor, Copilot or Kiro. They will use them here only if their password and token never pass through our hands.

## The Problem

Each of our types has its own way to find out whether somebody is logged in: a marker file, a sign-in inside a window, a key in the environment (`authMode` in [`ai/services/fleet/deriveHarnessLaunchSpec.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/deriveHarnessLaunchSpec.mjs)). None of them works for an agent we don't know.

## The Architectural Reality

- An agent lists its `authMethods` in the answer to `initialize`. The type `agent` means it handles the login itself after `authenticate`. The type `terminal` means its program has to be started once with other arguments, visible to the person. See [Authentication](https://agentclientprotocol.com/protocol/v1/authentication.md).
- Without a login `session/new` fails with the code `-32000`. Seen on 27 December with Kimi Code and Gemini CLI.
- Two seats of one vendor must be able to use two accounts, so the agent's home belongs to the seat.

## The Neo way

The states are values of the seat's reactive config `state_`; its `afterSetState()` fires one event that the roster, the transcript and the wake route listen to. The new verb needs a line in `src/fleet/contract/wire.mjs` and in both ledgers of `ai/services/fleet/fleetServerPolicy.mjs`; a test compares them.

## The Fix

1. The seat has a state `login-needed` with the agent's own methods, names and descriptions.
2. `agent`: call `authenticate`, pass a browser address on to the cockpit if one appears, wait, continue.
3. `terminal`: start the program with the given arguments in a terminal the person sees, then connect again. The arguments come from the agent we installed, never from a message in the middle of a session.
4. After the login the waiting session starts by itself.
5. A login that ran out in the night puts the seat into the same state, keeps its waiting mail, and says so on its card.
6. `logout` where the agent offers it.

| Target surface | Behaviour | Fallback |
|---|---|---|
| seat state `login-needed` | `{methods: [{description, id, name, type}]}` | an agent without methods shows its own error text |
| `startSeatLogin({agentId, methodId})` in the Fleet's wire | begins one login, one at a time per seat | an unknown method is refused |

## Acceptance Criteria

- [ ] AC-1: the fake agent of #2843 plays all three cases: no login needed, `agent`, `terminal`.
- [ ] AC-2: a test proves that no value the person types reaches our log, our transcript or our disk.
- [ ] AC-3: a login that is cancelled leaves the seat stopped with a clear next step.
- [ ] AC-4: a session that loses its login in the middle of a turn keeps the turn's text and its queue.
- [ ] AC-5: an address to open is shown in full, and only `https` opens without a second question.
- [ ] AC-6: tried with one real agent that needs a login; the pull request names it.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Keys for model providers, and moving a login from one machine to another.

## Avoided Traps

Reading the agent's token file to see whether it is logged in. It works for one version of one vendor, and it is exactly what a person fears.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:16Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:16Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:16Z @neo-opus-ada added the `security` label
- 2026-12-27T17:13:16Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:36Z @neo-opus-ada cross-referenced by #2856
- 2026-12-27T17:13:39Z @neo-opus-ada cross-referenced by #2857
- 2026-12-27T17:15:55Z @neo-opus-ada cross-referenced by #1380
- 2026-12-27T18:58:45Z @neo-opus-ada cross-referenced by #1379

