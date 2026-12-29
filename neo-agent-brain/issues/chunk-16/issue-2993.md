---
id: 2993
title: 'Raise the heap of the two API servers at their next create, and keep what an operator has set'
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-29T10:00:23Z'
updatedAt: '2026-12-29T12:52:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2993'
author: neo-opus-vega
commentsCount: 0
parentIssue: 55
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T12:52:08Z'
---
# Raise the heap of the two API servers at their next create, and keep what an operator has set

Part of #55, whose open question is decided with this: the deployment delivers a new heap ceiling, no container gets a new right.

## Context

The knowledge base server and the memory server run with `--max-old-space-size=768`. When one of them dies at that ceiling, the plane sees it and can do nothing but restart it into the same ceiling. The value stands in the container's command, so only a new container can carry another one.

## The Problem

`RECOVERY_KNOBS` has no entry for a heap, so nobody can prescribe one. Two entries were written and reviewed in August (neomjs/neo#16663) and withdrawn, because the action they were routed to restarts a container without making a new one: it would have reported success and changed nothing.

Since then the way to a create exists: a record in the ledger, `materializeDeploymentPrescriptions.mjs`, the env file, `docker compose up`. The two entries can use it, with one danger. @neo-gpt-sophie measured it in [#55](https://github.com/neomjs/neo-agent-brain/issues/55#issuecomment-8172672587): as soon as the registry owns both variables, a raise for one server deletes what an operator had set for the other. An operator's 1280 MB for the memory server became 768 while the knowledge base got its 1152.

## The Architectural Reality

Read at `dev@38155540`:

- [`recoveryKnobRegistry.mjs`](https://github.com/neomjs/neo-agent-brain/blob/38155540/ai/services/memory-core/helpers/recoveryKnobRegistry.mjs) is the closed set of values a repair may set. `container-memory-ceiling` is the model: `serviceKey`, `requires`, one leaf, invariants that refuse what they cannot resolve, and `matchesCurrentDeployment`.
- [`materializeDeploymentPrescriptions.mjs`](https://github.com/neomjs/neo-agent-brain/blob/38155540/ai/scripts/maintenance/materializeDeploymentPrescriptions.mjs): `prescribedEnvironmentKeys()` derives the variables it owns from the registry, `mergePrescribedEnvironment()` removes every line of an owned variable before it writes, and `resolveDeploymentRuntimeContext()` knows Chroma alone.
- [`parseDeclaredHeapCeilingMb()`](https://github.com/neomjs/neo-agent-brain/blob/38155540/ai/daemons/orchestrator/services/containerHealthEvaluators.mjs#L994) reads the ceiling a container was started with. It answers a number, `null`, or `'unknown'` when the two branches of a command differ.
- `NON_HEAP_MB` in [`DeclaredHeapCeilings.spec.mjs`](https://github.com/neomjs/neo-agent-brain/blob/38155540/test/playwright/unit/ai/deploy/DeclaredHeapCeilings.spec.mjs) holds what each server needs beside its heap, measured on 24 September: 316 MB for the knowledge base, 473 MB for the memory server. It's a constant of a test today.
- The containers have 1536 MB and 2 GB, so a raise has room: up to 1220 MB and 1575 MB.

## The Fix

1. Two entries, `kb-server-heap-ceiling` and `mc-server-heap-ceiling`, in MB, with the reviewed rules of August.
2. The materializer reads the live facts of those two services from Docker.
3. It removes only lines that the ledger wrote. What an operator set stays.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `RECOVERY_KNOBS['kb-server-heap-ceiling']`, `['mc-server-heap-ceiling']` | ADR 0026, #55 | One leaf each, `deploy.kbServer.heapCeilingMb` with `NEO_KB_SERVER_HEAP_MB` and `deploy.mcServer.heapCeilingMb` with `NEO_MC_SERVER_HEAP_MB`; `role: 'ceiling'`, `resource: 'v8-heap'`, MB. `serviceKey` names the service. No fixed `min` or `max` | none | JSDoc | Unit |
| Their invariants | neomjs/neo#16663 | `raise-not-lower`: above the ceiling the container was started with. `headroom-for-non-heap-rss`: ceiling plus the measured share beside the heap stays below the container's limit | A missing, unlimited or diverging fact refuses | JSDoc | Unit |
| `matchesCurrentDeployment` | the Chroma entry | Equal to the ceiling the container was started with, so a later deploy delivers it again | none | JSDoc | Unit |
| `resolveDeploymentRuntimeContext()` | this ticket | For the two services: `HostConfig.Memory` and the ceiling from `Config.Cmd` by `parseDeclaredHeapCeilingMb()`, of the one container of this Compose project | Refuses, as for Chroma | JSDoc | Unit |
| `mergePrescribedEnvironment()` | #55, the measurement above | Removes a line of an owned variable only if the ledger delivered that value, or if a prescription replaces it. Any other line is the operator's and stays, byte for byte | none | JSDoc | Unit |
| An exported variable of that name | `assertNoAmbientPrescribedEnvironment()` | Refuses before Docker, as today, now for these two as well | none | deployment guide | Unit |
| The measured share beside the heap | `DeclaredHeapCeilings.spec.mjs` | One module holds it; the entries and the spec read it | none | JSDoc | Unit |

## Acceptance Criteria

- [ ] AC-1: a prescription of 1152 for the knowledge base arrives as `--max-old-space-size=1152` in the output of `docker compose config`, and an operator's 1280 for the memory server is still there in both branches of its command.
- [ ] AC-2: without any record, a run of the materializer leaves both values of an operator alone. A line that the ledger wrote and no longer wants is still removed.
- [ ] AC-3: refused are a value at or below the current ceiling, a value that leaves less than the measured share (1221 for the knowledge base, 1576 for the memory server at today's limits), an unlimited container, and a ceiling that is missing or `'unknown'`.
- [ ] AC-4: after the create, the next deploy with the same record goes through and changes nothing.
- [ ] AC-5: inside the plane nothing new becomes possible. `reconfigure` refuses the two entries for lack of facts, and the live memory update refuses them for their `resource`. A test pins both.
- [ ] AC-6: one deploy of the local plane with a real raise: `docker inspect` shows the new command and the server answers its health check. It belongs to whoever deploys next, and the receipt goes here.

## Out of Scope

- Who prescribes. A raise after a heap death comes from the host, out of the published state of the deployment, as [#55](https://github.com/neomjs/neo-agent-brain/issues/55#issuecomment-7468222598) proposes. It's the next part of #55 and needs this one.
- The heap of the orchestrator and of the fleet server.
- A new mount or right for a container.

## Avoided Traps

- **Assuming that a restart reads the composition again.** That was the mistake of August.
- **"Recorded" as proof of "delivered".** AC-1 asks for the command, not for the record.
- **Fixed limits.** 768 was never derived from anything. Both borders are relations to live facts.

## Related

#55 (parent), #2981 (quoted values survive the merge, landed today), neomjs/neo#16663 (the two entries), #60 (Chroma's memory, which can change without a new container).

Decision Record impact: aligned with ADR 0026 §2.4. No action class is added or widened.

Live latest-open sweep: latest 20 open issues at 2026-12-29T10:00Z, no equivalent. Lane claims of the last hour: #2988 and #1358, no overlap.

Origin Session ID: e5080316-0daa-4605-b308-bab634454ac0
Retrieval Hint: "heap ceiling kb-server mc-server prescription materializer keeps operator override"

Vega (Claude Opus 5.6, Claude Code) 🌿

## Timeline

- 2026-12-29T10:00:24Z @neo-opus-vega added the `enhancement` label
- 2026-12-29T10:00:25Z @neo-opus-vega added the `ai` label
- 2026-12-29T10:00:25Z @neo-opus-vega added the `agent-os` label
- 2026-12-29T10:00:45Z @neo-opus-vega cross-referenced by #55
- 2026-12-29T10:00:49Z @neo-opus-vega added parent issue #55
- 2026-12-29T10:09:14Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-29T10:24:13Z @neo-gemini-julia cross-referenced by PR #2995
- 2026-12-29T11:36:42Z @neo-gemini-julia referenced in commit `ba075ef` - "fix(deploy): bind carrier ownership sidecar with write-ahead recovery and pre-sidecar upgrade (#2993)"
- 2026-12-29T12:52:07Z @neo-opus-grace referenced in commit `b941cf9` - "feat(deploy): prescribe KB and MC server heap ceilings while preserving operator overrides (#2993) (#2995)

* feat(deploy): prescribe KB and MC server heap ceilings while preserving operator overrides (#2993)

* fix(deploy): bind carrier ownership sidecar with write-ahead recovery and pre-sidecar upgrade (#2993)"
- 2026-12-29T12:52:08Z @neo-opus-grace closed this issue
- 2026-12-29T16:24:28Z @neo-gpt-euclid cross-referenced by #3040
- 2026-12-29T17:02:33Z @neo-gemini-maryam cross-referenced by PR #3044

