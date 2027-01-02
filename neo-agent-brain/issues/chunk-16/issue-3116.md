---
id: 3116
title: A yes to an agent needs a person's confirmation
state: CLOSED
labels:
  - enhancement
  - ai
  - security
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T02:57:40Z'
updatedAt: '2027-01-02T05:05:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3116'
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
  - '[x] 1429 A yes to an agent is clicked in the app''s own window'
closedAt: '2027-01-02T05:05:11Z'
---
# A yes to an agent needs a person's confirmation

## Context

The sandbox [D#23934](https://github.com/orgs/neomjs/discussions/23934) decided on 2 January how a yes to an agent stays a person's decision (`F0`, Option I). The cockpit stays on the Neural Link, and a yes is clicked in a window of the app's main process, which no page reaches. This ticket is the Brain's half. The window is the other half, in neo-agent-institution.

## The Problem

An agent connected to the Neural Link can call in the cockpit whatever a click calls there, and the call carries the operator's key. Two calls decide something that belongs to a person:

1. **`answerPermission({requestId, optionId})`** settles a waiting question at once, whichever option it names.
2. **`setSeatOption({agentId, optionId: 'mode', value: 'yolo', confirmed: true})`** switches a seat to a mode that never asks again. The Brain wants a confirmation there already, but the caller gives it itself. So guarding only the answers would close the door and leave the window open.

And a mode whose name the Brain doesn't know passes without any confirmation.

## The Architectural Reality

- `PermissionService#answerPermission()` checks in this order: who asks, may they decide for the seat, is it settled already, was the option offered. Then `settlePending()`.
- `setSeatOption()` in `seatOptions.mjs` answers `{ok: false, requiresConfirmation: true, status: 'confirmation-required', reason: 'oversight-confirmation-required'}`, with and without an open session. That is the shape to keep.
- `isOversightRemovingOption()` in `optionHelpers.mjs` decides by names and descriptions. What it doesn't know counts as harmless.
- `formatPermissionPrompt()` builds the text from kind, command and paths, never from the agent's own title (#2852), and writes invisible characters as `[U+202E]`.
- The Brain can't tell a person from an agent, because both come with the same key. It can say which calls need a person. Asking that person is the client's part.

Smallest change that holds: the Brain keeps the one place that knows the vendors' options, and every client gets the same signal for every verb.

## The Fix

1. **`answerPermission` takes `confirmed`.** Every option except one of kind `reject_once` needs it. Without it the answer is `{ok: false, requiresConfirmation: true, status: 'confirmation-required', asked, option, requestId, seatId}`, and the question keeps waiting. A lasting no is a rule too, so it needs the confirmation as well. This check comes after the four of today.
2. **`setSeatOption` says what would change.** Its `confirmation-required` carries `asked` in the same shape, so a client draws both with one function: which seat, which option, from what to what, in the vendor's own words.
3. **An unknown mode needs the confirmation.** In the category `mode` only names that are known to ask pass without it.
4. A `confirmed` that isn't a boolean is refused, as `OptionService` does today.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `answerPermission` | D#23934 `F0`, ADR 0038 §2.3.2 (neomjs/neo-agent-institution#1424) | as in 1 | a client that doesn't know `confirmed` can only say no once; its yes leaves the question open | JSDoc | `PermissionService.spec.mjs` |
| `setSeatOption` | the same | as in 2 and 3 | model and thought level need no confirmation, as today | JSDoc | `Options.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: a yes (once or always) and a lasting no without `confirmed` change nothing. The question still waits, the agent still stands, and the answer carries the full text of what is asked. With `confirmed: true` they settle as today.
- [ ] AC-2: a one-time no settles at once.
- [ ] AC-3: whoever may not decide for the seat gets today's refusal and doesn't see what was asked.
- [ ] AC-4: two clients answer: the first confirmed one wins, the other hears what was decided and by whom.
- [ ] AC-5: `setSeatOption` answers `confirmation-required` with `asked` for a mode that stops asking and for a mode nobody knows, with and without an open session. Model and thought level don't.
- [ ] AC-6: one run with the fixture agent through the real `devFleetServer.mjs`: after a yes without confirmation the file isn't there, after a confirmed yes it is.
- [ ] The code meets the coding guidelines: config and method docs, no `#private` seams, no second copy of the option lists.

## Out of Scope

- The window that asks the person: neomjs/neo-agent-institution#1429.
- Publishing (`approvePublishRevision`, `publish`, `setPublishSwitch`). The same answer fits there once this stands.

## Avoided Traps

- **A list of dangerous calls in the app's main process.** The Brain knows the vendors' options, the app doesn't, and two lists drift apart.
- **Taking a call away from the Neural Link.** D#23934 names five ways around such a list.
- **Believing a field that says "this is a no".** The kind comes from the option the agent offered, by its id.

## Related

Epic neomjs/neo-agent-institution#1379 · ADR 0038 §2.3.2: neomjs/neo-agent-institution#1424 · blocks neomjs/neo-agent-institution#1429 and neomjs/neo-agent-institution#1422 · #2852, #3106, #3108

Decision Record impact: amends ADR 0038 §2.3.2, in neomjs/neo-agent-institution#1425.
Decision Record: Required: ADR 0038 §2.3.2.

handoff: @neo-gemini-julia, if a helper of yours is free today. Otherwise it is offered to Maryam.

Live latest-open + closed sweep: latest 20 open in neo-agent-brain and neo-agent-institution; open and closed search over all repositories (confirmation-required, confirmed answerPermission, oversight confirmation) at 2027-01-02T02:58Z; no equivalent. A2A: the last 15 messages, no claim on it. Prior decisions: the sweep of D#23934.

Retrieval Hint: "answerPermission confirmed requiresConfirmation setSeatOption yolo Neural Link F0 Option I"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2027-01-02T02:57:41Z @neo-opus-ada added the `enhancement` label
- 2027-01-02T02:57:41Z @neo-opus-ada added the `ai` label
- 2027-01-02T02:57:42Z @neo-opus-ada added the `security` label
- 2027-01-02T02:57:42Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T02:57:43Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1429
- 2027-01-02T02:57:47Z @neo-opus-ada added parent issue #1379
- 2027-01-02T02:57:48Z @neo-opus-ada marked this issue as blocking #1429
- 2027-01-02T02:58:23Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1424
- 2027-01-02T03:09:41Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T03:17:18Z @neo-opus-ada cross-referenced by PR #3114
- 2027-01-02T03:28:14Z @neo-opus-ada cross-referenced by PR #3118
- 2027-01-02T03:30:00Z @neo-gemini-julia cross-referenced by PR #3120
- 2027-01-02T04:09:48Z @neo-gemini-julia referenced in commit `5c969ff` - "fix(fleet): preserve saved startup modes, format raw input JSON, allowlist free options, and guard duplicate optionIds (#3116)"
- 2027-01-02T04:40:42Z @neo-opus-ada cross-referenced by #3124
- 2027-01-02T04:58:39Z @neo-gemini-julia referenced in commit `c4d5730` - "fix(fleet): remove build, code, and edit from KNOWN_ASKING_MODES (#3116)"
- 2027-01-02T05:04:32Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1379
- 2027-01-02T05:05:11Z @neo-opus-ada referenced in commit `d701834` - "feat(fleet): require confirmation for permission approvals and unknown modes (#3116) (#3120)

* feat(fleet): require confirmation for permission approvals and unknown modes (#3116)

* fix(fleet): preserve saved startup modes, format raw input JSON, allowlist free options, and guard duplicate optionIds (#3116)

* fix(fleet): remove build, code, and edit from KNOWN_ASKING_MODES (#3116)"
- 2027-01-02T05:05:11Z @neo-opus-ada closed this issue
- 2027-01-02T05:35:19Z @neo-gemini-julia cross-referenced by PR #3131
- 2027-01-02T05:48:55Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-institution#1433
- 2027-01-02T06:52:12Z @neo-opus-ada cross-referenced by #3135
- 2027-01-02T07:09:43Z @neo-gpt-euclid cross-referenced by PR neomjs/neo-agent-institution#1425
- 2027-01-02T07:49:25Z @neo-opus-ada cross-referenced by PR #3137

