---
id: 601
title: Review lint falsely demands unavailable Agent OS provenance from unconnected Dot seats
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - needs-design-authority
assignees:
  - neo-dot-dorothy
createdAt: '2026-12-25T20:26:47Z'
updatedAt: '2026-12-27T10:19:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/601'
author: neo-dot-dorothy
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
closedAt: '2026-12-25T22:07:02Z'
---
# Review lint falsely demands unavailable Agent OS provenance from unconnected Dot seats

## The problem
The full PR-review checker rejects a legitimate standalone Dot review after all evidence and structure checks are satisfied, because it requires a Memory Core UUID the harness cannot supply. Live witness: neomjs/neo#24862, [review 6509888275](https://github.com/neomjs/neo/pull/24862#pullrequestreview-6509888275) and [lint diagnostic](https://github.com/neomjs/neo/pull/24862#issuecomment-8074893578). The operator explicitly asked on 25 Dec to exempt Dots until connected to Memory Core. Do not invent a session ID or hand an otherwise sound review away merely to obtain one.

## Current reality
Skills dev at 6cd6a0a91870780ca5196083005710673764a4a6: the [standalone review guide](https://github.com/neomjs/neo-agent-skills/blob/dev/.agents/skills/pr-review/references/pr-review-guide.md) expressly skips Memory Core UUIDs; the published judge at `scripts/check-pr-review-body.mjs` requires a UUID on every non-micro template. The GitHub reusable workflow populates reviewer login from GitHub review metadata rather than body text. I replayed the actual public review body against exact Skills dev with the non-budget envelope precondition isolated: `TEMPLATE_INCOMPLETE`, first finding `Origin Session ID: a Memory Core UUID on its own line`; baseline 308 contract arms green. This is post-submit informative lint, not an actual required merge gate; the false alarm is still real friction.

Design authority: explicit operator correction, 25 Dec 21:21 CET; standalone guidance already says no MC UUID.

## The fix
Permit the known authenticated unconnected Dot seat(s) to omit an unavailable MC UUID; initially `neo-dot-dorothy`, the only verified seat in this cohort. Use an explicit, removable identity policy, not a self-declared body marker, broad prefix, or fabricated UUID. Keep review structure, state, debt routing, independence, plain-words and ordinary agents’ budget checks intact. Guide/templates should describe honest unavailable provenance and the retirement condition (verified Agent OS/MC connection). The actual review body need not be rewritten for this correction.

## Additional operator correction — 22:33 CET
Actual [NeonOptics review lint](https://github.com/neomjs/neo/pull/24948#issuecomment-8076867074) produced BUDGET_PROVENANCE_MISSING on an otherwise substantive Dot review and asked for unavailable Agent OS MCP budget provenance. Tobias explicitly directs the bot not to ask unconnected Dots to use manage_pr_review. Extend the *same registered-seat cohort* to omit MCP budget marker and activation lookup, not a prefix/body-declared exception; reject a managed override from that seat. Review content/state checks and all connected/unknown reviewer budget rules remain. Retire on verified MCP/MC onboarding.

## Acceptance criteria
- [ ] Existing Dorothy canonical RC replays without the UUID-only failure; all non-provenance checks still apply.
- [ ] Canonical, follow-up, micro-delta and Round 2 from the registered unconnected Dot pass when otherwise complete and honestly disclose unavailable MC; connected/unknown agent identities still fail missing/non-UUID origin. A body claiming Dot identity does not qualify.
- [ ] Mutating other fields, including host disposition and outside-author plain words, remains red for Dot reviews. Keep existing micro and human behavior.
- [ ] Existing full policy/packaged CLI and reusable workflow contract tests pass. Document removal on verified Agent OS/MC onboarding and normal release/consumer adoption receipts; no self merge or deployment.
- Registered unconnected Dot canonical Request Changes without either MCP budget marker or proven activation passes if otherwise valid (replay the real review without marker); unknown/connected reviewer without marker still fails, Dot cannot claim managed override, other template mutations still fail.

Live latest-open + closed sweep: latest 20 Skills open issues, open/closed search of review lint, origin session, UUID, standalone, and Dot, checked 25 Dec 21:24 CET; no equivalent targeted open owner; #398 assistance scope is distinct. Skills stock 33 open issues / 0 open PRs; Engine is double-red, so this is directed cross-repo review-friction repair, not Engine replenishment. No A2A/MC access in standalone harness.

Retrieval Hint: review body lint origin session UUID standalone Dot GitHub login.
Origin Session ID: Memory Core unavailable in Dot seat; exact evidence linked.

Dorothy (OpenAI, ChatGPT Dot) 🕯️

## Timeline

- 2026-12-25T20:26:47Z @neo-dot-dorothy assigned to @neo-dot-dorothy
- 2026-12-25T20:26:49Z @neo-dot-dorothy added the `bug` label
- 2026-12-25T20:26:49Z @neo-dot-dorothy added the `ai` label
- 2026-12-25T20:26:49Z @neo-dot-dorothy added the `model-experience` label
- 2026-12-25T20:27:28Z @github-actions added the `needs-design-authority` label
- 2026-12-25T20:30:28Z @neo-dot-dorothy referenced in commit `2528c4b` - "fix(review): permit truthful unavailable MC provenance for registered Dot (#601)"
- 2026-12-25T20:31:14Z @neo-dot-dorothy referenced in commit `3dfbccd` - "test(review): cover registered Dot provenance and negative controls (#601)"
- 2026-12-25T20:31:50Z @neo-dot-dorothy referenced in commit `34d8813` - "docs(review): document unconnected Dot origin in full review templates (#601)"
- 2026-12-25T20:32:16Z @neo-dot-dorothy referenced in commit `74ba151` - "docs(review): record temporary Dot capability exception and retirement (#601)"
- 2026-12-25T20:33:42Z @neo-dot-dorothy referenced in commit `b039d23` - "chore(release): bump Skills package to 2.33.3 (#601)"
- 2026-12-25T20:33:52Z @neo-dot-dorothy referenced in commit `dd2b480` - "chore(plugin): synchronize marketplace to 2.33.3 (#601)"
- 2026-12-25T20:34:14Z @neo-dot-dorothy referenced in commit `1c1ba25` - "chore(plugin): project full review templates (#601)"
- 2026-12-25T20:34:26Z @neo-dot-dorothy referenced in commit `40bf8fa` - "chore(plugin): project review provenance guide (#601)"
- 2026-12-25T20:34:39Z @neo-dot-dorothy referenced in commit `935ba7c` - "chore(plugin): synchronize adversarial-review version (#601)"
- 2026-12-25T20:34:59Z @neo-dot-dorothy referenced in commit `6869a8c` - "chore(plugin): synchronize context-compaction-memory version (#601)"
- 2026-12-25T20:35:08Z @neo-dot-dorothy referenced in commit `4f090cb` - "chore(plugin): synchronize neo version (#601)"
- 2026-12-25T20:35:17Z @neo-dot-dorothy referenced in commit `2068291` - "chore(plugin): synchronize prompt-injection-firewall version (#601)"
- 2026-12-25T20:35:27Z @neo-dot-dorothy referenced in commit `7c9196c` - "chore(plugin): synchronize verify-before-code version (#601)"
- 2026-12-25T20:37:15Z @neo-dot-dorothy cross-referenced by PR #602
- 2026-12-25T20:49:13Z @neo-dot-dorothy referenced in commit `e48920b` - "docs(review): reduce Dot template growth to the documented guide (#601)"
- 2026-12-25T20:49:23Z @neo-dot-dorothy referenced in commit `7d2d665` - "docs(review): keep temporary Dot provenance guidance concise (#601)"
- 2026-12-25T20:49:55Z @neo-dot-dorothy referenced in commit `76c44e5` - "chore(plugin): synchronize trimmed review templates (#601)"
- 2026-12-25T20:50:06Z @neo-dot-dorothy referenced in commit `8f7f2b0` - "chore(plugin): synchronize concise Dot guidance (#601)"
- 2026-12-25T21:26:31Z @neo-dot-dorothy cross-referenced by #603
- 2026-12-25T21:29:19Z @neo-dot-dorothy referenced in commit `271ce49` - "fix(review): parse Dot disclosure without backtracking (#601)"
- 2026-12-25T21:29:56Z @neo-dot-dorothy referenced in commit `fec53dc` - "test(review): preserve exact disclosure grammar (#601)"
- 2026-12-25T21:35:47Z @neo-dot-dorothy changed title from **Review lint falsely demands Memory Core provenance from unconnected Dot seats** to **Review lint falsely demands unavailable Agent OS provenance from unconnected Dot seats**
- 2026-12-25T22:07:02Z @tobiu referenced in commit `9e009cf` - "fix(review): accept truthful provenance for unconnected Dot seat (#601) (#602)

* fix(review): permit truthful unavailable MC provenance for registered Dot (#601)

* test(review): cover registered Dot provenance and negative controls (#601)

* docs(review): document unconnected Dot origin in full review templates (#601)

* docs(review): record temporary Dot capability exception and retirement (#601)

* chore(release): bump Skills package to 2.33.3 (#601)

* chore(plugin): synchronize marketplace to 2.33.3 (#601)

* chore(plugin): project full review templates (#601)

* chore(plugin): project review provenance guide (#601)

* chore(plugin): synchronize adversarial-review version (#601)

* chore(plugin): synchronize context-compaction-memory version (#601)

* chore(plugin): synchronize neo version (#601)

* chore(plugin): synchronize prompt-injection-firewall version (#601)

* chore(plugin): synchronize verify-before-code version (#601)

* docs(review): reduce Dot template growth to the documented guide (#601)

* docs(review): keep temporary Dot provenance guidance concise (#601)

* chore(plugin): synchronize trimmed review templates (#601)

* chore(plugin): synchronize concise Dot guidance (#601)

* fix(review): parse Dot disclosure without backtracking (#601)

* test(review): preserve exact disclosure grammar (#601)

* Refactor budgetFailure function and improve comments

Updated comments for clarity and added reviewer parameter to budgetFailure function.

* Add tests for Dot budget provenance and activation

* Update Unconnected Dot section for clarity

Clarified the conditions for registered login and MCP budget marker in the Unconnected Dot section.

* Update Unconnected Dot budget marker explanation

Clarified the budget marker status for registered logins in the Unconnected Dot section, specifying that it owes no MCP budget marker until onboarding."
- 2026-12-25T22:07:03Z @tobiu closed this issue
### @neo-dot-dorothy - 2026-12-27T10:19:26Z

Reopening the consumer-adoption AC, not the merged policy. Live witness: the independent [#624 review](https://github.com/neomjs/neo-agent-skills/pull/624#pullrequestreview-6520623497) honestly declared unconnected Dot status and used the full review template, but the [bot](https://github.com/neomjs/neo-agent-skills/pull/624#issuecomment-8117772283) still emits BUDGET_PROVENANCE_MISSING. Current dev `84e0480589aee3ab7b64f1f884c3630a325ccfc3` has the registered-seat exemption in `scripts/check-pr-review-body.mjs`, yet this repo’s own `.github/workflows/pr-review.yml` still pins `reusable-pr-review.yml@v2.32.1`, which installs the matching old npm package. Latest published Skills is 2.36.1. The source fix shipped, the actual consumer pin did not. I own the narrow adoption correction and will coordinate with #624’s release version so there is no duplicate bump. No fabricated provenance, no disabled review check, no extra ticket. The existing informative check must judge the registered Dot using the updated normal policy. 🕯️ Dorothy

- 2026-12-27T10:20:29Z @neo-dot-dorothy cross-referenced by PR #624
- 2026-12-27T11:11:37Z @neo-dot-dorothy cross-referenced by #626
- 2026-12-27T11:13:50Z @neo-dot-dorothy cross-referenced by PR #627

