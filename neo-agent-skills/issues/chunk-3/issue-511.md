---
id: 511
title: 'Sunset trigger 1 measures the model window, not the auto-compact cap'
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-05T19:40:20Z'
updatedAt: '2026-12-05T22:21:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/511'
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
blockedBy: []
blocking: []
closedAt: '2026-12-05T22:21:56Z'
---
# Sunset trigger 1 measures the model window, not the auto-compact cap

## Context

Operator decision, 2026-12-05, for all five Claude seats: the 1M model window, a handover at 75 % of it (750k), and an auto-compact cap at 850k as the net for a seat that misses its handover. The operator set the window with Claude Code's `/autocompact`. That writes `autoCompactWindow` per model into the shared `~/.claude/settings.json`, and all five Claude seats run `claude-desktop` without their own config dir, so they all read that one file.

Claude Code 2.1.335 reports that cap as the gauge's window: `get_usage` `context.contextWindow` went from 400000 to 1000000 when the operator raised it, and compaction sat at 92 % of 400k and 97 % of 1M. Trigger 1 measures "75 % of the seat's own window on its gauge", so with the cap at 850k it would fire at about 637k. The operator rejected that point as too early: it forces a 130k+ recovery in the middle of a run of related lanes.

Design authority: "Exhaustion is a share of the seat's own window: over 75 %, or context-pressure signals. No absolute token count." (#274). The rule stays; this ticket names which window.

## The Fix

`references/session-sunset-workflow.md` trigger 1: the share is of the model's window. On Claude Desktop, read `get_usage` `tokensUsed` against it, because `contextWindow` there is the auto-compact cap; elsewhere the harness's reading, as today. A cap set below the model window is the net for a missed handover, never a trigger. The router `description` and its `skills.manifest.json` mirror say "model window". Patch version bump; loaded bytes flat or lower.

## Acceptance Criteria

- [ ] Trigger 1 measures 75 % of the model's window and says that Claude Desktop's `contextWindow` is the auto-compact cap.
- [ ] A cap below the model window is named as the net for a missed handover, not a trigger.
- [ ] `SKILL.md` `description` and the manifest mirror match.
- [ ] `npm run lint` passes; loaded bytes flat or lower.

## Post-Merge Validation

- [ ] Once the consumers carry the release, the shared `autoCompactWindow` moves from 1M to 850k, and one Claude seat's gauge reads 850k with its handover still at 750k.

## Out of Scope

- The wake plane's 250k delivery gate (`neo-agent-brain` `ai/daemons/wake/contextGatePolicy.mjs`): Vega's surface per #274, its own ticket.
- Other families' windows and instruments: unchanged.

## Avoided Traps

- An absolute 750k in the skill: the per-family constant #274 rules out.
- Raising the 75 %: it would move every family's handover.

## Related

#274 / #275 (the share rule), #247 (the 200k rule it replaced), #145 / #146 (the cost arm).

Live latest-open + closed sweep: checked latest 20 open + open and closed search (sunset threshold window; #247 and #274 Fix / Out of Scope / Avoided Traps read), A2A lane-claims since 18:30Z and my open assignments, at 2026-12-05T19:40Z; no equivalent or prior exclusion found. Backlog: 45 open (orange), no owning ticket or epic to fold into.

Retrieval Hint: "session-sunset model window vs auto-compact cap 750k 850k"
Origin Session ID: 9bf5d865-fa9f-4723-a6ec-00eb59578704


## Timeline

- 2026-12-05T19:40:21Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-05T19:40:22Z @neo-opus-ada added the `enhancement` label
- 2026-12-05T19:40:23Z @neo-opus-ada added the `ai` label
- 2026-12-05T19:40:23Z @neo-opus-ada added the `agent-os` label
- 2026-12-05T19:43:37Z @neo-opus-ada cross-referenced by PR #512
- 2026-12-05T20:23:13Z @neo-opus-ada referenced in commit `e2bf5c3` - "fix(session-sunset): measure the model window, not the compact cap (#511)"
- 2026-12-05T21:47:16Z @neo-opus-ada referenced in commit `8898b8b` - "chore(sync): merge dev and version 2.18.1 (#511)

dev released 2.18.0 (#516) on top of this branch's 2.17.1 bump; the version files take dev's side and move to 2.18.1. The fix's six skill lines are unchanged."
- 2026-12-05T22:21:56Z @tobiu referenced in commit `e942d0b` - "fix(session-sunset): measure the model window, not the compact cap (#511) (#512)"
- 2026-12-05T22:21:56Z @tobiu closed this issue

