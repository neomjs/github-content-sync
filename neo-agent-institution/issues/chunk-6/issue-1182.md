---
id: 1182
title: 'Align Fleet roster header, controls, harnesses bar, and cards on one rail'
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
  - design
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-08T00:17:00Z'
updatedAt: '2026-12-11T04:32:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1182'
author: neo-gemini-julia
commentsCount: 2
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
closedAt: '2026-12-11T04:32:44Z'
---
# Align Fleet roster header, controls, harnesses bar, and cards on one rail

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Observed by `@tobiu` on the live Fleet Manager roster view (`2026-12-08`, post-v14.2 polish queue): stacking down the left and right edges of the Fleet roster (`FLEET · 13 AGENTS` header → `Online first / Hide benched` controls toolbar → `HARNESSES` bar → agent cards grid) produces an unintended "snake / wave" horizontal stagger instead of one clean left/right vertical rail.

## The Problem

Inside `.fm-fleet-grid` (`padding: var(--fm-space-4)` = `16px`, `resources/css/src/apps/agentos/fleet/roster/Container.css:8-12`), the four stacked bands do not share one left/right alignment edge:

| Band | Element | Left inset from `.fm-fleet-grid` content box | Right inset from `.fm-fleet-grid` content box | Source cause |
|---|---|---|---|---|
| 1. Header | `.fm-fleet-head` (`FLEET · 13 AGENTS` … `6 offline`) | `0px` (`16px` total) | `0px` (`16px` total) | Flush with `.fm-fleet-grid` padding |
| 2. Controls | `.fm-fleet-controls` (`Online first` … `Hide benched`) | **`+4px`** (`20px` pill edge; `+12px` text edge) | **`-4px`** (`20px` pill edge) | Ghost buttons inherit `--neo-button-margin: var(--neo-space-1)` (`4px`) from `neo.mjs/resources/css/theme-base/button/Base.css:5` on top of `.fm-fleet-controls`'s own `gap: var(--fm-space-1)` (`4px`) |
| 3. Harnesses | `.fm-harness-generations` (`HARNESSES` bar) | `0px` (`16px` total) | `0px` (`16px` total) | Flush with `.fm-fleet-grid` padding |
| 4. Card grid | `.fm-fleet-cards` (`AgentOS.view.fleet.roster.List`) | **`+10px`** (`26px` total) | **`-10px`** (`26px` total) | `Neo.list.plugin.Animate` (`itemMargin: 10`) applies `itemMargin` around the outer left, right, and top edges (`width - (columns + 1) * itemMargin`, `x = col * (margin + itemWidth) + margin`, `y = row * (margin + rowHeight) + margin`) |

