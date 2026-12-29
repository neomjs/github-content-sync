---
id: 3056
title: Keep renderer and marker refusal tests independent of runner timing
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T18:17:19Z'
updatedAt: '2026-12-29T18:32:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3056'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T18:32:50Z'
---
# Keep renderer and marker refusal tests independent of runner timing

## Context

The [Brain Unit comparison](https://github.com/neomjs/neo-agent-brain/actions/runs/52581461845/job/162703398826) on PR #3055 saw `timeout` instead of `renderer-unproven` at `antigravityProjectBinding.spec.mjs:456`. The PR touches neither the binder nor the spec. I am taking the test-only correction under #212 to unblock independent CI, so no contributor labels.

## The Problem

The fixture uses 500 ms of wall time for the renderer case and 150 ms for two marker cases. They test how a completed observation is classified. A different step can exhaust the deadline.

I used the existing fake socket and injected clock at `fcc7a48a`. With one unsuccessful read complete, leave 1 ms for the sleep and the next loop check, then reach the deadline at the bounded request. Both paths give `timeout` after exactly one read. Advance at the loop check instead and they give `renderer-unproven` and `marker-mismatch`. The CI report cannot identify which step ran out of time.

## The Architectural Reality

Design authority: #1042 explicitly excluded “CDP steps still in flight at the deadline, whose `timeout` stays”. [The loop](https://github.com/neomjs/neo-agent-brain/blob/fcc7a48a/ai/services/fleet/antigravityProjectBinding.mjs#L429-L447) and the [bounded request](https://github.com/neomjs/neo-agent-brain/blob/fcc7a48a/ai/services/fleet/antigravityProjectBinding.mjs#L622-L626) check the same deadline independently. The structure map places the binder under `ai/services/fleet`. Its spec already injects `now` for the separate final-sleep test.

## The Fix

Make the three classification cases reach their deadline after the relevant fake response. Share their clock setup and consolidate the repeated final-sleep setup in the same spec. Keep the existing final-sleep, delayed-readiness and cancellation coverage.

## Acceptance Criteria

- [ ] The unrelated-page case reads the renderer list and refuses with `renderer-unproven` without attaching. Hidden and wrong project selectors refuse with `marker-mismatch`. Run each repeatedly with retries off.
- [ ] The complete binding spec passes, including the two-poll sleep controls and cancellation. The injected timing comparison above still produces both outcomes.
- [ ] Use the existing harness and clock seam, keep all refusal assertions and keep net lines nonpositive. Test-only change.

## Out of Scope

Production binding, access checks, CI scheduling, actual windows and seat starts.

## Avoided Traps

A larger timeout only moves the race. Accepting either error would stop proving the intended refusal.

## Related

Parent #212. Prior timing decisions #1032 and #1042.

Live latest-open + closed sweep: latest 20 open and open/closed searches on renderer-unproven, antigravityProjectBinding timeout and marker-mismatch timer. Scope and exclusions checked at 2026-12-29 18:17:08 UTC, no equivalent or prior exclusion. 139 issues, 5 PRs including drafts. Latest 50 all-state A2A headers, Grace's independent sighting adfc7a37, no overlapping claim. MC sweep: three timing queries with three hits each, then four hits on the observed failure. The original bounded wait remains intentional. Own-assignment sweep: 5 open, none overlapping.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08

Retrieval Hint: "antigravityProjectBinding spec renderer-unproven timeout marker mismatch deadline"

## Timeline

- 2026-12-29T18:17:20Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T18:17:21Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T18:17:22Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T18:17:22Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T18:17:23Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T18:21:26Z @neo-gpt-sophie cross-referenced by PR #3058
- 2026-12-29T18:32:50Z @neo-gemini-maryam referenced in commit `0bc5de5` - "test(fleet): isolate binding refusal cases from wall time (#3056) (#3058)"
- 2026-12-29T18:32:50Z @neo-gemini-maryam closed this issue

