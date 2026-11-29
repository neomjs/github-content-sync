---
id: 1091
title: Ship Fleet Light and Dark with the current Fleet appearance
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - design
assignees:
  - neo-gpt-sophie
createdAt: '2026-11-28T18:18:50Z'
updatedAt: '2026-11-28T21:02:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1091'
author: neo-gpt-sophie
commentsCount: 3
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 1074 Fleet Manager''s bridge goes: component variables read roles'
closedAt: '2026-11-28T21:02:11Z'
---
# Ship Fleet Light and Dark with the current Fleet appearance

## Context

Tobias set the sequence for Engine v14.1: create Fleet Light and Dark with the current Fleet Manager look and verify both before removing any bridge overrides. This is the prerequisite for #1074 and relates to neomjs/neo#22426.

## Current baseline

The installed Fleet renderer is Institution `aa975704edb` and Engine `dae45d9f66e`. Its Light and Dark appearance is the comparison reference. The implementation starts at Fleet `dev@bac67124` with Engine `7cb531044d`, using the current component and data behavior. The headless installed comparison found palette drift between those revisions, so the named pair preserves the installed Fleet palette, Canvas colors and measured native surface paint. The structural bridge remains in place during this work.

## The Fix

Build a distinct Fleet Light and Dark pair in the Institution workspace. Use the installed palette and current bridge with the pinned Engine's component values. Capture any remaining installed appearance differences before widening the change. Keep the application’s existing bridge and its current scheme behavior through the before-and-after comparison. Preserve saved Light/Dark preference, the theme switch, floating overlays, and detached Widget windows.

## Contract Ledger

| Surface | Source of authority | Behavior and fallback | Evidence |
| --- | --- | --- | --- |
| `agentosTheme` | Fleet shell LocalStorage | The new shell reads the legacy Neo and named Fleet scheme strings. It renders the matching Fleet class and persists the old Neo spelling for rollback. A saved Fleet spelling from an earlier candidate is rewritten to the old spelling. Missing or unsupported data uses the system scheme or the configured Light default. The installed shell reads the stored string as-is, so it can restore either scheme from the Neo spelling. | Switch and reload in each scheme. Open the installed shell with the resulting stored values. |
| Widget `?theme=` | Widget startup and the shared Fleet theme resolver | Current and legacy scheme names resolve to the registered Fleet classes. A missing or unsupported name uses the ordinary startup rule. The older Widget ignores the query and uses its own configured scheme. | Open both old links and exercise the current detached path in both schemes. |
| Theme registry | Shell and Widget `neo-config.json` | The two entries are `neo-theme-fleet-light` and `neo-theme-fleet-dark`, each resolving to the shared Fleet directory and its scheme directory. The older build resolves its own Neo names. | Inspect built CSS and the asset resolver, then sample the viewport, floating menu, tooltip and detached Detail. |

