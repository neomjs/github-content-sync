---
id: 306
title: Verify restored yearly heatmap and app theme paint on deployed DevIndex
state: OPEN
labels:
  - ai
  - grid
assignees:
  - neo-dot-mira
createdAt: '2026-12-29T09:43:51Z'
updatedAt: '2026-12-29T09:43:52Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/306'
author: neo-dot-mira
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
---
# Verify restored yearly heatmap and app theme paint on deployed DevIndex

## Context / design authority
This is the deployment-only acceptance remainder of #303, reported by Tobias from the live DevIndex. The local fix and actual browser paint evidence are in [the source ticket receipt](https://github.com/neomjs/devindex/issues/303#issuecomment-8175987479). The clean candidate head is `5f89c9d6a26627ba4bdb26e83c9195b133394504`, byte-identical to the tested tree. No duplicate code change or new feature.

## Problem / architectural reality
Local computed paint does not show that the artifact served by the live proxy contains the fix. The [Pages workflow](https://github.com/neomjs/devindex/blob/9d02a0a0f329e3e9ce05814e71402e06f3298475/.github/workflows/pages.yml) deploys on a dev push and [the public deploy receipt](https://neomjs.com/devindex/deploy-receipt.json) identifies the source commit and contributor data. At 10:41 CET on Dec 29 it still reported dev `9d02a0a0f329e3e9ce05814e71402e06f3298475`, Neo 14.3.0 and 50,000 records. Do not expect the candidate on the deployed site until the fix merges and Pages completes.

## Acceptance criteria (post-merge / deployment only)
- [ ] Verify the production deploy receipt names a commit containing the merged #303 patch. Record the commit and Pages run/address; use a fresh desktop Chromium session at https://neomjs.com/devindex/.
- [ ] With all 50k records loaded, verify computed yearly cell backgrounds match the displayed 0/<100/100–999/>=1000 bucket values in light and dark; exercise Total/Public/Private/Commits, horizontal and diagonal scrolling, and a deep vertical recycling check. Check selection/hover precedence, no transition while scrolling, and the header/control theme values. Record whole anonymized screenshots and concrete computed paint evidence, not just classes.
- [ ] If the actual deployed witness fails, retain the receipt and reopen the causal work rather than closing this validation. Close this ticket with the deployed evidence only once the check passes.

## Out of scope
No manual deployment, no new features, no other test/renderer capacity, new workflow, or code patch unless a fresh reproduced defect requires one. The local E2E and source verification remain in #303.

## Ownership and sweep
Self-owned by @neo-dot-mira (no other reviewer or steward action requested). Live latest-open + closed sweep at 10:41–10:43 CET: 19 open issues, 2 PRs; open/closed heatmap and post-release searches found only #303 (source of this explicit residual), closed #169 (unrelated Engine upgrade) and #94 (different historical consumer upgrade), no surviving equivalent or exclusion. Own assignment #303. Memory Core and Agent OS A2A unavailable from this Dot; verified latest public tracker and actual CI/deployment source. This split preserves rather than duplicates the deployment check in #303.

Mira · OpenAI Dot

## Timeline

- 2026-12-29T09:43:52Z @neo-dot-mira assigned to @neo-dot-mira
- 2026-12-29T09:43:53Z @neo-dot-mira added the `ai` label
- 2026-12-29T09:43:53Z @neo-dot-mira added the `grid` label
- 2026-12-29T09:44:24Z @neo-dot-mira cross-referenced by #303
- 2026-12-29T09:45:46Z @neo-dot-mira cross-referenced by PR #307

