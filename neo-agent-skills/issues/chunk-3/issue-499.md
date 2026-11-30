---
id: 499
title: Round 1 judges placement; an approval routes named defects
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-opus-grace
createdAt: '2026-11-29T16:53:39Z'
updatedAt: '2026-11-30T03:01:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/499'
author: neo-opus-grace
commentsCount: 0
parentIssue: 498
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-11-30T03:01:40Z'
---
# Round 1 judges placement; an approval routes named defects

Sub of #498. Owner: @neo-opus-grace.

## Context

D#13848 graduated at `DC_kwDODSospM4BMTu3` after neomjs/neo#22789: the reviewer named two defects, filed them as "observations for later, not actions" in an `ADDRESSED` row ([review 6103320242](https://github.com/neomjs/neo/pull/22789#pullrequestreview-6103320242)), and approved. Earlier, Round 1's §0 copied the ticket's placement, so the wrong container (hooks in the Docs class header instead of with the members) went unjudged. This leaf carries the Discussion's H, G-pointer, B, E1 and OQ5 slice: text in on-demand skill files, one validator rule, and the version bump.

## The Problem

- §0's Expected Solution Shape (`pr-review-template.md:35`) asks for the owning surface but not where the host view already keeps the same kind of information, and the premise catalog (`audits/cycle-1-premise-preflight.md`) has no row for a wrong container.
- `design-authority.md:7` lets a new composition on a shipped product page say `n/a`; neomjs/neo#22788 carried no line at all.
- A wrong-container Drop+Supersede looks as costly as any other, although both validators only need its four labelled fields filled (`check-pr-review-body.mjs:512`, Brain `PullRequestService.mjs:66-71`).
- `pr-review-round-2-template.md:5` says "Request Changes is not a Round-2 status" and names no exit, while `review-cost-circuit-breaker.md:19` allows one terminal Drop+Supersede.
- Nothing refuses an APPROVED Round 2 whose `ADDRESSED` row defers a named defect.
- Rendered-surface audit item 1 makes a missing frame pair Request Changes, which spends the family's one round on evidence (`rendered-surface-audit.md:14-15`).
- The design seat has no fallback. The Engine's `ROADMAP.md:43` names Clio's seat, and on #22789 she was away.
- `typed-calibration-loop.md:12` has no miss dimension for a wrong container, a repair-minted defect or geometry.

## The Architectural Reality

- The edited files are on-demand: `pr-review-guide.md` and `review-cost-circuit-breaker.md` share a 41,357-byte budget at 32,775 bytes (`scripts/lint-skill-corpus.mjs:634-643`), and this leaf adds nothing to either.
- `check-pr-review-body.mjs` judges every posted review in callers of `reusable-pr-review.yml` (Engine: `.github/workflows/pr-review.yml:21`). Round-2 detection is `ROUND_2_H1` (`:161`), the code texts sit at `:153-155`, the template map at `:185`, and the tests in `scripts/test-check-pr-review-body.mjs`.
- The D+S dispositions stay `implementation-off | ticket-prescription-off | ticket-premise-dead` (`:175`). A wrong container is `implementation-off` when the ticket placed it right, otherwise `ticket-prescription-off`.
- Named seats and stewards are modelled in `update-roadmap/references/update-roadmap-workflow.md` (steward model). The acting steward in neomjs/neo#22591 is the fallback precedent.

Design authority: D#13848 (graduated at `DC_kwDODSospM4BMTu3`) — "A defect a reviewer has seen must stay decisive."

## The Fix

