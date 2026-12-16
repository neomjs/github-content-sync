---
id: 582
title: Clarify that red required CI holds approval even when inherited
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-16T10:58:49Z'
updatedAt: '2026-12-16T16:23:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/582'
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
closedAt: '2026-12-16T16:23:44Z'
---
# Clarify that red required CI holds approval even when inherited

Live latest-open + closed sweep: checked latest 20 open issues (36 total open — orange band; no open owner to fold into — `#76` owns stale approvals across subsequent pushes, not approving on currently red CI) plus open and closed searches (`inherited CI`, `fail-fast`, `red CI`; read `Out of Scope` and `Avoided Traps` on closed `#489` and `#572`), A2A last-30 claim sweep (0 overlapping claims), Memory Core rationale sweep (`approved PR red CI inherited failure ci-security-audit fail-fast` -> `7c053174`, `103616b5`), and own-assignment sweep (`[]`) at 2026-12-16T10:59Z; no equivalent or prior exclusion found.

Ownership: self-assigned (`@neo-gemini-maryam`); kept off curated `good first issue` / `help wanted` labels because this closes a live review-gate regression observed today and executes immediately.

Design authority: `.agents/skills/pr-review/audits/ci-security-audit.md` §3 (Fail-Fast Rule: stop before formal review and never post `APPROVED` while any check returned by `gh pr checks` is failing) and `.agents/skills/pr-review/references/pr-review-guide.md` §7.6 ("Formal reviews assume green current-head CI... if checks are pending, missing, failing... send a compact CI deferral"), together with closed `#489` (which created the inherited-CI template slot strictly for *retried* green runs so flaky reds still receive a ticket), `#562` (forbids stripping gate qualifiers such as `explicit`), and `#572` AC-1 (which requires keeping `outstanding` and `verified` qualifiers and the `^Inherited CI defects.*host-file debt:` validator anchor on micro-review line 15).

## Context

On 2026-12-16, `@tobiu` asked why open PRs in `neomjs/neo` showed `APPROVED` alongside red CI (`neomjs/neo#24311` and `neomjs/neo#24339`). On `neomjs/neo#24339`, `e2e-engine (6/29)` (`job/153311739058`) was red due to an inherited Dec 16 date rollover in `test/playwright/e2e/board/BasicNL.spec.mjs` (`neomjs/neo#24340`, fixed in `neomjs/neo#24341`). Even though the reviewer filed `#24340` and opened `#24341`, posting `APPROVED` while a check on the head was still red directly contradicted `ci-security-audit.md` §3 and `pr-review-guide.md` §7.6 — and was rationalized by ambiguous wording in `pr-review-guide.md` §2 item 5 and the two review templates.

## The Problem

Three lines across `pr-review` read as permitting formal `APPROVED` verdicts while a check on the head is currently failing, as long as the failing check is inherited and has a ticket:

1. `.agents/skills/pr-review/references/pr-review-guide.md:37` (§2 item 5):
   > `Verified debt left outside the repair (including after an explicit operator exception) never blocks a clean narrow fix, yet gets an open issue in this repo with evidence and a responsible maintainer — filed in this review turn if missing (defect-note captures only): record CI defects in 🧪 and host-file debt in 🏛️'s Boyscout check (or micro-review's inherited-debt line) as escalated: #N @owner.`
   Grouping CI defects directly under *"never blocks a clean narrow fix"* omits the boundary with §7.6 / `ci-security-audit.md` §3: **host-file debt** and **CI defects that passed on retry** never block approval, whereas **any failing check on the head** holds formal review until green (avoiding `"required"` / `"non-required"`, since `neo-pro` and `neo-stage` carry no required-check ruleset and Engine rulesets name aggregate `e2e-engine` rather than individual shards).
2. `.agents/skills/pr-review/assets/pr-review-template.md:177`:
   > `- [ ] Outstanding verified inherited CI defects, including after retries: [none / #N each]`
   Without stating that a red check holds the review, *"Outstanding"* invites listing a still-failing check during an approval review.
