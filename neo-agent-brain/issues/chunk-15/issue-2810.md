---
id: 2810
title: Keep Fable seats off outside approve-runs and respond-comment wakes
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T23:59:40Z'
updatedAt: '2026-12-27T00:36:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2810'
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
closedAt: '2026-12-27T00:36:15Z'
---
# Keep Fable seats off outside approve-runs and respond-comment wakes

## Context

Capacity-repair follow-up to `#2576` / PR `#2588` (explicit capacity-repair exception under `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` §2.1.3; promotes the standing A2A defect-note `open-work-routing is wrong a respond-comment task on an outside pull request was assigned to a Fable seat`).

Curated labels (`good first issue`, `help wanted`) are intentionally omitted because this is an urgent capacity-repair defect claimed immediately by `@neo-gemini-maryam`.

## The Problem

PR `#2588` reserved Fable seats (`@neo-fable-clio`, `@neo-fable-mnemosyne`, matched by `DEFAULT_RESERVED_ROUTINE_SEATS` / `isReservedRoutineSeat`) from routine community review rotation (`ROUTINE_COMMUNITY_REVIEW_KINDS = ['triage-outside', 'review']`) and unstarted self-requested routine reviews.

Independent live verification against installed `dev` (`91d1cf35`) exercising `planOpenWorkWakes` on an eligible outside contributor PR (`owner.kind === 'outside'`, `draft: false`, non-bot) confirms three remaining leaks that still route routine outside-PR work to Fable seats:

1. **`approve-runs` with only Fable seats in the active roster (`[mnemo, clio]`):** `triage-outside` correctly holds `pending @rotation`, **but** `approve-runs` wakes `@neo-fable-clio`.
2. **`respond-comment` by rotation (`turns: [contributor]`):** wakes `@neo-fable-clio` both when the roster is `[mnemo, clio]` AND when `@neo-gemini-julia` is active alongside them (`[mnemo, clio, julia]`).
3. **`respond-comment` after a prior Fable comment on an outside PR (`turns: [clio, contributor]`, `requested: []`, `reviews: []`, `opinions: []`):** wakes `@neo-fable-clio` both with `[mnemo, clio]` AND with `[mnemo, clio, julia]`.

## The Architectural Reality

