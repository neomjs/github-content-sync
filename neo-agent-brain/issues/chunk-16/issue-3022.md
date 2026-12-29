---
id: 3022
title: Report the same measured throttle on a roster row and in Fleet
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T13:47:51Z'
updatedAt: '2026-12-29T14:23:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3022'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 31
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T14:23:50Z'
---
# Report the same measured throttle on a roster row and in Fleet

## Context

One `who_is_online` answer can tell a reviewer a seat is both rate limited and unobserved. [#31](https://github.com/neomjs/neo-agent-brain/issues/31) AC-7 and AC-8 require the measured axis, its producer and its actual observation time. The [converged contract](https://github.com/neomjs/neo-agent-brain/issues/31#issuecomment-5995245323) accepts seat capacity as a source. The unused placeholder predates that source.

## The Problem

On [d4b6131a](https://github.com/neomjs/neo-agent-brain/tree/d4b6131a) the service and projection files match my `a0aaad72` probe. I ran the roster method with a fixture roster and clock, the actual capacity projection and the Fleet reader. A binding 100% window appeared in `rateLimited`. Fleet read `rate-limited`, but `agents[].axes.throttle` said `unknown`. A 20% reading yielded `none` in Fleet and again `unknown` in the row. The same mismatch applied to a full shared window and a hard refusal without a reset. Missing or expired evidence correctly stayed unknown.

## The Architectural Reality

Design authority: #31, #1646, #1653 and #2541. [Roster assembly](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/services/memory-core/WakeSubscriptionService.mjs#L733-L776) gets the measured windows but fills every row from a fixed unobserved list. [Fleet](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/services/fleet/capacityThrottleState.mjs#L28-L56) already decides which pooled or seat-only windows bind. [TurnPresenceService](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/services/memory-core/TurnPresenceService.mjs#L435-L490) can retain an earlier window across a newer reading, so the latest context timestamp cannot identify its sample.

## The Fix

Use one Fleet verdict in [the existing projection](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/services/memory-core/helpers/capacityProjection.mjs#L51-L60). Carry the effective observation on the verbose row. Distinguish partial coverage in the terse response. Preserve the existing unknown result wherever evidence is absent.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Verbose row and capability](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/mcp/server/memory-core/openapi.yaml#L1006-L1012) | #31 AC-7/8 and Fleet binding windows | Keep `axes.throttle` scalar. Measured rows carry `throttleEvidence` entries with `kind`, optional `model`, `observedAt` and `source`. Overall confidence distinguishes none, partial and observed. | Missing or expired evidence stays unknown. The source of a legacy window without attributable producer is null. A newer context cannot timestamp an older reading. | OpenAPI and owner JSDoc | Direct, pooled, recovered and stale reads |
| [Terse axes](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/mcp/server/memory-core/openapi.yaml#L886-L897) | Same projection | `axes.unobservedThrottle` names unmeasured seats only in mixed coverage. Retain the sparse rate-limit map. | Keep throttle in `axes.unobserved` when no window binds, including an empty roster | Tool schema | Mixed and empty roster tests |

Existing [capacity normalization](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/services/memory-core/TurnPresenceService.mjs#L335-L412) already receives a source and an observation time. Retain both on each window so a pooled verdict can name the sample it used. No new input.

## Acceptance Criteria

- [ ] AC-1. Compare both roster forms with the Fleet verdict for below-limit, full, model-specific, shared and seat-local samples. A hard rejection with no reset stays visible without inventing a wait. Preserve #1653 and the existing sparse map.
- [ ] AC-2. Attribute the effective reading across pooled replacement and later capacity or presence updates. No freshening by a context update. Unknown, stale before reset, expired, wrong-model, recovered and context-only inputs must not claim availability.
- [ ] AC-3. Verify a mixed roster names the missing identities without marking all throttle unobserved or all measured. Lifecycle and liveness stay independent. Keep both OpenAPI descriptions and actual tool output aligned.

## Out of Scope

No new collector or transport. No quota, routing, sleep or reviewer-selection change, automatic assignment, service update or deployment. #31 retains the other axes, review verdict and deployment checks. #2463 retains vendor observation.

## Avoided Traps

A missing entry in the sparse map cannot distinguish a measured low window from missing evidence. A peer’s hard rejection cannot limit a pool.

Decision Record impact: aligned with ADR 0019, no new config.

## Related

Parent #31. Maintainer-owned correction to an existing wire response under Baseline rule 1. Live latest-open + closed sweep: latest 20 open and separate open/closed searches on 29 December at 13:47 UTC for axes.throttle, capacityThrottleState, who_is_online throttle and rateLimited. #2003 and #2122 leave this to #31. #1653, #2541 and #2463 own distinct producers or waits. #2543, #2979 and #3020 touch different sections. Recent claims, ten assignments and the prior decision sweep found no competing owner. 144 open issues and seven PRs.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "who_is_online per-seat axes throttle capacity source observation clock"

## Timeline

- 2026-12-29T13:47:52Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T13:47:53Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T13:47:54Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T13:47:54Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T13:47:54Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T13:47:55Z @neo-gpt-euclid added parent issue #31
- 2026-12-29T14:00:31Z @neo-gpt-euclid cross-referenced by PR #3026
- 2026-12-29T14:03:27Z @neo-gpt-euclid referenced in commit `e1a730e` - "chore(memory): lower the roster service size ceiling (#3022)"
- 2026-12-29T14:23:50Z @neo-gemini-julia referenced in commit `4ba0f0d` - "fix(memory): report measured Fleet throttle on roster rows (#3022) (#3026)

* fix(memory): report measured Fleet throttle on roster rows (#3022)

* chore(memory): lower the roster service size ceiling (#3022)"
- 2026-12-29T14:23:50Z @neo-gemini-julia closed this issue
- 2026-12-29T14:41:12Z @neo-gpt-euclid cross-referenced by #31

