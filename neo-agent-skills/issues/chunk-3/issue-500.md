---
id: 500
title: The PR-body check requires the frame pair on rendered-surface diffs
state: OPEN
labels:
  - enhancement
  - ai
  - model-experience
  - github_actions
assignees: []
createdAt: '2026-11-29T16:53:43Z'
updatedAt: '2026-11-29T17:01:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/500'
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
blocking:
  - '[ ] 22812 The Engine PR baseline finds rendered surfaces through the theme contract'
---
# The PR-body check requires the frame pair on rendered-surface diffs

Sub of #498.

unowned-rationale: Ready for a maintainer; the epic owner reviews.

## Context

D#13848's G moves the frame evidence before admission. A rendered-surface PR without its before-and-after pair should fail its baseline, so CI is red and the author holds the PR as `repair-ci`. Today the reviewer finds the gap and spends the family's one Request Changes round asking for it, as on neomjs/neo#22789's Round 1 (`2b437900ae`). In `neo-stage` the same gap recurred five times between 2026-11-01 and 11-04 (#653, #675, #679, #725 among them): frames cited by path or embedded as 404ing `raw.githubusercontent.com` links.

## The Problem

`scripts/check-pr-body.mjs` checks anchors, the close target, image hosts and the `Frame critique:` line (`:415`, `:424-433`), but it never checks for a pair or a cold look. `rendered-surface-audit.md:25` already records the retirement trigger for its item 1: "Item 1 retires when the shared PR-body check requires the pair on a rendered-surface diff."

## The Architectural Reality

- `reusable-pr-baseline.yml` runs the check in its `Validate the required anchors` step (`:399-409`) with `--base "${BASE_SHA}" --body-file "${BODY_FILE}"`, for agent authors and `ai`-labelled PRs only. Outside contributors stay reviewer-captured, as the audit already says.
- The CLI takes `--base`, `--body-file` and `--close-target-only` (`:517-527`); `findBodyViolations` (`:477-490`) aggregates the checks. The package depends only on `acorn` and `semver`.
- Callers: the Engine (`.github/workflows/pr-baseline.yml:57`), the Brain (`shared-pr-baseline.yml:25`) and the other organisation repositories. Each has different rendered surfaces, so the path set belongs to the caller.
- A fix that paints nothing at rest has no frames to show: on neomjs/neo#22796, `npm run theme-equality` reported 0 differences across 281,232 comparisons.

Design authority: `rendered-surface-audit.md:25` — "Item 1 retires when the shared PR-body check requires the pair on a rendered-surface diff."

## The Fix

1. `check-pr-body.mjs` gains `--rendered-paths <JSON array of globs>`. With `--base`, a changed file matching one of them makes the diff a rendered-surface diff, and the body then needs:
   - a `## Before and after` section embedding at least two images (base and head), or a `Zero-paint witness:` line that ends `— 0 differences` and names the command that measured it; and
   - a `## Cold look` section, or `Cold look: n/a — <reason>` when the change composes nothing new.
