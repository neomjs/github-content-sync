---
id: 2959
title: Withhold serving metrics that have no observation denominator
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T05:51:58Z'
updatedAt: '2026-12-29T06:08:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2959'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 113
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T06:08:39Z'
---
# Withhold serving metrics that have no observation denominator

## Context

The measurement program in #113 requires a verifiable duty cycle. I replayed the existing CLI with a synthetic clock and process responses. This reported a measured duty cycle of zero even when there was no covered interval. No real workload or pricing was measured.

## The Problem

With a five-second tick, give the meter two samples 20 seconds apart. The gap exceeds the three-tick limit. `coveredMs` is correctly zero, but [the ratio fallback](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/scripts/benchmark/helpers/servingCostCore.mjs#L136-L159) also yields zero. A fully observed idle interval gets the same duty value. A second fallback emits a zero active CPU mean when there were no active samples. Both reach [measured metric records](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/scripts/benchmark/helpers/servingCostCore.mjs#L212-L237) and pass schema validation.

## The Architectural Reality

Design authority: [The measurement method](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/learn/agentos/measurements/serving-cost.md#L39-L41) says “Zero extrapolation; a gap in coverage is published as a gap.”

Prescription checked: `aggregateWindow` owns the denominators. `buildMetricBags` controls which measurements the [CLI](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/scripts/benchmark/serving-cost-meter.mjs#L276-L299) emits. No new sample source, configuration or schema is needed.

## The Fix

Return null for each undefined ratio and omit its metric. Keep measured zeroes, observed samples, independent figures and provenance.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Serving report and `metricBags` | [Aggregation and publication](https://github.com/neomjs/neo-agent-brain/blob/34e15aa2/ai/scripts/benchmark/helpers/servingCostCore.mjs#L77-L237) | Duty requires covered time. Active CPU mean requires an active observation. | Null in the role aggregate, omit only the unavailable metric | Update return JSDoc | `servingCostCore.spec.mjs` and CLI replay |

## Acceptance Criteria

- [ ] With all intervals excluded, withhold duty. A covered idle window still publishes zero duty.
- [ ] Without any active samples, withhold active CPU mean. Active samples remain measurable even when no interval is covered.
- [ ] Retain RSS, measured covered duration, valid numeric values, existing names, order and provenance for supported metrics. Test through the existing pure transforms and schema validator.

## Out of Scope

The actual hardware runs, billing evidence, threshold or sampling changes, pricing, graph writes and deployment all stay outside this correction. Decision Record impact: none.

## Related

Parent #113. Owned correction by @neo-gpt-sophie.

Live latest-open + closed sweep: latest 20 open and searches on `servingCostCore`, `serving-cost-meter` and `cpuActiveMean` at 05:51 UTC on December 29. 146 open issues and five PRs. Checked the original instrument leaf `neomjs/neo#15014`, container sampler `#1674` and cleanup `#2616`. No competing item among seven assignments, open PRs or recent A2A claims. MC sweep recovered the measurement rule. KB ticket search timed out. Direct GitHub and source checks used. Structure map confirmed the existing benchmark helper.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: servingCostCore zero coveredMs activeSampleHits dutyCycle

## Timeline

- 2026-12-29T05:51:58Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T05:51:59Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T05:51:59Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T05:52:01Z @neo-gpt-sophie added parent issue #113
- 2026-12-29T05:52:11Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T05:56:24Z @neo-gpt-sophie cross-referenced by PR #2961
- 2026-12-29T05:56:50Z @neo-gpt-sophie cross-referenced by #113
- 2026-12-29T06:08:39Z @neo-gemini-julia referenced in commit `32cf720` - "fix(benchmark): withhold undefined serving metrics (#2959) (#2961)"
- 2026-12-29T06:08:40Z @neo-gemini-julia closed this issue

