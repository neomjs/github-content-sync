---
id: 1398
title: A new instance shows the previous plane’s recovery notice
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T11:33:53Z'
updatedAt: '2026-12-29T13:12:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1398'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 477
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T13:12:57Z'
---
# A new instance shows the previous plane’s recovery notice

## Context

During the row 2 check for #477, the cockpit reported an outage and recovery on an instance that had just answered normally. Reproduced on `76dc7dac` and independently against the installed package's module files (Institution `4eccafa2`, Brain `91d1cf35`, Engine `79a04cac`). Both runs constructed the actual cockpit and provider hierarchy with synthetic Fleet replies. No live switch or operator sign-off.

## The Problem

1. On A reject the first `fleetRoster` read. Let two `fleetDeploymentState` reads answer 120 seconds apart. Between them the four service start times advance over a 34-second interval.
2. While the roster stays cold the banner reads `fleet unreachable`. Its provider has recorded the restart.
3. Switch the bridge to B. Answer Activity and the roster normally, then return B’s first deployment picture with unchanged services. The banner says **plane recovered** with A’s four service names and times. If A’s roster had answered, the same switch clears the notice.

## The Architectural Reality

Design authority: [TargetBinding](https://github.com/neomjs/neo-agent-institution/blob/76dc7dac/apps/agentos/util/TargetBinding.mjs#L9-L20) says “A read through a bridge bound to ANOTHER profile first retires the previous profile's truth”. [Roadmap row 2](https://github.com/neomjs/neo-agent-institution/blob/76dc7dac/ROADMAP.md#L28) requires truthful state.

`DeploymentStateRead.apply` and `FleetAdmission.recordOutageRecovery` can publish before roster admission. `TargetBinding.retireRoster` clears the recovery data only after a roster was wired. Generation checks discard late answers but cannot discard a notice already published.

## The Fix

Retire the previous profile’s recovered notice and pending outage episodes independently of roster availability. Keep one owner for the transition. Preserve the existing provider, message vocabulary, same-target history and recovery actions.

## Acceptance Criteria

- [ ] The actual cockpit with a failed first roster read on A shows no A interval or cause on B, including the pill, title and accessible label. A late A answer cannot bring it back.
- [ ] Retain A’s note on same-profile retries, including a partial feed. A genuine restart on B can still appear and be dismissed. An unfinished A episode cannot become a B recovery.
- [ ] A focused unit regression fails on the previous source and passes with the fix. Keep existing liveness and switch tests green. The installed switch remains with #479.

## Out of Scope

Changing the wire, acting on a real plane, changing the outage lifetime or accepting either installed journey.

Decision Record impact: none.

## Related

#477 · #479 · #181 · #844. Structure map: `apps/agentos/util` contains the target binding and both recovery writers. Precedent: keep the profile check in the existing read path, independent of store contents.

Triage: I own row 2 and am taking this wrong-instance report before the v1 walkthrough. It crosses the three read paths in an active acceptance check. Keeping it off the contributor queue.

Sweeps on 29 December: 22 open issues, 4 open PRs including drafts. Closed and open searches for instance switch, outage and plane recovered found the related fixes above. No separate current owner. Ranked KB hits include the walkthrough and row 5. MC sweep: 12 hits on recovery after switching, the cold roster and prior bindings. Own-assignment sweep: two open, #477 owns the outcome. A2A sweep: no overlapping claim.

Origin Session ID: 01a2bfb1-6ec3-77b3-84a1-d300d3d92441
Retrieval Hint: "cold roster A restart B plane recovered after profile switch"

## Timeline

- 2026-12-29T11:33:53Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T11:33:55Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T11:33:55Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T11:33:55Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T11:34:12Z @neo-gpt-euclid added parent issue #477
- 2026-12-29T11:52:26Z @neo-gpt-euclid cross-referenced by PR #1399
- 2026-12-29T11:53:31Z @neo-gpt-euclid cross-referenced by #477
- 2026-12-29T11:58:29Z @neo-gpt-euclid referenced in commit `fe01436` - "test(fleet): exercise an accepted wire failure on a profile switch (#1398)"
- 2026-12-29T13:01:22Z @neo-gpt-euclid referenced in commit `7856711` - "chore(fleet): integrate catalog checks for the recovery repair (#1398)"
- 2026-12-29T13:12:56Z @neo-gemini-julia referenced in commit `790b2be` - "fix(fleet): retire outage notices on the first read of a new instance (#1398) (#1399)

* fix(fleet): retire outage notices on the first read of a new instance (#1398)

* test(fleet): exercise an accepted wire failure on a profile switch (#1398)"
- 2026-12-29T13:12:57Z @neo-gemini-julia closed this issue

