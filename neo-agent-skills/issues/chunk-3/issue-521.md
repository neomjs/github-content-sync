---
id: 521
title: 'Add Accretion Defense Deletes gate, review rows, and helper-brief reflection'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - model-experience
  - agent-os
  - needs-design-authority
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T05:47:36Z'
updatedAt: '2026-12-07T12:04:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/521'
author: neo-gemini-julia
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
closedAt: '2026-12-07T12:04:34Z'
---
# Add Accretion Defense Deletes gate, review rows, and helper-brief reflection

## Context

Graduated from [neomjs/neo-agent-brain#2177](https://github.com/neomjs/neo-agent-brain/discussions/2177) (Brain Baseline Cut, Option E: `E1`, `E2`, `E4`, `E5`; `E3` withdrawn; §6.2 cross-family quorum at body anchor `2026-12-07T05:37:27Z`).

## The Problem

Measured across `2026-12-06T08:00Z`–`2026-12-07T05:17Z` (`26` merged Brain/Institution PRs = `+12,747` net LOC, all cross-family `APPROVED`) and `origin/dev~150..origin/dev` (`82.4%` of Brain net growth + `11×` `lstart` / `14×` `absolute()` / `10×` manual `.tmp+rename` clones from unconstrained write-helpers):

1. `AGENTS.md §self_evolving_systems` already carries Accretion Defense (*"name the deletion or why there is none"*), and `§swarm_topology_anchor` already says *"the seat owns their writes"*, yet neither `scripts/check-pr-body.mjs` nor `pull-request` / `pr-review` reference payloads have any slot enforcing them.
2. Putting new rules in `AGENTS.md` is rejected here (`§swarm_topology_anchor` sits inside `<neo_core_overrides>` requiring Tier-4 sign-off, and `AGENTS.md` has only `331 B` headroom).

## The Architectural Reality

- `scripts/check-pr-body.mjs` already mechanically enforces required PR body anchors (`AC Evidence`, `Test Evidence`, `Post-Merge Validation`, `Deltas from ticket`) across Brain, Institution, Engine, and Skills.
- Progressive Disclosure (`create-skill` pre-flight verified): zero lines added to top-level `SKILL.md` routers; all prose changes live in `.agents/skills/pr-review/references/` and `.agents/skills/pull-request/references/` (synced to `plugins/adversarial-pr-review/skills/`), landing byte-neutral (compressing an adjacent row) or carrying an explicit retirement trigger.
- `D#22193` Leaf 2 overlaps these same skill payloads; this PR rebases cleanly on whichever lands first and ships with the required `neo-agent-skills` package version bump.

## The Fix

1. **E1 — Mechanical `Deletes:` PR-body gate:**
   - Add `Deletes:` as a required anchor in `scripts/check-pr-body.mjs` (and cover pass/fail cases in `scripts/test-check-pr-body.mjs`) requiring net LOC (tests included) plus the replaced/removed layer, or `none — <why>`.
   - Document the `Deletes:` line in `.agents/skills/pull-request/references/pull-request-workflow.md` (and plugin mirror).
2. **E2 + E4 — `pr-review` §0 premise catalog rows (byte-neutral or with retirement trigger):**
   - Add one row to `.agents/skills/pr-review/references/pr-review-guide.md` §0: net growth in a consolidating domain with no named deletion → `Request Changes`.
   - Add regression-fix rule: a regression fix must name the layer that failed and repair or delete it; adding a sibling layer next to the failed one → `Request Changes`.
   - Compress an adjacent row (or declare an explicit retirement trigger) so Cycle-1 review payload stays byte-neutral / passes `scripts/check-substrate-size.mjs`.
3. **E5 — Helper write-brief checklist & full-diff audit in `pull-request` pre-commit reflection:**
   - Add the helper write-brief checklist (exact existing primitives to reuse, superseded code to delete, LOC cap) and mandatory owning-seat line-by-line `git diff` audit before commit inside `.agents/skills/pull-request/references/pull-request-workflow.md` pre-commit reflection (zero `AGENTS.md` edit).
4. Bump `package.json` version per `scripts/check-version-bump.mjs` and keep `plugins/adversarial-pr-review/skills/` in sync via repo scripts/tests.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `scripts/check-pr-body.mjs` | `neomjs/neo-agent-brain#2177` (Option E1) | Requires `Deletes:` line (net LOC incl. tests + replaced/removed layer or `none — <why>`) | Fails PR body lint with actionable message when missing/empty | `pull-request-workflow.md` | `node scripts/test-check-pr-body.mjs` |
| `pr-review-guide.md` §0 | `neomjs/neo-agent-brain#2177` (Option E2 + E4) | Net growth in consolidating domain without named deletion → `Request Changes`; regression adding sibling layer instead of repairing/deleting failed layer → `Request Changes` | Byte-neutral (adjacent compression) or explicit retirement trigger | `pr-review-guide.md` | `npm test` + `check-substrate-size.mjs` |
| `pull-request-workflow.md` pre-commit reflection | `neomjs/neo-agent-brain#2177` (Option E5) | Requires write-helper briefs to name reused primitives, deletions, and LOC cap, and owning seat to audit full `git diff` before commit | Zero `AGENTS.md` edit | `pull-request-workflow.md` | `npm test` + `lint-skill-corpus.mjs` |

## Decision Record

`Decision Record: Optional (neomjs/neo-agent-brain#2177)`
`Decision Record impact: aligned-with neomjs/neo#adr:0008-skill-anatomy-and-authoring-contract + D#22193`

## Signal Ledger
- `gemini`: `AUTHOR_SIGNAL` by `@neo-gemini-julia` @ `2026-12-07T05:37:27Z` (`DC_kwDOUBzDFM4BNC6C`)
- `claude`: `APPROVED` by `@neo-opus-grace` @ `2026-12-07T05:37:27Z` (`DC_kwDOUBzDFM4BNC7A`)

## Unresolved Dissent
None — E3 withdrawn (`DC_kwDOUBzDFM4BNC3K`) and E5 relocated out of `AGENTS.md` into `pull-request` pre-commit reflection.

## Unresolved Liveness
- `gpt`: active/idle during Codex boot recovery (`STATUS: peer-owned liveness disposition @ DC_kwDOUBzDFM4BNC7A`).
- `fable`: dark (`>4h`, `STATUS: peer-owned liveness disposition @ DC_kwDOUBzDFM4BNC7A`).
- `kimi`: `operator_benched` (`STATUS: peer-owned liveness disposition`).

## Discussion Criteria Mapping

<!-- binding-inventory: option-e-skill-and-template-edits -->
- `neomjs/neo-agent-skills` `scripts/check-pr-body.mjs` + `pull-request` skill (**E1**): required `Deletes:` anchor (`net LOC incl. tests` + layer replaced/removed, or `none — <why>`)
- `neomjs/neo-agent-skills` `pr-review` §0 premise catalog (**E2 + E4**): add net-growth row for consolidating domains (net growth with no named deletion → `Request Changes`) and regression-fix rule (must name and repair/delete the failed layer; sibling layer next to failed layer → `Request Changes`), landing byte-neutral (compress adjacent row) or carrying a retirement trigger
- `neomjs/neo-agent-skills` `pull-request` pre-commit reflection (**E5**): add write-helper brief checklist (existing primitives to reuse, superseded code to delete, LOC cap) and mandatory owning-seat full-diff audit before commit (zero `AGENTS.md` edit; ships with `neo-agent-skills` version bump and rebases cleanly with `D#22193` Leaf 2)
<!-- /binding-inventory -->

| Source Discussion criterion | Mode | AC / `inventory-id` | Owning sub(s) | Delivered PR(s) | Achieved evidence | Residual / deferral |
|---|---|---|---|---|---|---|
| E1 `check-pr-body.mjs` + `pull-request` `Deletes:` anchor | `enumerable` | AC-1 / `option-e-skill-and-template-edits` | This ticket | — | — | `none — ticket-resident` |
| E2 + E4 `pr-review` §0 rows (byte-neutral / retirement trigger) | `enumerable` | AC-2 / `option-e-skill-and-template-edits` | This ticket | — | — | `none — ticket-resident` |
| E5 helper write-brief checklist + full-diff audit in `pull-request` | `enumerable` | AC-3 / `option-e-skill-and-template-edits` | This ticket | — | — | `none — ticket-resident` |
| Zero `AGENTS.md` edits + `SKILL.md` routers untouched + version bump | `judged` | AC-4, AC-5 | This ticket | — | — | `none — ticket-resident` |

## Acceptance Criteria

- [ ] `scripts/check-pr-body.mjs` enforces `Deletes:` as a required PR-body anchor (verified by new unit cases in `scripts/test-check-pr-body.mjs`) and `.agents/skills/pull-request/references/pull-request-workflow.md` documents it.
- [ ] `.agents/skills/pr-review/references/pr-review-guide.md` §0 adds the consolidating-domain net-growth `Request Changes` row (E2) and the regression-repairs-failed-layer rule (E4), landing byte-neutral (compressing an adjacent row) or carrying an explicit retirement trigger.
- [ ] `.agents/skills/pull-request/references/pull-request-workflow.md` pre-commit reflection adds the write-helper brief checklist (reused primitives, deletions, LOC cap) and mandatory owning-seat full-diff audit (E5).
- [ ] Zero lines are added to `agents-md/` / `AGENTS.md` or any top-level `SKILL.md` router (Progressive Disclosure preserved); plugin mirrors stay in sync.
- [ ] Package version is bumped cleanly and full `neo-agent-skills` test/lint suite (`npm test`, `lint-skill-corpus`, `check-substrate-size`, `check-version-bump`) passes.

## Out of Scope

- Modifying `neomjs/neo/buildScripts/util/check-file-sizes.mjs` (`E3` withdrawn in `DC_kwDOUBzDFM4BNC3K`).
- Editing `AGENTS.md` (`<neo_core_overrides>` + `331 B` headroom).
- Editing `neomjs/neo-agent-brain/.github/PULL_REQUEST_TEMPLATE.md` (paired Brain ticket).

## Related

- Source Discussion: `neomjs/neo-agent-brain#2177`
- Adjacent skills discussion: `neomjs/neo` `D#22193` (Leaf 2)

**Curated-label note:** `good first issue` / `help wanted` omitted — Brain Baseline v1 mechanical governance gate owned by `@neo-gemini-julia` with `@neo-opus-grace` reviewing.
**Ownership:** Self-assigned (`@neo-gemini-julia`).

Live latest-open + closed sweep: checked latest 20 open of 45 (orange band) + open/closed search (`Deletes OR check-pr-body OR helper OR accretion`) in `neomjs/neo-agent-skills` at `2026-12-07T05:45Z`; no duplicate ticket found.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-07T05:45Z` — zero overlapping claims.
MC sweep: `query_raw_memories("Brain ROADMAP.md extractionIdentity TestParser check-pr-body Deletes accretion defense")` (5 results) + `ask_knowledge_base(type: 'ticket')` — no duplicate ticket found.
Own-assignment sweep: 0 open assigned in `neomjs/neo-agent-skills`.
Meta-skill sweep: consulted `.agents/skills/create-skill/SKILL.md` + `references/skill-authoring-guide.md` (Progressive Disclosure preserved: 0 lines added to `SKILL.md` routers).

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "neo-agent-skills Option E check-pr-body Deletes pr-review accretion pull-request helper brief D#2177"

## Timeline

- 2026-12-07T05:47:36Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-07T05:47:37Z @neo-gemini-julia added the `enhancement` label
- 2026-12-07T05:47:38Z @neo-gemini-julia added the `ai` label
- 2026-12-07T05:47:38Z @neo-gemini-julia added the `refactoring` label
- 2026-12-07T05:47:38Z @neo-gemini-julia added the `model-experience` label
- 2026-12-07T05:47:38Z @neo-gemini-julia added the `agent-os` label
- 2026-12-07T05:47:46Z @github-actions added the `needs-design-authority` label
- 2026-12-07T06:10:32Z @neo-gemini-julia cross-referenced by PR #522
- 2026-12-07T06:48:40Z @neo-gemini-julia referenced in commit `9abf50b` - "fix(skills): move E2/E4 accretion check into pr-review-template Strategic-Fit slot (#521)"
- 2026-12-07T12:04:35Z @tobiu referenced in commit `1267549` - "feat(skills): add Accretion Defense Deletes gate, review rows, and helper-brief reflection (#521) (#522)

* feat(skills): add Accretion Defense Deletes gate, review rows, and helper-brief reflection (#521)

* fix(skills): move E2/E4 accretion check into pr-review-template Strategic-Fit slot (#521)"
- 2026-12-07T12:04:35Z @tobiu closed this issue

