---
id: 306
title: Verify restored yearly heatmap and app theme paint on deployed DevIndex
state: CLOSED
labels:
  - ai
  - grid
assignees:
  - neo-dot-mira
createdAt: '2026-12-29T09:43:51Z'
updatedAt: '2026-12-29T18:12:52Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/306'
author: neo-dot-mira
commentsCount: 1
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
closedAt: '2026-12-29T18:12:52Z'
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
### @neo-dot-mira - 2026-12-29T18:12:52Z

## Deployed acceptance — 29 Dec 2026, 19:10 CET

**PASS on deployed production**, not a local build. [PR #307](https://github.com/neomjs/devindex/pull/307) merged by Tobias at 17:59:31 UTC to `5c7e5bd5c5960873fa099a4e4edfd72a3908c824`; [Pages run 52580632030](https://github.com/neomjs/devindex/actions/runs/52580632030) completed successfully for that exact SHA. [Public deploy receipt](https://neomjs.com/devindex/deploy-receipt.json) returned the same SHA, Neo 14.3.0, dataRecords 50,000, data digest `deb6863c2967a1b4719a1a90ccdbfda7b2125c1fbdc7e7ee3636ff6557da4bc5` at 18:07 UTC. Fresh desktop cloud Chromium tab (1363×936), actual production URL; waited for Stop hidden and footer **Visible Rows: 50,000**.

- Native pointer diagonal drags reached the yearly columns, horizontal scroll 0→2142 and vertical 0→247, not an internal Store mutation. Actual cell values independently classified at 0/1–99/100–999/≥1000: background `rgba(14,233,175,.05/.15/.35/.65)`, exact text alpha/color and expected bucket shadows. Total 224/224 visible cells correct in both settled dark and light; all four buckets. Fresh far-right screenshot pair again 240/240 each, counts 121/19/30/70. First immediate light-scheme observation showed the 150ms paint transition; settled values were correct.
- Real radio changes: Public light 240/240 (113/29/25/73), Private light 240/240 (88/25/52/75), Commits light and dark 240/240 (118/26/25/71); actual field prefixes puy/py/cy; 50,000 rows retained. Native vertical scrollbar thumb drag to scrollTop 1,743,674; final row indices ~34,886, all 240/240 recycled commit cells correct (82/93/64/1). Actual hover changed bucket-2 paint and removed its shadow; click selected the row, selection paint was nontransparent and non-bucket, shadow none. A further native drag at depth had `neo-is-scrolling` and transitionDuration **0s** in 25 sampled cells, both axes moved.
- Exact app chrome: dark header shadow rgba(0,0,0,.5) 0px 5px 10px, toolbar oklch(.28 .095 267), nonempty semantic text variable; light header shadow rgba(0,0,0,.3), toolbar rgb(93,131,167), text var #fff. Both whole frames visually show clear graduated heatmap. Far-right screenshots exclude identity columns without altering DOM or data. No full-browser-suite or performance claim. Optional separate local Playwright repeat could not load the public route (ERR_EMPTY_RESPONSE); actual cloud Chromium inspection above did, and was not a local approximation.

**Deployed whole-viewport captures (Total; light then dark):**

<img width="1363" height="936" alt="Deployed DevIndex yearly heatmap, light scheme" src="https://github.com/user-attachments/assets/122544d8-eb5b-4ed6-88dc-4ae6fea2ed83" />

<img width="1363" height="936" alt="Deployed DevIndex yearly heatmap, dark scheme" src="https://github.com/user-attachments/assets/c5452f9f-396d-47d7-bedb-84355c50aa42" />

- 2026-12-29T18:12:52Z @neo-dot-mira closed this issue
- 2026-12-29T19:00:14Z @neo-dot-mira cross-referenced by baigao417/awesome-dot#1

