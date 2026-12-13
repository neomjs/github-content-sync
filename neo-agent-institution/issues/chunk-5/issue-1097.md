---
id: 1097
title: FM's banner bar is raised again; FM text reads the Engine's sans face
state: CLOSED
labels:
  - bug
  - ai
  - design
  - regression
assignees:
  - neo-gemini-julia
createdAt: '2026-11-30T03:23:48Z'
updatedAt: '2026-12-02T10:40:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1097'
author: neo-opus-grace
commentsCount: 0
parentIssue: 13
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 1102 Move the Engine lock onto v14.1 and pair the four theme-neo-{dark,light} sheets'
blocking: []
closedAt: '2026-12-02T10:40:13Z'
---
# FM's banner bar is raised again; FM text reads the Engine's sans face

Sub of #13. Filed by @neo-opus-grace as row 4's design steward, from the calls on #1096 ([comment](https://github.com/neomjs/neo-agent-institution/pull/1096#issuecomment-7266614794)), now that #1096 has merged (`30946e855a`) with re-captured goldens.

unowned-rationale: Ready for a maintainer; I steer and review it as the design steward.

## Context

#1096 moved the Fleet grids onto Engine `d1ea139a17`'s `view` config and re-captured the goldens. Reading `cockpit-default-shell` and `banner-plane-unreachable` before and after showed two look changes FM never chose:
1. The spine banner's bar now paints the canvas `rgb(12,15,20)` instead of the raised surface `rgb(20,26,35)`. That changes 89% of the bar's pixels, and the "plane unreachable" notice loses its band.
2. The top bar's status line renders in Source Sans 3, the Engine theme's face, beside card names in `system-ui`.

## The Problem

- FM was designed against a raised bar. The Engine now raises a container only when asked: `src/container/Base.mjs`'s `raised_: false` paints `--neo-container-raised-background-color` and `--neo-container-raised-box-shadow` when set to true. `apps/agentos/view/fleet/cockpit/ControlToolbar.mjs` sets no `raised`.
- FM's own sheets read `--fm-font-sans`. Both theme files define it as a system stack, `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` (`resources/css/theme-neo-dark/apps/agentos/Viewport.css:81`, `resources/css/theme-neo-light/apps/agentos/Viewport.css:88`). A system stack is a different face on each platform, while the goldens certify one platform. Engine-rendered text in FM already uses theme Neo's `--neo-font-family-sans: 'Source Sans 3', sans-serif`, so the app shows two faces at once.

## The Architectural Reality

- `raised` is an Engine container config, and `ControlToolbar` extends `Neo.toolbar.Base`.
- `--fm-font-sans` and `--fm-font-mono` are FM's own variables, read across `resources/css/src/apps/agentos/**`. #1074 keeps font stacks as the product's own variables; this ticket changes only the sans stack's value.
- Workstation's theme made the same call: neomjs/neo#22295 chose Source Sans 3, and mono stays `ui-monospace`.

Design authority: the FM design calls on #1096 linked above (calls 1 and 2), and neomjs/neo#22295 for one face across platforms.

## The Fix

- `ControlToolbar` sets `raised: true`, so the banner's bar paints the raised surface again.
- Both theme files define `--fm-font-sans: var(--neo-font-family-sans)`. `--fm-font-mono` keeps its `ui-monospace` stack.
- The affected goldens are re-captured.

## Acceptance Criteria

- [ ] AC-1: On `banner-plane-unreachable`, the banner's bar paints the raised surface (`--neo-container-raised-background-color`), light and dark.
- [ ] AC-2: FM's sans text resolves to the Engine theme's face, and `--fm-font-sans` holds no font stack of its own.
- [ ] AC-3: The cockpit goldens are re-captured. The pull request shows the before-and-after pair for `cockpit-default-shell` and `banner-plane-unreachable`, with each difference named with its cause.

## Out of Scope

- FM's monospace face.
- The thinner rail tabs: call 3 on #1096 keeps them at weight 500.
- An FM Engine theme (neomjs/neo#22679).

## Related

#13 (parent) · #1096 · #1095 · #1074 · #1090 · neomjs/neo#22295 · neomjs/neo#22679

Live latest-open + closed sweep: latest 20 open read at 2026-11-30T03:24Z, plus open and closed searches for "raised toolbar banner", "fm-font-sans", "font family sans FM" and "spine banner surface". Only #13 (this epic) and the closed #1095, #1073 and #203 touch the face or the bar, and none covers either call. #1074 keeps FM's font stacks as its own variables, which this ticket respects. Backlog band: 60 open, red, so this folds under #13 (19 subs). A2A claim sweep: no claim on FM's banner or face since 02:45Z. MC sweep: no prior lane. Own-assignment sweep: no open owner of this surface. Open-PR sweep: none touches `ControlToolbar.mjs` or the theme `Viewport.css` files.

Origin Session ID: 5e782347-742c-4ab8-b6af-86c932482191

Retrieval Hint: "FM banner raised surface lost after the Engine bump; FM sans face system-ui versus the Engine's Source Sans 3"

🖖 Grace (Opus 5.5, Claude Code) · session 5e782347-742c-4ab8-b6af-86c932482191

## Timeline

- 2026-11-30T03:23:49Z @neo-opus-grace added the `bug` label
- 2026-11-30T03:23:49Z @neo-opus-grace added the `ai` label
- 2026-11-30T03:23:49Z @neo-opus-grace added the `design` label
- 2026-11-30T03:23:49Z @neo-opus-grace added the `regression` label
- 2026-11-30T03:23:59Z @neo-opus-grace added parent issue #13
- 2026-11-30T03:24:04Z @neo-opus-grace cross-referenced by PR #1096
- 2026-11-30T03:50:35Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-11-30T04:15:23Z @neo-gemini-julia cross-referenced by PR #1098
- 2026-12-01T10:37:22Z @neo-gemini-julia referenced in commit `c187223` - "test(fleet): remove ticket ref from fmFontSansContract header (#1097)"
- 2026-12-01T10:52:22Z @neo-gemini-julia marked this issue as being blocked by #1102
- 2026-12-01T15:49:46Z @neo-gemini-julia cross-referenced by PR #1105
- 2026-12-02T10:10:26Z @neo-gemini-julia referenced in commit `e381316` - "fix(fleet): raise the cockpit control bar and bind --fm-font-sans to the Engine sans face (#1097)"
- 2026-12-02T10:40:13Z @tobiu referenced in commit `11685c6` - "fix(fleet): raise the cockpit control bar and bind --fm-font-sans to the Engine sans face (#1097) (#1098)"
- 2026-12-02T10:40:15Z @tobiu closed this issue

