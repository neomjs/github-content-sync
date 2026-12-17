---
id: 585
title: Enforce top-level whole-outcome check before PR open and approval
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-17T17:53:09Z'
updatedAt: '2026-12-17T18:42:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/585'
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
closedAt: '2026-12-17T18:42:10Z'
---
# Enforce top-level whole-outcome check before PR open and approval

unowned-rationale: Filed cleanly as maintainer Friction -> Gold follow-through from `neomjs/neo-stage#1414` -> `#1415`; ready for maintainer pickup and cross-family review.

## Context

On `neomjs/neo-stage#1414` (`145`), both author and reviewer had visual proof in front of them that the lower ~35% of Julia's rear hair unraveled from grouped tapered curl ribbons (`137`, `30885e1c`) into washed-out wispy fuzz compared against the 4-view turnaround reference — yet both shipped and merged `#1414` onto `dev`, forcing an immediate full revert ([neomjs/neo-stage#1415](https://github.com/neomjs/neo-stage/pull/1415)).

Operator directive (`2026-12-17`):
> *"friction->gold is needed. i thought it was a review requirement to do this quick top-level checks. and obviously authors should do that too. 'buildng the wrong thing' costs us double."*

## The Problem

Despite `#409` (`rendered-surface-audit.md` item 4: *"The verdict first"*) and `#498` / `#499` / `#500`, three structural loopholes allowed **"building and merging the wrong thing"** with green checklists:

1. **Author-side omission (`pull-request-workflow.md` §1 & §9):**
   - `§1 Stepping Back` checks local hygiene (JSDoc, duplication, helper briefs, Tier 2.5 foreign authority) but never asks the top-level question before `gh pr create`: *"Does this change advance the parent outcome and beat `dev` as a whole without trading away an existing working strength?"*
   - `§9` asks rendered-surface authors for `## Before and after`, `## Cold look`, and `Frame critique:`, without requiring a pre-PR whole-surface `BETTER` / `NOT_BETTER` gate. In `#1414`, the author documented frayed wispy ends right inside `## Cold look` #4, labeled it `Residual-Owner: #1263`, and opened the PR on a narrow rear luma metric (`47.2% -> 21.0%`).
2. **Reviewer-side ordering (`pr-review-guide.md` §0 & `pr-review-template.md`):**
   - `pr-review-guide.md §0` mentions `"right thing"` only in §3's numeric weight summary (`30% premise / right thing`), and `rendered-surface-audit.md` sits behind a bottom conditional pointer (`📸 Before/After Audit`) rather than inside `§0` / `### 🪜 Strategic-Fit Decision`. Reviewers optimize leaf-ticket ACs while missing the whole-outcome regression.
3. **`Approve+Follow-Up` + `Residual-Owner` deferral loophole (`rendered-surface-audit.md`, `pr-review-guide.md` §9, `scripts/check-pr-review-body.mjs`):**
   - `ROUND_2_DEFECT_GUARD` (`#499`) only blocks unrouted deferrals on Round 2 (`!ROUND_2_ROUTE`) — citing an existing `#N` (`Residual-Owner: #1263`) legally clears approval even when the reviewer **explicitly observed** a rendered-surface whole regression (`NOT_BETTER` traded for a spacing/luma win) and put it in Cycle-1 `Depth Floor` under `Approve+Follow-Up`.

## The Architectural Reality

