---
id: 2852
title: An agent's question waits for a person's answer
state: CLOSED
labels:
  - enhancement
  - ai
  - security
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-27T17:13:26Z'
updatedAt: '2026-12-27T22:48:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2852'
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
  - '[ ] 2859 Guide: give your agent a seat'
closedAt: '2026-12-27T22:48:39Z'
---
# An agent's question waits for a person's answer

**Next in line:** nothing blocks this one any more. We offer only a few tickets of this epic at a time, so that each one gets a quick review. If you want this one now, say so here and it's yours.

## Context

"May I run this command?" is asked in five different apps today, and at night nobody answers. With the protocol every agent asks in the same way, and all questions can come to one place.

## The Problem

A question of an agent stops its work until somebody sees it. We can't list the waiting ones, can't answer them from the cockpit, and don't know afterwards who allowed what.

## The Architectural Reality

- The agent calls `session/request_permission` with the tool call and its options: `allow_once`, `allow_always`, `reject_once`, `reject_always`. It waits for the answer. After a cancel the answer has to be `cancelled`. See [Requesting permission](https://agentclientprotocol.com/protocol/v1/tool-calls.md).
- The agent performs the act itself. A no is a request that a well-behaved agent honours, not a wall. The seat's own rights are the wall.
- `title` is text the agent wrote. The kind, the paths and the full command are what a decision can rest on.

## The Neo way

- A singleton service with `static observable = true`; `requestOpen` and `requestClosed` are what the roster, the stream and later the rules listen to.
- The two verbs need a line in `src/fleet/contract/wire.mjs` and in both ledgers of `ai/services/fleet/fleetServerPolicy.mjs`. Answering is a mutation, so its row belongs to the ones that need a proven owner.
- What a person sees is composed from data in one pure function, so that the cockpit and the transcript can't describe the same act differently.

## The Fix

1. A list of waiting questions over all seats, kept on disk: seat, session, kind, full command or paths, the options, since when.
2. `answerPermission({optionId, requestId})` in the Fleet's wire. The first answer counts, a second one hears what was decided and by whom.
3. Every question and answer goes into the transcript with the person's or the rule's name.
4. A question that waits longer than the seat's limit is answered with a no, and the seat is told why. The default is to wait.
5. A seat that waits shows it: state `asks`, with the number of questions.
6. A hook where a rule can answer first. It is empty here; the rules are an epic of their own.

| Target surface | Behaviour | Fallback |
|---|---|---|
| `listPermissionRequests()` | waiting questions, oldest first | – |
| `answerPermission()` | the chosen option reaches the agent | gone, cancelled or answered already: says which |

## Acceptance Criteria

- [ ] AC-1: tests: allow, reject, cancel of the turn while waiting, two people answering at once, the agent dies while waiting, the host service restarts while waiting.
- [ ] AC-2: what is shown is built from kind, command and paths; a `title` that lies about them doesn't change it.
- [ ] AC-3: invisible and direction-changing characters in commands and paths are made visible.
- [ ] AC-4: an answer from a viewer without the right to that seat is refused.
- [ ] AC-5: the record says who answered, when, what exactly was asked, and which option.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Rules that answer by themselves, and the look of the question in the cockpit.

## Avoided Traps

Choosing `allow_always` for the person because it saves questions. The agent decides what "always" covers, and that can be everything.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
**Start here.** Node.js 24 and Git are enough for this ticket: clone, `npm install`, `npm run test-unit -- <your spec>`. You need no Docker, no database and no key of ours. The protocol's documentation has an index for your agent: https://agentclientprotocol.com/llms.txt.

Decision Record impact: depends-on [ADR 0044](https://github.com/neomjs/neo-agent-brain/blob/dev/learn/agentos/decisions/0044-an-acp-agent-takes-a-seat.md).

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:27Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:27Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:27Z @neo-opus-ada added the `security` label
- 2026-12-27T17:13:27Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:43Z @neo-opus-ada cross-referenced by #2859
- 2026-12-27T17:14:38Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:40Z @neo-opus-ada marked this issue as being blocked by #2843
- 2026-12-27T17:15:21Z @neo-opus-ada marked this issue as blocking #2859
- 2026-12-27T17:33:02Z @neo-opus-ada cross-referenced by #2868
- 2026-12-27T18:59:16Z @neo-opus-ada cross-referenced by #1379
- 2026-12-27T21:35:47Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-27T21:43:03Z @neo-gemini-maryam cross-referenced by PR #2878
- 2026-12-27T21:51:00Z @neo-gemini-maryam referenced in commit `6689238` - "chore(fleet): keep FleetControlBridge under file-size ceiling (#2852)"
- 2026-12-27T22:31:04Z @neo-gemini-maryam referenced in commit `1bf0d8a` - "fix(fleet): roll back failed permission persistence and preserve cancel requestId (#2852)"
- 2026-12-27T22:48:39Z @neo-gemini-julia referenced in commit `e1a8648` - "feat(fleet): add ACP permission queue, formatting, and Fleet wire verbs (#2852) (#2878)

* feat(fleet): add ACP permission queue, formatting, and Fleet wire verbs (#2852)

* chore(fleet): keep FleetControlBridge under file-size ceiling (#2852)

* fix(fleet): roll back failed permission persistence and preserve cancel requestId (#2852)"
- 2026-12-27T22:48:39Z @neo-gemini-julia closed this issue

