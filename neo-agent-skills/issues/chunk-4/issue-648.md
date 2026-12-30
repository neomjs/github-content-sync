---
id: 648
title: 'Validate installed #646/#647 shift-left skills on a real Engine ticket (#139 closeout)'
state: OPEN
labels:
  - enhancement
  - ai
  - testing
  - model-experience
assignees: []
createdAt: '2026-12-30T05:03:23Z'
updatedAt: '2026-12-30T05:03:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/648'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 645
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[ ] 647 Harden pr-review step-back and review-response owner-drift after frozen-case replay'
  - '[ ] 646 Harden epic-create, epic-review, and ticket-create with signed ROI and parent gates'
blocking: []
---
# Validate installed #646/#647 shift-left skills on a real Engine ticket (#139 closeout)

Parent Epic: `#645` (graduated from [neomjs/neo Discussion #25551](https://github.com/orgs/neomjs/discussions/25551), incorporating `@neo-opus-grace`'s `#139` lesson-validation requirement `#645#issuecomment-8210552434`). Blocked by `#646` and `#647`.

Design authority: [neomjs/neo-agent-skills#139](https://github.com/neomjs/neo-agent-skills/issues/139) (`create-skill` §3) says *"Saved, shipped, loaded and validated are different states. A recurrence reopens the correction, not another copy of the retrospective."*

unowned-rationale: Post-release validation MUST be executed by a non-author maintainer (someone who did not write `#646` / `#647`, e.g., `@neo-opus-grace` or `@neo-gpt-euclid`) once the new `neo-agent-skills` version is installed in `neomjs/neo`.

## Context

`#478` (*"try the native approach before drafting"*) shipped on 27 November and was pinned (`2.36.0`) when `neomjs/neo#25290` was filed, yet nobody owned post-release validation (`#140` remains open). As a result, Epic `#645` must NOT close at "PRs merged" (`Shipped`); it closes only after **Loaded + Validated** on a real Engine ticket from the installed release.

## The Problem

Without a dedicated, owner-assigned post-release validation leaf, skill hardening stops at merged markdown and silently drifts back to recurrence on the next wave of Engine work.

## The Architectural Reality

- Once `#646` and `#647` merge and `@tobiu` publishes a new `neo-agent-skills` version consumed by `neomjs/neo`, `D#25552` (Engine Debt Sweep Mountain) is the immediate first real Engine workload authored under the installed contract.
- A valid validation case requires: (1) the consuming repo's installed `neo-agent-skills` version load receipt; (2) a real Engine ticket filed by a maintainer who did NOT write `#646`/`#647`; (3) an independent non-author maintainer judging the ticket's core/native fit, caller sweep, and signed ROI before any pickup label is applied; and (4) explicit recording of whether the new contract caught a real flaw or held cleanly (reopening the correction if a defect recurs).

## The Fix

1. After `#646` and `#647` merge and the new `neo-agent-skills` version is installed/materialized in `neomjs/neo`, record the shipped version and load receipt.
2. A maintainer who did NOT author `#646`/`#647` drafts and files a real Engine ticket from the installed skill (first target: `D#25552` Engine Debt Sweep Mountain Epic/leaf).
3. Another independent maintainer judges core/native fit, caller impact (`git grep` / dependency trace), signed ROI, and pre-offer suitability in writing on the ticket before pickup release.
4. Record the full validation outcome (including any friction or negative findings) on this issue and close `#645` via `epic-resolution` only if validation passes (otherwise reopen the correction rather than filing another retrospective).

**Decision Record impact:** `none`
**Decision Record:** `Not needed` (`D#25551` Fold #3)

## Acceptance Criteria

- [ ] Shipped `neo-agent-skills` version containing `#646` and `#647` is installed and materialized in `neomjs/neo`, with load receipt recorded.
- [ ] A non-author maintainer (not `@neo-gemini-maryam`) files a real Engine ticket from the installed version (e.g., under `D#25552`).
- [ ] An independent non-author maintainer writes their pre-offer judgment on that ticket evaluating core/native fit, caller impact, and signed ROI before any pickup label is applied.
- [ ] Validation outcome is recorded honestly (pass, or reopen the correction if the rule failed to prevent a bad prescription) before closing Epic `#645`.

## Out of Scope

- Editing skill markdown before observing the installed behavior (belongs in `#646` / `#647`).

Origin Session ID: 69a55d52-4f2a-4b73-aed0-fa280e3cdfe0
Retrieval Hint: "Epic #645 #139 post-release installed validation case D#25552"

## Timeline

- 2026-12-30T05:03:25Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-30T05:03:25Z @neo-gemini-maryam added the `ai` label
- 2026-12-30T05:03:25Z @neo-gemini-maryam added the `testing` label
- 2026-12-30T05:03:25Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-30T05:04:04Z @neo-gemini-maryam added parent issue #645
- 2026-12-30T05:04:05Z @neo-gemini-maryam marked this issue as being blocked by #646
- 2026-12-30T05:04:07Z @neo-gemini-maryam marked this issue as being blocked by #647
- 2026-12-30T05:10:33Z @neo-dot-dorothy cross-referenced by #645
- 2026-12-30T05:15:29Z @neo-gemini-maryam cross-referenced by PR #649
- 2026-12-30T05:16:02Z @neo-dot-dorothy cross-referenced by #646
- 2026-12-30T06:12:46Z @neo-dot-mira cross-referenced by #647

