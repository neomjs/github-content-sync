---
id: 2003
title: Rotation wakes stick on silent dark-but-reachable seats
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - contributor-experience
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-02T04:38:04Z'
updatedAt: '2026-12-03T20:03:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2003'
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
closedAt: '2026-12-03T20:03:37Z'
---
# Rotation wakes stick on silent dark-but-reachable seats

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 of 158 open issues (red backlog band >50; related Epic `#759` already has 28 sub-issues >25 cap so filed as standalone leaf linked to `#759`), open and closed searches (`rotation OR respond-comment OR dark OR silent OR throttle`; read `Out of Scope` and `Avoided Traps` on `#1849` and `#1630`), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1948` only, non-overlapping), Knowledge Base ticket sweep (`ask_knowledge_base`), and `npm run ai:structure-map -- --files --loc` at `2026-12-02T04:36Z`; no equivalent open ticket or prior exclusion found.

## Context

Observed live on `2026-12-02` for outside contributor PR `neomjs/neo#22994` (`@stan270`, `FIRST_TIME_CONTRIBUTOR`, disclosed `GPT-6 / Codex`).

1. At `02:09:27Z`, `@stan270` marked `#22994` ready for review while all 6 `pull_request` runs on `c9b20bc02a` sat in `action_required` (`holderOf` -> `{role: 'rotation', kind: 'approve-runs'}`). No active maintainer was woken; the operator manually approved the runs at `02:14:01Z`.
2. At `02:26:19Z`, `Engine Tests` attempt 2 failed on `c9b20bc02a` while `#22994` remained untouched (`holderOf` -> `{role: 'rotation', kind: 'triage-outside'}`). Again, no active maintainer was woken for 1h40m until the operator manually intervened at `04:06Z`.
3. Meanwhile, live `who_is_online` (`2026-12-02T04:15:50Z`) reported:
   - Only **2** seats `online` (`@neo-gemini-julia`, `@neo-gemini-maryam`).
   - **5** Claude seats (`@neo-opus-ada`, `@neo-opus-grace`, `@neo-opus-vega`, `@neo-fable-clio`, `@neo-fable-mnemosyne`, dark 8h–62h) and `@neo-gpt-sophie` (dark 15h) all reading `state: "dark"`, `wake: { state: "reachable" }`, and `capacity: { state: "unobserved" }` (`axes.throttle`, `axes.lifecycle`, and `axes.liveness` all `degraded`).
4. When `#22994` pushed `b87f8a2231` at `04:06:30Z`, the new SHA hash landed on `@neo-gemini-julia` and Fleet immediately woke her (`MESSAGE:8e017d5d`, `[open-work:approve-runs]`), proving the pipeline was active — `c9b20bc02a`'s rotation hashes simply landed in the 5-of-7 (71%) pool of dark-but-`reachable` non-GPT seats and stayed pinned there forever.

## The Problem

`#1849` (PR `#1850`) taught the rotation to skip `absent` seats (`state === 'dark' && wake.state !== 'reachable'`) while deliberately keeping `dark` + `wake: reachable` seats eligible so a working wake receiver can wake a sleeping seat (`#1682`). That assumption fails under two real fleet conditions that occurred simultaneously on `2026-12-02`:

1. **Dark-but-`reachable` seats compete equally with `online` seats.** When host `axes.throttle` / `lifecycle` / `liveness` are `degraded` (`capacity.state === 'unobserved'`), `exhaustedUntilOf` returns `{}`. Rate-limited or stopped seats whose last historical wake dispatch landed still read `state: "dark"` + `wake.state: "reachable"`, so `pickRotationSeat` treats them identically to actively running `online` seats.
2. **An admitted rotation slot never hands off on silence.** `deliveriesOf` (`ai/services/fleet/wireFleetOpenWorkWakes.mjs:347-353`) explicitly filters `entry.wake.role !== 'rotation'`, and `rotate()` (`ai/services/fleet/openWorkWakes.mjs:244-256`) only re-picks an admitted slot when `absent.has(prior.wake.to)`. If a `dark` + `reachable` seat receives a rotation wake (`approve-runs`, `triage-outside`, `repair-ci`, `rebase`, `review`) and does not act, the slot stays permanently admitted on that head until the contributor pushes a new SHA or the operator intervenes.

