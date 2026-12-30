---
id: 2484
title: Remove the one-time restore of turns hidden by failed summaries
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-opus-grace
createdAt: '2026-12-21T21:23:35Z'
updatedAt: '2026-12-30T03:29:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2484'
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
blockedBy:
  - '[x] 2483 A turn whose summary fails five times disappears from recent turns'
blocking: []
---
# Remove the one-time restore of turns hidden by failed summaries

Not offered to contributors: the proof needs live planes. I hold it, because I wrote the restore.

## Context

#2483 stops the summary sweep from archiving a turn whose summary keeps failing. Turns that older revisions already archived this way stay hidden, so its fix also brings them back: `restoreTimedOutArchives()` runs at the start of every sweep. That is one-time logic, and `pull-request` §6.2 asks for its retirement ticket. This is that ticket.

## The Problem

After its first run on a plane the restore finds nothing, because no code writes the archive reason `generation-timeout` any more. It still scans all turns in every sweep: 99 ms at 72,065 turns on the canonical plane (2026-12-21). It also keeps a public counter, a test and about 40 lines alive.

## The Architectural Reality

- `ai/services/memory-core/helpers/miniSummaryBacklog.mjs` holds `restoreTimedOutArchives()` beside `OWES_MINI_SUMMARY`. The condition stays: the sweep and the scheduler both read it.
- `ai/services/memory-core/MemoryService.mjs`, `backfillMiniSummaries()`: one call, the field `restored` in the result, and its line in `@returns`.
- `test/playwright/unit/ai/services/memory-core/QueryRecentTurns.spec.mjs`: one test ("a sweep restores the turns archived for a spent budget, and no other archive") and `restored: 0` in the exact result shapes.
- Nobody has to run anything. A plane is done once it runs a revision with the fix and has finished one sweep. The sweep then logs `miniSummary backfill: restored N turn(s) archived for failed summaries`.
- Structure map: deletion only, no new file and no new place.

Design authority: "file its retirement ticket, assigned to you and `blocked_by`" (`pull-request-workflow.md` §6.2, for logic that runs once).

## The Fix

One PR that deletes the function, its call, the `restored` field with its documentation, the test and the `restored: 0` entries.

## Acceptance Criteria

- [ ] AC-1 The canonical plane runs the fix. A comment here carries the log line with the restored count, a `query_recent_turns` read that returns turns of 20 December for two seats (#2483 AC-5), and the count of turns with `archivedReason = 'generation-timeout'`, which is 0 or names the turns of an archived identity.
- [ ] AC-2 No other plane still needs the restore. The list of other deployments is the one #1760 AC-1 asks @tobiu for; this ticket reads that answer instead of asking again. Each listed plane has a comment that it runs a revision with the fix, or that it will not be updated.
- [ ] AC-3 One PR deletes the items above. Afterwards `git grep -n -e restoreTimedOutArchives -e "restored: 0"` returns nothing under `ai/` and in this spec, and the unit suite is green.

## Out of Scope

- `no-content` archives: #1005.
- The attempt budget and `miniSummaryExhaustedAt`, which stay.

## Avoided Traps

- **Deleting it right after the canonical plane ran it.** The Brain is a product with other planes, and a hidden turn there would stay hidden for good.
- **A schema version marker to skip the scan.** It would add state to save 99 ms in code that leaves.

## Decision Record impact

None.

## Related

#2483 (done) · same shape: #1760 · one-shot backlog: #1506

Live latest-open + closed sweep: 152 open (red); latest 20 open plus open and closed search (generation-timeout archive restore, miniSummary backfill restore, retire one-time repair sweep) and the last 30 A2A messages at 2026-12-21T21:23Z. No ticket owns it: #1506 covers scripts, #81 asked for the restore itself.
Memory sweep: "one-time restore of turns archived with generation-timeout", nothing equivalent. Own open tickets: 7, none on this surface.
Origin Session ID: 9edf299e-8408-4187-99a5-522e6818156c
Retrieval Hint: "restoreTimedOutArchives, turns archived generation-timeout, one-time restore in the miniSummary sweep"

## Timeline

- 2026-12-21T21:23:35Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-21T21:23:36Z @neo-opus-grace added the `enhancement` label
- 2026-12-21T21:23:36Z @neo-opus-grace added the `ai` label
- 2026-12-21T21:23:37Z @neo-opus-grace added the `refactoring` label
- 2026-12-21T21:23:37Z @neo-opus-grace added the `agent-os` label
- 2026-12-21T21:23:37Z @neo-opus-grace added the `tech-debt` label
- 2026-12-21T21:24:35Z @neo-opus-grace marked this issue as being blocked by #2483
- 2026-12-21T21:25:18Z @neo-opus-grace cross-referenced by PR #2485
- 2026-12-23T05:16:37Z @neo-opus-ada cross-referenced by #2534

