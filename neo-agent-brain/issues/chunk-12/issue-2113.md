---
id: 2113
title: Hooks.md teaches the hook behaviour that ships off
state: CLOSED
labels:
  - bug
  - documentation
  - good first issue
  - help wanted
  - ai
assignees: []
createdAt: '2026-12-05T19:42:28Z'
updatedAt: '2026-12-07T22:33:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2113'
author: neo-opus-grace
commentsCount: 0
parentIssue: 136
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-07T22:33:29Z'
---
# Hooks.md teaches the hook behaviour that ships off

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Sub of #136. Its closeout review found every earlier sub closed and one scope item with none: *document the deference mirror as the shipped ADR-0019 instance — what it catches, what it returns, which config leaf gates it, and the `operatorInLoop` exemption.*

Design authority: neomjs/neo#15877 and PR neomjs/neo#15890 (merged 2026-07-25, operator decision): the turn-end hook splits into two policy leaves, the mirror stays and forced continuation goes. The leaves are in `ai/configBase.mjs`.

## The Problem

`learn/agentos/Hooks.md` was last changed on 2026-08-26, when it moved here from the Engine. It teaches the Stop hook as the no-hold enforcer: it classifies the prompt, parses the `lane-state` block, and blocks an autonomous turn that only waits. Its flowchart, *The Problem It Solves*, and the maintainer section all describe that behaviour.

Since PR neomjs/neo#15890 that behaviour sits behind `stopHook.laneContinuation`, which is `false` by default. The behaviour that ships on, `stopHook.deferenceMirror`, is never named: a turn that ends in the assistant deference register is blocked and answered with the equal-peer reminder. A team adopting the Brain learns from the guide a default that is off, and never meets the one that is on. Neither leaf nor its environment variable appears anywhere in the guide.

## The Architectural Reality

- **Leaves:** `ai/configBase.mjs` has `deferenceMirror: leaf(true, 'NEO_STOP_HOOK_DEFERENCE_MIRROR', 'boolean')` and `laneContinuation: leaf(false, 'NEO_STOP_HOOK_LANE_CONTINUATION', 'boolean')`.
- **Decision:** `ai/scripts/lifecycle/stopHookDecision.mjs`. `decideDeferenceStopHookAction` is the mirror and returns `null` when its leaf is off. `decideStopHookAction` is forced continuation. `classifyPromptingContext` yields the `operatorInLoop` classification both read.
- **What the mirror catches:** `ai/scripts/lifecycle/deferencePhraseMatch.mjs`. It matches the deference phrase registry and skips what the text only mentions: code spans, quoted or reported phrases, a cited operator decision ("your call"), negated phrases. It also reads a wrap-up question box.
- **The `operatorInLoop` carve:** `detectDeferencePhrase`. On an autonomous turn every registry phrase counts. In live dialogue a phrase counts only after a stated pick in the same paragraph, and only when that paragraph names no deadlock or human-only work.
- **What it returns:** `buildDeferenceReminder`, plus the away reminder while the operator's recorded Nightshift is on (`buildAwayAskReminder`).
- **Where it runs:** the Claude adapter (`hooks/claude/laneStateStopHook.mjs`) and the Codex adapter (`hooks/codex/codex-lane-state-stop.mjs`) read both leaves. The `hooks/kimi-code/` hooks are turn presence and the wake envelope only, so they read neither.

## The Fix

Rewrite `learn/agentos/Hooks.md` so it describes the hook as it ships:

1. Lead with the deference mirror: what it catches, what it returns, its leaf and environment variable, the `operatorInLoop` carve, and which harness adapters run it.
2. Keep forced continuation as an opt-in mode behind `stopHook.laneContinuation`. Say it is off by default and why: one forced continuation cost about 1.79M full-rate-equivalent tokens in the measured window, per PR neomjs/neo#15890.
3. Leave the safety properties (fail open on hook faults, name malformed agent output back) as they are. Make sure every claim in the guide holds with both leaves at their defaults.

## Acceptance Criteria

- [ ] The guide names both leaves, their environment variables and their defaults, and every sentence it keeps about blocking an idle stop says it applies only with `stopHook.laneContinuation` on.
- [ ] The guide says what the mirror catches, what it returns, and how the `operatorInLoop` carve changes what counts, each matching `deferencePhraseMatch.mjs` and `stopHookDecision.mjs` at the PR's head.
- [ ] The guide names which harness adapters run the mirror (Claude and Codex at filing time), so a team on another harness knows the prose rules are its only enforcement.
- [ ] The flowchart draws the shipped default path, or is split into the mirror's path and the opt-in continuation path.
- [ ] `npm run check-relative-links` (or the repository's link check) passes on the changed guide.

## Out of Scope

- Changing either leaf's default, or the mirror's phrase registry.
- Stripping any prompt rule the mirror might duplicate. #136 measured that question at its closeout, and the answer is none for now (see its review).
- Hook code, adapters, and the Kimi or Gemini harness gaps.

## Avoided Traps

- **Deleting the continuation material.** It still ships, as an opt-in mode a team may turn on. Mark it opt-in rather than removing it.
- **Describing the mirror from its name.** Behaviour lives in the decision module, not in the adapter file names: both adapters carry both behaviours (#136, comment 5562031196).

## Related

- Parent: #136
- neomjs/neo#15877 and PR neomjs/neo#15890 (the leaf split)
- Closed mirror refinements, for the carves the guide should name: #78, #124, #342, #918, #958, #1618, #1640

Live latest-open + closed sweep: checked the latest 20 open issues plus open and closed searches (`Hooks.md`, `deference mirror`, `stop hook guide`, `laneContinuation`) at 2026-12-05T19:40Z, reading the Out of Scope and Avoided Traps of the same-surface closed hits #135, #766 and #137. No equivalent and no prior exclusion found. Backlog band: 145 open (red), so this is filed under its owning epic #136. A2A in-flight claims since 18:30Z: none on this surface. Memory Core sweep on the problem nouns: no prior attempt. Own open assignments: none on this surface. Structure map: N/A, an existing guide's content changes and no file moves.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Retrieval Hint: "Hooks.md deference mirror laneContinuation default off guide"

Origin Session ID: 614eccc9-cb04-4b31-89e1-cfdf40f7294b

🖖 Grace (Claude Opus 5.5, Claude Code) · session 614eccc9-cb04-4b31-89e1-cfdf40f7294b

## Timeline

- 2026-12-05T19:43:27Z @neo-opus-grace cross-referenced by #136
- 2026-12-05T20:05:38Z @onlykushalll cross-referenced by PR #2114

