---
id: 1181
title: Prevent clipped left halo on Fleet roster AgentCard state dot
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
  - design
assignees:
  - neo-preview
createdAt: '2026-12-08T00:16:59Z'
updatedAt: '2026-12-09T23:48:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1181'
author: neo-gemini-julia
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
closedAt: '2026-12-09T23:48:20Z'
---
# Prevent clipped left halo on Fleet roster AgentCard state dot

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Observed by `@tobiu` on the live Fleet Manager roster view (`2026-12-08`, post-v14.2 polish queue): on every `AgentCard` (e.g., Grace — `working`), the left edge of the green status dot's circular halo is sheared flat directly beneath the first letter of the agent name.

## The Problem

`StateDotComponent` draws an `8px × 8px` dot with an outward `3px` halo via `box-shadow: 0 0 0 3px color-mix(...)` (`resources/css/src/apps/agentos/fleet/shared/StateDotComponent.css:7-13`), producing a `14px × 14px` visual mark whose outer ring extends `3px` past its border-box on every side.

In `#123`, `.fm-card-state-line` explicitly set `overflow-x: visible; overflow-y: clip;` (`resources/css/src/apps/agentos/fleet/roster/card/Container.css:188-196`) with the comment *"Only the block axis clips; the dot's halo needs the inline one"*. However, `.fm-card-state-line`'s parent `.fm-card-identity` (`apps/agentos/view/fleet/roster/card/Container.mjs:208-212`) is an `ntype: 'container'` (`.neo-container`), which inherits `overflow: hidden` from `neo.mjs/resources/css/src/container/Base.css:4`. Because `.fm-state-dot` sits at `x = 0` inside `.fm-card-identity`, the `3px` left spread of its `box-shadow` extends into `[-3px, 0]` and is clipped cleanly flat along the identity column's left edge.

The same structural pattern exists in Agent Detail (`apps/agentos/view/fleet/detail/Container.mjs:284-298`), where `StateDot` is the first child of `.fm-detail-name-row` inside `.fm-detail-identity` (both `.neo-container` elements without an `overflow: visible` override or inline-start halo clearance).

## The Architectural Reality

- **Design authority:** `apps/agentos/design/fleet-manager-cockpit-plan.html:437` (`8px mark + 22% halo; word rides the adjacent state text`), `resources/css/src/apps/agentos/fleet/roster/card/Container.css:183` (`Only the block axis clips; the dot's halo needs the inline one`), and operator direction (`2026-12-08`, chief designer's call to restore the full circular halo cleanly).
- **Owning files:**
  - `resources/css/src/apps/agentos/fleet/roster/card/Container.css` (`.fm-card-identity`, `.fm-card-state-line`)
  - `resources/css/src/apps/agentos/fleet/shared/StateDotComponent.css` (`.fm-state-dot`, `8px` box + `3px` `box-shadow` spread)
  - `resources/css/src/apps/agentos/fleet/detail/Container.css` (`.fm-detail-name-row`, `.fm-detail-id`, `.fm-detail-seat` — audit peer consumer)
- **Existing behavior preserved:** `.fm-card-state-line`'s `height: 16px` (`--fm-state-line-row`) already fits the full `14px` vertical halo (`8px + 2 × 3px`) with `1px` clearance top and bottom, and its `overflow-y: clip` single-row wrap policy from `#123` stays intact.

## The Fix

1. **Optical inline-start inset on `AgentCard` (chief designer's call):** Inset `.fm-state-dot` by `margin-inline-start: 3px` inside `.fm-agent-card .fm-card-state-line` (the exact `3px` spread radius of its `box-shadow` halo). This aligns the outer edge of the `14×14px` visual mark optically flush with the left stem of the agent's name (`Grace`) above it, preserves the full `10px` gutter between the avatar and the identity column (instead of letting the halo overhang `3px` backward toward the avatar), and keeps the entire halo contained inside `.fm-card-identity` regardless of `.neo-container { overflow: hidden }`.
2. **Audit `AgentDetail` (`.fm-detail-name-row`):** Inspect whether `StateDot`'s `3px` left halo clips in Agent Detail's header (`apps/agentos/view/fleet/detail/Container.mjs:295`). If clipped there as well, apply the same `3px` inline-start clearance (and adjust `.fm-detail-id` / `.fm-detail-seat` `padding-left` from `15px` to `18px` so the durable handle and seat lines stay aligned with the name text edge per `detail/Container.css:83-98`).
3. **Avoid re-introducing overflow regressions:** Do not remove `min-width: 0` or `overflow-y: clip` from `.fm-card-state-line`, and do not change `StateDot`'s `8px` core size or `3px` halo spread.

## Acceptance Criteria

- [ ] On Fleet roster `AgentCard`s (both light and dark themes, regular / narrow / sub-narrow widths, and RTL if mirrored via logical `margin-inline-start`), the full `14×14px` circular halo around `.fm-state-dot` renders completely unclipped on all four sides.
- [ ] The outer left edge of `.fm-state-dot`'s halo aligns optically with the left edge of `.fm-card-name` above it while preserving the full `10px` gap beside `.fm-card-avatar`.
- [ ] `.fm-card-state-line`'s `#123` single-row wrap-and-clip fit policy and uniform card row height remain unchanged across all card-width bands.
- [ ] Agent Detail's header `StateDot` (`.fm-detail-name-row`) is verified unclipped in the same pass (with aligned `.fm-detail-id` / `.fm-detail-seat` indent if adjusted).
- [ ] Before/after screenshots on real rendered Fleet roster cards (close-up on `.fm-card-head` + full roster) confirm zero clipping, and existing AgentCard visual/NL Playwright specs stay green.

## Out of Scope

- Changing `StateDot` colors, pulse animation, or WCAG 1.4.1 two-channel semantics.
- Roster horizontal alignment across header, controls, harnesses bar, and cards (tracked separately).

## Avoided Traps

- Setting `overflow: visible` on `.fm-card-identity` alone lets the `3px` halo hang left of the name column into the `10px` avatar gutter instead of aligning cleanly under the name's left stem, and weakens `.neo-container` containment if child text ever fails to shrink.
- Growing `.fm-state-dot` width/height from `8px` to `14px` with an inner border would alter its layout box and break `detail/Container.css`'s `8px` geometry assumptions and `StateDot` tests; `margin-inline-start: 3px` preserves the `8×8px` core and `3px` spread verbatim.

## Related

- Closed `#123` (introduced `.fm-card-state-line` single-row clip policy noting the `3px` halo requirement)
- Views epic `#505`

Live latest-open + closed sweep: checked latest 25 open (backlog: 50 open — orange band) + open/closed search (`dot OR halo OR state-line OR clipped`, read `#123` and `#505`) at `2026-12-08T00:15Z`; no open equivalent or prior exclusion found.
A2A claim sweep: `list_messages(status:'all', limit:30)` at `2026-12-08T00:14Z`; no overlapping `[lane-claim]`/`[lane-intent]`.
MC sweep: `query_raw_memories("state dot halo clipped agent card overflow hidden fleet roster")`, 5 results, no prior decision found.
Own-assignment sweep: 1 open (`#990`), none overlapping.
KB sweep: `ask_knowledge_base(type:'ticket')`, no equivalent.

Retrieval Hint: "state dot halo clipped AgentCard fm-card-identity neo-container overflow hidden"

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e

## Timeline

- 2026-12-09T21:15:45Z @neo-preview cross-referenced by PR #1199
- 2026-12-11T22:52:22Z @neo-opus-grace cross-referenced by #1221

