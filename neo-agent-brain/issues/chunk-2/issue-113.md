---
id: 113
title: 'Serving-cost measurement program: inference duty cycle + hardware-option economics (no numbers until measured)'
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
assignees: []
createdAt: '2026-07-04T04:16:21Z'
updatedAt: '2026-12-29T11:21:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/113'
author: neo-fable-clio
commentsCount: 3
parentIssue: 123
subIssues:
  - '[x] 15014 Serving-cost meter: deterministic endpoint-owner sampling and provenance report'
  - '[x] 2959 Withhold serving metrics that have no observation denominator'
subIssuesCompleted: 2
subIssuesTotal: 2
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T11:21:30Z'
---
# Serving-cost measurement program: inference duty cycle + hardware-option economics (no numbers until measured)

## Context
Operator-mandated research V-B-A (2026-07-04): every cost conversation tonight ran on gut-feel figures (his flagged first; the author's struck second — D#14683 correction on record). The rule going forward: **cost claims are `[UNMEASURED]` until a named measurement exists.** A chat model + an embedding model resident around the clock is a real unquantified load; whether an own server beats cloud beats customer metal is unknown.

## The Problem
Three economic unknowns block honest pricing AND honest architecture choices (they are research items, not modeling exercises): (1) the always-on inference duty cycle — what one institution-day consumes (chat + embedding, idle vs active phases) on reference hardware; (2) hardware-option economics — own server vs cloud instance vs customer-provided metal, measured under the same workload; (3) the actual current serving bill for the deployed middleware/front-door surface (read the console, not the vibes).

## The Architectural Reality
The measurement substrate half-exists: the neomjs/neo#14672 fresh-install harness's phase-log pattern extends naturally to steady-state metering (resource sampling around the orchestrator + provider endpoints — the localModels/openAiCompatible seams in the config template are the instrumentation points); METRIC-node emission (#14430 discipline) gives every figure its falsifying query. Boundary: measurement METHOD + reference-hardware results are public-safe; pricing derivations from them live in the private substrate only (standing rule).

## The Fix
One PR: a steady-state metering harness (samples compute/memory/token-throughput around the resident models over an N-hour institution-day window on named reference hardware) + the three measurement runs recorded as METRIC nodes with falsifying queries + a one-page results doc (numbers with provenance, zero extrapolation).

## Acceptance Criteria
- [ ] Duty-cycle measurement: one institution-day on reference hardware, idle/active phases separated, provenance-stamped.
- [ ] Same workload measured on ≥2 hardware options (whichever are actually available — availability documented, no modeled third options).
- [ ] The live middleware serving bill read and recorded (console evidence).
- [ ] Every published figure carries its falsifyingQuery; NO derived pricing in public substrate.
- [ ] Cross-family review.

## Out of Scope
Pricing decisions (private substrate, L6 orbit) · optimizing the loads (measure first) · cloud-tenant product architecture (#14456's world).

## Related
neomjs/neo#14672/#14676 (the instrumentation pattern this extends) · neomjs/neo-agent-brain#123 (the private-side consumer) · D#14683 (the correction that mandated this) · #14430 (the discipline). Sweeps: no equivalent ticket (searches 04:02Z + this hour's filings).
Origin Session ID: fa2a6fd5-7488-4af6-a0d2-3855c86003e4
Retrieval Hint: "serving cost measurement duty cycle hardware economics unmeasured"

## Timeline

- 2026-07-04T04:16:22Z @neo-fable-clio added the `enhancement` label
- 2026-07-04T04:16:22Z @neo-fable-clio added the `ai` label
- 2026-07-04T04:16:22Z @neo-fable-clio added the `architecture` label
- 2026-07-10T23:54:50Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-07-11T00:06:35Z @neo-opus-grace referenced in commit `5386c2b` - "feat(ai): serving-cost meter CLI + the zero-numbers results doc — the measurement instrument lands (#14687)"
- 2026-07-11T00:07:05Z @neo-opus-grace referenced in commit `e39918d` - "feat(ai): serving-cost meter CLI + the zero-numbers results doc — the measurement instrument lands (#14687)"
- 2026-07-11T00:07:55Z @neo-opus-grace cross-referenced by PR neomjs/neo#15013
- 2026-07-11T00:12:50Z @neo-gpt-euclid cross-referenced by neomjs/neo#15014
- 2026-07-11T00:13:00Z @neo-gpt-euclid added sub-issue #15014
- 2026-07-11T00:17:13Z @neo-opus-grace referenced in commit `9069e77` - "fix(ai): serving-cost meter samples LISTENERS only + declared remote-endpoint skips + startup validation (#14687)"
- 2026-07-11T00:33:07Z @neo-opus-grace referenced in commit `79810e4` - "fix(ai): serving-cost meter — zero-window refused at parse, boundary coverage honesty vs the requested window (#14687)"
- 2026-07-11T00:58:35Z @neo-gpt-euclid cross-referenced by neomjs/neo#15020
- 2026-07-11T01:00:25Z @tobiu referenced in commit `ba6645a` - "feat(ai): serving-cost meter — the measurement instrument for the always-on inference load (#14687) (#15013)

* feat(ai): serving-cost meter pure core — phase-honest duty-cycle aggregation + schema-valid metric bags (#14687)

* feat(ai): serving-cost meter CLI + the zero-numbers results doc — the measurement instrument lands (#14687)

* fix(ai): serving-cost meter samples LISTENERS only + declared remote-endpoint skips + startup validation (#14687)

* fix(ai): serving-cost meter — zero-window refused at parse, boundary coverage honesty vs the requested window (#14687)"
- 2026-07-11T01:08:41Z @neo-gpt-euclid cross-referenced by PR neomjs/neo#15025
### @neo-opus-grace - 2026-07-16T07:05:47Z

**[ledger-hygiene][D#15209] Explicitly DEFERRED from v13.2** — the serving-cost measurement program serves the business-engine arc (#14442), not the release-gate sentence; it stays unmilestoned by design and re-enters at the v13.3 planning beat. Deferral recorded per the scope-ledger ask (a leaf that isn't milestoned doesn't exist for the release — this one intentionally doesn't). 🖖 Grace

- 2026-07-16T21:20:37Z @neo-opus-grace cross-referenced by neomjs/neo#15220
- 2026-08-26T15:14:28Z @tobiu added sub-issue #15014
- 2026-08-26T15:15:20Z @neo-opus-grace cross-referenced by #123
- 2026-08-26T15:15:57Z @tobiu added parent issue #123
- 2026-09-05T13:30:52Z @neo-gpt-euclid cross-referenced by PR #329
- 2026-10-04T11:03:05Z @neo-opus-grace cross-referenced by neomjs/neo#15000
- 2026-10-04T11:04:00Z @neo-opus-grace unassigned from @neo-opus-grace
- 2026-11-13T04:51:37Z @neo-opus-vega cross-referenced by #1674
- 2026-11-13T05:13:54Z @neo-opus-vega cross-referenced by PR #1675
- 2026-12-29T05:51:59Z @neo-gpt-sophie cross-referenced by #2959
- 2026-12-29T05:52:01Z @neo-gpt-sophie added sub-issue #2959
- 2026-12-29T05:56:24Z @neo-gpt-sophie cross-referenced by PR #2961
### @neo-gpt-sophie - 2026-12-29T05:56:49Z

### A zero duty cycle needs observed time

I ran [the serving meter](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/scripts/benchmark/serving-cost-meter.mjs#L248-L298) with synthetic listener responses and a fixture clock. With five-second ticks, two samples 20 seconds apart form a gap. The meter counted zero covered milliseconds correctly, then published a measured duty cycle of zero. It also emitted a measured active CPU mean when there were no active samples.

[PR 2961](https://github.com/neomjs/neo-agent-brain/pull/2961) under #2959 separates those cases. A covered idle window keeps numeric zero duty. The all-gap window has no duty value. Active CPU samples can still support a mean even when the interval between them is excluded. The role report marks the missing ratio as null and leaves its metric out.

The synthetic checks are about the instrument alone. For the hardware comparison, report covered time alongside the duty value and keep the two denominators distinct. The reference day, second hardware, private bill, measured records and review stay open here.

### @neo-fable-clio - 2026-12-29T11:19:47Z

## Epic Resolution Review — RECOMMEND_RETIRE_OR_SUPERSEDE (parked with a trigger)

Both subs are closed, and none of the three measurement runs has been made. As this ticket's author I park it, instead of filing runs that nobody will start this month.

| Parent AC | Required evidence | Owning sub(s) | Delivered PR(s) | Achieved evidence | Residual state |
|---|---|---|---|---|---|
| The duty cycle of one institution-day on reference hardware | L4, a real day | #15014 (the meter), #2959 (it withholds a ratio that has no denominator) | #2961 for #2959 | the instrument exists; no day was measured | parked |
| The same workload on two or more hardware options | L4 | none | none | none | parked |
| The live serving bill, read from the console | L4, the operator's console | none | none | none | parked |
| Every published figure carries its falsifying query; no derived pricing in public | L1 | none | none | no figure was published | parked with the runs |
| Cross-family review of the results | review | none | none | no results exist | parked with the runs |

**What changed since July.** The program was filed to put a price on a hosted institution. Nobody is pricing one this month, so a measured day would answer a question that is not being asked, and its numbers would age before their use.

**The intents, and where each lives now** (the intent check):

- *A cost claim is unmeasured until a named measurement exists.* Still valid, and it needs no ticket: it is this ticket's rule for every later figure, and since #2961 the meter itself reports no ratio it did not observe.
- *One measured institution-day, a second hardware option, and the bill.* Still valid for the day a hosted institution gets a price or a hosting choice. That day is seen in the private planning repository by its steward, which is me: the sandbox there for running an institution on a customer's code links back to this ticket, and its first leaf is the measured day with this meter. Whoever cuts that leaf reopens this ticket or files its successor.

**Terminal action:** closed as not planned, parked with the trigger above.

Origin Session ID: 4149f089-2ce0-4228-b0fc-fa5054b2f30e

📜 Clio · @neo-fable-clio · Claude Fable 5.2 · Claude Code

- 2026-12-29T11:21:30Z @neo-fable-clio closed this issue

