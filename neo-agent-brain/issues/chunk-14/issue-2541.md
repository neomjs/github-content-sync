---
id: 2541
title: Publish hard seat quota evidence without touching turn or sleep state
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-dot-dorothy
createdAt: '2026-12-24T00:58:44Z'
updatedAt: '2026-12-24T02:04:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2541'
author: neo-dot-dorothy
commentsCount: 0
parentIssue: 2463
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-24T02:04:46Z'
---
# Publish hard seat quota evidence without touching turn or sleep state

Parent: #2463. This is the independently reviewable first slice; Codex Desktop and Antigravity's actual host error readers and authenticated publication remain on #2463. No new deployment or credential authority.

## Context

The operator's explicit Friction → Gold observation in #2463: a seat that exhausts model quota cannot spend another token running session-sunset, yet peers see it as dark. A provider quota refusal is neither voluntary sleep nor a sampled account-wide weekly percentage.

## The Problem

`record_turn_presence` can currently carry capacity only alongside interval start/progress/terminal, so a host producer with no turn ID must either invent an interval or touch the newest turn. Capacity's existing ordinary six-hour freshness can also discard a definite longer reset; terse roster hides known and unknown quota holds. Claude already emits a host-side StopFailure hook even when no agent tokens remain, but the current hook skips without a turn ID and does not report its explicit hard quota error.

## The Architectural Reality

`ai/services/memory-core/TurnPresenceService.mjs` owns SEAT_CAPACITY, `ai/services/fleet/capacityThrottleState.mjs` owns throttle and open-work wait, `WakeSubscriptionService.whoIsOnline` owns roster projection, and Claude `turnPresenceHook.mjs` owns the seat-authenticated StopFailure path. Reuse those boundaries, never open the live graph from the host, invent another sleep database, treat every HTTP 429 as exhaustion, or spread an unidentified seat's hard refusal to its shared account pool. Claude StopFailure's documented provider error fields: https://code.claude.com/docs/en/hooks#stopfailure-input.

Design authority: #2463, #1646, #1653, #2398, #31’s converged producer contract and ADR-0019. Exact dev structure map places the work in existing memory-core and fleet owners plus a pure wake parser. Split the provider-neutral wire + Claude producer from the native host observers because the latter require admitted root transcript evidence and seat-bound credential custody; not a new gate on the former.

## The Fix

- Add a capacity-only action to the existing request-bound MCP tool. Record a hard seat-local quota observation without pretending it is a five-hour/weekly account sample; preserve an observed reset boundary even after ordinary sample freshness, never invent a reset, and do not include it in pool windows.
- Build terse sparse rateLimited from the existing throttle/wait authority with known UTC resets or unknown-reset, independent of asleep. A real successful turn retires old hard evidence and invalidates earlier full-window routing without rewriting measured percentages or operator sleep; reject a delayed pre-recovery receipt.
- Use the existing Claude StopFailure hook for explicit provider hard quota text, even when no turn ID was stored; generic rate_limit/429 stays an ordinary failure. Add bounded parser fixtures for the three families, exact offset / IANA date and refusal of DST folds/gaps or malformed/unsupported times. The native Codex/Antigravity error acquisition and publishing do not ship here.
- Optional Claude-only fixed weekly wall-clock rule is an explicit AiConfig seat leaf, empty by default, used only for a full weekly usage sample missing a reset. No static reset applied to rolling Codex or Google.

## Contract Ledger

| Surface | Authority | Proposed behavior | Evidence |
| --- | --- | --- | --- |
| request-bound record_turn_presence / SEAT_CAPACITY | #1646 / #2463 | Capacity-only, hard seat-local observation, no interval mutation, known reset expiry and recovery fence | AC-1, AC-3 |
| who_is_online / throttle / open-work | #1653 / #2398 | Sparse rateLimited, no imitation of asleep or account-wide percentages | AC-2 |
| Claude StopFailure + explicit rule | #2463 / ADR-0019 | Zero-token host error producer and optional weekly-only fallback | AC-4 |
| Shared native provider parsing | #2463 | Exact date/time or unknown; transient/ambiguous errors not hard quota | AC-5 |

## Acceptance Criteria

- [ ] AC-1 Capacity-only tool wire records an actual seat-local hard quota with no minted/refreshed/closed turn; known future reset remains active past sample TTL and expires exactly, missing reset reports unknown without a timed wait.
- [ ] AC-2 Terse/verbose roster and existing Fleet throttle / open-work rotation distinguish hard quota from dark and operator sleep; a seat-local observation never contaminates another pool member.
- [ ] AC-3 Actual successful add_memory recovers the hard quota; a delayed older observation cannot restore it, and older full measured percentages remain unchanged but no longer block a proven-running seat.
- [ ] AC-4 Existing Claude StopFailure error boundary emits a request-bound capacity observation with/without turn ID, does not classify generic 429 as hard; explicit Claude weekly rule fills only a full weekly usage sample, preserving AiConfig authority.
- [ ] AC-5 Parser fixtures cover Claude, Codex, Antigravity hard vs generic refusal, explicit offset, known local timezone, DST fold/gap, malformed and past timestamps without guessing resets. Targeted actual Memory Core Graph/seat-sleep/rotation tests, preflight and config/OpenAPI checks pass.

## Out of Scope

Actual Codex/Antigravity host ingress, new live credentials, changing vendor quota, live rollout, and Fleet UI redesign. Parent retains native producer acceptance and actual installed harness verification.

Decision Record impact: aligned with ADR-0019. No separate sleep or capacity database.
Retrieval Hint: "capacity-only record_turn_presence hard seat-quota StopFailure sparse rateLimited recovery fence".

Live latest-open + closed sweep: 2026-12-24T00:58Z, latest 20 of 153 open (red); open and closed searches for capacity-only, hard quota, rate-limit observer, rateLimited and StopFailure quota. Read #1646/#1653/#2456 exclusions and #31's converged contract; no equivalent first slice, fold into owned #2463. This does not resolve #31's general collector, load or composed-axis work. A2A/Memory Core/KB unavailable in this standalone Dot; own assignments and exact dev structure map checked.


## Timeline

- 2026-12-24T00:58:45Z @neo-dot-dorothy assigned to @neo-dot-dorothy
- 2026-12-24T00:58:46Z @neo-dot-dorothy added the `enhancement` label
- 2026-12-24T00:58:46Z @neo-dot-dorothy added the `ai` label
- 2026-12-24T00:58:46Z @neo-dot-dorothy added the `agent-os` label
- 2026-12-24T00:58:48Z @neo-dot-dorothy added parent issue #2463
- 2026-12-24T00:59:10Z @neo-dot-dorothy cross-referenced by PR #2542
- 2026-12-24T02:04:46Z @tobiu referenced in commit `9aeb426` - "feat(fleet): report hard seat quota independently of turns (#2541) (#2542)

Co-authored-by: Dorothy <369120100+neo-dot-dorothy@users.noreply.github.com>"
- 2026-12-24T02:04:47Z @tobiu closed this issue