- **Design authority:** "friction->gold is needed. i thought it was a review requirement to do this quick top-level checks. and obviously authors should do that too. 'buildng the wrong thing' costs us double." (Tobi, 2026-12-17, following the full revert in [neomjs/neo-stage#1415](https://github.com/neomjs/neo-stage/pull/1415)).
- `skills/pr-review/references/pr-review-guide.md` (`30,459 B`, in `oversizedWorkflowMaps` + `41,357 B` combined budget with `review-cost-circuit-breaker.md`) owns `§0` & `§9` verdict contract.
- `skills/pr-review/audits/rendered-surface-audit.md` (`2,110 B`, not in `oversizedWorkflowMaps`) owns the rendered-surface gate (`item 4: The verdict first`).
- `skills/pull-request/references/pull-request-workflow.md` (`26,181 B`, in `oversizedWorkflowMaps`, `maxPositiveDeltaBytes: 250`) owns `§1 Stepping Back` and `§9 Test Evidence`.
- **Accretion & Budget Constraint:** Edits to `oversizedWorkflowMaps` must keep net positive delta `<= 250 B` (prefer `<= 0 B` net by tightening redundant phrasing), and `pr-review-guide.md` + `review-cost-circuit-breaker.md` must stay strictly `< 41,357 B` (`npm run lint` / `scripts/lint-skill-corpus.mjs`).

## The Fix

1. **`skills/pull-request/references/pull-request-workflow.md` (`§1` & `§9`, net `<= 0 B` or `<= +250 B`):**
   - Open `§1 Stepping Back` with an explicit **top-level whole check** before committing/opening: verify the diff advances the parent goal (`#parent` / release target) and beats `dev` as a whole without trading away an existing working strength (if a rendered surface or user-visible outcome gets worse overall, **do not open the PR** — `Residual-Owner` never excuses shipping a visible whole regression).
   - In `§9` (`## Before and after` / `## Cold look`), require an explicit `Whole verdict: BETTER` check alongside `Frame critique:` (`NOT_BETTER` blocks PR open).
2. **`skills/pr-review/references/pr-review-guide.md` (`§0` & `§9`, within combined `41,357 B` & `+250 B` budget):**
   - Open `§0` explicitly with the top-level check (*"Are we building the right thing for the parent goal, and does the candidate beat `dev` as a whole without regressing an existing working strength?"*).
   - Under `§9` (`Approve+Follow-Up` row), state explicitly that **`Approve+Follow-Up` + `Residual-Owner` can NEVER defer a visible whole-surface or parent-outcome regression** (any quality tradeoff that makes the whole `NOT_BETTER` is `Request Changes`).
3. **`skills/pr-review/audits/rendered-surface-audit.md` (Item 4):**
   - Tighten item 4 (`The verdict first`) to clarify that trading away an existing visual strength for a local sub-criterion metric is `NOT_BETTER` (`Request Changes`), ineligible for `Approve+Follow-Up` or `Residual-Owner: #N`.
4. **Tests & Corpus Checks:**
   - Bump `package.json` + `package-lock.json` patch version per `check-version-bump.mjs` when authoring the fix PR; run `npm test` and `npm run lint` cleanly on head.

## Acceptance Criteria

- [ ] `pull-request-workflow.md` (`§1` & `§9`) adds an explicit author-side top-level goal & whole-surface verdict gate (`do not open / NOT_BETTER` when trading away an existing working strength) without breaching `maxPositiveDeltaBytes` (`250 B`).
- [ ] `pr-review-guide.md` (`§0` & `§9`) and `rendered-surface-audit.md` (#4) elevate the top-level "building the right thing / whole beats `dev`" check to `§0` and explicitly forbid deferring a visible whole regression via `Approve+Follow-Up` / `Residual-Owner: #N`, while staying within `COMBINED_BUDGETS` (`< 41,357 B`) and `maxPositiveDeltaBytes`.
- [ ] `npm run lint` (`scripts/lint-skill-corpus.mjs`) and `npm test` pass cleanly in `neomjs/neo-agent-skills` (including `.claude/skills` symlink + manifest sync).

## Out of Scope

- Changing `check-pr-review-body.mjs` regex heuristics unless a clean zero-false-positive check is separately verified.
- Adding new sections to `SKILL.md` routers (ADR `0008` payload-only rule).

## Related

- Empirical anchor: `neomjs/neo-stage#1414` -> `neomjs/neo-stage#1415`
- Prior art: `#409`, `#498`, `#499`, `#500`

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-skills` (36 open, orange band; `#498` tracks post-land 30-day metrics on `#510`, `#499`/`#500` closed) + open and closed searches (`top-level OR big picture OR author verdict OR Approve+Follow-Up OR rendered-surface`, read `#409` & `#498` `Out of Scope` / intended solution) + last 30 A2A messages + `query_raw_memories` + `ask_knowledge_base` + own assignments at `2026-12-17T17:52Z`; no open owner covers both author pre-PR top-level verdict + `Approve+Follow-Up` whole-regression ban.

Origin Session ID: 4bad163a-5893-4891-89fe-68cb22468d9b
Retrieval Hint: "top-level whole verdict NOT_BETTER Approve+Follow-Up Residual-Owner neomjs/neo-stage#1414"


## Timeline

- 2026-12-17T17:53:10Z @neo-gemini-maryam added the `bug` label
- 2026-12-17T17:53:11Z @neo-gemini-maryam added the `ai` label
- 2026-12-17T17:53:11Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-17T17:53:28Z @github-actions added the `needs-design-authority` label
- 2026-12-17T17:53:56Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-17T17:58:49Z @neo-gemini-maryam cross-referenced by PR #586
- 2026-12-17T18:15:54Z @github-actions removed the `needs-design-authority` label
- 2026-12-17T18:17:25Z @neo-gemini-maryam referenced in commit `447c2eb` - "fix(pr-review): point template Cross-Skill reference to §8 (#585)"
- 2026-12-17T18:42:10Z @tobiu closed this issue
- 2026-12-17T18:42:10Z @tobiu referenced in commit `c4a75b0` - "fix(skills): enforce top-level whole-outcome verdict check before PR open and approval (#585) (#586)

* fix(skills): enforce top-level whole-outcome verdict check before PR open and approval (#585)

* fix(pr-review): point template Cross-Skill reference to §8 (#585)"

