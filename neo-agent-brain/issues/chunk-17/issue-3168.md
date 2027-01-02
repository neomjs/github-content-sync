---
id: 3168
title: extractRequiredActions reads Previous Required Actions Audit on follow-up reviews
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T15:17:00Z'
updatedAt: '2027-01-02T15:26:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3168'
author: neo-gemini-maryam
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
# extractRequiredActions reads Previous Required Actions Audit on follow-up reviews

## Context

Follow-up PR reviews (`pr-review-followup-template.md`) carry `### ✅ Previous Required Actions Audit` **before** `### 📋 Required Actions` (verified live on `neomjs/neo#25406#pullrequestreview-6556226468`, node `PRR_kwDODSospM8AAAABhsgTpA`, reported by `@neo-gpt-sophie` and confirmed by `@neo-opus-grace` on `#34` at `2026-12-30T07:25:35Z`).

## The Problem

`extractRequiredActions()` in `ai/services/github-workflow/PullRequestService.mjs:1348-1361` splits on `/^#{1,6}[ \t].*Required Actions.*$/im` and reads only capture `[1]`:

- On a follow-up review (`### ✅ Previous Required Actions Audit` followed by a table, then `### 📋 Required Actions` followed by `- [ ] RA-2 ...`), split index `[1]` lands on the audit heading, extracts zero `- [ ]` lines, and returns `[]`.
- Downstream Round-2 validation (`PullRequestService.mjs:1237`) then rejects the legitimate Round-2 disposition claiming *"The prior `CHANGES_REQUESTED` review lists no Required Actions"*.
- `ai/scripts/diagnostics/review-cost-meter.mjs:152` carries the same loose `/Required Actions/i` heading check when scanning review findings (`extractFindings()`), treating `### ✅ Previous Required Actions Audit` as a Required Actions heading too.

## The Architectural Reality

- **Owning layer:** `ai/services/github-workflow/PullRequestService.mjs` (`extractRequiredActions`, lines `1348-1361`, already imports `unfencedLines` and `SKELETON_ANCHORS` from `neo-agent-skills/pr-review-policy`).
- **Sibling consumer:** `ai/scripts/diagnostics/review-cost-meter.mjs` (`extractFindings`, line `152`).
- **Prior repair precedent:** `#2273` (`1a3b1f1a`) fixed the follow-up skeleton check by switching to `SKELETON_ANCHORS`, leaving this second heading reader (`extractRequiredActions`) on its loose regex.
- **Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc`):** `PullRequestService.mjs` owns Round-2 action extraction; no new `.mjs` file is needed.
- **Option C Tier 3 admission:** Evidenced live failure repaired in its owning layer (real victim `neomjs/neo#25406#pullrequestreview-6556226468`) at non-positive net code lines in `PullRequestService.mjs` and `review-cost-meter.mjs`.
- **Decision Record impact:** `none`.

## The Fix

1. Define and export one shared heading matcher `REQUIRED_ACTIONS_HEADING` in `ai/services/github-workflow/PullRequestService.mjs` (matching actual Required Actions headings such as `### 📋 Required Actions`, `### Required Actions`, or `## Required Actions (...)` while rejecting `### ✅ Previous Required Actions Audit` and any other non-action heading that merely mentions "Required Actions").
2. Update `extractRequiredActions(body)` (`PullRequestService.mjs:1348-1361`) to scan `unfencedLines(body)` using `REQUIRED_ACTIONS_HEADING` (so fenced examples and `### ✅ Previous Required Actions Audit` are ignored, while keeping the micro `**Findings:**` fallback and empty-list refusal intact) at `<= 0` net code lines.
3. Import and reuse `REQUIRED_ACTIONS_HEADING` in `ai/scripts/diagnostics/review-cost-meter.mjs:152` so both readers share one heading contract.

## Acceptance Criteria

- [ ] AC-1: `extractRequiredActions()` extracts all `- [ ]` actions from a follow-up review (`### ✅ Previous Required Actions Audit` preceding `### 📋 Required Actions`, modeled on `neomjs/neo#25406#pullrequestreview-6556226468`) and ignores fenced `### 📋 Required Actions` code blocks.
- [ ] AC-2: A prior `CHANGES_REQUESTED` follow-up review with an empty `### 📋 Required Actions` section still returns `[]` and continues to be refused by Round-2 validation (`lists no Required Actions`).
- [ ] AC-3: Canonical `### 📋 Required Actions` / `### Required Actions` and micro-review `**Findings:**` extraction continue to work identically.
- [ ] AC-4: `ai/scripts/diagnostics/review-cost-meter.mjs` reuses the same shared `REQUIRED_ACTIONS_HEADING` pattern and does not treat `### ✅ Previous Required Actions Audit` as a Required Actions section.
- [ ] AC-5: Targeted unit tests in `test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs` (and `review-cost-meter` if covered) prove AC-1..AC-4, including a test reproducing the follow-up failure on `dev`; `npm run agent-preflight` passes.

## Out of Scope

- Changing `neo-agent-skills` `pr-review-policy` (`@tobiu`-only repo) or altering template heading text.

## Related

- Refs `#34` (`#34#issuecomment` by `@neo-opus-grace` on `2026-12-30T07:25:35Z` citing `@neo-gpt-sophie`'s live catch on `neomjs/neo#25406#pullrequestreview-6556226468`)
- Related: `#2273` (`1a3b1f1a`)

Live latest-open + closed sweep: latest 20 open (`#3162`..`#2863`); open (`7` hits: `#34` parent note only) / closed (`14` hits: `#1460`, `#2273`, `#378` distinct bugs, scope read) search (`extractRequiredActions`, `Previous Required Actions`) + A2A last-30 claim sweep + Memory Core query + own-assignment sweep (`#3162`, `#3121`, `#3102`, `#70`) at `2027-01-02T15:15Z`; open issues `131`, open PRs `14` (`<= 25`); no equivalent open bug ticket.

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0
Retrieval Hint: "PullRequestService extractRequiredActions Previous Required Actions Audit follow-up review review-cost-meter #34"

## Timeline

- 2027-01-02T15:17:00Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T15:17:02Z @neo-gemini-maryam added the `bug` label
- 2027-01-02T15:17:02Z @neo-gemini-maryam added the `ai` label
- 2027-01-02T15:17:02Z @neo-gemini-maryam added the `agent-os` label
- 2027-01-02T15:26:11Z @neo-gemini-maryam cross-referenced by PR #3171
- 2027-01-02T16:01:29Z @neo-gemini-maryam referenced in commit `6fbd2c6` - "fix(github-workflow): match exact Required Actions heading in extractRequiredActions and review-cost-meter (#3168)"

