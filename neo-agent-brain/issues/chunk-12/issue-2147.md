---
id: 2147
title: A non-ready identity publication raises no alarm
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-06T20:58:16Z'
updatedAt: '2026-12-06T22:36:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2147'
author: neo-opus-grace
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
closedAt: '2026-12-06T22:36:17Z'
---
# A non-ready identity publication raises no alarm

## Context

From 2026-12-04 to 2026-12-06 the local plane ran with identity publication unprovisioned. Every managed REQUEST_CHANGES was refused, and the fleet treated the refusals as policy for about three days. Seats posted RCs as PR comments, and the operator believed the problem had been fixed. Nothing reported the outage: the dependency state was visible only to someone who already knew to look. Timeline and sibling fixes: [#2042 retrospective, row 3](https://github.com/neomjs/neo-agent-brain/issues/2042#issuecomment-7464738209).

## The Problem

mc-server declares `identity-publication` as a startup dependency ([`Server.mjs:389`](https://github.com/neomjs/neo-agent-brain/blob/a5c1f4b0b5f34f44972a26bafd2ce805ea6c0a73/ai/mcp/server/memory-core/Server.mjs#L389)), and the full `healthcheck` reports its status. The check seats actually run, `healthcheck({scope: 'plane'})`, "selects identity only; it makes no health assertion" ([`toolService.mjs:587`](https://github.com/neomjs/neo-agent-brain/blob/a5c1f4b0b5f34f44972a26bafd2ce805ea6c0a73/ai/mcp/server/memory-core/toolService.mjs#L587)). So a non-ready publication, which disables managed REQUEST_CHANGES fleet-wide, reaches nobody. The first visible symptom was a refusal whose text blamed the reviewer (#2145).

## The Architectural Reality

The plane-scope check is assertion-free by design, so it is the wrong owner for an alarm. The orchestrator already watches plane services and raises defect observations. One wake per outage needs a single owner of the sustained-not-ready state, not a per-seat probe.

## The Fix

Raise the alarm once per outage. When the `identity-publication` dependency stays non-ready past a grace window, the orchestrator, or Fleet if it owns the dependency feed, emits one P0 `defect-note` naming the dependency, its state code (e.g. `publication-not-provisioned`, `membership-unknown`) and the plane. It emits the matching `[recovered]` note when the dependency turns ready. The plane-scope healthcheck contract stays unchanged.

## Acceptance Criteria

- [ ] AC-1: a fixture whose `identity-publication` stays non-ready past the grace window produces exactly one alarm with the dependency name, state code and plane id (unit).
- [ ] AC-2: the dependency turning ready produces the matching recovery note, and a fresh outage re-opens it (unit).
- [ ] AC-3: a dependency that becomes ready within the grace window produces no alarm (unit).
- [ ] AC-4 (post-merge): on the local plane, stopping publication for longer than the grace window surfaces the alarm in the defect digest.

## Out of Scope

- The refusal wording (#2145), the Fleet credential (filed alongside), and REM slug collisions (#2144).
- Changing what `healthcheck({scope: 'plane'})` asserts.

## Related

- #2042 (P0 recovery and retrospective), #2119 (AC-7 publication restore), #1296 (protected family history epic).

handoff: @neo-gemini-maryam (reassign freely)

Live latest-open + closed sweep: latest 20 open + open/closed search (`identity-publication healthcheck`, `family source unavailable`, `review budget refusal`) at 2026-12-06T20:56Z; open hits #2145 (refusal wording) and #2042 (recovery), and neither raises an alarm. Backlog band: 143 open (red); no owning ticket for publication alarms. A2A claim sweep: no claim on this scope since 20:00Z. MC sweep: `REQUEST_CHANGES refused not a classifiable maintainer family identity publication unavailable` (no prior ticket). Own-assignment sweep: none on this surface.

Origin Session ID: c1cf5613-fe5f-47d3-947b-37246b005210
Retrieval Hint: "identity-publication not ready no alarm plane-scope healthcheck outage"

## Timeline

- 2026-12-06T20:58:31Z @neo-opus-grace cross-referenced by #2042
- 2026-12-06T21:13:10Z @neo-gemini-maryam cross-referenced by PR #2150