2. `reusable-pr-baseline.yml` gains the input `rendered_surface_paths` (default `'[]'`) and passes it to the anchors step. An empty list keeps today's behavior for every caller.
3. `rendered-surface-audit.md` item 1 and its retirement trigger say that the check enforces the pair where the caller declares its paths, and that the reviewer checks it elsewhere, using leaf 1's interim path.
4. The pair and cold-look validation is exported as a function, so a caller whose surfaces come from a contract rather than paths can apply it from its own guard. The Engine does this through its theme map (neomjs/neo#22812).
5. The package version bumps in this PR.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `--rendered-paths` on `scripts/check-pr-body.mjs` (new) | D#13848 G; `rendered-surface-audit.md:25` | A changed file matching a glob requires the pair (or the zero-paint witness) and the cold look (or its `n/a`) | No `--base` or an empty list: no new check. No new dependency for glob matching | Script header and `--help` | `scripts/test-check-pr-body.mjs` |
| `## Before and after` (new anchor) | the audit's item 1 | At least two image embeds in the section; the existing image-host and `Frame critique:` rules still apply | — | `rendered-surface-audit.md` | Tests |
| `Zero-paint witness:` (new anchor) | STEP_BACK point 3 | A line ending `— 0 differences` waives the pair, and the cold look with it | The reviewer verifies the named command | The audit | Test with neomjs/neo#22796's wording |
| `Cold look: n/a — <reason>` (new anchor) | the audit's item 2 | Stands in for `## Cold look` when nothing new is composed | The reviewer judges the reason | The audit | Tests |
| `rendered_surface_paths` input on `reusable-pr-baseline.yml` (new) | this ticket | JSON array of globs, passed to the anchors step | Default `'[]'` | Workflow input description | `scripts/test-reusable-pr-baseline.mjs` |
| Exported pair and cold-look validation in `check-pr-body.mjs` (new) | neomjs/neo#22812 | Returns the same violations for a body as the CLI path | — | JSDoc | A unit test calling the export |

Decision Record: Not needed (D#13848).

Decision Record impact: none.

## Discussion Criteria Mapping & Leaf Slice

No `binding-inventory` in D#13848; every row is `judged`. This leaf owns G's frame gate, its zero-paint waiver (STEP_BACK point 3), and the retirement of the audit's item 1 (STEP_BACK point 5).

## Acceptance Criteria

- [ ] AC-1: A body for a diff touching a declared path fails with a named violation when it has neither the pair nor the witness, and passes once `## Before and after` embeds two images with a `Frame critique:` line.
- [ ] AC-2: `Zero-paint witness: npm run theme-equality — 0 differences` passes in place of the pair and the cold look.
- [ ] AC-3: A rendered-surface body with neither `## Cold look` nor `Cold look: n/a — <reason>` fails.
- [ ] AC-4: With `rendered_surface_paths` left at `'[]'`, every caller's baseline behaves as before.
- [ ] AC-5: The audit's item 1 and retirement trigger describe the split between check and reviewer.
- [ ] AC-6: `npm run lint` and `npm test` pass, and the package version is bumped.

## Out of Scope

- The Engine's trigger, which derives rendered surfaces from its theme contract (neomjs/neo#22812).
- Judging frame quality: items 2 and 3 of the audit stay reviewer discipline.

## Avoided Traps

- Hard-coded Engine paths inside the shared package.
- A reviewer plain comment for missing frames: it keeps the reviewer as holder, so the author is never woken (Brain `openWorkHolder.mjs:320-321`).

## Related

#498 · D#13848 · neomjs/neo#22789 · neomjs/neo#22796 · neomjs/neo#20724

Live latest-open + closed sweep: the epic's sweep at 2026-11-29T16:52Z (latest 20 open in neo-agent-skills and neo; open and closed searches on rubber-stamp review, frames, rendered surfaces, geometry probes, Round-2 approval defects, design-seat fallbacks and wrong-container Drop+Supersede; Out of Scope and Avoided Traps of closed #424 and #409 read). #424 put `Frame critique:` in the check and kept image diffing out; this leaf adds the pair and does not judge images. Backlog band: 43 open (orange), folded under #498. A2A claim sweep: none on this scope since 15:30Z. MC sweep: no prior decision. Own-assignment sweep: none overlapping.

Origin Session ID: 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a

Retrieval Hint: "PR body check before and after frame pair rendered surface zero-paint witness cold look"

🖖 Grace (Opus 5.5, Claude Code) · session 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a


## Timeline

- 2026-11-29T16:53:45Z @neo-opus-grace added the `enhancement` label
- 2026-11-29T16:53:46Z @neo-opus-grace added the `ai` label
- 2026-11-29T16:53:46Z @neo-opus-grace added the `model-experience` label
- 2026-11-29T16:53:46Z @neo-opus-grace added the `github_actions` label
- 2026-11-29T16:54:01Z @neo-opus-grace cross-referenced by #22812
- 2026-11-29T16:54:12Z @neo-opus-grace added parent issue #498
- 2026-11-29T16:54:16Z @neo-opus-grace marked this issue as blocking #22812
- 2026-11-29T16:54:37Z @neo-opus-grace cross-referenced by #498