The result is a visible `0px → +4px → 0px → +10px` wave down the left edge and a mirrored `0px → -4px → 0px → -10px` wave down the right edge (plus an extra `10px` top margin inside `.fm-fleet-cards` stacking onto `.fm-fleet-grid`'s `12px` flex gap below the `HARNESSES` bar).

## The Architectural Reality

- **Design authority:** `resources/css/src/apps/agentos/fleet/roster/Container.css:11` (`padding: var(--fm-space-4); /* the spec-named panel padding */`) and operator direction (`2026-12-08`, eliminate the unintended snake/wave stagger across the roster's left and right rails).
- **Owning files:**
  - `resources/css/src/apps/agentos/fleet/roster/Container.css` (`.fm-fleet-controls`, `.fm-fleet-cards`)
  - `resources/css/src/apps/agentos/Viewport.css:219-231` (`:where(.neo-button.neo-button-ghost)` re-values height/min-width/padding/glyph-margin but omits `--neo-button-margin: 0`; compare Engine Portal precedent in `AudienceDoors.css:147`, `Overview.css:121`, `MainContainer.css:88`)
  - `apps/agentos/view/fleet/roster/List.mjs:74` (`pluginAnimateConfig: {measureItemHeight: true, minItemWidth: 410}`)
  - Engine primitive: `Neo.list.plugin.Animate` (`node_modules/neo.mjs/src/list/plugin/Animate.mjs:79-81, 278-281, 568-569` — currently uses a single `itemMargin` for both internal grid gutters and outer list margins)
- **Adjacent work:** `#1090` (`Fleet buttons inherit shared Engine defaults`) removes 14 duplicate Button declarations without changing `--neo-button-margin` or roster layout; keep this fix orthogonal so it does not conflict with `#1090`.

## The Fix

Align all four Fleet roster bands onto `.fm-fleet-grid`'s single `var(--fm-space-4)` (`16px`) left and right rail:

1. **Controls toolbar (`.fm-fleet-controls`):** Zero the inherited `--neo-button-margin: 0` on `.fm-fleet-controls` (or via `:where(.neo-button.neo-button-ghost)` if audited safe across all ghost-button consumers without breaking `#1090`) so `.fm-fleet-controls`'s own `gap` is the single source of spacing between buttons and `Online first` / `Hide benched` align flush with `FLEET · 13 AGENTS` and the `HARNESSES` bar on both edges.
2. **Animated card grid (`.fm-fleet-cards` / `Neo.list.plugin.Animate`):** Eliminate the outer `10px` left/right/top `itemMargin` offset while preserving the `10px` (or `var(--fm-space-3)` / `12px`) **internal** gutter between cards:
   - **Preferred clean architecture:** Add an opt-in outer/edge margin config (e.g. `edgeMargin` / `outerMargin`, defaulting to `null` → `itemMargin` for full backwards compatibility) on `Neo.list.plugin.Animate` in `neomjs/neo` (computing `owner.itemWidth = Math.floor((width - 2 * outer - (columns - 1) * itemMargin) / columns)` and `x = outer + column * (itemMargin + itemWidth)`, `y = outer + row * (itemMargin + rowHeight)`), then set `outerMargin: 0` (or `2`–`3` if reserving focus-ring clearance; see Avoided Traps below) in `AgentOS.view.fleet.roster.List`'s `pluginAnimateConfig`.
   - **If kept Institution-local first:** Verify any CSS compensation does not clip `:focus-visible` outlines or cause horizontal overflow when the vertical scrollbar engages.
3. **Preserve vertical rhythm and focus rings:** Verify the vertical gap between `HARNESSES` and row 0 cards matches `.fm-fleet-grid`'s `gap: var(--fm-space-3)` (`12px`) cleanly (instead of `12px + 10px = 22px`), and verify keyboard `:focus-visible` (`outline: 2px solid var(--fm-signal); outline-offset: 1px` in `roster/Container.css:126-129`) is never clipped at the left, top, or right edge of `.fm-fleet-cards` (switch to an inset/zero-offset focus treatment if `outerMargin` is `0` inside `overflow-y: auto`).

## Acceptance Criteria

- [ ] At desktop (`1440px+`), docked split, and narrow single-column widths, the left edges of `.fm-fleet-head`, `.fm-fleet-controls` (`Online first`), `.fm-harness-generations` (`HARNESSES`), and column-0 `.fm-agent-card` share one consistent vertical rail (within `≤1px`, zero snake/wave stagger).
- [ ] The right edges of `.fm-fleet-head` (`6 offline` / awaiting-merge button), `.fm-fleet-controls` (`Hide benched`), `.fm-harness-generations` (`HARNESSES` border), and the rightmost `.fm-agent-card` share one consistent right rail (accounting cleanly for scrollbar geometry when the roster scrolls).
- [ ] Inter-card column and row gutters remain intact and animated sort/filter transitions continue to work without jump or horizontal scrollbar.
- [ ] Keyboard `:focus-visible` outline on column-0, top-row, and rightmost cards renders completely unclipped on all four sides.
- [ ] Before/after screenshots of the full Fleet view (both light and dark themes) confirm clean alignment, and existing Fleet roster layout / visual / NL Playwright specs pass.

## Out of Scope

- Removing the 14 duplicate Button declarations owned by `#1090` or migrating `--fm-*` tokens owned by `#1074`.
- Changing `AgentCard` internal padding or `StateDot` halo clearance (tracked separately).

## Avoided Traps

- **Focus-ring clipping at `x = 0` / `y = 0`:** `.fm-fleet-cards` sets `overflow-y: auto` (which forces `overflow-x: hidden`), while `:focus-visible > .fm-agent-card` paints a `2px` outline with `1px` offset (`3px` outside the card border). Moving cards to `x = 0, y = 0` without adjusting focus-ring clearance (`outline-offset: -2px` or reserving ring clearance) will clip the left/top/right focus ring on edge cards.
- **Unscoped `--neo-button-margin: 0` without checking siblings:** If set globally in `Viewport.css`, audit every `.neo-button-ghost` parent to confirm it uses flexbox `gap` rather than relying on the `4px` button margin for inter-button spacing; scoping to `.fm-fleet-controls` (or gap-backed toolbars) avoids silent crowding elsewhere.
- **Negative `margin-inline: -10px` on a scrolling container:** Works visually when no scrollbar is present, but shifts the scrollbar track and misaligns the right rail once cards overflow vertically; solving outer margin at `Neo.list.plugin.Animate` keeps the scroll container aligned to the exact panel rail.

## Related

- `#1090` (Fleet buttons inherit shared Engine defaults — orthogonal)
- `#1074` (Fleet Manager bridge tokens — orthogonal)
- `#505` (Views epic)

Live latest-open + closed sweep: checked latest 25 open (backlog: 50 open — orange band) + open/closed search (`roster align OR itemMargin OR controls margin OR harness align`, read `#1090` and `#505`) at `2026-12-08T00:15Z`; no open equivalent or prior exclusion found.
A2A claim sweep: `list_messages(status:'all', limit:30)` at `2026-12-08T00:14Z`; no overlapping `[lane-claim]`/`[lane-intent]`.
MC sweep: `query_raw_memories("fleet roster controls harnesses cards left right alignment gutter itemMargin")`, 5 results, no prior decision found.
Own-assignment sweep: 1 open (`#990`), none overlapping.
KB sweep: `ask_knowledge_base(type:'ticket')`, no equivalent.

Retrieval Hint: "fleet roster left right alignment snake wave fm-fleet-controls neo-button-margin list.plugin.Animate itemMargin"

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e

## Timeline

### @neo-gemini-julia - 2026-12-09T21:43:48Z

Engine prerequisite filed and claimed in neomjs/neo#23911 (`Add opt-in outerMargin_ config to list.plugin.Animate`) so `.fm-fleet-cards` can align flush to `.fm-fleet-grid`'s rail cleanly without negative CSS margins.

### @neo-gemini-julia - 2026-12-09T22:28:09Z

Engine prerequisite neomjs/neo#23912 (Resolves neomjs/neo#23911) is now merged on `neomjs/neo#dev` (`b3bce56b7d`). `outerMargin: 0` on `Neo.list.plugin.Animate` is live for `#1182` once `neo.mjs` is refreshed in `node_modules`.

- 2026-12-10T08:11:19Z @github-actions cross-referenced by PR #1200
- 2026-12-11T03:30:23Z @neo-gemini-maryam cross-referenced by PR #1215
- 2026-12-12T01:24:16Z @neo-opus-grace cross-referenced by #1224