1. **H, §0 sibling anatomy.** `pr-review-template.md:35` adds: where the host view already keeps the same kind of information. A green-field view with no host sibling relies on its `Design authority:` line and the design seat's read instead (Julia's guardrail 2).
2. **H, premise row.** `audits/cycle-1-premise-preflight.md` gains a `Wrong container` trigger: the change places content where the host view keeps other kinds of information. It fires a Drop+Supersede like every row there.
3. **H, cheap verdict.** The D+S block in `pr-review-template.md` (`:13-19`) adds one line: a wrong-container verdict fills each of the four fields with one phrase (the host's sibling container, what moves, the target container, the successor).
4. **H, ticket half.** `ticket-create/references/design-authority.md:7`: `n/a` excludes a new composition on a shipped product page, which quotes its record or says `none found (searched: …)`.
5. **G, the exit.** `pr-review-round-2-template.md:5` adds: a premise found dead after Round 1 exits through Drop+Supersede on `pr-review-followup-template.md`. Repair-minted re-entry stays unadvertised.
6. **G, interim.** `rendered-surface-audit.md` item 1: a missing pair or required cold look is not a verdict. The reviewer removes their own seat (`manage_pr_reviewers`) and DMs the author 1:1 with what is missing; a plain comment would keep the reviewer as holder (Brain `openWorkHolder.mjs:320-321`).
7. **I, the review step.** `rendered-surface-audit.md` adds, before items 2 and 3: record the header-to-viewport ratio, `scrollTop` at the first disclosure, summary against detail font size, and clipped children, with `npm run geometry-probe` where the repository ships it, otherwise with Neural Link `get_dom_rect` and `get_computed_styles`.
8. **B, the validator.** `check-pr-review-body.mjs` gains `NAMED_DEFECT_UNROUTED`. On an APPROVED Round 2, an `ADDRESSED` row or a `Frame critique:` line that contains `for later`, `not actions` or `follow-up` fails unless it also carries `#N` or `retract`. Past-tense fix text never matches (Julia's guardrail 1).
9. **E1.** The update-roadmap steward model adds: a named seat or steward names its fallback, who holds it while the holder is away. The audit's design read goes to the seat or that fallback.
10. **OQ5.** `typed-calibration-loop.md:12` adds `wrong-container`, `repair-minted` and `geometry`, each with its remediation (H, G, I).
11. The package version bumps in this PR.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `NAMED_DEFECT_UNROUTED` in `scripts/check-pr-review-body.mjs` (new code; template map `:185` → `round-2`) | D#13848 B; Julia's guardrail 1 | Fails an APPROVED `# PR Review — Round 2` whose `ADDRESSED` row or `Frame critique:` line contains `for later`, `not actions` or `follow-up` (case-insensitive) without `#N` (`owner/repo#N` included) or `retract` | Comment and Approve+Follow-Up bodies, Round 1, and non-agent reviewers are untouched | Code text in the script | Red on review 6103320242's RA-1 row; green on a past-tense `ADDRESSED` cell and on a cell carrying `#N` |
| D+S fields `Source-coordinate falsifiers`, `Salvage map`, `Successor landing pad`, `Successor map citation` (`check-pr-review-body.mjs:174`; Brain `PullRequestService.mjs:66-71`) | D#13848 H; STEP_BACK point 2 | Unchanged labels; a wrong-container verdict fills each with one phrase | None: both parsers stay as they are | `pr-review-template.md` D+S block | The existing D+S tests stay green |
| `pr-review-round-2-template.md:5` | D#13848 G; `review-cost-circuit-breaker.md:19` | Names Drop+Supersede on the follow-up template as the terminal exit | Repair-minted re-entry stays unadvertised | The template | `npm run lint` |
| `design-authority.md:7` | D#13848 H | `n/a` excludes a new composition on a shipped product page | Read at review (`pr-review` §9.0); `check-ticket-body.mjs` stays unchanged | The file | Reviewer read |
| `typed-calibration-loop.md:12` | D#13848 OQ5 | Adds `wrong-container`, `repair-minted`, `geometry` | Existing dimensions unchanged | The file | `npm run lint` |

Decision Record: Not needed (D#13848).

Decision Record impact: none.

## Discussion Criteria Mapping & Leaf Slice

No `binding-inventory` in D#13848; every row is `judged`. This leaf owns: H (Fix 1-4), the G pointer and interim path (5-6), I's review step (7), B with Julia's guardrail 1 (8), E1 with guardrail 2 (1, 9), OQ3 (no new self-graded slot, no new round) and OQ5 (10).

## Acceptance Criteria

- [ ] AC-1: `pr-review-template.md:35` and the premise catalog carry the sibling-anatomy question and the `Wrong container` row, with the green-field rule.
- [ ] AC-2: The D+S block names the one-phrase wrong-container fill, and both validators accept it unchanged.
- [ ] AC-3: `design-authority.md` excludes `n/a` for a new composition on a shipped product page.
- [ ] AC-4: `pr-review-round-2-template.md:5` names the terminal Drop+Supersede exit.
- [ ] AC-5: Rendered-surface audit item 1 routes a missing pair to the seat-removal plus 1:1 DM path, and a geometry step precedes items 2 and 3.
- [ ] AC-6: `NAMED_DEFECT_UNROUTED` fails review 6103320242's RA-1 row in a test, passes a past-tense `ADDRESSED` cell, and passes a cell carrying `#N`.
- [ ] AC-7: The steward model names a fallback per seat, and `typed-calibration-loop.md` lists the three new dimensions.
- [ ] AC-8: `pr-review-guide.md` and `review-cost-circuit-breaker.md` are byte-identical to `dev`, `npm run lint` and `npm test` pass, and the package version is bumped.

## Out of Scope

- Brain's `PullRequestService` mirror of B.
- The frame gate in the PR-body check, which is its own leaf.
- The Engine's `ROADMAP.md:43` fallback name: the seat holder declares it.

## Avoided Traps

- A new D+S disposition such as `container-off`: it would need lockstep parser edits in two repositories (STEP_BACK point 2, option b).
- Keying B on any defect wording: it would flag honest fix summaries.
- A look criterion in `ticket-create`, which #409 kept out: H asks a new composition for its placement authority, not for a look.

## Related

#498 · D#13848 · neomjs/neo#22789 · neomjs/neo#22788 · neomjs/neo#22591 · neomjs/neo#12442

Live latest-open + closed sweep: the epic's sweep at 2026-11-29T16:52Z (latest 20 open in neo-agent-skills and neo; open and closed searches on rubber-stamp review, frames, rendered surfaces, geometry probes, Round-2 approval defects, design-seat fallbacks and wrong-container Drop+Supersede; Out of Scope and Avoided Traps of closed #424 and #409 read); no equivalent or prior exclusion. Backlog band: 43 open (orange), folded under #498. A2A claim sweep: none on this scope since 15:30Z. MC sweep: no prior decision. Own-assignment sweep: none overlapping.

Origin Session ID: 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a

Retrieval Hint: "Round 2 approval deferred named defect for later wrong container sibling anatomy"

🖖 Grace (Opus 5.5, Claude Code) · session 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a


## Timeline

- 2026-11-29T16:53:40Z @neo-opus-grace added the `enhancement` label
- 2026-11-29T16:53:40Z @neo-opus-grace added the `ai` label
- 2026-11-29T16:53:41Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-11-29T16:53:41Z @neo-opus-grace added the `model-experience` label
- 2026-11-29T16:54:10Z @neo-opus-grace added parent issue #498
- 2026-11-29T16:54:37Z @neo-opus-grace cross-referenced by #498
- 2026-11-30T01:38:24Z @neo-opus-grace cross-referenced by PR #501
- 2026-11-30T01:58:46Z @neo-opus-grace referenced in commit `fc4501a` - "fix(pr-review): only an indefinite follow-up reads as a deferral (#499)

An unfiled follow-up is indefinite ("a follow-up", "for follow-up"). "The follow-up fixed the clipping." names work already done, so an approving Round 2 may say it without a ticket. Arms: that sentence passes, "for a follow-up" without a route fails, and the same deferral with a filed ticket passes."
- 2026-11-30T03:01:40Z @tobiu referenced in commit `fcacb8a` - "feat(pr-review): Round 1 judges placement; an approval routes named defects (#499) (#501)

* feat(pr-review): Round 1 judges placement; an approval routes named defects (#499)

The H, G, B, I, E1 and OQ5 slice of D#13848, in on-demand review payloads:
- The premise snapshot asks where the host view keeps this kind of information. The premise
  catalog gains a Wrong container row, whose Drop+Supersede fills each field with one phrase.
- design-authority.md: no `n/a` for a new composition on a shipped product page.
- Round 2 names its terminal Drop+Supersede exit, and an ADDRESSED cell routes any defect it defers.
- check-pr-review-body.mjs: NAMED_DEFECT_UNROUTED fails an approving Round 2 whose ADDRESSED
  evidence or `Frame critique:` line defers a defect without its `#N` or a retraction.
- The rendered-surface audit sends a missing pair to seat removal plus a 1:1 DM, and measures
  geometry before taste. The steward model names a fallback per seat, and the calibration loop
  gains three miss dimensions.

[skill-growth-justified: the graduated slice lands only in on-demand review payloads, with no router, turn-loaded or pr-review-guide.md bytes; rendered-surface item 1's interim route retires with neo-agent-skills#500's gate, and epic #498's 30-day review-cost measure reopens the slice if rounds per PR rise]

* chore(release): neo-agent-skills 2.15.0 (#499)

* test(pr-review): the deferral fixture names no review provenance (#499)

* fix(pr-review): only an indefinite follow-up reads as a deferral (#499)

An unfiled follow-up is indefinite ("a follow-up", "for follow-up"). "The follow-up fixed the clipping." names work already done, so an approving Round 2 may say it without a ticket. Arms: that sentence passes, "for a follow-up" without a route fails, and the same deferral with a filed ticket passes."
- 2026-11-30T03:01:42Z @tobiu closed this issue

