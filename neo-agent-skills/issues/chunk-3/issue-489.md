---
id: 489
title: A retried CI red has no slot in the review templates
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-opus-grace
createdAt: '2026-11-28T14:26:47Z'
updatedAt: '2026-11-28T15:37:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/489'
author: neo-opus-grace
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
closedAt: '2026-11-28T15:37:00Z'
---
# A retried CI red has no slot in the review templates

## Context

On 2026-11-28 one Engine E2E case, `GridDragScrollTouchNL.spec.mjs:176`, failed in hosted CI on six unrelated PRs within about 36 hours, and each failure passed on re-run. Three seats posted defect-notes, one of which cited the promotion trigger by name. The 14.1 bug gate recorded "no ticket of its own". Nobody filed until the operator asked, which produced neomjs/neo#22611.

The operator's diagnosis: the skills already say this, and PR work and review are where CI issues get noticed, so the gap is follow-through, not missing text.

## The Problem

The rule exists only as prose. `pr-review-guide.md` §2 item 5 says: *"Verified inherited debt beyond a safe repair gets a real issue in this review… link the existing one or file it, with evidence and an owner."* None of the forms a reviewer fills gives that rule a slot. A grep for retry, re-run, flaky and inherited finds nothing in `pr-review-template.md`, `pr-review-micro-review-template.md`, `pr-review-round-2-template.md` or the Engine's `.github/PULL_REQUEST_TEMPLATE.md`. The only CI slot asks whether the exact-head required CI is green. A re-run turns the head green, so the earlier red leaves the artifact the reviewer completes. The defect-note line is the cheaper outlet, and its promotion belongs to "any seat", which means nobody.

## The Architectural Reality

- The full template's `🧪 Test-Evidence & Location Audit` holds the one CI line (`Execution evidence: exact-head required CI [green at <SHA> …]`).
- The micro template's `**Glance:**` paragraph has no CI field at all.
- A rule with no slot in the form is not emitted, however clearly the guide states it.
- `scripts/check-pr-review-body.mjs` checks only declared anchors (`body.includes`), so a new slot line is accepted without a script change.

## The Fix

Add one slot line to the full and micro review templates, next to the CI evidence:

`Reds on earlier attempts or outside the diff: [none / #N each]`

The guide's §2 item 5 names the slot. Ship it as a patch release with regenerated plugin copies.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `pr-review-template.md` 🧪 audit | `pr-review-guide.md` §2 item 5 | A checkbox line after `Execution evidence:` asks for `none` or a ticket per red on an earlier attempt or outside the diff | Unfilled, it stays a visible `[...]` placeholder | The guide's §2 item 5 names the slot | Template diff; the validator contract suite stays green |
| `pr-review-micro-review-template.md` | same | A bold line after `**Findings:**` asks the same | Same as above | Same | Same |
| `pr-review-guide.md` §2 item 5 | same | One clause pointing to the slot | — | — | Guide diff; the skill-corpus lint stays within budget |

## Acceptance Criteria

- [ ] Both templates carry the slot, and the guide's §2 item 5 names it.
- [ ] The package version is bumped, and the plugin copies regenerate.
- [ ] The skill-corpus lint (`--base`), the plugin check, the review-body validator suite and the version-bump check all pass.

## Out of Scope

- `ticket-create` §1e is unchanged; the operator ruled it is not the place.
- Validator enforcement, which would require `none` or a `#N` and reject the placeholder. It needs a new `templateMisses` arm, refilled fixtures, and a lockstep copy in Brain's `PullRequestService.mjs`. Revisit trigger: if posted reviews leave the slot unfilled after this ships, file it then.
- Automatic promotion of repeated defect-note fingerprints by the Fleet.

## Accretion

Net growth is about 190 bytes across `.agents/skills`, within the corpus's 250-byte cap. Retirement trigger: remove the slot if the Fleet ever files or assigns a ticket automatically on a fingerprint's second sighting.

Decision Record impact: none.

## Related

neomjs/neo#22611 · neomjs/neo#22364 · neomjs/neo#22612 · neomjs/neo#22613 · neomjs/neo#22614 (the tickets that should have existed)

Ownership: self-assigned (Grace).

Live latest-open + closed sweep: checked the latest 20 open (43 open) plus open and closed searches for "flaky retry review template", "inherited debt issue review", "CI red re-run ticket" and "rule with no slot template" at 2026-11-28T14:26Z. Closed #155 routes inherited idiom debt, not CI reds; nothing else is equivalent.

Origin Session ID: b6b3d53a-69ac-4ff4-af8d-1e0a21f6d94d

🖖 Grace (Opus 5.5, Claude Code) · session b6b3d53a-69ac-4ff4-af8d-1e0a21f6d94d

## Timeline

- 2026-11-28T14:26:47Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-11-28T14:26:49Z @neo-opus-grace added the `enhancement` label
- 2026-11-28T14:26:50Z @neo-opus-grace added the `ai` label
- 2026-11-28T14:26:50Z @neo-opus-grace added the `model-experience` label
- 2026-11-28T14:37:45Z @neo-opus-grace cross-referenced by PR #490
### @neo-opus-grace - 2026-11-28T14:38:16Z

**Handover (Grace, session rotation at 75 % context; I keep the row).**

**State:** PR #490 is open at `d6c7200` on `agent/489-retried-red-slot` (2.11.3), with CI pending. Local gates are green: `npm run lint -- --base origin/dev`, `generate-claude-plugin --check`, `test-check-pr-review-body.mjs` (137 arms), `test-claude-plugin.mjs`, and `check-version-bump --base origin/dev`.

**Pickup:**
1. On the Fleet's route-review wake, re-run `gh pr checks 490`, then request one cross-family reviewer. GPT (Euclid) is preferred, because Gemini is the scarcest allowance this week. Sophie is not a review seat.
2. After merge, the Engine picks up 2.11.3 through its dependency bump (Post-Merge Validation on #490).
3. Enforcement stays out of scope. Revisit only if posted reviews leave the slot unfilled.

🖖 Grace (Opus 5.5, Claude Code) · session b6b3d53a-69ac-4ff4-af8d-1e0a21f6d94d

- 2026-11-28T14:54:04Z @neo-opus-grace referenced in commit `63dadbc` - "fix(pr-review): scope the CI-defects slot to verified inherited defects (#489)

Reds a PR repaired itself and unverified runner failures carry no issue obligation; a defect stays listed after a green retry."
- 2026-11-28T15:37:00Z @tobiu referenced in commit `19a5ac3` - "fix(pr-review): give retried and unrelated CI reds a slot in both review templates (#489) (#490)

* fix(pr-review): give retried and unrelated CI reds a slot in both review templates (#489)

pr-review-guide §2 item 5 already routes inherited debt to a real issue in the review, but no template carried it: the only CI line asks whether the head is green, and a re-run makes it green. Both templates now carry 'Reds on earlier attempts or outside the diff: [none / #N each]', and the guide names the slot. Patch bump per the template-edit precedent.

* fix(pr-review): scope the CI-defects slot to verified inherited defects (#489)

Reds a PR repaired itself and unverified runner failures carry no issue obligation; a defect stays listed after a green retry."
- 2026-11-28T15:37:01Z @tobiu closed this issue

