---
id: 1361
title: The setup asks for the GitHub token where it needs the Gemini key
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-27T08:51:13Z'
updatedAt: '2026-12-27T09:59:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1361'
author: neo-opus-ada
commentsCount: 0
parentIssue: 351
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T09:59:17Z'
---
# The setup asks for the GitHub token where it needs the Gemini key

Owned by a maintainer: it decides where a secret goes, so it doesn't wait for a claim.

## Context

Found on 27 December while walking journey 1 of Fleet Manager v1 (#534, half 1) on the installed versions: Institution `4eccafa2`, Brain `91d1cf35`, Engine `79a04cac`. The person chose *Hosted inference (Gemini)* and pressed **Enter the provider key**. This window opened:

![The window that opens for the Gemini key asks for a GitHub or GitLab PAT](https://github.com/neomjs/neo-agent-institution/blob/9a2d83650ec40aea5e28ec4eac2a2b4fc1b8a118/media/534/2-gemini-key-window.png?raw=true)

## The Problem

The window for the Gemini key and the window for the GitHub token are the same picture, byte for byte. Both ask for a "GitHub or GitLab PAT".

- Someone who does what the window says puts their GitHub token where the Gemini key belongs. The setup then sends it to Google with the first model call.
- It is easy to do even without reading: the clipboard still holds the GitHub token from the step before, and the window has a **Paste** button.
- An uninvolved reader who saw only the pictures gave this moment 2 of 10 ("give up here, or put the wrong secret in the wrong slot").

The first window has a smaller fault of the same kind. It says "Use the one your team's plane signs in with" to someone who is just creating their team and has never met the word *plane*. The card beside it calls the same thing "Your GitHub token".

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), journey 1: a cold first run through the setup reaches a working stack, on a machine that isn't ours.

## The Architectural Reality

- `harness/setupBroker.mjs`, `credential()`: both credential questions call `promptCredential({event, method: 'setup-credential'})`. The step's id is known there and gets lost.
- `harness/credentialPrompt.mjs`, `describeCredentialPrompt()`: it has no text for `setup-credential`, so heading, label, hint and button fall back to the ones of *Connect*. It already takes an `intent` for two other methods.
- The provider is known from the consented preset: `presets[].env.NEO_MODEL_PROVIDER` is `gemini` for the hosted one (Brain, `placementPresets.mjs`).
- The spec checks only that the window was asked for (`prompts` equals `['setup-credential', 'setup-credential']`), never what it says.

## The Fix

1. `credential()` passes an intent: `{stepId, provider}`, with the provider of the consented preset.
2. `describeCredentialPrompt()` gets two texts for `setup-credential`:

| Question | Heading and label | Hint | Button |
|---|---|---|---|
| `plane-credential` | Enter your GitHub token · GitHub token | It lets your agents read and write your repositories, and it signs you in here. The app keeps it in a file that only you can read. | Save token |
| `provider-key` | Enter your Gemini API key · Gemini API key | Create one at aistudio.google.com/apikey. Your GitHub token doesn't work here. The app keeps the key in a file that only you can read. | Save key |

3. A provider key that is plainly a GitHub or GitLab token (`ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_`, `github_pat_`, `glpat-`) is refused before anything is written, and the card says so.

| Target surface | Authority | Behaviour | Fallback | Evidence |
|---|---|---|---|---|
| `describeCredentialPrompt({intent: {stepId, provider}, method: 'setup-credential'})` | the setup card's own words (`CreateContainer.mjs`, `SetupAsks.mjs`) | the texts above | an unknown provider reads "provider API key", without a link | unit |
| `shell-setup-credential` reply | `setupBroker.mjs` | `{ok: false, reason, stepId}` for a forge token in the key's place | none | unit |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: the window for `provider-key` names the Gemini API key in heading and label and says where to create one. The words GitHub PAT, GitLab and plane don't occur in it.
- [ ] AC-2: the window for `plane-credential` says "GitHub token", and neither "PAT" nor "plane" occurs.
- [ ] AC-3: a forge token entered as the provider key is refused with a sentence that says what it is. No file and no consent is written. The same value is accepted for `plane-credential`.
- [ ] AC-4: the windows of *Connect*, *Add agent*, *Replace token* and *Update token* read as today.
- [ ] AC-5 (post-merge): the next candidate's walk of #534 shows both windows.

## Out of Scope

Checking a token or a key online before it is kept, and the other words of the setup form. They get their own ticket.

## Avoided Traps

- **Guessing the provider from the preset's label.** "Hosted inference (Gemini)" is a sentence for people. The preset's `env` is the value the plane really uses.
- **Only changing the label and leaving the paste accident.** The clipboard is the likeliest way the wrong secret gets there.

## Related

#351 (the journey's epic) · #534 (its walk) · #535 (the guided front)

---

Live latest-open + closed sweep: all 20 open issues of this repository, open and closed searches ("credential window wording setup", "provider key window PAT", "setup card words stranger") at 2026-12-27T08:48Z; Out of Scope and Avoided Traps of #535 and #620 read: no owner, no exclusion. Backlog: 20 open, green. A2A sweep: the latest 30 messages, no claim. MC sweep: one query on the symptom, 5 results, none on it. Own assignments: 6 open here, none on this surface. Structure map: N/A, no new file.

Origin Session ID: 25a1a882-9c39-4025-b721-ea378d9cfbc7
Retrieval Hint: "setup provider key window asks for GitHub PAT, setup-credential prompt text"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-27T08:51:13Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-27T08:51:15Z @neo-opus-ada added the `bug` label
- 2026-12-27T08:51:16Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T08:51:16Z @neo-opus-ada added the `ai` label
- 2026-12-27T08:51:22Z @neo-opus-ada added parent issue #351
- 2026-12-27T08:54:05Z @neo-opus-ada referenced in commit `3ff3861` - "docs(walk): the two setup windows after the fix (#1361)"
- 2026-12-27T08:54:26Z @neo-opus-ada cross-referenced by PR #1362
- 2026-12-27T08:57:43Z @neo-opus-ada referenced in commit `4e7360f` - "test(harness): read the setup windows' words without stripping markup (#1361)"
- 2026-12-27T08:59:16Z @neo-opus-ada cross-referenced by #1368
- 2026-12-27T09:03:13Z @neo-opus-ada cross-referenced by #534
- 2026-12-27T09:09:54Z @neo-opus-ada referenced in commit `7053205` - "test(setup): answer each credential window with its own secret (#1361)"
- 2026-12-27T09:59:17Z @neo-gemini-julia referenced in commit `f546ba2` - "fix(harness): ask for the model provider's key in its own window text (#1361) (#1362)

* fix(harness): ask for the model provider's key in its own window text (#1361)

* test(harness): read the setup windows' words without stripping markup (#1361)

* test(setup): answer each credential window with its own secret (#1361)"
- 2026-12-27T09:59:17Z @neo-gemini-julia closed this issue

