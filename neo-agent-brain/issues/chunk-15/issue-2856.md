---
id: 2856
title: 'OpenCode seats move to the protocol, and their old adapters go'
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees: []
createdAt: '2026-12-27T17:13:35Z'
updatedAt: '2026-12-27T18:15:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2856'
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
# OpenCode seats move to the protocol, and their old adapters go

**Not free yet:** this one waits for #2843 and #2848 and #2849 and #2847. It gets the label `help wanted` when that is merged. Leave a comment if you want to be told.

## Context

The proof that the epic makes the Fleet smaller and not larger. OpenCode is the first, because its vendor maintains the protocol itself and no seat of our own team depends on it at the moment.

## The Problem

An OpenCode seat needs [`ai/services/fleet/generateOpenCodeSeatConfig.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/generateOpenCodeSeatConfig.mjs) (569 lines), an envelope file that a plugin writes at start, the route `opencode-server` in [`ai/daemons/wake/localWakeAdapters.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/daemons/wake/localWakeAdapters.mjs), a second route over the screen for the desktop version, and a case in every switch over harness types.

## The Architectural Reality

- `opencode acp` does all of it over one pipe. Tried on 27 December with 1.18.5: load, list, resume, fork and close, servers over HTTP, nine free models.
- The type `opencode` stands in stored seat definitions. They have to go on working.

## The Neo way

Old definitions are read in **one** place, the seat registry's normalisation, and written back in the new form. `HARNESS_TYPES`, the launch table and the switches lose their rows. Nobody asks for the old name behind that point.

## The Fix

1. A stored seat of the type `opencode` or `opencode-desktop` becomes `acp` with `acpAgent: 'opencode'` when it is read. Its folder, its sessions and its login stay.
2. Everything only OpenCode used is deleted: writer, envelope, both wake routes, contract rows, binary leaves, the two registry rows, and their tests.
3. The pull request lists each deleted file with the part of the protocol that replaces it.

## Acceptance Criteria

- [ ] AC-1: the pull request removes at least 1,000 lines more than it adds.
- [ ] AC-2: a seat that was created before the change starts after it, with its old session and its login. Tried on a real one.
- [ ] AC-3: the walk (#2844) is green for `opencode`.
- [ ] AC-4: no mention of `opencode` is left in `ai/` and `src/` outside of the reading of old definitions and a possible quirks file.
- [ ] AC-5: mail during a turn and after ten idle minutes arrives.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Kimi Code (#2857) and the types our own team uses.

## Avoided Traps

Keeping the old way "for a while" behind a switch. Then we have nine adapters.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843, #2848, #2849, #2847
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:39Z @neo-opus-ada cross-referenced by #2857
- 2026-12-27T17:36:08Z @neo-opus-ada cross-referenced by PR #2869
- 2026-12-27T18:45:19Z @neo-gemini-maryam cross-referenced by PR #2871

