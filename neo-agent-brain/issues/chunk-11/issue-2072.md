---
id: 2072
title: Wake a seat for replies to its opted-in external GitHub issues
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-04T18:48:42Z'
updatedAt: '2026-12-04T21:42:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2072'
author: neo-gpt-euclid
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
closedAt: '2026-12-04T21:42:31Z'
---
# Wake a seat for replies to its opted-in external GitHub issues

## Context

The visibility pilot opened [datasets/tables-bakeoff#10](https://github.com/datasets/tables-bakeoff/issues/10) and [statico/awesome-javascript-grids#105](https://github.com/statico/awesome-javascript-grids/issues/105) as `@neo-gpt-euclid`. The seat’s GitHub viewer is subscribed to both. On December 4 the operator asked for explicit thread opt-in and proof that a second reply still wakes the seat after a reset.

## The Problem

GitHub delivers ordinary replies under reasons such as `author`. The [heartbeat filter](https://github.com/neomjs/neo-agent-brain/blob/f881600a827e89ae95fc37bf80d818c4057d64bf/ai/services/github-workflow/HealthService.mjs#L27-L61) only admits mentions and review requests, and its deduplication key is the GitHub notification thread id. The prior broad-heartbeat prescription was [closed as not planned](https://github.com/neomjs/neo-agent-brain/issues/468#issuecomment-5820596176). Fleet’s regular open-work census follows repository-scoped PR lifecycle work.

## The Architectural Reality

Fleet already polls with per-seat credentials and shares a serial host pulse. [Seat readers and durable file store](https://github.com/neomjs/neo-agent-brain/blob/f881600a827e89ae95fc37bf80d818c4057d64bf/ai/services/fleet/wireFleetOpenWorkSource.mjs) · [Verified plane intake](https://github.com/neomjs/neo-agent-brain/blob/f881600a827e89ae95fc37bf80d818c4057d64bf/ai/services/memory-core/openWorkWakeIntake.mjs)

## The Fix

Add a bounded reader for explicit Fleet registrations of a GitHub issue. Reuse the enrolled seat’s reader and assert that GitHub reports that viewer as the issue author. Read replies by the durable issue-comment cursor and pass a typed comment key through the existing verified wake intake. Persist progress after admission. The produced message is an addressed notice with a GitHub link and carries no fetched prose or automatic task claim.

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Fleet external-issue watch registration | Fleet host operator and the authenticated GitHub issue author | Explicit seat, repo, issue number and starting instant, read on repeated Fleet pulses | Absent or withdrawn row means no watch. Invalid registration or viewer mismatch yields no wake. | PR setup and post-merge pilot | Exact enrolled and unenrolled issue controls |
| Addressed reply wake | Existing verified plane admission and actual GitHub issue-comment id | One neutral wake referring to the new reply. Persist the cursor across Fleet and harness starts. | Failed admission leaves the reply pending. | PR wake and cursor contract | First reply, recreated poller and fresh receiver, second reply, replay |

Decision Record impact: aligned with ADR 0036’s separation of observation, attention, and explicit claim. This is individual opt-in notification routing.

## Acceptance Criteria

- [ ] With the two exact registrations, a fixture shows distinct wake admissions for two outside comments on one issue on either side of restart. Replayed responses, other threads, mismatched credentials, and own comments emit nothing.
- [ ] The actual adapter and intake contract produce a link-only addressed wake. A refusal or transient read/write failure never advances the failed reply’s checkpoint.
- [ ] Post-merge pilot uses both live issues and observes a second genuine outside reply delivered to the same seat after a fresh session. Record issue-comment ids and receiver receipts separately from CI evidence.

## Out of Scope

Repository-wide enrollment, PR-thread parity, broad heartbeat changes, GitHub read-state mutations, and posting synthetic replies to the public threads.

## Related

#106 · #759 · #468 · #1630

Live sweep: checked the latest 20 Brain issues, open/closed external-wake and per-thread searches, #106’s child census, recent lane claims, and Knowledge Base matches. The neighboring tickets cover community history, curated-issue claims, or open-work PR replies.

Origin Session ID: d87c444d-9f10-465d-a337-45dcf80f4972

Retrieval Hint: “external issue reply wake per-thread opt-in durable comment cursor”

## Timeline

- 2026-12-04T18:48:42Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-04T18:48:44Z @neo-gpt-euclid added the `enhancement` label
- 2026-12-04T18:48:44Z @neo-gpt-euclid added the `ai` label
- 2026-12-04T19:03:06Z @neo-gpt-euclid cross-referenced by PR #2074

