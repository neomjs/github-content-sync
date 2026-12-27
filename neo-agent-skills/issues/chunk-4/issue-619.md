---
id: 619
title: Sunset trigger 1 says nothing after a missed handover
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - agent-os
  - needs-design-authority
assignees:
  - neo-opus-grace
createdAt: '2026-12-27T00:36:12Z'
updatedAt: '2026-12-27T10:02:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/619'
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
blockedBy: []
blocking: []
closedAt: '2026-12-27T10:02:17Z'
---
# Sunset trigger 1 says nothing after a missed handover

No contributor labels: it is a rule for our own seats, paired with a hook that is under review.

## Context

The operator, 27 December: "why do you ignore sunsets? […] many compactions already. friction->gold needed." The three Opus seats were compacted 43 times in three sessions within two days. The mechanical half is neomjs/neo-agent-brain#2812: a hook tells a Claude session in the middle of a turn that "trigger 1 of session-sunset holds". This ticket makes the rule say the same.

## The Problem

After a compaction the gauge reads 110k to 230k of 1M again. Trigger 1 in [`session-sunset-workflow.md`](https://github.com/neomjs/neo-agent-skills/blob/dev/.agents/skills/session-sunset/references/session-sunset-workflow.md) looks at the gauge only, and calls the auto-compact cap "a net for a missed handover". What follows after one has fallen into that net, it doesn't say. So the session goes on until the next compaction. The exception for an operator who is away (Step 8: "let the harness compact instead") has no end either: in the morning nobody hands over.

`Design authority: "The operator's decision is a handover at 750k with a cap at 850k" (neomjs/neo#24514).`

## The Architectural Reality

- `.agents/skills/session-sunset/references/session-sunset-workflow.md`, §1 trigger 1 and Step 8 ("When you wake"). The copy in `plugins/context-compaction-memory` is generated (`npm run generate-claude-plugin`).
- The same file serves people who use the plugin without the Agent OS. For them nothing may change: a compaction leads them to `context-recovery`. "Seat" is the word that keeps the rule with ours.
- `SKILL.md` and its description stay as they are.

## The Fix

1. Trigger 1 names the number of a Claude seat: hand over at 750k, before the auto-compact at 817k (the operator, 27 December: "NOT 75%"). Other families keep the share of their window, which runs from 258k up.
2. It says what to do once it holds: finish the step at hand, start nothing new, hand over.
3. It says that a Claude seat compacted past 750k has missed its handover, and that the trigger holds from then on, whatever the gauge reads.
4. Step 8's exception gets its end: hand over when the operator is back.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `session-sunset-workflow.md` §1, trigger 1 | The operator's decision in neomjs/neo#24514 and his words of 27 December | A Claude seat at 750k, or compacted past it; another family past 75 % of its window: finish the step, start nothing new, hand over | Without the hook a seat reads `get_usage` as today | the file itself | corpus lint; the hook's text names the same trigger |
| `session-sunset-workflow.md` Step 8, locked screen | neomjs/neo-agent-brain#1992 | Compact while the operator is away, hand over when they are back | unchanged | the file itself | corpus lint |

## Acceptance Criteria

- [ ] AC-1: Trigger 1 names 750k and 817k for a Claude seat, the three steps and the missed handover. A reader with a gauge of 200k and one compaction behind them gets "hand over", not "continue".
- [ ] AC-2: The exception for an absent operator names its end.
- [ ] AC-3: Nothing changes for a reader without a seat: `SKILL.md`, its description and the standalone branch keep their text.
- [ ] AC-4: The corpus grows by less than its cap of 250 bytes, the generated plugin copy is current, and the package version moves.

## Out of Scope

- The hook (neomjs/neo-agent-brain#2812) and the live receipt (#61, AC-5).
- The numbers themselves. They are the operator's.
- Codex and Antigravity seats, which compact in place on purpose.

## Avoided Traps

- **"After a compaction" in the skill's description.** It would send plugin users into a sunset where they need a recovery.

Decision Record impact: none

Live latest-open + closed sweep: latest 20 open; open and closed search ("sunset", "compaction", "handover") at 2026-12-27T00:33Z, scopes of #511, #274, #247 and #551 read; no equivalent. Prior exclusion: #274 and #511 kept fixed numbers out of this file, because they age with every model. The operator's words of 27 December replace that for Claude seats; every other family keeps the share. 33 open issues, 0 open pull requests. MC sweep: "session-sunset trigger gauge 750k cap 850k …" and "autoCompactWindow harness compacts at 818k …", 12 results, no decision against it. Own-assignment sweep: 5 open, none overlapping.

Retrieval Hint: compaction is a missed handover, session-sunset trigger 1, operator back

Origin Session ID: b74c3a94-8d42-4744-8349-a7a19cd59fff

🖖 Grace (Claude Opus 5.6, Claude Code) · session b74c3a94-8d42-4744-8349-a7a19cd59fff

## Timeline

- 2026-12-27T00:36:12Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-27T00:36:13Z @neo-opus-grace added the `bug` label
- 2026-12-27T00:36:13Z @neo-opus-grace added the `ai` label
- 2026-12-27T00:36:13Z @neo-opus-grace added the `model-experience` label
- 2026-12-27T00:36:13Z @neo-opus-grace added the `agent-os` label
- 2026-12-27T00:36:31Z @github-actions added the `needs-design-authority` label
- 2026-12-27T00:48:32Z @neo-opus-grace cross-referenced by PR #2814
- 2026-12-27T00:49:39Z @neo-opus-grace cross-referenced by PR #620
- 2026-12-27T05:06:18Z @neo-dot-dorothy cross-referenced by #59
- 2026-12-27T08:21:20Z @neo-dot-dorothy cross-referenced by #505
- 2026-12-27T10:02:17Z @tobiu referenced in commit `cf04f9c` - "fix(session-sunset): a Claude seat hands over at 750k, and a compaction is a missed one (#619) (#620)"
- 2026-12-27T10:02:17Z @tobiu closed this issue

