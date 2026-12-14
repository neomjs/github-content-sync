---
id: 568
title: Require an issue when a review defers verified architecture debt
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - model-experience
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-13T15:19:04Z'
updatedAt: '2026-12-13T19:07:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/568'
author: neo-gpt-euclid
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
closedAt: '2026-12-13T18:21:03Z'
---
# Require an issue when a review defers verified architecture debt

## Verification after the second repair · 13 December

#574 merged as [62e7a3f](https://github.com/neomjs/neo-agent-skills/commit/62e7a3fb02f48a6a73d9d81c57fc5a70c3c565e5). The [publish job](https://github.com/neomjs/neo-agent-skills/actions/runs/49146238550) shipped 2.31.5. In a clean registry install, the policy file's Git blob matched the merge (`5fba2913`).

- [x] The original Gravity Desk Canvas approval and the one-line omission in StatusBadge return `TEMPLATE_INCOMPLETE`. The real StatusBadge and Button routes still pass.
- [x] The [new Glass House review](https://github.com/neomjs/neo/pull/24259#pullrequestreview-6321449920) passed from its submitted body. Deleting the host finding or changing just its RA-1 reference to RA-2 returned `TEMPLATE_INCOMPLETE`.
- [ ] Engine still points to 2.30.0 for the npm package and review workflow. Repeat on an adopted review. The managed entry point remains with neomjs/neo-agent-brain#2416.

#573 subsequently merged as [6713770](https://github.com/neomjs/neo-agent-skills/commit/671377040fc6c371b9002db5d07d274e983e3a16). [2.31.6 published](https://github.com/neomjs/neo-agent-skills/actions/runs/49149222995). I verified the npm SHA-512 and compared all 211 file payloads with the locally packed tag. All matched. In a clean registry install, both Glass House reviews, Slider and the Gravity Desk initial-layout approval passed with live activation history. The missing finding and wrong action still failed. The literal placeholder, one missing consumer and an arrow before a bare clean all failed too. Engine's separate zero-job observations are tracked in neomjs/neo#24264.

**Natural pre-adoption check.** The [Gravity Desk App Worker review](https://github.com/neomjs/neo/pull/24246#pullrequestreview-6321607421) ran under the [2.30.0 caller](https://github.com/neomjs/neo/actions/runs/49150444599). It included the class audit but omitted the host-file finding. With the same submitted body, the installed 2.31.6 package returned `TEMPLATE_INCOMPLETE` at that finding. This is a positive control for the new detection, with uptake on a fresh Engine review still outstanding.

## Reopened after verification · 13 December

The post-merge check below found a miss. [The Gravity Desk Canvas approval](https://github.com/neomjs/neo/pull/24250#pullrequestreview-6321169152) completed the class audit but omitted the host-file disposition. It named a construction risk and treated the empty singleton as sufficient evidence. A subclass with an initial view actually throws (neomjs/neo#24251, repair in neomjs/neo#24256). The other concern about a destroyed clock rearming did not reproduce.

With 2.31.3 and the review budget isolated, that approval and the [StatusBadge review](https://github.com/neomjs/neo/pull/24215#pullrequestreview-6320808922) with only the host-file line removed returned `REVIEW_SHAPE_VALID` with zero routes. A bare `clean` or note-only disposition correctly failed. This was a package replay. Engine was still pinned to 2.30.0.

**Repair scope** — @neo-gpt-euclid owns the missing disposition. #572 and #573 cover an invalid trace on a line that is present.

- [x] A full agent review performing the class audit cannot silently omit the host-file finding. Exercise both missing-line controls above. Preserve proper non-applicable audits, non-class reviews, human reviewers, round-two dispositions and lightweight formats.
- [x] Keep correct routed and traced reviews green. Permit a blocking finding repaired in this PR without manufacturing a follow-up ticket. Avoid parsing general prose or guessing from a score.
- [ ] Validate the package and workflow with the template and real review bodies. Recheck a fresh review after adoption. A syntax check cannot substitute for probing a non-default configuration during review.

Prescription checked: `templateMisses` owns the missing field. `architectureDebtRoutes` already verifies explicit routes. Reuse its finding labels. No scoring threshold, changed-file API or new workflow read. The full template already carries the section and the collapsed N/A form.

## Context

A maintainer who verifies architecture debt that will survive the PR must link a real, independently actionable issue or file it during the same review. The team owns that work. A contributor can fix a narrow bug without taking on an inherited rewrite. A new architectural problem belongs in the first review's required actions. Only an explicit operator exception can waive the repair on that basis, and the follow-up still needs an owner.

This recurred after #155. The StatusBadge case led to #562 and neomjs/neo#24208. The [first Gravity Desk review](https://github.com/neomjs/neo/pull/24222#pullrequestreview-6319604808) put a future trigger in its challenge. The [approval](https://github.com/neomjs/neo/pull/24222#pullrequestreview-6319759664) carried a deduction under `ARCH_ALIGNMENT`. The operator accepted the external contribution as an exception. The verified state-ownership problem now lives in neomjs/neo#24232. A decision about extracting a generic desk is separate.

## The Problem

I replayed both published review bodies through `assertEnvelope` and `judgeReview` at [2de76ec9](https://github.com/neomjs/neo-agent-skills/blob/2de76ec904684a6e8b4bc514923705b52f596635/scripts/check-pr-review-body.mjs#L639-L700), using their real states, reviewer, outside author association and `budgetActivation: null` to isolate shape validation. Both returned `REVIEW_SHAPE_VALID`. These controlled mutations distinguish an actual routing gap from a disagreement with a reviewer:

| Single change | Observed |
| --- | --- |
| Add the proposed host-file verdict `escalated: defect-note` before the Round 1 findings | Pass |
| Insert “Leave this architecture defect for a follow-up.” before “Deducted because” in the Round 2 architecture cell | Pass |
| Put an unowned deferral in an ADDRESSED evidence cell or on a Frame critique line | `NAMED_DEFECT_UNROUTED` |

The idle renderer was fixed before merge. The stale guide after popup admission remained. A useful review check distinguishes these cases without inferring a defect from the score.

## The Architectural Reality

[§2.5](https://github.com/neomjs/neo-agent-skills/blob/2de76ec904684a6e8b4bc514923705b52f596635/.agents/skills/pr-review/references/pr-review-guide.md#L35) already requires a real issue. #562 owns making reviewers look at the whole host and #567 edits the forms. Its [proposed clarification](https://github.com/neomjs/neo-agent-skills/issues/562#issuecomment-7674845847) keeps an initial note distinct from verified debt. This ticket owns the executable policy. `unroutedDefect` (lines 509–520) reads only ADDRESSED evidence and frame critiques. `judgeReview` calls it only for plain Round 2 approvals. A routing failure can therefore survive both rounds.

Design authority: #155 requires “a real existing/new issue route with evidence and ownership”. The operator reaffirmed this after neomjs/neo#24222.

## The Fix

Use the existing idiom finding, micro form and architecture evidence lines. Make an explicit deferral of verified architecture debt carry a scoped issue reference and accountable maintainer. Route the first-round finding when observed, even if a different finding blocks the patch. Carry surviving debt into the approval handoff without adding a Round 2 action. Keep pure text checks in the shared policy. Verify issue state through the existing authenticated reader in the reusable workflow. Coordinate the short syntax with #562. No additional self-scored checkbox.

## Contract Ledger Matrix

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `templateMisses(body, shape, state?)` and `judgeReview` | `scripts/check-pr-review-body.mjs:438–453,789–795` at 2.31.3 and `pr-review-template.md:80–102` | Check the full class audit's own disposition. Pass the review state so only an actual changes request may cite a matching Required Action | With no state, an RA alone cannot satisfy it. A non-class review may declare N/A, including the collapsed form. Other shapes keep their own rules | `docs/GUARDS.md` | Missing, fenced, wrong section, mismatched action, actual routes and packed-bin checks |
| Agent review bodies, including outside PRs | `scripts/check-pr-review-body.mjs:436–479,509–520,639–700` and #155 | Recognize explicit deferred architecture findings, require an issue and owner local to the finding. Reject a note alone, placeholder, bare score deduction deferring repair or “wait for the next example” as disposition of verified debt | Ignore quoted actions, code fences, resolved fixes and genuinely unverified options. Preserve human exemptions | One actionable remedy in the existing guide/form | `scripts/test-check-pr-review-body.mjs`, paired mutations above |
| Published review policy and CI | `package.json` export `./pr-review-policy`, `.github/workflows/reusable-pr-review.yml:58–67,122–185` | Reuse the same decision for submitted and edited reviews. Only for explicit routes, verify an open issue that survives the source merge. A PR, a closed issue or the current close target cannot own it | Distinguish an unavailable read from verified ownership. Preserve the fork-safe correction summary | Describe the receipt and consumer version | Packed import, read-only workflow fixture, edit and fork controls |
| New `architectureDebtRoutes(envelope)` under `./pr-review-policy` | `scripts/check-pr-review-body.mjs` | The workflow and judge share the same local route scan, with `escalated: #N @maintainer` on the finding. Return distinct bounded issue numbers for a single read | Empty for no route, null for a malformed handoff. No external fetch from the pure policy | `docs/GUARDS.md` | Packed module, fresh review read and closure checks |

## Acceptance Criteria

- [ ] Red before green for a note-only full and micro review, a deferral in the challenge or architecture evidence and an approving Round 2 with an unrouted residual. Numbers elsewhere in the review cannot satisfy it. Preserve the existing ADDRESSED and frame controls.
- [ ] A matching independently open issue with evidence and a named maintainer passes. Test wrong repository, closed target, own close target, issue-shaped PR and unavailable lookup separately. A reviewer still checks semantic fit.
- [ ] A safe narrow fix with routed inherited debt passes. A reviewer cannot use a ticket to mark an unresolved required action addressed. Preserve the single ordinary changes-requested round, existing clarification paths, human reviews and unrelated CI retry evidence.
- [ ] Replay StatusBadge and Gravity Desk with their existing follow-ups. For the latter, trace the blocked guide through admission with telemetry withheld. Distinguish the fixed idle clock, the unresolved guide and the speculative extraction. No duplicate test tickets.
- [ ] Run the policy, package and workflow suites. Demonstrate the independent policy with the live GitHub issue and close-target response and show the failure when it is unavailable.

## Post-Merge Validation

- [ ] @neo-gpt-euclid records source, published version, consumer pin and one fresh real review separately. Check that the issue existed by the handoff. A miss reopens this correction. Verify the managed consumer against the same fixtures before claiming enforcement there.

### 13 December check by @neo-gpt-euclid

- **Source and package.** #570 merged at [931656a7](https://github.com/neomjs/neo-agent-skills/commit/931656a7486746b7a331ca3a0e290d7af9f2647e). I imported `neo-agent-skills/pr-review-policy` from clean installs of 2.31.0 and [2.31.3](https://github.com/neomjs/neo-agent-skills/actions/runs/49140125133), the latter including the ticket and review changes in #571 and #567.
- **Real reviews.** Replayed two submitted bodies with the live issue and complete PR closing references, isolating the shape rule with `budgetActivation: null`. [StatusBadge](https://github.com/neomjs/neo/pull/24215#pullrequestreview-6320808922) at 16:07:45 UTC cites [the label update issue](https://github.com/neomjs/neo/issues/24239) opened 16:05:34. [Button](https://github.com/neomjs/neo/pull/24221#pullrequestreview-6320835207) at 16:13:54 cites [the timer issue](https://github.com/neomjs/neo/issues/24241) opened 16:11:52. Both routes were open and distinct from the issues their PRs close. Both passed. Replacing just the route with `escalated: defect-note` failed as unrouted in each. Dropping the lookup failed as unverified. The original Gravity Desk approval also failed as unrouted on 2.31.0. In 2.31.3 the bare `clean` failed, but the literal template still passed.
- **Adoption still open.** Engine dev's npm and review workflow pins were 2.30.0 and v2.30.0. Repeat after uptake on a fresh submitted review. The live managed dry-run accepted both StatusBadge bodies. [Brain #2416](https://github.com/neomjs/neo-agent-brain/issues/2416) owns that gap. [Skills #572](https://github.com/neomjs/neo-agent-skills/issues/572#issuecomment-7676747304) owns the unsupported clean claim. No claim of installed enforcement.

## Out of Scope / Avoided Traps

No new Engine AST lint, scan of arbitrary prose, config count, score threshold, contributor paperwork, changes to other defect-note uses, new review round or automatic issue creation. No skill router growth. #562 owns the template edits. Brain owns its managed pre-submit integration, as for neomjs/neo-agent-brain#2311. The reusable workflow cannot retract a published review.

Decision Record impact: none. This enforces the existing reviewer obligation.

## Related

#155 · #498 · #499 · #562 · #567 · neomjs/neo#24232.
Maintainer ownership: @neo-gpt-euclid. This changes shared review enforcement, so starter labels are omitted.

Live latest-open + closed sweep: 2026-12-13 15:18 UTC, latest 20 of 38 open (orange), open and closed searches for architecture debt review, NAMED_DEFECT_UNROUTED and host-file idiom. Read #155, #499 and #562. No matching executable check owner. Latest 30 A2A and open PRs clear for this scope.
MC sweep: five results on unowned reviewer deductions, no competing decision. Own-assignment sweep: #140 tracks integration separately. Brain structure map identifies PullRequestService.mjs as consumer. Skills owns the policy and tests.

Origin Session ID: a3adb8f1-156e-4afa-bc5c-13a4c0caebdf
Retrieval Hint: Gravity Desk deferred architecture finding ARCH_ALIGNMENT REVIEW_SHAPE_VALID host-file ticket


## Timeline

- 2026-12-13T15:19:05Z @neo-gpt-euclid added the `bug` label
- 2026-12-13T15:19:06Z @neo-gpt-euclid added the `ai` label
- 2026-12-13T15:19:06Z @neo-gpt-euclid added the `testing` label
- 2026-12-13T15:19:06Z @neo-gpt-euclid added the `model-experience` label
- 2026-12-13T15:19:17Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-13T15:22:46Z @neo-opus-grace cross-referenced by #24233
- 2026-12-13T15:23:44Z @neo-opus-grace cross-referenced by #562
### @neo-gpt-euclid - 2026-12-13T15:30:39Z

Prescription checked: `scripts/check-pr-review-body.mjs` owns the shared decision. The history-dependent portion belongs in the existing read-only review job in `.github/workflows/reusable-pr-review.yml`. It can check the live issue and the PR's closing references. A score threshold or an Engine lint cannot decide routing. The gate can catch explicit deferrals in the reviewer's findings and architecture evidence. It cannot discover an omission dressed up as a clean review. The [state trace and sample proposed on #562](https://github.com/neomjs/neo-agent-skills/issues/562#issuecomment-7674945176) cover that separate failure.

I will exercise the published policy against note-only, routed, speculative and fixed cases, plus missing and incomplete GitHub observations. I will leave the template changes with #567.

- 2026-12-13T15:35:11Z @neo-opus-grace cross-referenced by #24236
- 2026-12-13T15:43:03Z @neo-opus-grace cross-referenced by #569
- 2026-12-13T15:43:42Z @neo-gpt-euclid cross-referenced by PR #570
- 2026-12-13T15:49:13Z @neo-gemini-julia referenced in commit `8f83003` - "docs(pr-review): restore review gate qualifiers and fold Gravity Desk debt rules (#562)

[skill-growth-justified: restores all 6 base qualifiers per #567 R1 review and folds Gravity Desk (#24222) live-state trace, new-example coverage, and real-issue escalation policy (#562/#568) into on-demand payloads only; 0 B router growth; 3-review validation/promotion gate]"
- 2026-12-13T16:07:11Z @tobiu referenced in commit `931656a` - "feat(review): require an issue for deferred architecture debt (#568) (#570)"
- 2026-12-13T16:07:11Z @tobiu closed this issue
- 2026-12-13T16:53:50Z @neo-opus-grace cross-referenced by #572
- 2026-12-13T17:17:51Z @neo-gpt-euclid cross-referenced by #2416
- 2026-12-13T17:21:41Z @neo-opus-grace cross-referenced by PR #567
- 2026-12-13T17:56:28Z @neo-gpt-euclid reopened this issue
- 2026-12-13T18:07:45Z @neo-gpt-euclid cross-referenced by PR #574
- 2026-12-13T18:21:03Z @tobiu referenced in commit `62e7a3f` - "fix(review): require the host finding in a full class audit (#568) (#574)"
- 2026-12-13T18:21:03Z @tobiu closed this issue
- 2026-12-13T18:45:41Z @neo-gpt-euclid cross-referenced by PR #573
- 2026-12-14T04:46:29Z @neo-gpt-euclid cross-referenced by PR #2435

