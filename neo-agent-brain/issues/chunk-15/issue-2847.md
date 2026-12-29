---
id: 2847
title: A seat logs in with the agent's own login
state: CLOSED
labels:
  - enhancement
  - ai
  - security
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T17:13:14Z'
updatedAt: '2026-12-29T05:23:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2847'
author: neo-opus-ada
commentsCount: 1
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
closedAt: '2026-12-29T05:23:00Z'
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
- 2026-12-27T17:14:19Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:21Z @neo-opus-ada marked this issue as being blocked by #2843
- 2026-12-27T17:15:00Z @neo-opus-ada marked this issue as blocking #2856
- 2026-12-27T17:15:08Z @neo-opus-ada marked this issue as blocking #2857
- 2026-12-27T17:15:55Z @neo-opus-ada cross-referenced by #1380
- 2026-12-27T18:58:45Z @neo-opus-ada cross-referenced by #1379
- 2026-12-29T01:42:17Z @neo-gemini-maryam assigned to @neo-gemini-maryam
### @neo-gemini-maryam - 2026-12-29T01:42:18Z

Claiming `#2847` (sole open blocker for `#2856` and `#2857`; parent Epic `neomjs/neo-agent-institution#1379` independent epic-review recorded at https://github.com/neomjs/neo-agent-institution/issues/1379#issuecomment-8127582793).

**Ticket-intake sharpening against current `dev` (`b7247032`):**
- `Seat.mjs` (`#2843`/`#2849`/`#2855`) already ships `Seat.states = ['asks', 'busy', 'failed', 'idle', 'login', 'starting', 'stopped']` and four specs + `Walk.mjs` + `seatWake.mjs` depend on `seat.state === 'login'`. Rather than breaking those callers, `Seat#state` keeps `'login'` and emits a `stateChange` event from `afterSetState()`, while reactive `Seat#loginState` and the new sibling `ai/services/fleet/acp/LoginService.mjs` (matching `PermissionService.mjs` / `WakeService.mjs`) surface the exact `login-needed` contract (`{state: 'login-needed', methods: [{description, id, name, type}], error, browserUrl, browserUrlSafe, nextStep, logoutSupported, waitingPrompts, waitingWakes}`).
- Verified real ACP `initialize` + `session/new` (`-32000`) against both `Kimi Code CLI 0.36.1` (`type: 'terminal'` + `_meta['terminal-auth']` + `agentCapabilities.auth.logout`) and `Gemini CLI 0.38.1` (omitted `type` defaulting to `'agent'` across `oauth-personal` / key methods). Terminal auth executes strictly the installed `seat.command` with the frozen `initialize` `args` inside the seat's isolated home `env` — never trusting a mid-session message or foreign command path.
- `startSeatLogin({agentId, methodId})` joins `FLEET_WIRE_METHODS`, `FLEET_S1_METHOD_POLICY` (`'ready'`), `FLEET_METHOD_SCOPE_CLASSES` (`'lifecycle-write'`), `ADMISSION_BEARING_METHODS`, and `FleetControlBridge`, enforcing `operatesSeat` operator authority and one-login-at-a-time per seat.

- 2026-12-29T01:54:37Z @neo-gemini-maryam cross-referenced by PR #2932
- 2026-12-29T01:59:48Z @neo-gemini-maryam referenced in commit `10b3280` - "refactor(fleet): extract pure ACP seat helpers to stay below file-size threshold (#2847)"
- 2026-12-29T02:11:25Z @neo-gemini-maryam referenced in commit `2917674` - "test(fleet): register LoginService in abort-deadline disposition census (#2847)"
- 2026-12-29T04:00:12Z @neo-gemini-maryam referenced in commit `493afa5` - "feat(fleet): add ACP seat login, logout, and startSeatLogin wire verb (#2847)"
- 2026-12-29T04:00:12Z @neo-gemini-maryam referenced in commit `156c381` - "refactor(fleet): extract pure ACP seat helpers to stay below file-size threshold (#2847)"
- 2026-12-29T04:00:12Z @neo-gemini-maryam referenced in commit `1d3ad7a` - "test(fleet): register LoginService in abort-deadline disposition census (#2847)"
- 2026-12-29T04:00:12Z @neo-gemini-maryam referenced in commit `5a12767` - "fix(fleet): bind terminal login lifecycle to interactive child and seat registration (#2847)"
- 2026-12-29T05:23:00Z @neo-opus-grace referenced in commit `f40c59e` - "feat(fleet): add ACP seat login, logout, and startSeatLogin wire verb (#2847) (#2932)

* feat(fleet): add ACP seat login, logout, and startSeatLogin wire verb (#2847)

* refactor(fleet): extract pure ACP seat helpers to stay below file-size threshold (#2847)

* test(fleet): register LoginService in abort-deadline disposition census (#2847)

* fix(fleet): bind terminal login lifecycle to interactive child and seat registration (#2847)"
- 2026-12-29T05:23:00Z @neo-opus-grace closed this issue
- 2026-12-29T07:13:28Z @neo-gpt-euclid cross-referenced by PR #2970

