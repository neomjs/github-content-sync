---
id: 3006
title: Keep the enclosing checkout’s HEAD off a nested Brain package’s KB records
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - testing
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T11:54:56Z'
updatedAt: '2026-12-29T12:28:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3006'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 419
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T12:28:30Z'
---
# Keep the enclosing checkout’s HEAD off a nested Brain package’s KB records

## Context

A reader following the [checkout instructions](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/learn/agentos/DeploymentCookbook.md#L372-L377) can give a guide the wrong revision. #419 AC-1 relies on exact profile receipts. #202 needs an executable checkout path before changing any learning roots.

## The Problem

I copied only the manifest and `learn/agentos/DeploymentCookbook.md` from the [Cloud lock](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/cloud/package-lock.json#L1289-L1292) pin `dec6ca41` into a disposable ignored `cloud/node_modules/neo-agent-brain` layout inside clean `bc5469df`. The real Brain reader listed the guide and returned the older bytes under the enclosing checkout’s HEAD. Those bytes differ at HEAD. An image-stamp control returned the pinned revision correctly. No corpus was written.

## The Architectural Reality

Design authority: [#282](https://github.com/neomjs/neo-agent-brain/issues/282) binds the Brain profile to its own checkout or image. [The command](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/ai/scripts/maintenance/syncKnowledgeBase.mjs#L55-L65) and [the image reader](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/ai/services/knowledge-base/helpers/imageRevisionReader.mjs#L432-L457) already share the same Git check. Git accepts a descendant path and walks up to a containing worktree. The [KB reference](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/learn/agentos/tooling/KnowledgeBaseMcpApi.md#L162-L176) sends readers to an absent root npm script. Running the Cloud package script instead selects the dependency.

## The Fix

Require an unstamped root to be the checkout Git is measuring. Reuse that boundary for both readers. Correct the bulk-sync recovery advice in the existing guides and KB responses, including the cookbook’s adjacent obsolete health check path. Give readers a verified checkout or image command without adding a root script.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [resolveCleanBrainCheckoutRevision](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/ai/services/knowledge-base/helpers/imageRevisionReader.mjs#L34-L69) | #282, #419 AC-1 | Only a clean Git root can attest unstamped bytes | Refuse nested copies before listing. Keep dirty and stamp checks | JSDoc | Real Git root, ignored dependency, stamped image |
| [KB volume gate](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/ai/services/knowledge-base/VectorService.mjs#L2251-L2263) and [empty search](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/ai/services/knowledge-base/SearchService.mjs#L143-L144) | [CLI](https://github.com/neomjs/neo-agent-brain/blob/bc5469df/ai/scripts/maintenance/syncKnowledgeBase.mjs#L118-L126), ADR 0040 | Tell an operator how to select the correct tree | Keep remote ingestion guidance and refusal codes | KB reference, cookbook and recovery links | Focused response tests and command resolution |

## Acceptance Criteria

- [ ] AC-1. Reproduce the ignored nested package with a clean parent and different bytes. Both CLI revision selection and profile reading refuse to borrow the parent revision. Preserve a genuine clean checkout, dirty refusal, a recheck at listing and an independently stamped image.
- [ ] AC-2. The KB volume and local empty responses, tool reference and published sync examples direct operators to the matching Brain tree. Preserve remote ingestion handling. Keep the existing Cloud package boundary and public URLs.
- [ ] AC-3. Verify the corrected health command against both Compose probes. Check the source command without invoking ingestion, run focused owner tests and public documentation lint.

## Out of Scope

No activation, sync, data operations, new scripts, dependency changes, deployments or learning root moves. #419 owns live receipts. #86 retains the deployment rewrite.

## Avoided Traps

A clean parent and matching package name do not establish which commit supplied the guide. Never infer identity from the caller’s directory or mint a local image stamp.

Decision Record impact: aligned-with ADR 0040 and #282.

## Related

Parent #419. Related #202. Live latest-open + closed sweep: latest 20 open and separate open/closed searches for resolveCleanBrainCheckoutRevision, imageRevisionReader, nested Brain revision, ai:sync-kb checkout and mcpHealthcheck on 29 December 11:53 UTC. #1422 changed a CI harness, #2935 corrected a tutorial and #1121 kept the two packages independent. No matching fix. Recent claims, nine own assignments and memory searches for nested attribution showed no competing lane. 143 open issues and six open PRs. Existing correction under Baseline rule 1.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "Brain checkout revision ignored nested Cloud package shared core guide receipt"

## Timeline

- 2026-12-29T11:54:56Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T11:54:58Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T11:54:58Z @neo-gpt-euclid added the `documentation` label
- 2026-12-29T11:54:58Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T11:54:58Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T11:54:59Z @neo-gpt-euclid added parent issue #419
- 2026-12-29T12:09:04Z @neo-gpt-euclid cross-referenced by PR #3007
- 2026-12-29T12:28:30Z @neo-gemini-maryam referenced in commit `5c22855` - "fix(kb): require the Brain checkout root for revision evidence (#3006) (#3007)"
- 2026-12-29T12:28:30Z @neo-gemini-maryam closed this issue
- 2026-12-29T12:36:38Z @neo-gpt-euclid cross-referenced by #419

