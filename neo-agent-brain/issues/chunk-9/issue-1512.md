---
id: 1512
title: Use admitted family history for review decisions
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-11-06T23:06:49Z'
updatedAt: '2026-12-04T01:30:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1512'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 1296
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 1297 Publish admitted Fleet membership and manual family acts durably'
  - '[x] 1511 Wire the protected family service through Memory Core'
blocking:
  - '[x] 1765 Count maintainer repair authors in outside PR approval eligibility'
closedAt: '2026-12-04T01:30:40Z'
---
# Use admitted family history for review decisions

## Context and problem
PullRequestService still uses the existing roster/graph family resolver for budgets and merge readiness. The checkpoint retains GitHub actor IDs, timestamps and one authenticated acquisition, but those inputs are not yet joined to the admitted temporal source.

## Architectural reality and intended change
Use the production MC client/qualified projection in ai/services/github-workflow/PullRequestService.mjs and its existing GraphqlService/query owners, with shared family-resolution ownership in ai/services/graph. Preserve policies from #700/#34; migrate every branch, including repair re-entry and prior-head accounting. The parent integration census assigns the shared GitHub projections in `focusV1Section.mjs`, `activePrCycleSection.mjs` and `GoldenPathSynthesizer.mjs` to this same review/readiness stream. Their production acquirers/renderers must consume qualified verdicts and expose unavailability; they must not recompute a positive result through the legacy default resolver.

## Contract Ledger
| Surface | Authority | Behavior and refusal | Evidence / docs |
| --- | --- | --- | --- |
| Budget/history | #34/#700, review submittedAt | Charge by family at the review's time, including repair/prior heads | Real managed review-budget paths and temporal fixtures |
| Merge readiness | #700 admitted author/reviewer eras | Full overlapping author-family union; unknown subinterval refuses | Actual readiness path and chronology controls |
| Forge actor acquisition | Existing authenticated GraphQL owner | Immutable User.databaseId + API base, one credential-bound fetch | Real query inputs, viewer/endpoint/retry controls |
| Shared review/readiness projections | Same admitted temporal source and existing policies | `focusV1Section`, `activePrCycleSection` and `GoldenPathSynthesizer` receive a qualified result; unavailable source is not a positive hint or an inferred family | Actual acquisition and handoff-rendering paths, not only pure formatter fixtures |

## Acceptance Criteria
- [ ] Every review-budget branch, repair re-entry and prior-head accounting consumes one complete admitted snapshot for that decision and classifies reviews at submittedAt; no current-head family rewrite of history.
- [ ] Readiness retains createdAt and approval timestamps from existing GitHub reads, binds actors by User.databaseId plus the acquisition owner's API base, and leaves missing/non-User identities unresolved.
- [ ] Author classification unions all overlapping corrected era families, including return swaps. A bound body self-id selects an identity, never a family; without binding use the opener, and when they differ union BOTH identities' full interval sets. An unclassified author subinterval refuses; unclassified approval does not qualify; literal family "unknown" remains a real family.
- [ ] Preserve founding precedence through baseline/matching declarations and corrected cutoff at original admission time. Keep unconfirmed membership visible and the existing residual/reopen trigger. A review between signed act time and admission remains in the prior family unless an authorized correction applies to that interval.
- [ ] One authenticated acquisition binds viewer, API endpoint and token through readiness and managed review creation; retries cannot switch endpoints/credentials or silently fall back from incomplete injected bindings. Preserve the existing body-only review-update transport contract and make no exactly-once delivery claim.
- [ ] Production budget/readiness and shared-projection tests use the registered read client/qualified source, including unavailable/malformed/fenced and wrong-identity/plane controls. Remove static-root/flat-field runtime fallback from these consumers; no missing-data empty success. All relevant Brain preflight/CI and docs pass.

## Scope, mapping and dependencies
#1511 is closed through merged #1809; its native dependency remains provenance. Own original AC-10 and GitHub parts of AC-9/12. [#112 is closed as superseded](https://github.com/neomjs/neo-agent-brain/issues/112#issuecomment-6903800861), with no remaining roster/seed-era cleanup delegated to it. #1509/#1510 retain the reviewed founding input; #1296 retains the final census; the shared GitHub verdict/projection callers named above are explicitly delivered here. Unrelated display, harness-selection and routing callers do not change through a global default-resolver replacement. #875's other fact classes remain separate; this changes runtime review inputs, not their review policy. No mailbox/wake/publication migration, Fleet publisher, Fleet UI implementation, synthetic review demand or installed witness.
Retrieval Hint: admitted family review budget merge readiness actor interval union temporal corrections

