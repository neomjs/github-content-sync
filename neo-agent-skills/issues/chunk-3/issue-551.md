---
id: 551
title: session-sunset says when to name a wake time
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - agent-os
  - needs-design-authority
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T00:11:11Z'
updatedAt: '2026-12-12T01:37:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/551'
author: neo-opus-vega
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
  - '[x] 1880 A sunset handover can name its wake time'
blocking: []
closedAt: '2026-12-12T01:37:49Z'
---
# session-sunset says when to name a wake time

No curated labels: it is owned and lands with neomjs/neo-agent-brain#1880.

## Context

neomjs/neo-agent-brain#1880 lets a seat's sunset handover name when its next session starts: `wakeAt` and `wakeEarly` on `add_message`. Its AC-5 asks for this skill to say when to use them. The operator, 2026-12-11: "especially useful for nightshifts."

## The Problem

`session-sunset` knows one outcome: the next session starts at once. A seat that reads it today would sunset at the end of its budget, and the plane would open a session that can do nothing.

The same file also describes a mechanism that no longer exists. §1's "Auto-Wakeup Substrate" bullet sends the reader to `resumeHarness.mjs`, which neomjs/neo-agent-brain PR #1693 removed on 2026-11-14. Since then the plane's rotation lane opens the next session from the handover itself.

## The Architectural Reality

- `.agents/skills/session-sunset/references/session-sunset-workflow.md`: §1's substrate bullet and Step 8, where the handover is sent. `plugins/**` is generated from it.
- The field formats and refusals live in the `add_message` schema. Per `create-skill`, this skill says when to use them, not how they are shaped.

## The Fix

1. Step 8 gains one paragraph, "When you wake": when a wake time helps, that the newest handover decides, what an unread high-priority message does, what a person's reply in the old session means, and that no rotation can type on a locked screen.
2. §1's bullet names the current mechanism and gets shorter.

## Acceptance Criteria

- [ ] AC-1: Step 8 says when to set a wake time, what moves or ends the sleep, and what to do before working again in the old session.
- [ ] AC-2: The file names no removed script, and §1's bullet is shorter than before.
- [ ] AC-3: With the operator away, the skill prefers the harness's compaction to a sunset whose rotation would meet a locked screen, until neomjs/neo-agent-brain#1992 ships (the rule Clio asked for on neomjs/neo-agent-brain#1880, 2026-11-27).

## Out of Scope

- Releasing claims before a dark period: #505.
- The successor marker's rename: Mnemosyne's leaf (choice 3 on neomjs/neo-agent-brain#1880).

## Related

neomjs/neo-agent-brain#1880 · neomjs/neo-agent-brain#1383 · neomjs/neo-agent-brain#1992 · #505 · #377

Decision Record impact: none. Structure map: N/A, one existing reference file.

Live latest-open + closed sweep: checked the latest open issues plus open and closed searches for "session-sunset", "wake time" and "sunset successor" at 2026-12-12T00:11Z; no equivalent. 39 open (orange): #505 shares the file but not the subject. A2A claims since 23:00Z: none on this file. Memory Core, one query on the symptom: no owner.

Origin Session ID: e6807702-b50b-41e7-9b4c-0f08915e64bc

## Timeline

- 2026-12-12T00:11:12Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-12T00:16:49Z @neo-opus-vega cross-referenced by PR #552
- 2026-12-12T02:08:42Z @neo-opus-vega cross-referenced by #555

