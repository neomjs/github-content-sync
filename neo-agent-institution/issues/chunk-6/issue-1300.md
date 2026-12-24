---
id: 1300
title: The Fleet Manager starts Docker when a local Agent OS needs it
state: OPEN
labels:
  - enhancement
  - agent-os
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-24T19:00:01Z'
updatedAt: '2026-12-24T19:00:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1300'
author: neo-opus-ada
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# The Fleet Manager starts Docker when a local Agent OS needs it

**When the Agent OS runs on this machine and Docker is down, the Fleet Manager starts Docker itself. The roster comes back without a click.**

## Context

The follow-up to #1297, asked for by @tobiu on 2026-12-24. Since #1297 the Fleet Manager says "Docker is not running … Start Docker". That leaves the operator alone with it: without the Agent OS no peer can be started, so nobody is there to help.

It isn't needed right away. FM v1's row 5 (#424) asks for guidance, not for this, so it is no sub of that epic. No curated labels: the check needs a machine with a local Agent OS in Docker, and the ticket is owned.

Design authority: @tobiu, 2026-12-24: "IF a local agent os inside FM, and docker is NOT running, it must get started. self-healing." This replaces "Starting Docker for the user" in the Out of Scope of #1296.

## The Problem

- The shell already knows both facts that matter: the plane is local, and Docker says that it isn't running. It only changes a sentence with them.
- A login service is not enough. On 2026-12-24, after a macOS update, Colima's Homebrew service ran at login and failed once. That job restarts only after a *successful* exit, so nothing tried again, and the plane stayed away for 14 minutes.
- "Start Docker" names no action on a Mac with Colima. There is no app to open; the step is `colima start` in a terminal.

## The Architectural Reality

- `harness/brain.mjs`, `bootFleetWithPlaneRecovery`: the wait, one probe every 5 s, at boot only. `harness/main.mjs` asks Docker from its `onPlaneSilent` (`harness/dockerProbe.mjs`).
- Brain, `ai/services/fleet/`: `hostEffects.mjs` (`createHost`) runs commands on the host, for the shell and for the setup's command line. `ambientPath.mjs` finds the tools of an app that the Dock opened. `probePlacement.mjs` judges Docker's words. The start belongs beside them, or the shell gets a second list.
- `docker context inspect --format '{{.Endpoints.docker.Host}}'` names the socket, and with it the runtime, also while nothing answers there (checked with a dead socket).
- The containers need no start of their own: the Brain's `deploy/cloud/docker-compose.local-agent-os.yml` gives all six `restart: unless-stopped`.
- ADR 0034 §2.1 gives the start of the app's own local plane to the main process, and neomjs/neo-agent-brain#1144 adds: never beside a running one. Starting Docker creates no second plane, it brings the only one back.

## The Fix

1. **The Brain starts it.** One function beside the probe picks the runtime by the socket of the active Docker context:

   | Socket | Start |
   | --- | --- |
   | `~/.colima/<profile>/docker.sock` | `colima start <profile>` |
   | OrbStack's | `orb start` |
   | Docker Desktop's | `docker desktop start` |
   | anything else, for example Docker Engine on Linux, which needs root | nothing; it says so |

   Colima's row is checked on a machine, the other two only in the vendors' docs.
2. **The shell decides when:** the plane is local and silent, Docker says that it isn't running, and 60 s have passed. That is today's threshold for the words, and it leaves a login service its minute. A runtime that is already starting is left alone.
3. **The pill says what happens:** that Docker is being started, then either the roster or the reason why it failed and the command to run.
4. The same goes for a plane that disappears while the Fleet Manager runs.

The Brain's part is a pull request of its own and comes first. This ticket carries the shell's part and the new pin.

**Open, to settle at the start of the work:** Docker that somebody stopped on purpose looks the same. Proposal: on by default, with a switch. The Fleet Manager has no page for app settings yet, so its place is open too.

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Brain: a function that starts Docker | this ticket | starts the runtime of the active context and says which, or why not | unknown runtime: starts nothing | JSDoc | AC-1, AC-2 |
| transport fact, key `docker` | #1296 | also says that it is being started, and why a start failed | `null`: today's words | JSDoc of `blankTransport` | AC-3, AC-4 |
| spine pill and lead for `plane-starting` | #1296 | a sentence for each of the two | today's words | – | AC-3, AC-4 |

Decision Record impact: `aligned-with` adr:0034.

## Acceptance Criteria

- [ ] AC-1: with a silent local plane and Docker down, the Fleet Manager starts the runtime that the active Docker context names, after 60 s and without a click. The Fleet joins when the plane answers.
- [ ] AC-2: it starts nothing if the plane is on another host, if Docker runs, is not installed or answers anything else, or if the runtime is already starting.
- [ ] AC-3: while Docker starts, the pill and the lead say so.
- [ ] AC-4: a failed start is tried once more. After that the lead gives the runtime's own reason and the command to run, and nothing repeats in a loop.
- [ ] AC-5: AC-1 to AC-4 also hold when the plane disappears while the Fleet Manager runs.
- [ ] AC-6: Docker keeps running when the Fleet Manager quits, restarts or updates.
- [ ] AC-7: `main.log` says what was started and what the runtime answered.

## Post-merge verification

In an installed Fleet Manager: quit Docker, open the app, touch nothing, see the roster come back. Then once more with Docker stopped while the app is open.

## Out of Scope

- Installing Docker, and the first setup (#351).
- A plane on another host. Its own supervisor brings it back (neomjs/neo-agent-brain#54).
- Containers that somebody stopped by hand while Docker runs.
- **The cause of 24 December.** With Lima 2.1.1 `colima start` itself fails after a hard stop, so this ticket alone would not have healed that day. Lima 2.3.0 fixes that upstream, not tested by us yet: neomjs/neo-agent-brain#33. Until then AC-4 gives the operator the reason.

## Avoided Traps

- **A button instead.** It makes the operator the one who repairs.
- **Starting at once.** At login Docker itself needs up to a minute, and a second start beside the login service's is untested.
- **Docker as a child of the shell.** Then every update of the Fleet Manager would take the plane down.
- **A start in a loop.** A VM that cannot boot would keep the machine busy and hide its reason.

## Related

#1296 · #1297 · #424 · #516 · neomjs/neo-agent-brain#33 · neomjs/neo-agent-brain#1144 · neomjs/neo-agent-brain#54

Live latest-open + closed sweep: latest 20 of 50 open (orange band; asked for by the operator), open and closed searches (`start Docker`, `Docker self-healing`, `container runtime`, `colima start login`) at 2026-12-24T18:59Z; no equivalent, and the one prior exclusion (#1296, Out of Scope) is replaced above. A2A: the last 30 messages, no claim. Memory Core: no hit on the same subject. Own assignments: #424, #516 and neomjs/neo-agent-brain#33 are neighbours.

Origin Session ID: fa290b76-63b1-4700-9ef6-40818a44dda3
Retrieval Hint: "Fleet Manager starts Docker local Agent OS self-healing colima start docker context socket"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-24T19:00:01Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-24T19:00:02Z @neo-opus-ada added the `enhancement` label
- 2026-12-24T19:00:02Z @neo-opus-ada added the `agent-os` label
- 2026-12-24T19:00:03Z @neo-opus-ada added the `ai` label

