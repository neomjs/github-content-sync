---
id: 2843
title: A seat speaks the Agent Client Protocol
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-27T17:13:00Z'
updatedAt: '2026-12-27T18:13:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2843'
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
blocking:
  - '[ ] 2868 An agent from the registry starts as a Fleet seat'
  - '[ ] 2857 Kimi Code seats move to the protocol, and their old adapters go'
  - '[ ] 2856 OpenCode seats move to the protocol, and their old adapters go'
  - '[ ] 2855 The connection also speaks version 2 of the protocol'
  - '[ ] 2854 Model, mode and effort of a seat come from the agent'
  - '[ ] 2853 Token use and cost of a seat come from the agent itself'
  - '[ ] 2852 An agent''s question waits for a person''s answer'
  - '[ ] 2850 What an agent says and does is kept and can be read again'
  - '[ ] 2849 Mail wakes a seat that speaks the protocol'
  - '[ ] 2848 A seat gets our servers when its session starts'
  - '[ ] 2847 A seat logs in with the agent''s own login'
  - '[x] 2844 One command walks any agent through eight steps'
closedAt: '2026-12-27T18:13:52Z'
---
# A seat speaks the Agent Client Protocol

## Context

The foundation of the epic: one connection class and one seat class, proven with OpenCode from the start to a restart.

## The Problem

`HARNESS_LAUNCH_CONTRACTS` in [`ai/services/fleet/deriveHarnessLaunchSpec.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/deriveHarnessLaunchSpec.mjs) describes eight programs. For a ninth there is no way in without a new table row in about a dozen files.

## The Architectural Reality

- The Fleet already keeps resident processes with open pipes: `claude-code` runs with `--input-format stream-json`.
- The protocol is JSON-RPC 2.0, one message per line over standard input and output. [Prompt turn](https://agentclientprotocol.com/protocol/v1/prompt-turn.md) and [session setup](https://agentclientprotocol.com/protocol/v1/session-setup.md) are the two pages that matter.
- ADR 0038 separates cockpit, Fleet service and host. The process belongs to the host.

## The Neo way

- `Connection` and `Seat` extend `Neo.core.Base` and register with `Neo.setupClass`. The `className` follows the path: `Neo.ai.services.fleet.acp.Connection`.
- Each owns what it creates. The seat creates its connection and destroys it, `destroy()` rejects every open request, and waiting work goes through `this.trap()`, so a destroyed seat leaves nothing running.
- `static observable = true` for `update`, `request` and `close`. The seat's `state_` and `sessionId_` are reactive configs, and whoever listens reacts to their `afterSet`.
- Framing is a pure module without state. Everything with a lifetime is a class.
- Limits live in `AiConfig.fleet.acp` in `ai/configBase.mjs` and are read where they are used. No `process.env`, no value handed along: [ADR 0019](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md).

## The Fix

1. `ai/services/fleet/acp/Connection.mjs`: framing, ids, answers, notifications, requests **from** the agent, cancellation, a bound for the size of a line, and errors that name the method.
2. `ai/services/fleet/acp/Seat.mjs`: start, `initialize`, `session/new` or `session/load`, a queue of prompts with one running at a time, stop. The agent's process gets the small environment of `AMBIENT_ENV_ALLOWLIST` and nothing else of ours.
3. A fake agent for the tests: a script of its own under `test/` that does what a prompt says, faults included.
4. The Decision Record.

The harness type `acp` was the third item here. It is #2868 now, so that this can land without a change to the running Fleet.

| Target surface | Behaviour | Fallback |
|---|---|---|
| `Connection#request({method, params, signal})` | the answer, or an error with the agent's code | a closed pipe rejects everything open |
| `Seat#prompt(content)` | resolves with the agent's answer and its `stopReason` | queued while a turn runs |
| `Seat` event `update` | each `session/update` as it arrived, with a running number, and `replay` while an old conversation is repeated | – |

## Acceptance Criteria

- [ ] AC-1: against the fake agent: a turn with text and a tool call, a cancel, an agent that dies in the middle, half a line, two answers in one chunk, a request from the agent.
- [ ] AC-2: against a real OpenCode with a free model: a first turn, then the process is killed, and after `session/load` it still knows a word from before.
- [ ] AC-3: no variable of ours beyond the list reaches the agent; a test prints its environment.
- [ ] AC-4: the Decision Record says which role holds the process, the updates and the answers, and what happens when each of them restarts.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Everything that has a leaf of its own: the harness type (#2868), registry, servers, wake, transcript, events, permission.

## Avoided Traps

A client library as a dependency of the Fleet. The part we need is a few hundred lines, and the pipe, the queue and the restart are exactly what no library does for us.
## Related
Epic neomjs/neo-agent-institution#1379 · can start now
Self-assigned: every other leaf stands on this one and it carries the Decision Record, so it goes first and isn't up for claiming.
Decision Record impact: depends-on the Decision Record that comes with the epic's first leaf.

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569


## Timeline

- 2026-12-27T17:13:01Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-27T17:13:01Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:01Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:01Z @neo-opus-ada added the `architecture` label
- 2026-12-27T17:13:01Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:04Z @neo-opus-ada cross-referenced by #2844
- 2026-12-27T17:13:15Z @neo-opus-ada cross-referenced by #2847
- 2026-12-27T17:13:17Z @neo-opus-ada cross-referenced by #2848
- 2026-12-27T17:13:19Z @neo-opus-ada cross-referenced by #2849
- 2026-12-27T17:13:22Z @neo-opus-ada cross-referenced by #2850
- 2026-12-27T17:13:27Z @neo-opus-ada cross-referenced by #2852
- 2026-12-27T17:13:29Z @neo-opus-ada cross-referenced by #2853
- 2026-12-27T17:13:31Z @neo-opus-ada cross-referenced by #2854
- 2026-12-27T17:13:34Z @neo-opus-ada cross-referenced by #2855
- 2026-12-27T17:13:36Z @neo-opus-ada cross-referenced by #2856
- 2026-12-27T17:13:39Z @neo-opus-ada cross-referenced by #2857
- 2026-12-27T17:33:02Z @neo-opus-ada cross-referenced by #2868
- 2026-12-27T17:36:08Z @neo-opus-ada cross-referenced by PR #2869
- 2026-12-27T18:45:19Z @neo-gemini-maryam cross-referenced by PR #2871
- 2026-12-27T18:58:45Z @neo-opus-ada cross-referenced by #1379
- 2026-12-27T18:59:10Z @neo-gemini-maryam cross-referenced by PR #2870

