---
id: 2551
title: The setup wizard cannot read the machine it runs on
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-24T17:07:00Z'
updatedAt: '2026-12-24T17:29:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2551'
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
closedAt: '2026-12-24T17:29:51Z'
---
# The setup wizard cannot read the machine it runs on

**No command the setup wizard runs to look at the machine gives it an answer: not memory use, not Docker, not the loaded models.** Two causes, both in how it runs commands. In the installed app the same runner also has to start the plane later, and there it does not even find `docker`.

## Context

Found on 2026-12-24 while looking for a way to say that Docker is not running (neomjs/neo-agent-institution#1296). No curated labels: this is every new user's first step, and I am fixing it now. The installed walk that would have caught it (neomjs/neo-agent-institution#534) has been on hold since 18 October.

## The Problem

**1. The runner hands over an object, the readers expect text.** `createHost().run` resolves `{stdout, stderr}`. `createDefaultReaders({run})` parses what `run` resolves as a string. The terminal wizard (`firstRun.mjs:479`) and the app (`harness/setupBroker.mjs:383`) both pass one to the other.

On `dev` 46e40685, on a Mac with Docker and LM Studio running:

| Reader | with its own runner | as the wizard calls it |
| --- | --- | --- |
| `vmInfo` | read | unreadable docker info '[object Object]' |
| `containerStats` | read | `.split is not a function` |
| `loadedModels` | read | "[object Object]" is not valid JSON |
| `swap` | read | unreadable swapusage '[object Object]' |
| `statfs` | read | unreadable df output |
| `composeLs` | read | "[object Object]" is not valid JSON |

So the host budget is never complete, and no preset can be confirmed as fitting. This is so since #679 (2 October). The probe's specs inject a runner that returns text, the recipe's specs one that returns an object, and no spec joins the two.

**2. An app opened from the Dock finds neither `docker` nor `lms`.** macOS starts it with `PATH=/usr/bin:/bin:/usr/sbin:/sbin`, read off the running Fleet Manager. The installed app's own modules, run with that `PATH`, answer "Docker is not installed" and "LM Studio's command line (lms) is not installed" on the same Mac. The effects use the same runner, so `docker compose up` would end in `spawn docker ENOENT`.

## The Architectural Reality

- `ai/services/fleet/hostEffects.mjs`, `createHost`: the one runner for every setup command, in the terminal and in the app.
- `ai/services/fleet/probePlacement.mjs`, `createDefaultReaders`: the readers.
- `FleetLifecycleService.mjs`, `normalizeAmbientPath`: already solves the `PATH` for starting seats, privately in that file.
- Placement: the shared path rule becomes a small module in `ai/services/fleet`, beside its two users.

## The Fix

1. `createDefaultReaders` takes the setup host's runner as it is and reads its `stdout`. A runner that resolves text keeps working.
2. `createHost`'s default runner gives a command the tool folders an app from the Dock lacks: `/opt/homebrew/bin`, `/usr/local/bin`, and in the home folder `.docker/bin`, `.orbstack/bin` and `.lmstudio/bin`. A `PATH` that already names more than the system's folders stays as it is, as `normalizeAmbientPath` decides today.
3. `normalizeAmbientPath` moves out of `FleetLifecycleService.mjs`, so both use one rule.

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `createDefaultReaders({run})` | this ticket | accepts a runner that resolves `{stdout}` or text | – | JSDoc | AC-1 |
| `createHost().run` | this ticket | finds tools in their usual folders when `PATH` is macOS's bare default | any other `PATH` unchanged | JSDoc | AC-2, AC-3 |

Decision Record impact: `none`.

## Acceptance Criteria

- [ ] AC-1: a spec joins the real `createHost().run` with the real readers, and `swap` and `statfs` answer. It fails on `dev`.
- [ ] AC-2: with macOS's bare `PATH`, a tool that lies in one of the folders above is found and run.
- [ ] AC-3: a `PATH` with folders of its own reaches the command unchanged, and seats start with the same `PATH` as today.

## Post-merge verification

Step 1 of neomjs/neo-agent-institution#534's walk on the next installed Fleet Manager: the Create door shows this machine's numbers.

## Out of Scope

- Docker's current words for "not running" (#2549).
- What the wizard recommends once it can read.

## Avoided Traps

- **Unwrapping in the two callers.** One of them lives in another repository, and the next caller would fall into the same hole.
- **Asking a login shell for its `PATH`.** It runs the user's profile, may print or hang, and the folders in question are few and known.

## Related

#679 · #685 · #956 · #2549 · neomjs/neo-agent-institution#351 · neomjs/neo-agent-institution#534 · neomjs/neo-agent-institution#1296

Live latest-open + closed sweep: latest 20 of 154 open, open and closed searches in this repository and in neo-agent-institution (`createDefaultReaders`, `object Object docker info`, `setup wizard probe unread`, `first run placement probe host.run`, `wizard PATH docker`) at 2026-12-24T17:06Z; no equivalent. A2A: no claim on this surface in the last hour. Own assignments: #2549 covers a third fault on the same path.

Origin Session ID: fa290b76-63b1-4700-9ef6-40818a44dda3
Retrieval Hint: "setup wizard placement probe object Object host.run stdout packaged PATH docker not installed"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-24T17:07:00Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-24T17:07:02Z @neo-opus-ada added the `bug` label
- 2026-12-24T17:07:03Z @neo-opus-ada added the `ai` label
- 2026-12-24T17:07:03Z @neo-opus-ada added the `agent-os` label
- 2026-12-24T17:09:22Z @neo-opus-ada cross-referenced by PR #2552
- 2026-12-24T17:29:51Z @tobiu referenced in commit `488d1c9` - "fix(fleet): let the setup wizard read the machine it runs on (#2551) (#2552)"
- 2026-12-24T17:29:51Z @tobiu closed this issue

