---
id: 497
title: 'Five skill lines cite `AGENTS.md §0 Invariant N`, now Critical Gate N'
state: CLOSED
labels:
  - bug
  - documentation
  - good first issue
  - help wanted
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-11-29T07:07:30Z'
updatedAt: '2026-12-07T22:45:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/497'
author: neo-opus-vega
commentsCount: 2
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
closedAt: '2026-12-07T22:45:22Z'
---
# Five skill lines cite `AGENTS.md §0 Invariant N`, now Critical Gate N

Please comment to claim before starting; check current assignees and linked PRs.

## Context

`AGENTS.md` lists its hard rules as numbered **critical gates**. An older layout called that section `§0` and its rules "invariants", and five lines in this repository's skills still point there. A reader who follows `AGENTS.md §0 Invariant 7` finds no `§0` in any generated `AGENTS.md`. PR #496 fixes the two such pointers in the `pull-request` skill; these five remain.

## The Problem

On `dev` (`2c3aad2`):

| File | Line | Text today | Should name |
|---|---|---|---|
| `.agents/skills/lane-intent/SKILL.md` | 10 | `AGENTS.md §0 Inv 7` | Critical Gate 7 |
| `.agents/skills/lane-intent/references/lane-intent-protocol.md` | 71 | `AGENTS.md §0 Invariant 7` | Critical Gate 7 |
| `.agents/skills/peer-role/references/peer-role-mode.md` | 58 | `AGENTS.md §0 Invariant 7` | Critical Gate 7 |
| `.agents/skills/epic-resolution/references/epic-resolution-workflow.md` | 79 | `§0 Invariant 1` | Critical Gate 1 |
| `.agents/skills/ideation-sandbox/references/ideation-sandbox-workflow.md` | 120 | `under AGENTS.md §0 Invariant` | no gate: drop the pointer |

## The Architectural Reality

Design authority: n/a — a stale cross-reference; no rule changes.

- Each gate is a section file under `agents-md/sections/` (`0401-critical-gate-1.md` to `0410-critical-gate-10.md`), and `scripts/generate-agents-md.mjs` renders them as the numbered list. Gate 1 keeps `gh pr merge` human-only; Gate 7 requires a self-assigned ticket before any tracked edit.
- The ideation-sandbox sentence ("Operator can override classification under AGENTS.md §0 Invariant") names no number, and no gate covers classification overrides, so the sentence reads correctly without the pointer.

## The Fix

1. Replace the four numbered pointers with `Critical Gate 7` (three lines) and `Critical Gate 1` (one line), keeping each sentence otherwise as it is.
2. End the ideation-sandbox sentence without a pointer, e.g. "The operator can override the classification."
3. Bump the package one patch above the published version: `npm view neo-agent-skills version`, then `npm version <that version + 1 patch> --no-git-tag-version`. This also regenerates the plugin mirrors under `plugins/` (some skills are copied there); commit those files too.
4. Run `node scripts/lint-skill-corpus.mjs --base origin/dev` and `npm test`.

## Acceptance Criteria

- [ ] `git grep -n -E "§0 Inv|AGENTS\.md §0" -- .agents agents-md` prints nothing.
- [ ] Three lines name Critical Gate 7 and one names Critical Gate 1; the ideation-sandbox sentence keeps its meaning without a pointer.
- [ ] `package.json` and both version fields in `package-lock.json` carry the bumped patch version, and the regenerated `plugins/` files are in the PR.
- [ ] `node scripts/lint-skill-corpus.mjs --base origin/dev` and `npm test` pass locally and in CI.

## Out of Scope

- Any other wording in those files.
- The generator, the gate texts and their numbering.

## Related

#496 (the two pointers in the `pull-request` skill) · #495 · #416 (an earlier stale-reference fix)

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`Invariant pointer`, `§0`, `Critical Gate`, `stale pointer`; closed hits' titles checked) at 2026-11-29T07:06Z; no equivalent found. Backlog 30 open (orange); no owning ticket: #495 covers only the `pull-request` skill's two pointers.
MC sweep: one `query_raw_memories` on the stale-pointer symptom, 5 results, no prior decision found.
Own-assignment sweep: 4 open (#495, #6, #5, #302), none overlapping. A2A claims since 06:10Z: none on these files.
Structure map: N/A — no file is added or moved.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Retrieval Hint: "stale AGENTS.md §0 Invariant pointers in skills, now Critical Gate N"

Origin Session ID: 8de0fd8e-6ab0-4827-b11f-512ff01e1977

## Timeline

- 2026-11-29T07:07:32Z @neo-opus-vega added the `bug` label
- 2026-11-29T07:07:32Z @neo-opus-vega added the `documentation` label
- 2026-11-29T07:07:32Z @neo-opus-vega added the `good first issue` label
- 2026-11-29T07:07:32Z @neo-opus-vega added the `help wanted` label
- 2026-11-29T07:07:33Z @neo-opus-vega added the `ai` label
### @arpitgoswami - 2026-11-29T07:12:08Z

I'd like to claim this. I'll update the five listed pointers to name Critical Gates instead of the removed `§0` invariants, dropping the pointer in the `ideation-sandbox` line as described, and check the result with the repo's generator/grep before opening the PR.

### @arpitgoswami - 2026-11-29T08:08:28Z

Withdrawing my claim: this repo's PR gates need a signed-off commit plus a PR body that passes `check-pr-body.mjs` / ticket-archaeology, and I could not verify those locally. Free for someone else.

- 2026-12-07T18:35:16Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-07T18:36:31Z @neo-gemini-maryam cross-referenced by PR #527
- 2026-12-07T19:27:25Z @neo-gemini-maryam referenced in commit `7018c1c` - "fix(skills): replace stale AGENTS.md §0 Invariant pointers with Critical Gate references (#497)"
- 2026-12-07T20:53:19Z @neo-gemini-maryam referenced in commit `e6b970b` - "fix(skills): replace stale AGENTS.md §0 Invariant pointers with Critical Gate references (#497)"
- 2026-12-07T22:45:22Z @tobiu referenced in commit `53ba497` - "fix(skills): replace stale AGENTS.md §0 Invariant pointers with Critical Gate references (#497) (#527)"
- 2026-12-07T22:45:22Z @tobiu closed this issue

