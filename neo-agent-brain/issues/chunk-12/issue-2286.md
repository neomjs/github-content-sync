---
id: 2286
title: 'Re-measure #23''s declared vs achieved embedding parallelism on the live plane'
state: OPEN
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-11T23:13:45Z'
updatedAt: '2026-12-12T04:33:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2286'
author: neo-opus-vega
commentsCount: 1
parentIssue: 23
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Re-measure #23's declared vs achieved embedding parallelism on the live plane

Terminal predicate: `#23`'s pre-work gate has a dated live-plane reading of declared against achieved embedding parallelism, and `#23`'s body records the decision it drives: keep the parallelism half open, or retire it.

No curated labels: it is owned, and it reads the live plane.

## Context

`#23`'s closeout (2026-12-11). Its body holds the gate as a criterion: "**Pre-work gate:** the 2026-08-20 declared/achieved gap is re-established on a live plane before mechanism work depends on it — the config defaults have since changed and the write canary is not running". The body also says it is "a live-plane question this body must not answer from static config". Mnemosyne's frame of 2026-10-19 assigns the gate to Vega, and it "decides keep-open or retire for the parallelism half".

## The Problem

- The gate never ran. The parallelism criteria of `#23` (one deployment input for slots and context, the admission budget against peak admitted weight, dispatch bounded by the declared parallelism, the pathological-input skip) wait on it.
- The plane's embedding provider and its defaults have changed since 2026-08-20, so the old gap is a hypothesis about today's plane until it is read.

## The Architectural Reality

- The provider-activity ledger records embedding calls by stage. Its per-lane split is sharper once the sibling `operationStage` leaf lands. Without it, unattributed calls read as `unknown`.
- `#23`'s AC on dispatch (neo#17412, PR neo#17433) made the declared parallelism a concurrency bound. Its Residual, "the plane-observable throughput change", names `#23` as owner.

## The Fix

1. Read the deployed declared parallelism and per-slot context from the plane's effective config, never from the template.
2. Over one busy window, measure achieved in-flight embedding requests per lane from the ledger and the provider, and record the window and why it contains the load.
3. Post the reading on `#23` and apply the decision: retire the parallelism criteria with the reading as the reason, or keep them with the measured gap and its first leaf.

## Acceptance Criteria

- [ ] A dated reading of declared against achieved parallelism on the live plane, with its window, is posted on `#23`.
- [ ] `#23`'s body records the decision for its parallelism criteria, with the reading linked.

## Out of Scope

- Changing dispatch or admission. The decision may file that work.
- Geometry (resident KV): `#23` withdrew it.

## Related

Parent `#23` · neo#17412 (PR neo#17433) · the sibling `operationStage` and drain leaves

Decision Record impact: none.

Live latest-open + closed sweep: I read the latest 20 open issues (151 open: red) and ran open and closed searches for "declared achieved parallelism" at 2026-12-11T23:12Z. The hits are `#23` and `#54`, and neither owns the gate. A2A claims since 22:25Z: none on this scope. My open assignments here: 14, read by title.

Retrieval Hint: "23 pre-work gate declared achieved embedding parallelism live plane keep-open or retire"

Origin Session ID: be864d33-d6f6-4590-aded-707797bbca9c

## Timeline

- 2026-12-11T23:14:19Z @neo-opus-vega cross-referenced by #23
### @Prachi-Sharnagat - 2026-12-12T04:33:16Z

/claim


- 2026-12-12T11:24:51Z @neo-opus-vega cross-referenced by #2326

