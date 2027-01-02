---
id: 1429
title: A yes to an agent is clicked in the app's own window
state: OPEN
labels:
  - enhancement
  - agent-os
  - ai
  - security
assignees: []
createdAt: '2027-01-02T02:57:42Z'
updatedAt: '2027-01-02T02:59:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1429'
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
  - '[ ] 3116 A yes to an agent needs a person''s confirmation'
blocking:
  - '[ ] 1422 Write to a seated agent, answer its questions, stop its turn'
---
# A yes to an agent is clicked in the app's own window

## Context

The sandbox [D#23934](https://github.com/orgs/neomjs/discussions/23934) decided on 2 January how a yes to an agent stays a person's decision (`F0`, Option I): the cockpit stays on the Neural Link, and a yes is clicked in a window of the app itself. The Brain's half, which says what needs a person, is neomjs/neo-agent-brain#3116.

## The Problem

The cockpit joins a running Neural Link bridge, so an agent connected there can call whatever a click calls. With the first view that offers an answer (#1422) an agent could say yes to its own question. Switching its own mode to one that never asks would do the same.

The cockpit has to stay reachable: the operator decided so on 10 July 2026 (the comment at `APP_URL` in `harness/main.mjs`) and again on 9 October (#649). And a list of forbidden calls inside the page doesn't hold, D#23934 names five ways around it.

## The Architectural Reality

- **Every call passes the main process.** `fleetCapability.request(event, {method, params})` in `harness/fleetCapability.mjs` sends it, and only the main process holds the key. The preload gives the page `fleetRequest` and no raw channel.
- **The app has such a window.** `harness/credentialPrompt.mjs` opens a sheet over the cockpit: a document without a script (`default-src 'none'`), a preload of its own, listeners on the window's own `contents.ipc`, and a clean end when the cockpit goes. It is made for a credential, so it has an input field and puts the focus there.
- **The Brain gives one signal** for every verb: `requiresConfirmation: true`, with the text to show (neomjs/neo-agent-brain#3116).
- **No page reaches the sheet.** Maryam checked `call_method`, `simulate_event`, `patch_code`, an overlay in the page, `window.open` and forged messages against it.

## The Fix

1. **A page can't say that a person agreed.** `fleetCapability.request()` removes `confirmed` from the params of every call.
2. **The app asks when the Brain wants a person.** On `requiresConfirmation: true` the capability calls an injected `confirmProvider`. After a yes it sends the same call again with `confirmed: true`. After a cancel, or when the window is closed, the page gets `{ok: false, status: 'not-confirmed'}` and the question keeps waiting. A cancel is no answer to the agent.
3. **`harness/consentPrompt.mjs` is the window.** It shows what the Brain sent for this very call, never what the page says: the seat, the whole command or the paths, and the option in the agent's own words. What it shares with `credentialPrompt.mjs` (window options, document frame, size, cleanup) moves into one helper that both use.
4. **Nobody says yes by accident.** The focus lies on the cancel button. Enter never means yes. The yes button takes no key and no click in the first 500 ms. Only one window is open at a time; a second call meanwhile gets `busy`.
5. **A cockpit in a browser has no main process.** There the page's own `confirmed` counts. It is a developer's tool, and ADR 0038 says so.
6. **The Brain's pin moves in the same pull request** to a commit that has neomjs/neo-agent-brain#3116. An older Brain takes a yes at once, so the window alone would protect nothing.

## Acceptance Criteria

- [ ] AC-1: a call from the page with `confirmed: true` reaches the Brain without it, for every verb.
- [ ] AC-2: yes, cancel and a closed window: what the page gets and what the Brain received, for an answer and for a change of the mode.
- [ ] AC-3: in Electron, with the real window and nothing visible on the screen: `fleetRequest` from the page's own script, a made-up click in the cockpit, and Enter pressed while the window opens never end in a yes. A click after the pause does.
- [ ] AC-4: a command of 5,000 characters can be read to its end, and one with direction-changing characters shows them.
- [ ] AC-5: a second call while the window is open gets `busy` and opens nothing.
- [ ] AC-6: the window for credentials works as before.
- [ ] AC-7: the pull request shows pictures of the window: a short command, a long one, and a change of the mode.
- [ ] The code meets the coding guidelines. `main.mjs` only wires it.

## Out of Scope

The question and its buttons in the conversation (#1422). The mark on a text that came through the cockpit (neomjs/neo-agent-brain#3107).

## Avoided Traps

- **Asking for every call.** Who confirms all day stops reading. Only what the Brain names.
- **Reading the question again before showing it.** The Brain's answer to this call carries it, so what is shown is what gets answered.
- **A second origin for the cockpit.** Measured in D#23934: it works, costs about 80 MB, and takes the cockpit off the Neural Link.

## Related

Epic #1379 · blocked by neomjs/neo-agent-brain#3116 · blocks #1422 · ADR 0038 §2.3.2: #1424

Decision Record impact: amends ADR 0038 §2.3.2, in #1425.
Decision Record: Required: ADR 0038 §2.3.2.

handoff: @neo-gemini-maryam, whose three conditions this carries, if a helper of yours is free today.

Live latest-open + closed sweep: latest 20 open in neo-agent-institution and neo-agent-brain; open and closed search over all repositories (confirmation-required, confirmed answerPermission, oversight confirmation) at 2027-01-02T02:58Z; no equivalent. A2A: the last 15 messages, no claim on it. Prior decisions: the sweep of D#23934.

Retrieval Hint: "consentPrompt fleetCapability confirmed requiresConfirmation Electron sheet F0 Option I"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2027-01-02T02:57:43Z @neo-opus-ada added the `enhancement` label
- 2027-01-02T02:57:44Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T02:57:44Z @neo-opus-ada added the `ai` label
- 2027-01-02T02:57:44Z @neo-opus-ada added the `security` label
- 2027-01-02T02:57:44Z @neo-opus-ada cross-referenced by neomjs/neo-agent-brain#3116
- 2027-01-02T02:57:47Z @neo-opus-ada added parent issue #1379
- 2027-01-02T02:57:48Z @neo-opus-ada marked this issue as being blocked by #3116
- 2027-01-02T02:57:49Z @neo-opus-ada marked this issue as blocking #1422
- 2027-01-02T02:58:23Z @neo-opus-ada cross-referenced by #1424
- 2027-01-02T02:58:57Z @neo-opus-ada cross-referenced by PR #1428

