---
id: 2868
title: An agent from the registry starts as a Fleet seat
state: OPEN
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-27T17:33:01Z'
updatedAt: '2026-12-27T17:58:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2868'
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
  - '[ ] 2845 The Fleet knows the registry of agents'
  - '[x] 2843 A seat speaks the Agent Client Protocol'
blocking:
  - '[ ] 1380 Choose an agent from a gallery'
---
# An agent from the registry starts as a Fleet seat

## Context

The seat of #2843 works without the Fleet around it. This leaf puts it where seats live: defined, started, stopped and shown like the eight types we have.

## The Problem

`harnessType` is a closed list that a dozen files branch on, and [`FleetLifecycleService.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/FleetLifecycleService.mjs) spawns every program itself. A seat that owns its own process has no place there yet.

## The Architectural Reality

- [`harnessTypes.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/src/fleet/contract/harnessTypes.mjs) and `HARNESS_LAUNCH_CONTRACTS` in [`deriveHarnessLaunchSpec.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/deriveHarnessLaunchSpec.mjs) are compared when the module loads. A type in only one of them stops the Fleet.
- `FleetLifecycleService.mjs` has more than 3,000 lines and a size baseline that may only fall. What this leaf adds there has to take something else out.
- [`prepareManagedAgentWorkspace.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/prepareManagedAgentWorkspace.mjs) writes each product's own config files. An ACP seat needs none of them: its servers arrive with the session (#2848).
- The definition of a seat lives in `FleetRegistryService.mjs`, and it is the only place that survives a restart of the Fleet.

## The Neo way

- The lifecycle service makes the seat with `Neo.create(Seat, …)`, keeps it in the seat's process record and destroys it with the record. It follows `state` and `sessionId` with `observeConfig()`, no polling and no second state machine.
- One question decides: does this type own its process? The answer is a field of the type's row, so that no file compares `harnessType` with `'acp'`.
- Limits stay in `AiConfig.fleet.acp` and are read where they are used ([ADR 0019](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md)).

## The Fix

1. The harness type `acp`: `{type: 'acp', runsAs: 'cli', tenantMcpTarget: true}`, with a launch contract that says the seat starts itself.
2. The field `acpAgent` in a seat's definition: the id of an agent in the registry (#2845).
3. Start, stop, restart and status go through `Seat`. `login` reads as the existing `authRequired`, and a failed seat shows its `exitReason`.
4. Every new `sessionId` is written back to the definition, so that the next start continues the conversation.

| Target surface | Behaviour | Fallback |
|---|---|---|
| `defineAgent({harnessType: 'acp', acpAgent})` | stored | an unknown agent is refused with the list of known ones |
| `start(id)` on such a seat | the agent runs, its session is open or continued | `failed` with the seat's reason |
| `status(id)` | the same fields as for every other type | – |

## Acceptance Criteria

- [ ] AC-1: with the fake agent of #2843: define, start, status, stop, restart. After the restart the seat has the same `sessionId`, and the agent knows a word from before.
- [ ] AC-2: the eight existing types behave as before, and their specs pass unchanged.
- [ ] AC-3: an unknown `acpAgent` is refused with the list of known ones, and nothing is stored.
- [ ] AC-4: `FleetLifecycleService.mjs` is not longer than before, and the pull request names what moved out.
- [ ] AC-5: OpenCode as an ACP seat starts and stops in the real Fleet Manager, run headless, with a picture of its card.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Waking the seat (#2849), its transcript (#2850), its permission card (#2852) and the gallery that offers the agents (neomjs/neo-agent-institution#1380).

## Avoided Traps

A branch for `'acp'` in each of the dozen files. That is the shape this epic ends.

## Related

Epic neomjs/neo-agent-institution#1379 · starts after #2843 and #2845
Self-assigned: it changes the largest file of the Fleet, which other open work touches too.
Decision Record impact: aligned-with ADR 0044, which comes with #2843.

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain ("acp", "harness type", "lifecycle") at 2026-12-27T17:33Z; no equivalent. It was item 3 of #2843 and got a ticket of its own, so that the connection can land without a change to the running Fleet.

Retrieval Hint: "acp harness type lifecycle seat acpAgent"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:33:24Z @neo-opus-ada cross-referenced by #2843
- 2026-12-27T17:36:08Z @neo-opus-ada cross-referenced by PR #2869
- 2026-12-27T18:58:45Z @neo-opus-ada cross-referenced by #1379

