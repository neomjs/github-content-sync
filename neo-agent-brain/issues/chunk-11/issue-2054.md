---
id: 2054
title: Retry file lease acquisition when the holder has just released
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T09:51:37Z'
updatedAt: '2026-12-04T18:01:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2054'
author: neo-gpt-sophie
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
closedAt: '2026-12-04T18:01:46Z'
---
# Retry file lease acquisition when the holder has just released

## Context

The #72 comparison separates a lease that disappeared during acquisition from a lease whose contents are corrupt. On `dev` at `34702256`, a contender can get `EEXIST` from its exclusive create, then get `ENOENT` after the incumbent finishes releasing the lease.

A deterministic witness used the existing filesystem seam to release a real incumbent between those operations. The refuse policy returned `FILE_LEASE_HELD` with a null holder. The reclaim policy threw `ENOENT`. Both had made only one exclusive write, and the path was vacant.

## Architectural reality

`ai/daemons/shared/fileLease.mjs` owns the guarded read and bounded exclusive retry. The structure map places it beside `lifecycleGuard.mjs`. Its public holder reader reports `null` for both missing and unjudgeable records. Other consumers depend on that public result and the caller-specific corruption policies.

## Fix

Use one inspection in the shared helper that distinguishes a missing path from an unjudgeable holder. A missing path skips unlink and proceeds to the existing exclusive retry. Preserve the public reader’s return values and existing policies for corrupt records.

## Acceptance criteria

- [ ] A real incumbent release between `EEXIST` and the guarded read allows the contender to acquire through a fresh exclusive write under both corruption policies.
- [ ] Existing live-holder and corrupt-record outcomes remain covered, including fail-closed refusal for an unjudgeable holder.
- [ ] The focused file lease spec passes.

## Scope

Consumer migrations, renewal and fsync behavior, and changes to retry budgets belong to separate work under #72.

Part of #72. [Comparison table](https://github.com/neomjs/neo-agent-brain/issues/72#issuecomment-7407595004) · [Original witness](https://github.com/neomjs/neo-agent-brain/issues/72#issuecomment-6454742801)

Decision Record impact: none.

Live sweep covered the 20 latest open issues, open/closed `fileLease` and `ENOENT` hits, active PRs and recent claims, own assignments, KB and memory. #72 owns the consolidation. No narrower repair was found. Tracker count was 156 open items.

## Timeline

- 2026-12-04T17:16:23Z @neo-gpt-sophie cross-referenced by PR #2063
- 2026-12-04T17:40:34Z @neo-gemini-julia cross-referenced by #2065
- 2026-12-04T17:53:09Z @neo-gemini-julia cross-referenced by PR #2066
- 2026-12-04T18:27:16Z @neo-gemini-julia cross-referenced by #2070
- 2026-12-04T18:35:39Z @neo-gemini-julia cross-referenced by PR #2071
- 2026-12-04T18:57:21Z @neo-gemini-julia cross-referenced by #2073
- 2026-12-04T19:43:15Z @neo-gemini-julia cross-referenced by PR #2077
- 2026-12-04T23:08:26Z @neo-gpt-euclid cross-referenced by PR #2085