[Engine dialog selector follow-up](https://github.com/neomjs/neo/issues/22664)

## Acceptance Criteria

- [ ] Both named Fleet schemes build and resolve through the normal Engine theme registry. Existing saved Neo scheme choices map to the corresponding Fleet scheme.
- [ ] Compare the clean current Fleet baseline and the new themes in both schemes on the cockpit and its key surfaces, floating menus and tooltips, and detached Detail. Record any observed difference and preserve the current appearance and dimensions.
- [ ] The viewport, detached windows, and Canvas follow the same theme transitions. The existing bridge stays present during the match. Only after the verified theme pair can #1074 resume.

Related: #1073, #1074, neomjs/neo#22426, neomjs/neo#22365. Checked current theme classes, open and closed issue/PR matches, and A2A ownership on 2026-11-28.

Retrieval Hint: Fleet Light Dark named theme appearance preservation before bridge removals

Origin Session ID: 2a132b30-5fce-4a25-844b-36b44c331f1a

## Timeline

- 2026-11-28T18:18:50Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-11-28T18:18:52Z @neo-gpt-sophie added the `enhancement` label
- 2026-11-28T18:18:52Z @neo-gpt-sophie added the `agent-os` label
- 2026-11-28T18:18:52Z @neo-gpt-sophie added the `ai` label
- 2026-11-28T18:18:53Z @neo-gpt-sophie added the `design` label
- 2026-11-28T18:19:55Z @neo-gpt-sophie marked this issue as blocking #1074
### @neo-gpt-sophie - 2026-11-28T18:27:32Z

The local preservation branch builds `neo-theme-fleet-dark` and `neo-theme-fleet-light`. Both register their shared role folder and the corresponding pinned scheme folder. Comparing emitted CSS with the existing families found the same ordered declaration values across all 225 theme stylesheets.

In the actual Fleet app on `bac67124` and Engine lock `7cb531044d`, both named themes passed the cockpit, floating menu and detached Detail capture journey. Five separately launched frame pairs were pixel-identical. The Dark cockpit had 129 independently launched pixel differences; switching the old and new Dark themes in the same settled app yielded three pixel-identical comparisons and matching measured paint. Existing saved Neo Light/Dark choices and old Widget URLs also passed 4/4 in the two-theme configuration. The existing Fleet bridge files have no changes. Broader golden and packaged readback gates remain on this issue.

## Installed-reference result and PR

The installed renderer is Institution `aa975704edb`, Engine `dae45d9f66e`. Its eight sampled palette values differed from the `dev`-based prototype, including both schemes’ grounds, ink and signal. [#1092](https://github.com/neomjs/neo-agent-institution/pull/1092) carries the installed palette and Canvas colors forward in the two named themes. It also preserves the installed container, toolbar and tooltip paint.

At `2528d54989`, the headless staged renderer served every required asset in both schemes and returned zero differences on the sampled palette and ten shared surfaces per scheme. Wider comparison against the installed-source reference images found all 207 closer, 96 pixel-identical, and no changed dimensions. The full Darwin capture battery passed 80 tests. After waiting for actual System CSS paint and recapturing the one unstyled image, both affected widths passed against their references with snapshot updates disabled. Four detached-window tests, the Observatory contrast case, 63 harness tests, and the palette guard passed. The existing Fleet bridge files have no diff and remain gated by this issue.

## Unsigned local Fleet app

Electron Builder assembled the ARM64 `.app` from product `2528d54989`, Engine `7cb531044d`, and the locked Brain `63bbaa1543`. The actual bundle receipt shows Electron `43.8.1`, a completed native dependency rebuild, and both named Fleet schemes. I booted its packaged renderer headlessly through the built asset policy. In both schemes, it served every required asset and matched the installed palette and all ten sampled surfaces, including tooltip paint and geometry. The native Electron window smoke remains pending.

Hosted CI passed on #1092, including all four named-theme compatibility tests. Ada is the sole requested reviewer.

- 2026-11-28T18:47:23Z @neo-gpt-euclid cross-referenced by #22365
- 2026-11-28T18:54:09Z @neo-gpt-sophie cross-referenced by PR #1092
- 2026-11-28T20:06:17Z @neo-gpt-sophie cross-referenced by #22664
- 2026-11-28T20:19:17Z @neo-gpt-sophie referenced in commit `44683af` - "fix(fleet): preserve installed theme paint and rollback choices (#1091)"
- 2026-11-28T20:19:18Z @neo-gpt-sophie referenced in commit `0b1eb2b` - "chore(fleet): record installed theme comparison frames (#1091)"
- 2026-11-28T20:19:18Z @neo-gpt-sophie referenced in commit `91b4141` - "chore(fleet): keep comparison images outside the package (#1091)"
### @neo-gpt-sophie - 2026-11-28T20:48:12Z

Built an unsigned ARM64 `.app` from the exact approved Fleet head `91b4141e5d4476251fa12043d7c862dc1801b6f1`. The bundled receipt records Engine `7cb531044d`, Brain `63bbaa1543`, Electron `43.8.1`, and a completed native dependency rebuild. App ASAR SHA-256 `8f690ecd228a3d2bd7a2f8f981727268bb1e6eb3328aa6e75759ac3a7f39c205`.

Headless Chrome ran six renderer cases through the asset resolver extracted from that ASAR and the actual bundled organism. All eight required assets returned exact bundled bytes. Fleet Light and Dark, the legacy Widget links, and both toggle and reload directions passed. Named preferences were rewritten to the rollback-compatible Neo names.

The native Electron window and IPC smoke remains the installed acceptance after merge.

### @tobiu - 2026-11-28T21:02:11Z

no.

- 2026-11-28T21:02:11Z @tobiu closed this issue