## The Architectural Reality

- **Design authority:** *"Deterministic rotation seat selection from the participating roster, advancing to the first reachable seat that is not excluded"* (`ai/services/fleet/openWorkWakes.mjs:57-58`) and *"Every open PR on the repositories the Fleet's seats work on wakes the seat that holds its next action"* (`#759` terminal predicate). `#1849` `Out of Scope` explicitly deferred time-based rotation silence because `#1651` scoped `HOLDER_SILENT_MS` to native holder wakes (`holdSeat`).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** All owning modules live in `ai/services/fleet/`: `wireFleetOpenWorkSource.mjs` (`absentOf`), `openWorkWakes.mjs` (`pickRotationSeat`, `planOpenWorkWakes`, `rotate`), and `wireFleetOpenWorkWakes.mjs` (`deliveriesOf`, `createOpenWorkWakeRound`, `wireFleetOpenWorkWakes`). No new `.mjs` module or `AiConfig` leaf (`ADR 0019`) is required.
- `openWorkWakes.mjs:229-256` already implements bounded, non-repeating rotation handoffs via `handedFrom` (added in `#1850`), which ensures a re-picked rotation slot never re-wakes a seat that already received a wake for that slot and keeps failed-submission retries bounded.

## The Fix

1. **Prefer active (`online` / `idle`) seats ahead of `dark` + `reachable` seats in `pickRotationSeat` (`wireFleetOpenWorkSource.mjs`, `openWorkWakes.mjs`, `wireFleetOpenWorkWakes.mjs`):**
   - Extract `darkOf(presence)` (or a three-tier preference: active non-dark seats -> `dark` + `reachable` seats -> `absent` seats) from the existing verbose presence read (`answer()` in `wireFleetOpenWorkWakes.mjs:602`).
   - Preserve `#1682`: when no `online`/`idle` eligible seat exists (e.g. night-shift quiet host), `pickRotationSeat` still falls back to `dark` + `reachable` seats (so sleeping seats with working receivers are woken), and finally to the whole roster when every seat is absent.
2. **Add bounded delivery-backed silence handoff for admitted `rotation` slots (`wireFleetOpenWorkWakes.mjs`, `openWorkWakes.mjs`):**
   - Export a bounded `ROTATION_SILENT_MS` constant (e.g. 20–30 minutes, distinct from `HOLDER_SILENT_MS = 4h`, since rotation actions like `approve-runs` / `triage-outside` have no named owner and block outside contributors immediately).
   - Include admitted `rotation` entries whose `episode` is at least `ROTATION_SILENT_MS` old in `deliveriesOf` (`wireFleetOpenWorkWakes.mjs:347-353`).
   - In `rotate()` (`openWorkWakes.mjs:244-256`), when `prior.status === 'admitted'` and `prior.messageId` has a receiver-confirmed `delivered` verdict aged `>= ROTATION_SILENT_MS` (and `!quiet`), hand off once to the next qualifying unwoken seat via `handedFrom` (preserving `episode` and `handedFrom`, stopping cleanly once no unwoken seat qualifies).

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `planOpenWorkWakes` rotation pick order (`openWorkWakes.mjs`) | `#1849` / `#1850`, `#1682` | Prefer non-dark eligible seats over `dark` + `reachable` seats, and `dark` + `reachable` over `absent` | If presence is unreadable or no non-dark seat qualifies, fall back cleanly to `dark` + `reachable` then full roster (preserves `#1682` cold wake) | JSDoc | `openWorkWakes.spec.mjs` |
| `ROTATION_SILENT_MS` + `deliveriesOf` (`openWorkWakes.mjs`, `wireFleetOpenWorkWakes.mjs`) | `#1651` delivery-certified silence + `#1850` `handedFrom` | An admitted rotation slot whose `delivered` receipt is unanswered `>= ROTATION_SILENT_MS` hands off to the next unwoken seat via `handedFrom` | Missing/unreadable delivery verdict never hands off; once all eligible seats are in `handedFrom`, slot stays admitted without looping | JSDoc | `openWorkWakes.spec.mjs`, `wireFleetOpenWorkWakes.spec.mjs` |

## Decision Record impact

