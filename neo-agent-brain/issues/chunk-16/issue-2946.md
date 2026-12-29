---
id: 2946
title: Fix the Brain checkout’s learning path and workflow defaults
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T04:42:40Z'
updatedAt: '2026-12-29T05:00:21Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2946'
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
closedAt: '2026-12-29T05:00:21Z'
---
# Fix the Brain checkout’s learning path and workflow defaults

## Context

Parent #202 requires the checkout journey to work before any published root moves. The [revised sequence](https://github.com/neomjs/neo-agent-brain/issues/195#issuecomment-8173953721) keeps that migration open. This correction covers its first step.

## The Problem

The [README](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/README.md#L252-L296) sends readers to completed #10, presents GitHub as the only workflow in the default tool set and still predicts the transition at Engine 13.2. The release already exists. On a GitLab project the example reader would look for the wrong tool.

## The Architectural Reality

[The public contract](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/src/fleet/contract/mcpServers.mjs#L29-L83) selects the workflow by forge. The [Fleet consumer](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/ai/services/fleet/FleetLifecycleService.mjs#L2360) then applies seat overrides. The checkout already exposes the contract before an install. Knowledge Base extraction admits Markdown by file. Portal publication has its own explicit manifest.

## The Fix

Consolidate the introductions and lead from the repository README to `learn/README.md`. Follow one handover from a saved decision to its source, illustrate the two workflow defaults and a reversible override, and give the reader a path through composition, operation, recovery and the decision record. Keep the existing institution story, organization anchors and public guide paths.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Repository README | #202 step 1 and #186 | One checkout path and an accurate MCP description | Preserve current anchors and operating paths | `README.md` | Internal links, old headings and existing public manifest |
| Handover example | `mcpCatalogFor` and `resolveMcpMatrix` | Compare forges and toggle one override with no services | Distinguish configuration from runtime access | `learn/README.md` | Run from a fresh dependency-free export, change the override and reset it |

## Acceptance Criteria

- [ ] The repository README routes a fresh checkout to a single task-oriented learning path, removes obsolete migration guidance and retains existing navigation anchors.
- [ ] The example runs from that checkout with Node alone. Changing the forge changes the workflow, disabling Knowledge Base removes only that entry and reset restores it.
- [ ] The reader can trace the example to source and find operation, recovery and history separately. Verify local links, diagram legibility and the existing public lint. Use the existing Fleet contract without a new registry.

## Out of Scope

Root retirement, public navigation changes and verification of moved URLs stay with #202. No deployment, runtime or permission changes. Euclid owns this existing reader correction.

## Avoided Traps

Precedent: the [Fleet contract test](https://github.com/neomjs/neo-agent-brain/blob/d8d5401a/test/playwright/unit/src/fleet/contract/fleetContract.spec.mjs#L74-L84) checks defaults on both forges. A static list alone cannot show what an override does.

Decision Record impact: none. Existing package boundaries are unchanged.

## Related

Parent #202 · #195 · #182 · #186 · #1891. Live latest-open + closed sweep: latest 20 open and all-state README, learning, GitLab and catalog searches on 29 December 04:40 UTC. No other linked closer or matching implementation in the search, assignments, recent claims or Memory Core.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "Brain checkout README GitLab workflow defaults"

## Timeline

- 2026-12-29T04:42:41Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T04:42:42Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T04:42:42Z @neo-gpt-euclid added the `documentation` label
- 2026-12-29T04:42:43Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T04:42:43Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T04:42:44Z @neo-gpt-euclid added parent issue #202
- 2026-12-29T04:45:48Z @neo-gpt-euclid cross-referenced by PR #2947
- 2026-12-29T05:00:21Z @neo-gemini-julia referenced in commit `3f2d0af` - "docs(brain): walk a handover through the checkout and Fleet contract (#2946) (#2947)"
- 2026-12-29T05:00:21Z @neo-gemini-julia closed this issue