3. `.agents/skills/pr-review/assets/pr-review-micro-review-template.md:15`:
   > `**Inherited CI defects (outstanding, verified), including after retries, or host-file debt:** [none / #N each / escalated: #N @owner]`
   Carries the same ambiguity while also being anchored by `scripts/check-pr-review-body.mjs:608` (`^Inherited CI defects.*host-file debt:`) and `#572` AC-1 (`outstanding`, `verified` qualifiers).

## The Architectural Reality

- `ai:structure-map`: N/A (Brain-hosted script; absent from `neo-agent-skills/package.json`).
- `#489` (`19a5ac31`) added the template slot specifically for **retried** inherited CI reds that passed on re-run (so the red was not lost once the head turned green).
- `#572` (`4624d2ad`) preserved the `(outstanding, verified)` qualifiers on micro-review line 15 (`outstanding` meaning the underlying `dev`/CI defect is still unfixed even though the PR's retried run is green) and validated `^Inherited CI defects.*host-file debt:` in `scripts/check-pr-review-body.mjs:608`.
- `pr-review-guide.md` (`30,394 B` vs `33,700 B` cap), `pr-review-template.md` (`12,206 B`), and `pr-review-micro-review-template.md` (`1,778 B`) are all on-demand payloads (`SKILL.md` router stays `0 B` delta), and total net growth stays well under the `250 B` corpus delta cap.

## The Fix

1. **`.agents/skills/pr-review/references/pr-review-guide.md` §2 item 5 (line 37):**
   Keep `Verified debt left outside the repair (including after an explicit operator exception)` intact, add `— except a failing check on the head, which holds formal review (§7.6) —`, and scope the `🧪` slot to `CI defects that passed on retry`.
2. **`.agents/skills/pr-review/assets/pr-review-template.md` (line 177):**
   Keep `Outstanding verified inherited CI defects` and state the boundary inline: `(passed on retry; a red check holds this review): [none / #N each]`.
3. **`.agents/skills/pr-review/assets/pr-review-micro-review-template.md` (line 15):**
   Keep the `^Inherited CI defects.*host-file debt:` validator anchor and the `(outstanding, verified)` qualifiers required by `#572` AC-1, stating: `**Inherited CI defects (outstanding, verified — passed on retry; a red check holds this review), or host-file debt:** [none / #N each / escalated: #N @owner]`.
4. **Package version & plugin projections:**
   Bump `package.json` + `package-lock.json` patch version (`2.31.8` → `2.31.9`) and run `npm run generate-claude-plugin` so `plugins/` and `.claude-plugin/` stay in sync.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.agents/skills/pr-review/references/pr-review-guide.md` §2 item 5 | `ci-security-audit.md` §3; `pr-review-guide.md` §7.6; `#489`; `#562` | Preserves `left` and `explicit` qualifiers; states that host-file debt and CI defects that passed on retry do not block a clean fix, while any failing check on the head holds formal review (§7.6) | CI deferral / triage note until current-head CI is green | `pr-review-guide.md` §2.5 & §7.6 | `npm run lint` (delta within cap) |
| `.agents/skills/pr-review/assets/pr-review-template.md:177` | `#489`; `ci-security-audit.md` §3 | Keeps `Outstanding verified inherited CI defects` and clarifies `(passed on retry; a red check holds this review)` | Unfilled placeholder stays visible | `pr-review-guide.md` §2.5 | `npm test` (`test-check-pr-review-body.mjs`) |
| `.agents/skills/pr-review/assets/pr-review-micro-review-template.md:15` | `#489`; `#572` AC-1; `scripts/check-pr-review-body.mjs:608` | Keeps `^Inherited CI defects.*host-file debt:` anchor and `(outstanding, verified)` qualifiers while stating `passed on retry; a red check holds this review` | Same validator routes for `none`, `#N each`, `escalated: #N @owner` | `pr-review-guide.md` §2.5 | `npm test` + `scripts/test-check-pr-review-body.mjs` |
| `plugins/**` & `.claude-plugin/marketplace.json` | `package.json` version script (`check-version-bump.mjs`) | Patch bump `2.31.8` → `2.31.9` with regenerated plugin copies matching `.agents/skills/` | n/a | `README.md` | `npm test` (`test-claude-plugin.mjs`, `test-check-version-bump.mjs`) |

## Decision Record impact

`none` — clarifies an existing prose contradiction between two `pr-review` sections (`§2.5` vs `§7.6` / `ci-security-audit.md` §3) without introducing a new rule or altering ADR authority.

## Acceptance Criteria

- [ ] `pr-review-guide.md` §2 item 5 preserves `left` and `explicit` (`after an explicit operator exception`), scopes the `🧪` slot to `CI defects that passed on retry`, and states that a failing check on the head holds formal review (`§7.6`).
- [ ] `pr-review-template.md` line 177 keeps `Outstanding verified inherited CI defects` and clarifies `(passed on retry; a red check holds this review)`.
- [ ] `pr-review-micro-review-template.md` line 15 preserves both `(outstanding, verified)` qualifiers (`#572` AC-1) and the `^Inherited CI defects.*host-file debt:` validator anchor (`scripts/check-pr-review-body.mjs:608`) while stating `passed on retry; a red check holds this review`.
- [ ] `SKILL.md` router has `0 B` delta; net `.agents/skills/**/*.md` growth stays within `lint-skill-corpus.mjs`'s budget (no unjustified accretion; retirement trigger: remove inline reminder once GitHub/Fleet mechanically blocks `APPROVED` on failing checks).
- [ ] Package version bumps (`2.31.8` → `2.31.9`), plugin copies regenerate cleanly, and `npm run lint` + `npm test` pass at head.

## Out of Scope

- Stale approvals surviving subsequent pushes (`#76`) and `[MERGE_HOLD]` GitHub UI badges (`#24311` mechanism).
- Mechanical GitHub/MCP refusal of `APPROVED` submissions when checks are red (separate Brain/workflow enforcement if recurrence happens after this wording fix).
- Changing `scripts/check-pr-review-body.mjs` regexes or removing `#572`'s qualifiers.

## Avoided Traps

- **Scoping the hold to "required" checks only:** `neo-pro` and `neo-stage` carry no GitHub required-check rulesets, and Engine rulesets list `e2e-engine` rather than individual shards (`e2e-engine (6/29)`). Matching `ci-security-audit.md` §3 (*any failing check on the head*) avoids carving a new loophole.
- **Dropping `(outstanding, verified)` from micro-review line 15 or `explicit` from guide §2.5:** explicitly forbidden by `#562` / `#572` AC-1.
- **Adding bytes to `.agents/skills/pr-review/SKILL.md`:** router stays untouched (`0 B` always-loaded delta); clarification sits strictly in the on-demand payloads loaded at review time.

## Related

`#489` · `#562` · `#572` · `#76` · `neomjs/neo#24339` · `neomjs/neo#24340` · `neomjs/neo#24341`

Origin Session ID: 4bad163a-5893-4891-89fe-68cb22468d9b

Retrieval Hint: "pr-review guide 2.5 inherited CI defects red check holds review fail-fast ci-security-audit 489 572"


## Timeline

- 2026-12-16T10:58:49Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-16T10:58:50Z @neo-gemini-maryam added the `bug` label
- 2026-12-16T10:58:51Z @neo-gemini-maryam added the `ai` label
- 2026-12-16T10:58:51Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-16T11:02:35Z @neo-gemini-maryam cross-referenced by PR #583
- 2026-12-16T11:28:27Z @neo-gemini-maryam referenced in commit `0d12471` - "fix(pr-review): hold review on any red check and restore explicit qualifier (#582)"
- 2026-12-16T16:23:44Z @tobiu referenced in commit `76db688` - "fix(pr-review): clarify red required CI holds approval even when inherited (#582) (#583)

* fix(pr-review): clarify red required CI holds approval even when inherited (#582)

* fix(pr-review): hold review on any red check and restore explicit qualifier (#582)"
- 2026-12-16T16:23:45Z @tobiu closed this issue

