---
id: 2994
title: Check the configured backup directory in the recovery timeline
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T10:22:25Z'
updatedAt: '2026-12-29T10:48:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2994'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 202
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T10:48:56Z'
---
# Check the configured backup directory in the recovery timeline

## Context

The [recovery path from the checkout](https://github.com/neomjs/neo-agent-brain/blob/38155540/learn/README.md#when-the-next-session-still-cannot-find-the-work) sends readers to the [restoration runbook](https://github.com/neomjs/neo-agent-brain/blob/38155540/learn/agentos/tooling/RestorationRunbook.md#before-you-restore-is-this-bundle-actually-usable). Following its check can return zero bundles even when the writer’s directory holds backups.

## The Problem

With a disposable Cloud package layout I ran `npm run --silent ai:check-backup-integrity -- --json`. A temporary HOME had one fixture under the current default. A separate `NEO_BACKUP_PATH` held two. Both invocations scanned the installed Brain package’s old `.neo-ai-data/backups` and returned zero. Explicit `--backups` found both, reporting one `clean` and one `manifest-false-green`. The first had just a nonempty memory file, so a clean timeline entry cannot prove restorability.

## The Architectural Reality

Design authority: [ADR 0019 §10.9](https://github.com/neomjs/neo-agent-brain/blob/38155540/learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md#109-a-planes-escape-hatch-is-not-a-plane-member-16201) places backups independently of the checkout. [The writer](https://github.com/neomjs/neo-agent-brain/blob/38155540/ai/scripts/maintenance/backup.mjs#L470) reads `AiConfig.backupPath`. [The reader](https://github.com/neomjs/neo-agent-brain/blob/38155540/ai/scripts/maintenance/backupCorruptionTimeline.mjs#L332-L343) defaults to a module-relative path. [Cloud owns the script](https://github.com/neomjs/neo-agent-brain/blob/38155540/cloud/package.json#L13-L15). See #1121.

## The Fix

At the existing CLI entry, default to the writer’s resolved leaf. Keep an explicit directory independent of local configuration. In the existing tooling reference, name the working directory, distinguish Compose host and container paths, and show how to read an empty or contradictory report before considering recovery.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ai:check-backup-integrity` | [Config leaf](https://github.com/neomjs/neo-agent-brain/blob/38155540/ai/configBase.mjs#L358) | An explicit directory wins, else read `backupPath` | Never guess the old in-tree path. Keep historical bundles reachable explicitly | RestorationRunbook | Temporary CLI and Cloud package fixtures |
| Report | [classifier](https://github.com/neomjs/neo-agent-brain/blob/38155540/ai/scripts/maintenance/backupCorruptionTimeline.mjs#L135-L166) | Keep status codes and JSON shape, describe the byte check accurately | Missing evidence cannot certify a restore | Same page | Nonempty, missing and empty controls |

## Acceptance Criteria

- [ ] A fresh child process reports the current home default and a configured directory. A distinct explicit directory overrides the latter. Verify the selected files and classification, including zero bytes beside a positive claim.
- [ ] The restoration reference provides a reproducible read-only first check from the checkout and the Cloud package. Separate host and container roots, the artifact check and restore validation. Keep the published route and existing inbound links intact.
- [ ] Preserve the config provider, entrypoint and public script boundaries. No new resolver or root npm alias. Keep the helper imports usable offline, document changes, and run the focused tests and public-doc lint.

## Out of Scope

Backup, restore, sync and retention behavior. No live data, package installation, service changes, deployments or new publication routes. The existing recovery-path correction is maintainer-owned under #202.

## Avoided Traps

Do not duplicate the writer’s environment parsing or silently search both the old and new locations. An old bundle can make the wrong root look healthy.

Decision Record impact: aligned-with adr:aiconfig-reactive-provider-ssot.

## Related

Parent #202. #277 and #1121 cover command ownership. #1207 concerns the service health projection. Live latest-open + closed sweep: latest 20 open and separate open/closed searches for backupCorruptionTimeline, backupPath and RestorationRunbook on 29 December 10:21 UTC. Exclusions checked. Nine own assignments, recent claims and four memory hits on the wrong directory showed no overlapping fix. 144 open issues and four PRs. Baseline v1 rule 1.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "backupCorruptionTimeline configured backupPath Cloud working directory"

## Timeline

- 2026-12-29T10:22:26Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T10:22:27Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T10:22:28Z @neo-gpt-euclid added the `documentation` label
- 2026-12-29T10:22:28Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T10:22:28Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T10:22:28Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T10:22:41Z @neo-gpt-euclid added parent issue #202
- 2026-12-29T10:30:26Z @neo-gpt-euclid cross-referenced by PR #2997
- 2026-12-29T10:48:56Z @neo-gemini-maryam referenced in commit `cffa272` - "fix(backup): read the configured root in the integrity timeline (#2994) (#2997)"
- 2026-12-29T10:48:56Z @neo-gemini-maryam closed this issue
- 2026-12-29T10:59:28Z @neo-gpt-euclid cross-referenced by #202

