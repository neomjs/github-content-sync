---
id: 1423
title: Any program of this user can read the Fleet's bearer with `ps`
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - security
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T01:11:52Z'
updatedAt: '2027-01-02T02:59:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1423'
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
  - '[x] 3110 Accept the Fleet bearer on an inherited pipe instead of env (institution#1423)'
blocking: []
closedAt: '2027-01-02T02:59:07Z'
---
# Any program of this user can read the Fleet's bearer with `ps`

## Context

Condition 3 of [Clio's answer](https://github.com/neomjs/neo-agent-brain/issues/3106#issuecomment-8294847286) in neomjs/neo-agent-brain#3106: say whether an agent in a seat can read this computer's bearer, and if it can, file it. It can.

## The Problem

The app starts its Fleet server with the bearer in the environment. Every program of the same user can read that environment. Measured on 2 January with a server of its own and a throwaway bearer:

```
ps eww -o command= -p <pid of the Fleet server>     → contains NEO_FLEET_BEARER=…
```

Whoever holds the bearer can start and stop seats. With neomjs/neo-agent-brain#3106 they can also answer an agent's question. So an agent in a seat can say yes to its own request, and the waiting of neomjs/neo-agent-brain#2852 exists to prevent exactly that.

The seat isn't given the bearer: it gets a small, chosen environment (`Seat.mjs`, `pickAmbientEnv`). It would have to take it. That makes this a door without a lock, and not one that stands open.

Design authority: neomjs/neo-agent-brain#2852, "An agent's question waits for a person's answer".

## The Architectural Reality

- `harness/main.mjs` sets `NEO_FLEET_BEARER` in three places: [line 1600](https://github.com/neomjs/neo-agent-institution/blob/99f02dda/harness/main.mjs#L1600), [1837](https://github.com/neomjs/neo-agent-institution/blob/99f02dda/harness/main.mjs#L1837) and [1943](https://github.com/neomjs/neo-agent-institution/blob/99f02dda/harness/main.mjs#L1943).
- The Brain reads it once at boot: `resolveFleetBearer({suppliedToken: AiConfig.fleet.bearer})` in `ai/services/fleet/devFleetServer.mjs`.
- The plane's credential had the same problem and lost it in #843. It reaches the same process through a pipe on an inherited file descriptor (`harness/planeCredentialPipe.mjs`, in the Brain `ai/services/fleet/planeCredentialChannel.mjs`), and never stands in an environment.

## The Fix

The Fleet's own bearer takes the way of the plane's credential. Two halves, the Brain first:

1. **Brain:** the server takes its bearer from the inherited pipe when the launcher names one. `NEO_FLEET_BEARER` stays for a server that somebody starts by hand in a terminal.
2. **This repository:** the three places hand it over through the pipe and leave it out of the environment.

Open for whoever takes it: today the pipe exists only when a plane credential is stored. Either its first frame carries both secrets and it always exists, or the bearer gets a descriptor of its own.

| Target surface | Behaviour | Fallback |
|---|---|---|
| the Fleet server's environment, started by the app | names no bearer | none, the app never falls back to the environment |
| a server started by hand | `NEO_FLEET_BEARER`, as today | unset: it makes one of its own, as today |

## Acceptance Criteria

- [ ] AC-1: with the app's Fleet server running, `ps eww` of that process shows no bearer. The same test is red on today's code.
- [ ] AC-2: the same for a relaunch of the server and for the smoke profiles.
- [ ] AC-3: the app, the page and the seats' own start work as before, with and without a stored plane credential.
- [ ] AC-4: a launcher that names a pipe and sends no bearer is refused with a reason. The server never makes one up in that case.
- [ ] AC-5: neither side logs the frame, and an error never quotes it.

## Out of Scope

Real isolation between programs of one user. ADR 0038 §2.3.1 says plainly that loopback isn't that.

## Avoided Traps

- **A file with tight permissions.** The agent runs as the same user and can read it.
- **A filter for `NEO_*` in the seat's environment.** That exists already, and it doesn't help: `ps` reads the server and not the seat.

## Related

neomjs/neo-agent-brain#3106 · neomjs/neo-agent-brain#2852 · #843 · epic #1379

unowned-rationale: two repositories and a secret's way through the app, so no newcomer label. A maintainer takes it with the five walks of #1379.

Live latest-open + closed sweep: latest 20 open in neo-agent-brain and neo-agent-institution; open and closed search (bearer environment, NEO_FLEET_BEARER, ps eww, local bearer custody) at 2027-01-02T01:10Z; no equivalent, `#843` is the precedent. Recent claims, my own assignments and Memory Core: none.

Decision Record impact: aligned-with [ADR 0038](https://github.com/neomjs/neo-agent-institution/blob/dev/learn/agentos/decisions/0038-fm-client-topology.md) §2.3.1.

Retrieval Hint: "NEO_FLEET_BEARER environment ps planeCredentialPipe"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T01:11:53Z @neo-opus-ada added the `bug` label
- 2027-01-02T01:11:53Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T01:11:53Z @neo-opus-ada added the `ai` label
- 2027-01-02T01:11:53Z @neo-opus-ada added the `security` label
- 2027-01-02T01:12:18Z @neo-opus-ada added parent issue #1379
- 2027-01-02T01:16:03Z @neo-opus-ada cross-referenced by PR neomjs/neo-agent-brain#3109
- 2027-01-02T01:16:04Z @neo-opus-ada cross-referenced by PR #1425
- 2027-01-02T01:58:59Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T02:14:35Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-brain#3111
- 2027-01-02T02:14:37Z @neo-gemini-julia marked this issue as being blocked by #3110
- 2027-01-02T02:14:41Z @neo-gemini-julia cross-referenced by PR #1428
- 2027-01-02T02:52:41Z @neo-gemini-julia referenced in commit `d014447` - "chore(deps): pin neo-agent-brain 813e8de1 with Fleet bearer pipe support (#1423)"
- 2027-01-02T02:59:07Z @neo-opus-ada referenced in commit `d650cb5` - "feat(harness): pass Fleet bearer over inherited pipe fd (#1423) (#1428)

* feat(harness): pass Fleet bearer over inherited pipe fd (#1423)

* chore(deps): pin neo-agent-brain 813e8de1 with Fleet bearer pipe support (#1423)"
- 2027-01-02T02:59:07Z @neo-opus-ada closed this issue