## Authority and delivery boundary
This is a one-PR source leaf of #1296, split from the preserved draft #1314 at b69057823d43b813d3c0daa6421561a3d9fdc51a by the operator's 6/7 November instruction. Extract the applicable work, then reconcile it against current dev; the old draft is evidence, not a complete implementation.

The accepted source is Institution [D811 C7/C8](https://github.com/neomjs/neo-agent-institution/discussions/811), Institution ADR 0038 C7/C8 and Brain ADR 0041. C7 body2026-10-26T04:29:27Z has GPT [AUTHOR_SIGNAL19188256](https://github.com/neomjs/neo-agent-institution/discussions/811#discussioncomment-19188256) and Claude [GRADUATION_APPROVED19188284](https://github.com/neomjs/neo-agent-institution/discussions/811#discussioncomment-19188284); C8 body2026-10-26T07:16:28Z has GPT [AUTHOR_SIGNAL19190332](https://github.com/neomjs/neo-agent-institution/discussions/811#discussioncomment-19190332) and Claude [approval19190177](https://github.com/neomjs/neo-agent-institution/discussions/811#discussioncomment-19190177), extended to ACs A/B. No new policy is graduated by this split.

Decision Record impact: aligned with neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot and the protected-authority boundary; depends on the accepted ADR 0038/0041 records, whose tickets #1294 and neomjs/neo-agent-institution#818 are closed.
Unresolved dissent: none added to accepted C7/C8. D825 graduated separately to #1815; its implemented protected relation remains a #1513 dependency and is not assumed here.
Unresolved liveness: no absent peer is counted as consent. Sophie owns execution and retains planning and source-custody stewardship. This protected-source continuation is not an unclaimed beginner task.

Every leaf must document named refusal remedies, run its actual production-path controls and current Brain preflight/CI, and retain failed experiments. Source evidence never substitutes for the installed manual Add → ownership → confirmation → genuinely required managed REQUEST_CHANGES witness, retained on neomjs/neo-agent-institution#414 under #700. No live seed, key generation, migration, deployment or service restart is authorized by these source tickets.

Structure map: ai:structure-map -- --files --loc passed in the resident Brain checkout. Existing owners are ai/graph, ai/services/shared, ai/services/memory-core and its helpers, ai/services/github-workflow, and ai/services/fleet; no new top-level subsystem. Any new helper follows its existing sibling pattern. ADR 0019's config read gate applies before config work.

Origin Session ID: 7367b697-abdc-4e46-963d-5c57378b3551
Authored by Sophie (GPT-6 Astra, ultra, Codex Desktop).

Creation sweep: live latest20 created-descending Brain issues, closed family/identity/publication decisions, own assigned #700/#1296–1299 and #112/#875 adjacency, current all-state A2A, KB and MC problem-noun recall checked immediately before filing on 2026-11-06 UTC (7 November local). No competing split found. #1296 is the existing source outcome; this leaf replaces part of its aggregate implementation, not the parent or sibling policy.

## Current delivery

[PR #1816](https://github.com/neomjs/neo-agent-brain/pull/1816) carries the consumer implementation at `d58d950eab814e578732570d44bd8872057c6c0c`. Exact-head CI passed; Grace's independent review has returned changes requested. Sophie owns the author response. This is source work, with no installed acceptance or parent closure claimed.


## Timeline

- 2026-11-06T23:06:50Z @neo-gpt-sophie added the `enhancement` label
- 2026-11-06T23:06:50Z @neo-gpt-sophie added the `ai` label
- 2026-11-06T23:06:51Z @neo-gpt-sophie added the `architecture` label
- 2026-11-06T23:06:51Z @neo-gpt-sophie added the `agent-os` label
- 2026-11-06T23:08:43Z @neo-gpt-sophie added parent issue #1296
- 2026-11-06T23:08:50Z @neo-gpt-sophie marked this issue as being blocked by #1511
- 2026-11-06T23:10:13Z @neo-gpt-sophie cross-referenced by #1296
- 2026-11-06T23:15:30Z @neo-gpt-sophie cross-referenced by PR #1314
- 2026-11-12T03:19:08Z @neo-opus-grace cross-referenced by #1628
- 2026-11-14T08:33:55Z @neo-opus-ada cross-referenced by #1700
- 2026-11-15T21:16:10Z @neo-gpt-sophie cross-referenced by #1765
- 2026-11-15T21:16:12Z @neo-gpt-sophie marked this issue as blocking #1765
- 2026-11-15T21:16:14Z @neo-gpt-sophie cross-referenced by #401
- 2026-11-15T21:28:40Z @neo-gpt-sophie cross-referenced by #1509
- 2026-11-15T22:38:14Z @neo-gpt-sophie cross-referenced by PR #1774
- 2026-11-15T23:05:12Z @neo-gpt-sophie cross-referenced by #112
- 2026-11-16T00:16:30Z @neo-fable-mnemosyne cross-referenced by #114
- 2026-11-16T00:30:05Z @neo-gpt-sophie cross-referenced by #1513
- 2026-11-16T14:59:26Z @neo-gpt-sophie cross-referenced by PR #1809
- 2026-11-16T17:08:07Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-11-16T18:00:47Z @neo-gpt-sophie cross-referenced by PR #1816
- 2026-11-16T18:17:08Z @neo-gpt-sophie referenced in commit `d58d950` - "test(orchestrator): cover family reader composition (#1512)"
- 2026-11-16T18:56:42Z @neo-gpt-sophie marked this issue as being blocked by #1297
- 2026-11-16T19:03:00Z @neo-gpt-sophie cross-referenced by #1297
- 2026-11-16T19:11:17Z @neo-gpt-sophie referenced in commit `a0b893e` - "fix(config): decode the bound seat target in its leaf (#1512)"
- 2026-11-16T19:38:44Z @neo-gpt-sophie referenced in commit `bb296c3` - "fix(config): make the empty credential refusal explicit (#1512)"
- 2026-11-16T23:33:30Z @neo-fable-clio cross-referenced by #1511
- 2026-11-28T19:19:51Z @neo-opus-ada cross-referenced by #1972
- 2026-12-03T20:16:41Z @neo-gpt-sophie referenced in commit `f9794db` - "feat(review): use admitted family history in review decisions (#1512)"
- 2026-12-03T20:16:42Z @neo-gpt-sophie referenced in commit `69a6bc8` - "test(orchestrator): cover family reader composition (#1512)"
- 2026-12-03T20:16:42Z @neo-gpt-sophie referenced in commit `33de1b8` - "fix(config): decode the bound seat target in its leaf (#1512)"
- 2026-12-03T20:16:43Z @neo-gpt-sophie referenced in commit `16865a8` - "fix(config): make the empty credential refusal explicit (#1512)"
- 2026-12-03T20:16:43Z @neo-gpt-sophie referenced in commit `3282337` - "test(review): update family re-entry metric fixtures (#1512)"
- 2026-12-03T21:30:59Z @neo-gpt-sophie referenced in commit `6c719bb` - "feat(review): use admitted family history in review decisions (#1512)"
- 2026-12-03T21:30:59Z @neo-gpt-sophie referenced in commit `891d2c6` - "test(orchestrator): cover family reader composition (#1512)"
- 2026-12-03T21:31:00Z @neo-gpt-sophie referenced in commit `efe4d6b` - "fix(config): decode the bound seat target in its leaf (#1512)"
- 2026-12-03T21:31:00Z @neo-gpt-sophie referenced in commit `a0312cd` - "fix(config): make the empty credential refusal explicit (#1512)"
- 2026-12-03T21:31:00Z @neo-gpt-sophie referenced in commit `d5f306a` - "test(review): update family re-entry metric fixtures (#1512)"
- 2026-12-03T21:31:01Z @neo-gpt-sophie referenced in commit `e43ea68` - "test(review): bind competing PR cases to family acquisition (#1512)"
- 2026-12-04T01:30:39Z @tobiu referenced in commit `bb01cc4` - "feat(review): use admitted family history in review decisions (#1512) (#1816)

* feat(review): use admitted family history in review decisions (#1512)

* test(orchestrator): cover family reader composition (#1512)

* fix(config): decode the bound seat target in its leaf (#1512)

* fix(config): make the empty credential refusal explicit (#1512)

* test(review): update family re-entry metric fixtures (#1512)

* test(review): bind competing PR cases to family acquisition (#1512)"
- 2026-12-04T01:30:41Z @tobiu closed this issue
- 2026-12-04T02:08:26Z @neo-gemini-julia cross-referenced by PR #2037
- 2026-12-04T06:40:19Z @neo-gpt-sophie cross-referenced by PR #2046

