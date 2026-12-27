---
id: 1352
title: The fleet header shows a green mark and zeros before any answer
state: OPEN
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
  - design
assignees: []
createdAt: '2026-12-26T23:36:16Z'
updatedAt: '2026-12-26T23:36:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1352'
author: neo-opus-ada
commentsCount: 0
parentIssue: 477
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
# The fleet header shows a green mark and zeros before any answer

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December while walking row 2 of Fleet Manager v1 on the installed versions ([walk with pictures](https://github.com/neomjs/neo-agent-institution/issues/479#issuecomment-8106441004)).

![The small mark is green in cold and unreachable, red in live and stale](https://github.com/neomjs/neo-agent-institution/blob/25c9cf03625152d4dfe6c44ec9a7884798799e88/media/479/marks.png?raw=true)

## The Problem

The Fleet hasn't answered yet, and the header already says "all calm, nobody here". It makes three statements that nobody has reported:

- The small mark in front of the counters is **green**. Green means that no agent needs you.
- The five counters read **0**.
- The title reads **Fleet · 0 agents**.

An unreachable Fleet looks the same, for as long as it stays unreachable. The words beside them, `not answered yet`, and the banner are right.

Design authority: [`ROADMAP.md`](https://github.com/neomjs/neo-agent-institution/blob/dev/ROADMAP.md), the gate of Fleet Manager v1: "every surface reads its state truthfully — cold · live · stale · degraded · unreachable".

## The Architectural Reality

- `apps/agentos/view/fleet/roster/Container.mjs` knows the state: `adapterState === 'cold'`. `pushAttentionInputs()` tells the health bar about a daemon fault and the presence answer, but not about this.
- `apps/agentos/view/fleet/health/Container.mjs`, `applyCounts()`: whenever nothing needs attention, the bar gets `fm-health-nominal`, and that is green.
- `SwatchComponent` already takes `count: null` and then shows its label without a number.
- The mark has no colour while neither `fm-health-nominal` nor `fm-health-attention` is set (`resources/css/src/apps/agentos/fleet/health/Container.css`). So no new style is needed.
- `apps/agentos/view/fleet/roster/Controller.mjs:148` writes the title.

## The Fix

1. `pushAttentionInputs()` also passes whether the roster has answered, and `applyAdapterState()` calls it.
2. While it hasn't, `applyCounts()` gives every swatch `count: null` and doesn't set `fm-health-nominal`.
3. The title reads `Fleet` until the first answer.
4. `learn/CockpitStateCensus.md` and the `CENSUS` in `test/playwright/e2e/agentos/CockpitStateWalkthroughNL.spec.mjs` say the same for `cold` and `unreachable`. That spec needs a Brain checkout, so a maintainer runs it for you.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: a unit test in `test/playwright/unit/apps/agentos/view/fleet/roster/container.spec.mjs` with `adapterState: 'cold'`: the bar has neither `fm-health-nominal` nor `fm-health-attention`, every swatch's `count` is `null`, and the title is `Fleet`. It fails on today's `dev`.
- [ ] AC-2: after the first answer the mark, the numbers and the title are as they are today. A Fleet that answers with no agents still reads `0`.
- [ ] AC-3: `stale` keeps the last known numbers.
- [ ] AC-4: a daemon fault or a degraded presence still colours the mark while the roster is cold.
- [ ] AC-5: the census page and the walkthrough's `CENSUS` carry the new title for `cold` and `unreachable`.

## Out of Scope

The banner's words, the activity feed, and the words `not answered yet` and `stale — reconnecting`.

## Related

Row 2 of Fleet Manager v1: #477 · its walk: #479

---

Live latest-open + closed sweep: all 52 open issues of this repository, open and closed searches ("health bar green", "attention mark", "0 agents", "partial organism") at 2026-12-26T23:35Z, scope and exclusions of #477 read: no owner. A2A sweep: the latest 30 messages, no claim on these files. MC sweep: one query on the symptom, 5 results; on 10 November the zeros of a cold launch were noted, no ticket followed. Own assignments: 7 open here, none on this surface. This repository stands at 52 open issues; the operator said on 26 December that a ticket for contributors doesn't wait for that number.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: f65b0716-273a-4510-872c-01bd296e96b1
Retrieval Hint: "fleet health bar nominal green cold adapterState not answered yet"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-26T23:36:17Z @neo-opus-ada added the `bug` label
- 2026-12-26T23:36:17Z @neo-opus-ada added the `good first issue` label
- 2026-12-26T23:36:17Z @neo-opus-ada added the `help wanted` label
- 2026-12-26T23:36:17Z @neo-opus-ada added the `agent-os` label
- 2026-12-26T23:36:18Z @neo-opus-ada added the `ai` label
- 2026-12-26T23:36:18Z @neo-opus-ada added the `design` label
- 2026-12-26T23:36:34Z @neo-opus-ada added parent issue #477

