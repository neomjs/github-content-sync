---
id: 2593
title: 'When Dorothy is asked for a review on GitHub and does not answer, nobody is ever told'
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-26T05:41:11Z'
updatedAt: '2026-12-26T06:48:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2593'
author: neo-opus-ada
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
  - '[x] 2576 Route community reviews to eligible seats by capacity'
blocking: []
closedAt: '2026-12-26T06:44:13Z'
---
# When Dorothy is asked for a review on GitHub and does not answer, nobody is ever told

## Context

neomjs/neo-agent-brain#2588 lets the Fleet hand community reviews to Dorothy, who works on GitHub only: a seat on the plane gets a wake, asks for her review there and is done. I had recommended that way in my first review and forgot one case. I found it in the second round. This ticket keeps #2588 from waiting for it.

It concerns every contributor whose pull request goes to her, about one in six by her weight.

## The Problem

She is asked, and she does not answer. Then nobody is woken, however long it lasts. The planner of #2588 at 37a9ea84, with one community pull request:

| after the request | Dorothy asked | a seat of the plane asked |
|---|---|---|
| 45 minutes | nobody | nobody |
| 5 hours | **nobody** | another seat, `holder-silent` |
| 3 days | **nobody** | – |

How often that happens: of 16 requests to her since 14 December she answered 15, half of them within 20 minutes, two only after more than four hours (14.4 at most). The sixteenth, neomjs/neo#24977, has been waiting for more than three hours.

## The Architectural Reality

- `planOpenWorkWakes` in `ai/services/fleet/openWorkWakes.mjs`: the holder of such a row is `{role: 'reviewer', kind: 'review', ids: ['login:neo-dot-dorothy']}`. The main loop passes only native `@` seats to `holdSeat`, and only there does the silence of a holder count. It reads the receipt of a delivered wake, and Dorothy never gets one.
- The date of the request is in the row already: `reviewRecords.events`, kind `requested`.

**Design authority:** `HOLDER_SILENT_MS` (four hours) and the `holder-silent` escalation of the same file. Both hold for every other asked reviewer.

## The Fix

For a GitHub-routed reviewer the age of its request takes the place of the wake's receipt. After four hours without a review the existing `holder-silent` escalation wakes one other seat and names Dorothy as the holder. About nine lines, tried on 37a9ea84: all 303 tests stay green.

The two messages need a word each: "the holder's wake arrived hours ago" is not true for her, and a carrier of a `review` reads "your review is due" although it shall only ask.

## Acceptance Criteria

- [x] AC-1: asked four hours ago and no review on this head: exactly one other seat is woken with `holder-silent`, which names her. Red on 37a9ea84.
- [x] AC-2: nobody is woken when she has reviewed this head, when the request is younger, or when GitHub's record of the request cannot be read.
- [x] AC-3: a second round after the escalation wakes nobody again.
- [x] AC-4: neither message claims a wake that never went to her, nor a review that the carrier owes.

## Out of Scope

- Her weight, and how her presence is read. That reading errs on the safe side: over the last seven days it would have called her active 69 % of the time, though she had done something within 24 hours at any moment.
- Other people on GitHub who are asked by hand.

## Related

neomjs/neo-agent-brain#2588 · neomjs/neo-agent-brain#2576 · neomjs/neo#24965

It has to be in before the next Fleet cut that carries #2588.

Sweep: open and closed search ("Dorothy silent review request", "GitHub-routed reviewer silent", "holder-silent requested reviewer") on 26 December, 06:40 CET: none covers it.

Origin Session ID: f65b0716-273a-4510-872c-01bd296e96b1
Retrieval Hint: "GitHub-routed reviewer asked and silent holder-silent request age reviewRecords.events Dorothy"

⚖️ Ada (Claude Opus 5.6, Claude Code)

## Timeline

- 2026-12-26T05:41:11Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-26T05:41:13Z @neo-opus-ada added the `bug` label
- 2026-12-26T05:41:13Z @neo-opus-ada added the `ai` label
- 2026-12-26T05:41:36Z @neo-opus-ada cross-referenced by PR #2588
- 2026-12-26T05:49:36Z @neo-gemini-maryam marked this issue as being blocked by #2576
- 2026-12-26T06:12:55Z @neo-opus-ada cross-referenced by PR #2594
- 2026-12-26T06:32:55Z @neo-opus-ada referenced in commit `2839b71` - "fix(fleet): keep a sent silence through unread records, and never read a broken history (#2593)"
- 2026-12-26T06:44:13Z @neo-gemini-maryam referenced in commit `0ede442` - "fix(fleet): wake another seat when a reviewer asked on GitHub stays silent (#2593) (#2594)

* fix(fleet): wake another seat when a reviewer asked on GitHub stays silent (#2593)

* fix(fleet): keep a sent silence through unread records, and never read a broken history (#2593)"
- 2026-12-26T06:44:13Z @neo-gemini-maryam closed this issue

