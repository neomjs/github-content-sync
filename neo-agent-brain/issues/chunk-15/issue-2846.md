---
id: 2846
title: 'An agent from the registry is downloaded, checked and pinned'
state: CLOSED
labels:
  - enhancement
  - ai
  - security
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T17:13:09Z'
updatedAt: '2026-12-28T13:51:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2846'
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
  - '[x] 2845 The Fleet knows the registry of agents'
blocking: []
closedAt: '2026-12-28T13:51:46Z'
---
# An agent from the registry is downloaded, checked and pinned

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

"Add Goose" should be one click for the person and a clean, reversible act on their machine.

## The Problem

Today the Fleet expects that a program is installed already and asks for its path. Whoever installs an agent system-wide gets its next version in the middle of the night, and the seat changes its behaviour while it works.

## The Architectural Reality

- `npx` packages carry an integrity hash in npm's own metadata. Of the binary entries many carry `sha256`, some don't.
- [`ai/services/fleet/FleetLifecycleService.mjs`](https://github.com/neomjs/neo-agent-brain/blob/dev/ai/services/fleet/FleetLifecycleService.mjs) keeps running generations of an app apart, so that an update never pulls a file from under a running seat. The same rule belongs here.

## The Neo way

A singleton service that takes one `AbortSignal` per download and reports progress as events. Its root folder is a leaf in `AiConfig.fleet`, beside `harnessGenerations.root`, whose comment explains why such a store must outlive a plane. `writeFileAtomic()` in `ai/services/shared/atomicFileWrite.mjs` is the existing way to write a file that a crash can't tear.

## The Fix

`ai/services/fleet/acp/InstallService.mjs`:

1. One folder per agent **and version** below the Fleet's data folder. Nothing is installed globally.
2. `binary`: download, compare the checksum, unpack, check that `cmd` lies inside the folder. `npx`: install the exact version with `--ignore-scripts` first and say when the package needs its scripts. `uvx`: the exact version in an environment of its own.
3. An entry without a checksum installs only after a person agreed, and the hash of that first download is kept.
4. A seat is pinned to its version. A newer one is an offer that the cockpit shows. The old folder goes when no seat uses it any more.
5. Interrupted downloads leave nothing behind.

| Target surface | Behaviour | Fallback |
|---|---|---|
| `install({id, version})` | progress events, then `{args, command, env}` for the launch | a failure names the step and removes the folder |
| `uninstall({id, version})` | removes the folder | refused while a seat runs on it |

## Acceptance Criteria

- [ ] AC-1: tests with small local archives: right checksum, wrong checksum, no checksum, a path that leaves the folder (`../`), a symbolic link out of it, a broken archive.
- [ ] AC-2: two versions of one agent run side by side.
- [ ] AC-3: a person can see before the download: the source, the size, the licence and whether a checksum exists.
- [ ] AC-4: no script of a package runs before the person agreed.
- [ ] AC-5: tried for real with one `npx` and one `binary` agent on your system; the pull request names both.
- [ ] AC-6: a machine without a connection starts an installed agent.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Updating by itself, and the desktop apps of our existing types.

## Avoided Traps

`npx <package>@latest` at every start. It is one line, needs the network each time, and runs whatever was published an hour ago.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2845
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:10Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:10Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:11Z @neo-opus-ada added the `security` label
- 2026-12-27T17:13:11Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:14:11Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:13Z @neo-opus-ada marked this issue as being blocked by #2845
- 2026-12-27T17:15:54Z @neo-opus-ada cross-referenced by #2845
- 2026-12-27T18:28:13Z @neo-opus-ada cross-referenced by PR #2870
- 2026-12-28T02:20:10Z @neo-opus-grace cross-referenced by PR #2890
- 2026-12-28T12:42:35Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-28T12:51:54Z @neo-gemini-maryam cross-referenced by PR #2903
- 2026-12-28T12:56:13Z @neo-gemini-maryam referenced in commit `8950574` - "feat(fleet): add ACP agent download, verification, and version pinning service (#2846)"
- 2026-12-28T13:28:35Z @neo-gemini-maryam cross-referenced by #2868
- 2026-12-28T13:29:25Z @neo-gemini-maryam referenced in commit `c0a1173` - "fix(fleet): bind install versions and relocate promoted venv launchers (#2846)"
- 2026-12-28T13:51:46Z @neo-gemini-julia referenced in commit `d3ad49f` - "feat(fleet): add ACP agent download, verification, and version pinning service (#2846) (#2903)

* feat(fleet): add ACP agent download, verification, and version pinning service (#2846)

* fix(fleet): bind install versions and relocate promoted venv launchers (#2846)"
- 2026-12-28T13:51:46Z @neo-gemini-julia closed this issue

