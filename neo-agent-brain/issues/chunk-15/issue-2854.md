---
id: 2854
title: 'Model, mode and effort of a seat come from the agent'
state: OPEN
labels:
  - enhancement
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-27T17:13:30Z'
updatedAt: '2026-12-27T18:15:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2854'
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
# Model, mode and effort of a seat come from the agent

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

An agent knows best which models it offers today. When OpenCode opened a session on 27 December it listed nine free models and two modes, *build* and *plan*.

## The Problem

[`ai/services/fleet/deriveHarnessLaunchSpec.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/deriveHarnessLaunchSpec.mjs) and `seatSettings` in [`src/fleet/contract/harnessTypes.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/src/fleet/contract/harnessTypes.mjs) describe per product how a model gets set: an argument, a line in `config.toml`, an environment variable, or not at all. A new model of a vendor needs a change of ours.

## The Architectural Reality

- `session/new` answers with `configOptions`: `id`, `name`, `category` (for example `model` or `mode`), `currentValue` and `options`. `session/set_config_option` changes one, `config_option_update` tells about a change from the agent's side. See [Session config options](https://agentclientprotocol.com/protocol/v1/session-config-options.md).
- The list can differ per session and per account. So it belongs to the seat, not to the agent's type.
- The cockpit has places for model and effort: `apps/agentos/view/fleet/detail/SeatModelContainer.mjs` in neomjs/neo-agent-institution.

## The Neo way

The offered options and the choices are reactive configs of the seat. A choice is set with one `set({...})`, its `afterSet` sends the request, and the agent's answer updates the same config, so there is one truth. The verb joins the wire and both ledgers.

## The Fix

1. The seat keeps the last offered options and the person's choices.
2. At each start the choices are set again before the first prompt. A choice that isn't offered any more leaves the agent's default, and the seat says so.
3. `setSeatOption({agentId, optionId, value})` in the Fleet's wire; during a turn it takes effect after it.
4. Unknown categories are passed on as they are, so a new kind of option needs no change here.

## Acceptance Criteria

- [ ] AC-1: tests with recorded answers of OpenCode and one other agent, for a choice that vanished, an option that depends on another one, and a change from the agent's side.
- [ ] AC-2: a choice survives a restart of the agent, of the Fleet and of the machine.
- [ ] AC-3: two seats of the same agent keep two different models.
- [ ] AC-4: the transcript notes each change with who made it.
- [ ] AC-5: a mode that takes away the person's oversight is never set by itself, also not from a stored choice of another session; the seat asks.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

The form in the cockpit, and choosing a model by task.

## Avoided Traps

A list of models of our own for nicer names. It is wrong the week after.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:32Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:32Z @neo-opus-ada added the `ai` label
- 2026-12-27T18:59:16Z @neo-opus-ada cross-referenced by #1379

