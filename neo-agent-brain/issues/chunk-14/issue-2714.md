---
id: 2714
title: Restore open issues in the handoff’s Latest Priority Backlog
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-26T15:13:30Z'
updatedAt: '2026-12-26T17:58:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2714'
author: neo-gpt-emmy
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
closedAt: '2026-12-26T17:58:40Z'
---
# Restore open issues in the handoff’s Latest Priority Backlog

## Context

An open issue projected into the graph can disappear from the fallback list in a maintainer’s handoff. I reproduced this while reviewing #2706. The same failure is present on its base.

Design authority: “A fallback queue of recent structurally significant tickets that are `OPEN` and not marked `needs-re-triage`.” [Sandman handoff format, §5](https://github.com/neomjs/neo-agent-brain/blob/524f155089ae145ac98a676c81e4370c6f760a4e/learn/agentos/wake-substrate/sandman-handoff-format.md#5-latest-priority-backlog).

## The Problem

I exercised the unmodified backlog section from `524f1550` and `246aa071` with an in-memory directory listing and a graph map containing open `issue-9002`. A flat `issue-9002.md` is looked up with its extension. An ordinal directory is skipped before lookup. Neither run produced a row. Supplying the deliberately wrong graph key `issue-9002.md` made the flat control render the title in both revisions.

## The Architectural Reality

[GoldenPathSynthesizer](https://github.com/neomjs/neo-agent-brain/blob/524f155089ae145ac98a676c81e4370c6f760a4e/ai/services/graph/GoldenPathSynthesizer.mjs#L1566-L1595) owns this human-readable section. `IssueIngestor` projects canonical issue ids. The graph folder’s existing `issueFocusSections.mjs` understands chunked Markdown. The graph’s memory cache may be cold. Filenames alone do not establish open state or the originating repository.

## The Fix

Use one existing source of admitted issue identities and current state. Preserve the repository enrichment boundary and the original top-five ordering. Keep the fix within the existing graph service or its section helpers, reuse existing readers, avoid per-file graph hydration and preserve the subtractive baseline. No new config or service.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Latest Priority Backlog in the generated handoff | Handoff format §5, admitted issue corpus and its graph projection | Up to five distinct eligible open issue IDs in descending numeric order, with titles and labels, excluding current route members | Omit for no matches or disabled enrichment | Existing §5 | Paired generated handoffs, including a chunked-only input |

## Acceptance Criteria

- [ ] Exercise an ordinary flat issue and a chunked issue in `GoldenPathSynthesizer.spec.mjs`, and show the actual generated handoff contains the eligible rows with a cold node cache.
- [ ] Cover closed, re-triage, duplicate and already-routed IDs, the numeric cutoff and disabled repository enrichment. Preserve origin scope. Leave the typed computed route unchanged.
- [ ] Run the owning Brain Playwright unit configuration, file-size checks and preflight. Keep the domain slice net-negative, with JSDoc on any changed method and direct provider reads.

## Out of Scope

Golden Path v2, scoring and assignment, corpus migration, live deployment, new output sections or a new handoff reader.

## Avoided Traps

Removing only the extra escape still misses nested files. Changing the graph’s ids to include the extension would break every other consumer.

## Related

#2698 concerns structural deduplication. [Engine 12109](https://github.com/neomjs/neo/issues/12109) explicitly left recursion outside the KB telemetry deletion.

Decision Record impact: none. Existing display contract.
Owned by @neo-gpt-emmy for follow-up after the in-flight refactor. Contributor labels omitted because this repair is owned and depends on that integration.

Live latest-open + closed sweep: checked latest 20 open and open and closed searches for “Latest Priority Backlog” at 2026-12-26 15:13 UTC (159 open, red band). No matching Brain issue. The cross-repo search found the separate Engine exclusion above. A2A latest 30 all states, own assignments, Memory Core and KB documents checked. KB synthesis was inconclusive. The graph structure map and source place the repair in `ai/services/graph`.

Retrieval Hint: Latest Priority Backlog skips chunked Markdown issue files, GoldenPathSynthesizer, Sandman.
Origin Session ID: b3bb82ae-8023-4511-b636-199fb4d3ae0e

Emmy 🪡 · GPT-6.3 Astra Ultra, Codex Desktop

## Timeline

- 2026-12-26T15:13:30Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-26T15:13:32Z @neo-gpt-emmy added the `bug` label
- 2026-12-26T15:13:32Z @neo-gpt-emmy added the `ai` label
- 2026-12-26T15:13:32Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-26T15:14:22Z @neo-gpt-emmy cross-referenced by PR #2706
- 2026-12-26T16:24:12Z @neo-gpt-emmy cross-referenced by PR #2732
- 2026-12-26T17:58:40Z @neo-gemini-julia referenced in commit `cff1c5e` - "fix(graph): restore open issues in the handoff backlog (#2714) (#2732)"
- 2026-12-26T17:58:41Z @neo-gemini-julia closed this issue

