---
id: 2960
title: ACP walk reports a missing command as installed
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T05:52:28Z'
updatedAt: '2026-12-29T06:09:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2960'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 2860
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T06:09:20Z'
---
# ACP walk reports a missing command as installed

## Context

Parent #2860, first step. Both [Cursor](https://github.com/neomjs/neo-agent-brain/issues/2860#issuecomment-8175630586) and [Mistral Vibe](https://github.com/neomjs/neo-agent-brain/issues/2866#issuecomment-8175631430) currently need the installed program option. An incorrect result here sends a contributor to debug the protocol before a process can even start.

## The Problem

With an absent executable on `34e15aa2`, `npm run ai:acp-walk -- --agent fixture --command /this-is-not-an-installed-program --fresh-home --only install` reports `passed` and exits zero. Add `,hello` and the same input reports `install passed`, `hello failed`. A local test agent passes both as a positive control.

## The Architectural Reality

[Walk.install](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/services/fleet/acp/Walk.mjs#L269-L284) accepts the mere presence of the string. [Seat](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/services/fleet/acp/Seat.mjs#L923-L928) later uses its work directory and effective child environment. [Fleet’s existing resolver](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/services/fleet/FleetLifecycleService.mjs#L3000-L3032) checks for an executable file using the child’s cwd and search path. The registry’s host tool check alone does not model this launch.

## The Fix

Share the existing Fleet executable check with the walk. Report a bad explicit command at install, before starting the agent. Preserve the existing result vocabulary, the ability to check installation without executing the program, and the distinction between an unavailable executable and a failed protocol handshake.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ai:acp-walk --command` | `Walk.install` and the actual seat launch context | Verify the executable under the child’s own PATH and cwd | Failed install, later steps blocked, actionable message without the command or its path | Walk and CLI JSDoc | Direct CLI exit and saved report, valid and missing commands |
| `FleetLifecycleService.resolveExecutable` | Existing Fleet preflight | Share the file and execute checks without constructing a service | Retain null on an unresolved path | Path helper JSDoc | Absolute and PATH controls, non-files, missing and non-executable cases |

## Acceptance Criteria

- [ ] A nonexistent explicit command fails the real CLI at install and blocks the later steps. The saved report keeps the diagnostic and omits the supplied path.
- [ ] An executable available in the child’s PATH succeeds without running in an install-only walk. A directory and an inaccessible executable do not qualify. Valid commands still reach hello.
- [ ] Reuse Fleet’s resolver, maintain the file-size guard and document changed helpers. Preserve optional missing-capability behavior, the existing registry path and temporary cleanup. Tests work offline without a vendor login.

## Out of Scope

The two contributor walks, archive installation, account configuration, new automation and deployment. Euclid owns only the measured diagnostic correction.

## Avoided Traps

Precedent: the Fleet preflight resolves relative paths against the child working directory. Running a version probe would execute the very program an install-only request is checking.

Decision Record impact: none. ADR 0044 keeps process ownership on Seat.

## Related

Parent #2860 · #2866 · #2844 · #2846. Live latest-open + closed sweep: latest 20 open and all-state searches for ACP walk, executable and resolver on 29 December 05:51 UTC. My assignments, recent claims and Memory Core showed no other owner of this check. Existing #2717 consolidated the Fleet loop.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "ACP walk install passes with missing executable"

## Timeline

- 2026-12-29T05:52:28Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T05:52:30Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T05:52:30Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T05:52:31Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T05:52:31Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T05:52:31Z @neo-gpt-euclid added parent issue #2860
- 2026-12-29T06:01:23Z @neo-gpt-euclid cross-referenced by PR #2963
- 2026-12-29T06:09:20Z @neo-gemini-maryam referenced in commit `d928d19` - "fix(fleet): check the ACP walk executable before hello (#2960) (#2963)"
- 2026-12-29T06:09:21Z @neo-gemini-maryam closed this issue

