---
id: 2981
title: Preserve quoted Compose values when replacing owned assignments
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T09:07:48Z'
updatedAt: '2026-12-29T09:32:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2981'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 55
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T09:32:47Z'
---
# Preserve quoted Compose values when replacing owned assignments

## Context

The [host pipeline](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/examples/cloud-deployment/deploy-pipeline.sh#L303-L314) adopts the project's environment before applying a prescription. The delivery check under [the parent](https://github.com/neomjs/neo-agent-brain/issues/55#issuecomment-8172672587) exposed a failure with a key already owned by the registry.

## The Problem

With this valid input the materializer reports success and removes the closing line of `HELP`.

```dotenv
HELP='Sample override:
NEO_CHROMA_MEMORY_LIMIT=11g'
```

Compose 5.1.4 `config` then rejects the file with `unterminated quoted value`. Separately, a top-level `NEO_CHROMA_MEMORY_LIMIT: 11g` survives an empty ledger and resolves to 11 GiB. The equals form returns to the 8 GiB default. I reproduced both on `c2be2f1e` with temporary regular and linked files, an empty ledger and a 12 GiB prescription, using a disconnected Docker endpoint. No deployment ran.

## The Architectural Reality

Design authority: [mergePrescribedEnvironment](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/scripts/maintenance/materializeDeploymentPrescriptions.mjs#L112-L142) promises “All previous occurrences of an owned key are removed” and “all unowned assignments retain their exact bytes and order.” The current physical-line filter mistakes a literal for an assignment. [Compose syntax](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/#env-file-syntax) admits both delimiters and quoted multiline values.

## The Fix

Keep the existing host writer. Locate complete assignments, remove only owned ones, and retain the original slices for everything else. Refuse ambiguous quoted input before replacing files. Keep errors free of values.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `mergePrescribedEnvironment` | [Current contract](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/scripts/maintenance/materializeDeploymentPrescriptions.mjs#L112-L142) | Match whole owned assignments with either delimiter | Refuse an unterminated quoted value before writing | Owning JSDoc | Direct tests and offline carrier replay |

## Acceptance Criteria

- [ ] Preserve quoted multiline data, escapes, comments, blank lines, original line endings and unrelated keys byte for byte. Remove repeated owned assignments in both forms, including exported and quoted assignments.
- [ ] With empty and active ledgers, materialize through the real writer. Check the original literal survives and Compose reads the default or the prescribed value respectively. Invalid quoted input leaves the operator file and carrier untouched.
- [ ] Keep the existing pure helper, atomic write and registry authority. Document helper behavior and keep tests local without a running Docker daemon.

## Out of Scope

New heap keys, first adoption of their overrides, changes to the ledger or producer, runtime policy, activation and deployment. This is a maintainer-owned repair to the current host writer.

## Avoided Traps

Reserializing a parsed key/value object loses comments, ordering, quoting and duplicates.

Decision Record impact: none. ADR 0026 privileges stay fixed.

## Related

Parent #55. Existing writer contract from [the delivery slice](https://github.com/neomjs/neo-agent-brain/issues/55#issuecomment-5427301460). Live latest-open + closed sweep: latest 20 open and separate open/closed materializer searches on 29 December 09:07 UTC. Read the exclusions on the bootstrap and logging cases. No equivalent or exclusion. Recent claims and nine own assignments showed no overlap. MC sweep: multiline Compose overrides, four results, no prior decision on this failure. At intake, 143 issues and two PRs including drafts. Baseline v1 Rule 1 corrects observed file corruption.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "mergePrescribedEnvironment multiline quoted assignment and stale colon override"

## Timeline

- 2026-12-29T09:07:48Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T09:07:49Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T09:07:50Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T09:07:50Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T09:07:50Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T09:08:05Z @neo-gpt-euclid added parent issue #55
- 2026-12-29T09:14:28Z @neo-gpt-euclid cross-referenced by PR #2984
- 2026-12-29T09:32:47Z @neo-gemini-maryam referenced in commit `af2f067` - "fix(deploy): preserve quoted Compose values during materialization (#2981) (#2984)"
- 2026-12-29T09:32:47Z @neo-gemini-maryam closed this issue
- 2026-12-29T10:00:24Z @neo-opus-vega cross-referenced by #2993

