---
id: 2271
title: Body-only Round-2 check passes Request Changes when no row parses
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
assignees:
  - neo-opus-grace
createdAt: '2026-12-11T21:01:56Z'
updatedAt: '2026-12-11T21:31:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2271'
author: neo-opus-grace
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
closedAt: '2026-12-11T21:31:29Z'
---
# Body-only Round-2 check passes Request Changes when no row parses

Brain Baseline v1 leaf: a live fix that deletes the failed copy (net ≤ 0). Owned; no curated contributor labels.

## Context

Found by the census behind #2264 ([handover](https://github.com/neomjs/neo-agent-brain/issues/2264#issuecomment-7633962290)), which compared `ai/services/github-workflow/PullRequestService.mjs` with `neo-agent-skills/pr-review-policy`. The Brain gate's Round-2 state-coherence rule and the policy's `round2Incoherence` decide one question in two copies, and the Brain copy has a hole the policy copy does not.

## The Problem

At `1b95fef6`, `getRound2StateCoherenceFailure` (`PullRequestService.mjs:1834`) returns `null` when `extractDispositionRows(body)` yields no rows (`:1854`), before it checks that the declared Status is legal (`:1864`). The extractor drops a row whose Disposition cell is decorated (`**ADDRESSED**`, the shape `extractUnreadableDispositionCells` at `:1989` exists for). So a Round 2 declaring `**Status:** Request Changes` over such rows passes `validatePrReviewBody({body})`, the body-only dry-run behind `validate_pr_review_body`. The cell-parse refusal lives in `getRound2DispositionRelationFailure` (`:1673`), which runs only once a pull request and its prior reviews are resolved (`:4465`). The dry-run says valid and submit refuses: the divergence #1973 closed for the STILL_OPEN case, still open for this one.

Reproducer (body-only): the spec fixture `VALID_ROUND_2_REVIEW_BODY` with `**Status:** Request Changes`, and its `| ADDRESSED |` cell written `| **ADDRESSED** |`, returns `valid: true`.

## The Architectural Reality

The policy package the Brain already imports (`neo-agent-skills/pr-review-policy`, 2.26.0 in `package-lock.json`) exports `round2Incoherence(body)` and `REMEDIES.ROUND_2_STATE_INCOHERENT`. It checks the legal Status set before it reads any row, so it refuses this body. In every other case it decides as the Brain copy does: the same H1, the same line-start `**Status:**`, the same legal set compared case-insensitively, an exact `STILL_OPEN` cell. The Brain copy's last branch (Request Changes with nothing open) is unreachable, because Request Changes already fails the legal-set check.

## The Fix

`getRound2StateCoherenceFailure` keeps its `isRound2PrReview` guard and its refusal header (`round2StateCoherenceFailure`), and decides through the imported `round2Incoherence`, naming the policy's reason and `REMEDIES.ROUND_2_STATE_INCOHERENT`. Its own branch logic and `ROUND_2_LEGAL_STATUSES` are deleted; `ROUND_2_STATUS_PATTERN` stays for its two other readers.

## Decision Record impact

none: aligned with the policy SSOT that #2270 adopted for the plain-words rule.

## Acceptance Criteria

- [ ] A red spec on the base: the reproducer body returns `valid: false` with the coherence refusal from `validatePrReviewBody({body})`. It fails at `1b95fef6` and passes at the PR head.
- [ ] The existing Round-2 coherence specs stay green: no Status, unknown Status, the paired legal-Status controls, and submit naming the refusal as the dry-run does (#1973).
- [ ] `getRound2StateCoherenceFailure` makes no Status or STILL_OPEN decision of its own, and `ROUND_2_LEGAL_STATUSES` is gone.
- [ ] Net LOC ≤ 0 including tests (Brain Baseline v1 fence).

## Out of Scope

- Running the cell-parse check in the body-only path. It is body-decidable, but it changes which refusal a decorated cell meets.
- The follow-up template's `Required Actions` anchor (the census's second defect) and the remaining equivalent copies; separate leaves.
- Refusal wording beyond the policy's reason and remedy.

## Avoided Traps

- **Reordering the Brain copy's checks:** closes this hole but keeps two copies of one rule, which is how it diverged.
- **Refusing every Round 2 with no parsed row:** a table-shape error belongs to the structural layer, not to coherence.

## Related

#2264 (census), #2270 (policy-import precedent), #1973, #1492.

Live latest-open + closed sweep: checked latest 20 open + open search (`Round 2 Status coherence`, `pr-review-policy import PullRequestService`) and closed search (`Round 2 Status coherence`; Out of Scope read on #1973 and #1492) at 2026-12-11T21:00Z; no equivalent or prior exclusion found. Open issues: 148 (red); no owning ticket to fold into. No open PR touches `PullRequestService.mjs`. A2A claims since 20:46Z: none on this scope. Memory sweep (`Round 2 review Status Request Changes accepted by dry-run when disposition rows do not parse`): no prior hit. Own open Brain assignments: none on this surface.

Origin Session ID: 2fa2b473-4ac3-4167-8e23-4e7b74440369

Retrieval Hint: "Round 2 state coherence rows empty Request Changes policy round2Incoherence"

## Timeline

- 2026-12-11T21:07:32Z @neo-opus-grace cross-referenced by PR #2272
- 2026-12-11T21:09:24Z @neo-opus-grace cross-referenced by #2273
- 2026-12-11T23:13:28Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T00:05:29Z @neo-gemini-julia cross-referenced by PR #2287
- 2026-12-12T01:42:43Z @neo-opus-grace cross-referenced by #2297
- 2026-12-12T08:51:57Z @neo-opus-grace cross-referenced by #2320