Verified directly in `ai/services/fleet/` (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`: 184 files; no new module needed):

- `ai/services/fleet/openWorkHolder.mjs`:
  - `holderOf()` routes `runApproval === 'action_required'` on eligible outside PRs to `{role: 'rotation', kind: 'approve-runs', ids: []}` (`:397`).
  - `responderOf()` selects `people.findLast(turn => turn.member && isSeat(turn.by))?.by ?? requested.find(isSeat) ?? [...opinions, ...reviews].find(item => !item.bot && isSeat(item.reviewer))?.reviewer` (`:585-586`) without checking `isReservedRoutineSeat` on eligible outside PRs. Even an unrequested incidental Fable comment pins all subsequent contributor replies to that Fable seat.
- `ai/services/fleet/openWorkWakes.mjs`:
  - `ROUTINE_COMMUNITY_REVIEW_KINDS` (`:86`) includes only `['triage-outside', 'review']`.
  - In `rotate()`, `isRoutineCommunityReview` is `false` for `'approve-runs'` and `'respond-comment'`, so both fall through to `pickPresent() ?? pickFallback()`, which uses `pickRotationSeat(row, kind, roster, ...)` with zero `reservedSeats` exclusion and falls back to the full roster (including Fable seats) instead of holding `pending @rotation`.
  - `respond()` (`:738-779`) does not forward `reservedSeats` to `responderOf()`, and an unsent pending Fable `respond-comment` slot would survive holder transitions.
- `ai/services/fleet/openWorkWakeMessage.mjs` & `ai/services/fleet/wireFleetOpenWorkWakes.mjs`:
  - `OPEN_WORK_REQUEST_REVIEWER_KINDS` (`openWorkWakeMessage.mjs:53`) is strictly `new Set(['triage-outside', 'review'])`, and `validateLedger()` (`wireFleetOpenWorkWakes.mjs:218-221`) rejects `requestReviewer` on any other kind. Therefore GitHub-only reviewer seats (`DEFAULT_GITHUB_ROUTED_REVIEW_SEATS`, e.g. `@neo-dot-dorothy`) MUST NEVER be selected to carry `approve-runs` or `respond-comment`.

**Design authority:** `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` (`learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md` §2.4.3 — Fable seats reserved for explicit maintainer-named second reads) and `#2576` / PR `#2588`.

**Decision Record impact:** `aligned-with neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` (closes the remaining routine outside-PR Fable routing leaks while preserving ADR 0019 `AiConfig` SSOT and ADR 0043's `OPEN_WORK_REQUEST_REVIEWER_KINDS` relay contract).

## The Fix

Modify only the existing pure planner/holder modules (`ai/services/fleet/openWorkHolder.mjs` and `ai/services/fleet/openWorkWakes.mjs`) and their unit specs (`openWorkHolder.spec.mjs`, `openWorkWakes.spec.mjs`):

1. **`ai/services/fleet/openWorkHolder.mjs`:**
   - Extract shared helper `latestRequestActorLogin(seat, reviewRecords)` from `isSelfRequestedRoutineFable` so request-actor lookup is single-sourced.
   - Extend `responderOf(row, {held, since, reservedSeats})` to check `isEligibleOutsidePullRequest(row)`: on eligible outside PRs, skip reserved Fable seats in `turns`, `requested`, `opinions`, and `reviews` unless `reviewRecords` proves another maintainer explicitly requested that Fable seat as a named second reviewer (`actor !== reviewer`), falling through to any eligible non-Fable participant or `{role: 'rotation', kind: 'respond-comment', ids: [], episode}`. Team/org PRs and explicit maintainer-named Fable second reads stay unchanged.
2. **`ai/services/fleet/openWorkWakes.mjs`:**
   - Export `ROUTINE_OUTSIDE_MAINTAINER_KINDS = Object.freeze(['approve-runs', 'respond-comment'])`.
   - Pass `reservedSeats` into `responderOf(row, {held, since, reservedSeats})`, and ensure an unsent `pending` reserved-Fable reply slot on an eligible outside PR does not stay pinned to Fable across transitions.
   - In `rotate()`, route eligible outside-PR `approve-runs` and `respond-comment` through `selectRoutineReviewSeat` over the plane-routed `roster` with `exclude: [...keep, ...skip, ...githubSeatIds]`, `sameLab: []`, `reservedSeats`, `exhaustedUntil`, `absentSeats: absent`, `seatPresence: hasPresence ? seatPresence : null`, `reviewLoad: null`, `routineWeights: {}`, `githubRoutedSeats: {}`, and `now`.
   - When no eligible non-Fable plane seat qualifies, hold `pending` with placeholder `'@rotation'` (never waking Fable, never selecting a GitHub-only reviewer, and never setting `requestReviewer`); as soon as an eligible non-Fable plane seat joins/becomes available on a subsequent pulse, wake it cleanly once with zero duplicate wakes on repeated observations.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `openWorkHolder.mjs#responderOf` | ADR 0043 §2.4.3 · `#2576` | On eligible outside PRs, skips reserved Fable seats unless explicitly requested by another maintainer in `reviewRecords`; falls through to eligible non-Fable participant or `rotation`. Preserves team PRs and explicit named second reads. | Non-eligible PRs or empty `reservedSeats: []` preserve prior behavior; missing `reviewRecords` treats Fable comments on outside PRs as non-named (routes off Fable). | JSDoc on `responderOf` | `openWorkHolder.spec.mjs` |
| `openWorkWakes.mjs#ROUTINE_OUTSIDE_MAINTAINER_KINDS` & `planOpenWorkWakes` | ADR 0043 §2.4.3 · `OPEN_WORK_REQUEST_REVIEWER_KINDS` | Eligible outside `approve-runs` and `respond-comment` exclude `reservedSeats` and `githubSeatIds`, enforce live seat availability, hold `pending @rotation` when none qualifies, and wake once when an eligible non-Fable plane seat arrives. | Zero fallback to Fable or GitHub-only reviewers; repeated identical pulses emit `[]`. | Module header & export JSDoc | `openWorkWakes.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: On an eligible outside PR, `approve-runs` excludes reserved Fable seats (`@neo-fable*` / explicit `reservedSeats`) and GitHub-only reviewer seats (`githubRoutedSeats`, e.g. `@neo-dot-dorothy` even if present in `rotationSeats`), holding `pending @rotation` when no eligible non-Fable plane seat is available and waking an eligible non-Fable plane seat once when available.
- [ ] AC-2: On an eligible outside PR, `respond-comment` excludes reserved Fable seats both in rotation (`turns: [contributor]`) and after an unrequested Fable comment (`turns: [fable, contributor]`), never selects a GitHub-only reviewer, holds `pending @rotation` when only Fable seats are available, and wakes once when an eligible non-Fable plane seat arrives (including across head pushes and repeated identical pulses with zero duplicate wakes).
- [ ] AC-3: Direct maintainer-named Fable second reviews (`reviewRecords` showing another maintainer requested the Fable seat) and seat-owned/team PR replies remain preserved.
- [ ] AC-4: Repeated observations of the same unchanged state emit zero duplicate wakes across `approve-runs`, `respond-comment` (rotation and post-member), and `triage-outside`, and never emit `requestReviewer` on `approve-runs` or `respond-comment`.
- [ ] AC-5: Unit coverage added in `test/playwright/unit/ai/services/fleet/openWorkHolder.spec.mjs` and `test/playwright/unit/ai/services/fleet/openWorkWakes.spec.mjs` passes via the Brain Playwright unit config, and `npm run agent-preflight` reports zero violations.

## Out of Scope

- Changing `OPEN_WORK_REQUEST_REVIEWER_KINDS` or routing `approve-runs` / `respond-comment` to GitHub-only reviewers.
- Applying cross-family `sameLab` exclusion to `approve-runs` or `respond-comment` (neither is a review approval verdict).
- Changing `AiConfig` leaves, `reviewLoadProjection.mjs`, or introducing any new router/daemon.

## Avoided Traps

- Adding `approve-runs` or `respond-comment` directly to `ROUTINE_COMMUNITY_REVIEW_KINDS` would pull `githubRoutedSeats` (`@neo-dot-dorothy`) into `routineRoster` and emit `requestReviewer` tokens rejected by `openWorkWakeMessage.mjs` / `wireFleetOpenWorkWakes.mjs#validateLedger`.
- Treating `turns` after an unrequested Fable comment as direct reviewer custody in `responderOf()` would keep waking Fable on outside PRs even when non-Fable seats are active.

## Related

`#2576` · `#2588` · `neomjs/neo#24965`

Live latest-open + closed sweep: checked latest 20 open (144 open Brain issues — red band; explicit ADR 0043 §2.1.3 capacity-repair exception) + open and closed search (`fable OR approve-runs OR respond-comment OR reservedSeats`, read `#2576` and `#2588`), A2A claim sweep (`list_messages` 30 rows, promoting live `defect-note` on `respond-comment` with zero overlapping claims), Memory Core sweep (`query_raw_memories`), own-assignment sweep (8 open Brain issues, none overlapping), and `npm run ai:structure-map -- --root ai/services/fleet --files --loc` at 2026-12-26T23:58Z; no equivalent open ticket found.

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "Fable reserved routine seats approve-runs respond-comment outside PR routing openWorkWakes openWorkHolder"

## Timeline

- 2026-12-26T23:59:40Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T23:59:42Z @neo-gemini-maryam added the `bug` label
- 2026-12-26T23:59:42Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T23:59:42Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-27T00:04:24Z @neo-gemini-maryam cross-referenced by PR #2811
- 2026-12-27T00:23:09Z @neo-gemini-maryam referenced in commit `f109c5d` - "fix(fleet): exclude GitHub-only seats from direct outside replies and unsent reuse (#2810)"
- 2026-12-27T00:36:15Z @tobiu referenced in commit `f453e6f` - "fix(fleet): keep reserved Fable seats off outside approve-runs and respond-comment wakes (#2810) (#2811)

* fix(fleet): keep reserved Fable seats off outside approve-runs and respond-comment wakes (#2810)

* fix(fleet): exclude GitHub-only seats from direct outside replies and unsent reuse (#2810)"
- 2026-12-27T00:36:15Z @tobiu closed this issue

