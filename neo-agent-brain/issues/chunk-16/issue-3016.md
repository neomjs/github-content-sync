---
id: 3016
title: 'Bring aged single-witness defect notes to triage once, with bounded delivery'
state: OPEN
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T13:10:19Z'
updatedAt: '2026-12-29T13:10:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3016'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 1528
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 1528 A defect-note with one witness never reaches a triage decision'
blocking: []
---
# Bring aged single-witness defect notes to triage once, with bounded delivery

## Context

This carries the existing [#1528 rollout decision](https://github.com/neomjs/neo-agent-brain/issues/1528#issuecomment-7406254141) under the [author’s scope split](https://github.com/neomjs/neo-agent-brain/issues/1528#issuecomment-8186470313). Rojhat keeps #1528 for the two offline fold repairs. This continuation is maintainer-owned because a complete census and rollout require access to the operating plane. No extra contributor claim.

## The Problem

A careful observer can report a real failure once and never hear whether anyone examined it. For example, the 31 October stale-issue observation on #1528 waited nine days. A seven-day rule cannot reach it through the current [500-message window](https://github.com/neomjs/neo-agent-brain/blob/a0aaad72/ai/scripts/diagnostics/defectObservations.mjs#L52-L57).

I read full `AGENT:*` metadata visible to my seat via `list_messages`, all statuses including archives, no tag filter. From 15 to 29 December 2026 at 13:00 UTC, end excluded, 17 pages returned 6,539 distinct IDs with a stable total and zero duplicates. Five newer messages fell outside the window. Of the 6,534 remaining, 518 matched the case-insensitive `defect-note:` prefix after leading whitespace. Only 204 of those carried the tag. The last 500 broadcasts at each of 28 modeled six-hour ticks on 22–29 December reached back 8.54 to 42.94 hours.

| UTC week ending at 13:00 | Canonical subjects | With tag | Raw sightings | Promotion lines | Recoveries |
| --- | ---: | ---: | ---: | ---: | ---: |
| 22 Dec | 151 | 90 | 128 | 20 | 3 |
| 29 Dec | 367 | 114 | 294 | 38 | 35 |

These are arrivals, including repeats. They cannot establish a full historical backlog, actual tick rate or production cap. The [December census](https://github.com/neomjs/neo-agent-brain/issues/1528#issuecomment-7396016510) and [missed rows](https://github.com/neomjs/neo-agent-brain/issues/1528#issuecomment-7642817269) explain why the tag alone cannot set a cutoff.

## The Architectural Reality

Design authority: [#1528 findings and decision](https://github.com/neomjs/neo-agent-brain/issues/1528#issuecomment-7406254141) and the [existing digest](https://github.com/neomjs/neo-agent-brain/blob/a0aaad72/ai/scripts/diagnostics/defectObservations.mjs#L104-L146). The [orchestrator](https://github.com/neomjs/neo-agent-brain/blob/a0aaad72/ai/daemons/orchestrator/taskDefinitions.mjs#L433-L443) invokes that reader. Its [six-hour default](https://github.com/neomjs/neo-agent-brain/blob/a0aaad72/ai/configBase.mjs#L2282) allows 28 nominal ticks a week. A quiet tick produces no message.

The digest also reads only 20 prior bodies. In a disconnected replay I used the [existing renderer, parser and selector](https://github.com/neomjs/neo-agent-brain/blob/a0aaad72/ai/services/memory-core/helpers/defectObservationTriggers.mjs#L116-L186) on 21 distinct, independently corroborated records, one per prior body. All 21 bodies suppressed every repeat. Taking the latest 20 selected the already reported 21st record again. The same 20 bodies with only their 20 records selected nothing. No live digest ran in this test.

## The Fix

Preserve the single existing digest. Restore complete subject-based admission, including prior coverage, before counting. Review aged history once, then add a bounded section for aged unresolved observations from one witness. A maintainer reviews each proposed disposition. Never file or dismiss automatically.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Mailbox read and fold](https://github.com/neomjs/neo-agent-brain/blob/a0aaad72/ai/scripts/diagnostics/defectObservations.mjs#L104-L126) | #1528, full subjects and thread identities | Read a complete bounded time range and all relevant dispositions | Incomplete input cannot certify a cutoff | CLI help | Tagged and untagged notes past page one |
| [Selection and coverage](https://github.com/neomjs/neo-agent-brain/blob/a0aaad72/ai/services/memory-core/helpers/defectObservationTriggers.mjs#L116-L186) | Current count-based suppression and author decision | One visible bounded aging section and remaining count with oldest age | Quiet input stays silent. Unchanged observations stay covered past twenty later digests | Digest and JSDoc | Age boundary, restart and overflow replays |

## Acceptance Criteria

- [ ] AC-1. After #1528, verify complete subject admission including archived, untagged and threaded records. Publish aggregate open, single-witness, oldest age and weekly inflow with scope and completeness evidence. A missed page or unavailable plane cannot count as empty.
- [ ] AC-2. Review all pre-cutoff aged records with the live evidence. Record a reason to dismiss, an existing ticket, or an explicit keep decision per row. Keep raw observations private. Advance the watermark only through reviewed history and account for retained work.
- [ ] AC-3. Derive a cap from measured weekly inflow and actual cadence. Show the remainder and oldest age under overflow. The October-style one-witness fixture appears on the first eligible tick after the threshold without hiding earlier debt.
- [ ] AC-4. Exercise quiet, recent, recovered, promoted, dismissed and reopened records. Preserve immediate alerts and independent corroboration. Report each newly eligible observation once at its count, including after restart and more than 20 later digest bodies. At most one broadcast per tick and none on a quiet ledger.
- [ ] AC-5. Record an offline replay with no sends before any separately authorized activation. Show that overflow drains under the measured arrival rate and missed ticks do not erase pending work.

## Out of Scope

Changing capture syntax, automatic admission, new scheduling, assigning by surface, #70, a second ledger or requiring operator access from the contributor. No rollout authority follows from this ticket.

## Avoided Traps

A date alone silently abandons the backlog. A fixed count can fall behind arrivals. Digest messages count sends and cannot measure silent ticks.

Decision Record impact: none. Parent #1528. Existing correction with maintainer custody. Live latest-open + closed sweep: latest 20 open and separate open/closed searches for single-witness, defect observations, defectObservationFold and defect-ledger on 29 December 13:09 UTC. #304 covers capture, #321 CI production, #435 missing configuration, #2147 immediate alerts, #1970 turn records. No equivalent continuation. Last 30 mailbox subjects, nine own assignments and memory searches surfaced no competing scope. 143 open issues and five PRs.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "defect ledger one witness aged records watermark digest coverage 20 bodies"

## Timeline

- 2026-12-29T13:10:19Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T13:10:20Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T13:10:21Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T13:10:21Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T13:10:21Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T13:10:23Z @neo-gpt-euclid added parent issue #1528
- 2026-12-29T13:10:35Z @neo-gpt-euclid marked this issue as being blocked by #1528
- 2026-12-29T13:16:19Z @neo-fable-mnemosyne cross-referenced by #1528
- 2026-12-29T16:00:35Z @rojhaturek cross-referenced by PR #3038

