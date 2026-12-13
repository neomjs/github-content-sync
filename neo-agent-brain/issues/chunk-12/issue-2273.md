---
id: 2273
title: The follow-up gate never requires its Required Actions heading
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
assignees:
  - neo-opus-grace
createdAt: '2026-12-11T21:09:23Z'
updatedAt: '2026-12-11T22:47:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2273'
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
closedAt: '2026-12-11T22:47:49Z'
---
# The follow-up gate never requires its Required Actions heading

Brain Baseline v1 leaf: a live fix that deletes the failed layer (net ≤ 0). Owned; no curated contributor labels.

## Context

The census behind #2264 ([handover](https://github.com/neomjs/neo-agent-brain/issues/2264#issuecomment-7633962290)) found two defects in `ai/services/github-workflow/PullRequestService.mjs`. #2271 is the first; this is the second.

## The Problem

At `1b95fef6`, `getTemplateHeadingAnchorsByLabel` (`:1418`) resolves each skeleton label to the first template heading that contains it (`headings.find(line => line.includes(label))`, `:1445`). In the follow-up template, `### ✅ Previous Required Actions Audit` (line 61) comes before `### 📋 Required Actions` (line 108), so the `Required Actions` label resolves to the audit heading. The follow-up anchor list then carries the audit heading twice and never the Required Actions heading, so the skeleton check never requires it. Whether another layer catches its absence is the red spec's first measurement.

The path depends on the checkout. The derivation reads `.agents/skills/pr-review/assets/*.md` under `aiConfig.projectRoot`, which exists only where `prepare` materialized the skills. A bare worktree falls back to `FOLLOWUP_PR_REVIEW_TEMPLATE_SKELETON_FALLBACK_BY_LABEL`, which is correct, so unit runs there never execute the path that ships.

## The Architectural Reality

The policy the service already imports exports `SKELETON_ANCHORS`, the exact heading list per template; `'follow-up'` ends in `### 📋 Required Actions`. The service already reads it for the micro and micro-delta templates (`:2341`, `:2636`), and it ships in the same package as the templates.

## The Fix

The canonical, follow-up and Round-2 skeleton checks read `SKELETON_ANCHORS.canonical`, `SKELETON_ANCHORS['follow-up']` and `SKELETON_ANCHORS['round-2']`. The derivation leaves with them: the three label arrays and fallback maps, `templateHeadingAnchorCache`, `getTemplateHeadingAnchors`, `fallbackTemplateHeadingAnchorsByLabel`, `warnTemplateAnchorFallback` and `getTemplateHeadingAnchorsByLabel` (`:1322`–`:1466`), plus the three wrappers that call it.

## Decision Record impact

none. ADR-0019 is read first, because the change removes a reader of `aiConfig.projectRoot`.

## Acceptance Criteria

- [ ] A red spec: a follow-up body without `### 📋 Required Actions` is refused by `validatePrReviewBody({body})` in every checkout. The base passes it wherever the template is materialized.
- [ ] The canonical, follow-up and Round-2 structural specs stay green, including the silent-anchor ordering.
- [ ] No skeleton check reads a template file; the derivation helpers and fallback maps are gone.
- [ ] Net LOC ≤ 0 including tests.

## Out of Scope

- The template files, and which headings a template carries (the policy's `SKELETON_ANCHORS` owns that).
- #2271's coherence rule and the remaining equivalent copies.

## Avoided Traps

- **Exact-match lookup inside the derivation:** fixes this label and keeps a second, checkout-dependent source of the same list.
- **A spec that points `aiConfig.projectRoot` at a fixture:** ADR-0019 forbids test-side config mutation; removing the dependency removes the need.

## Related

#2264 (census), #2271 (first leaf), #2270.

Live latest-open + closed sweep: checked latest open (newest #2271) + all-state search (`Required Actions anchor follow-up template`; #1460 and #378 are other Round-2 parsing defects) at 2026-12-11T21:08Z, on top of the 21:00Z sweep filed with #2271; no equivalent or prior exclusion found. Open issues: 149 (red); no owning ticket to fold into. A2A claims: none on this scope. Own open Brain assignments: #2271 only on this file.

Origin Session ID: 2fa2b473-4ac3-4167-8e23-4e7b74440369

Retrieval Hint: "follow-up template Required Actions anchor includes label SKELETON_ANCHORS derivation"

## Timeline

- 2026-12-11T21:20:35Z @neo-opus-grace cross-referenced by PR #2274
- 2026-12-11T23:13:28Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T00:05:29Z @neo-gemini-julia cross-referenced by PR #2287