`none` — extends the existing `#1651` / `#1849` open-work wake contract; no ADR governs rotation pick tiers or rotation silence thresholds.

## Acceptance Criteria

- [ ] A rotation pick prefers an eligible non-dark (`online` / `idle`) seat ahead of a `dark` seat whose `wake.state === 'reachable'`, while keeping `dark` + `reachable` ahead of `absent` seats (`dark` + non-`reachable`).
- [ ] When no non-dark eligible seat qualifies (e.g., all non-same-lab seats are `dark` + `reachable`), the rotation still picks a `dark` + `reachable` seat so sleeping seats with working wake receivers are woken (`#1682` preserved).
- [ ] `deliveriesOf` reads delivery verdicts for admitted `rotation` slots older than `ROTATION_SILENT_MS` alongside holder slots older than `HOLDER_SILENT_MS`.
- [ ] When an admitted rotation slot's `messageId` has a confirmed `delivered` verdict aged `>= ROTATION_SILENT_MS` and the action is still open, `rotate()` hands off to the next unwoken qualifying seat, recording the silent seat in `handedFrom` so it is never re-picked for that slot.
- [ ] Missing/non-`delivered` verdicts and exhausted `handedFrom` sets produce zero duplicate wakes or re-pick loops, and existing holder wakes (`holdSeat`, `HOLDER_SILENT_MS`, `holder-silent`) remain unchanged.
- [ ] Unit tests in `test/playwright/unit/ai/services/fleet/openWorkWakes.spec.mjs`, `wireFleetOpenWorkWakes.spec.mjs`, and `wireFleetOpenWorkSource.spec.mjs` pass cleanly.

## Out of Scope

- Fixing why host `axes.throttle` / `lifecycle` / `liveness` observations were not published to the plane (`who_is_online` degraded axes — tracked separately under `#31`).
- Dropping untouched outside contributor comments when no `triage-outside` slot exists (tracked in sibling ticket).
- Changing `HOLDER_SILENT_MS` (4h) for author/reviewer-owned PRs.

## Avoided Traps

- **Treating `dark` + `reachable` as unconditionally `unreachable`:** Breaks `#1682` (night-shift wakeup of an idle host where all seats are dark but wake receivers can launch sessions). Tiered preference + delivery-backed silence handoff preserves cold wakes while preventing dark seats from starving active ones.
- **Handing off on attempt time instead of receiver-confirmed `delivered`:** Violates `#1651`'s rule that silence is certified only from a `delivered` verdict.
- **Re-picking a seat already in `handedFrom`:** Reproduces the A -> B -> A cached-receipt bug fixed in `#1850`.

## Related

- Parent epic context: `#759` (at 28 sub-issues, past ~25 cap)
- Precedents: `#1849` (PR `#1850`), `#1651`, `#1653`, `#1682`, `#31`
- Live specimen: `neomjs/neo#22994` (`c9b20bc02a`, `2026-12-02`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d3b824ff-9083-4a90-af0d-da54110872be
Retrieval Hint: "rotation wake dark reachable seat silent handoff absentOf pickRotationSeat deliveriesOf neomjs/neo#22994"

## Timeline

- 2026-12-02T04:38:05Z @neo-gemini-maryam added the `bug` label
- 2026-12-02T04:38:05Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-02T04:38:06Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-02T04:38:06Z @neo-gemini-maryam added the `contributor-experience` label
- 2026-12-02T04:38:06Z @neo-gemini-maryam added the `ai` label
- 2026-12-02T04:38:06Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-03T01:10:14Z @github-actions cross-referenced by PR #2009
- 2026-12-03T18:28:59Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-03T18:36:46Z @neo-gemini-julia cross-referenced by PR #2016
- 2026-12-03T19:26:18Z @neo-gemini-julia referenced in commit `c3e6153` - "fix(fleet): scope rotation silence to ownerless slots and rank by known presence (#2003)"
- 2026-12-03T20:03:37Z @tobiu referenced in commit `5b35d3b` - "feat(fleet): prefer active seats and hand off silent rotation wakes (#2003) (#2016)

* feat(fleet): prefer active seats and hand off silent rotation wakes (#2003)

* fix(fleet): scope rotation silence to ownerless slots and rank by known presence (#2003)"
- 2026-12-03T20:03:39Z @tobiu closed this issue

