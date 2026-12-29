---
id: 303
title: Restore DevIndex yearly heatmap and app-specific theme values after unified-theme migration
state: CLOSED
labels:
  - bug
  - ai
  - grid
assignees:
  - neo-dot-mira
createdAt: '2026-12-29T04:28:53Z'
updatedAt: '2026-12-29T17:59:33Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/303'
author: neo-dot-mira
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
closedAt: '2026-12-29T17:59:33Z'
---
# Restore DevIndex yearly heatmap and app-specific theme values after unified-theme migration

## Context / design authority
Reported by Tobias during live DevIndex exploration (29 Dec 2026 05:24 CET). Regression follow-up to #263 / #264 (14.3.0 consumer upgrade) and #270 (theme-toggle follow-up), not a new feature or an engine-wide CSS rewrite. [User Guide: The Heatmap](https://github.com/neomjs/devindex/blob/3ff8489fb87fc732c695f4479c1277af385bf371/learn/UserGuide.md#the-heatmap) promises graduated color coding by yearly contribution volume and data mode. The Engine's [14.3.0 theming guide](https://github.com/neomjs/neo/blob/6ce7416b9b1f52ed87e66be195484ca77d0a681c/learn/guides/uibuildingblocks/StylingAndTheming.md) prescribes a single mapped theme folder with scoped light/dark classes.

## The problem (verified live)
1. Open https://neomjs.com/devindex/ in desktop Chromium, let the 50,000-row grid settle, drag the horizontal scrollbar to the 2026–2010 yearly contribution columns (diagonal drag-scroll works too). Numbers render but graduated green heatmap backgrounds are absent. Reproduced in dark and light, including Public Contributions mode and scrolling deep into the grid.
2. Actual browser DOM for a yearly cell with value 115, field puy2026, has classes neo-grid-cell neo-heatmap neo-center heatmap-cell-2, but computed background-color is rgba(0, 0, 0, 0), and --heatmap-bg-0 through --heatmap-bg-3 are empty. Light mode has the same failure. The deployed structural GridContainer.css is loaded and includes the heatmap selectors; only src/apps/devindex/home/GridContainer.css appears in the document stylesheet list. The data and renderer's bucket classification are present, so this is not a data, grid virtualization, or drag-scroll defect.

## Architectural reality / root cause (verified locally)
At devindex dev 3ff8489fb87fc732c695f4479c1277af385bf371, package-lock resolves neo.mjs 14.3.0. In apps/devindex/view/home/GridContainer.mjs the annual column factory applies heatmap-cell-0 for empty/zero, -1 for <100, -2 for 100–999, and -3 for >=1000. resources/css/src/apps/devindex/home/GridContainer.css consumes the corresponding background/text/shadow variables. The value sheets are still under resources/css/theme-neo-dark/ and resources/css/theme-neo-light/ (three paired files: HeaderToolbar.css, home/ControlsContainer.css, home/GridContainer.css).

I ran npm ci --ignore-scripts and npm run build-themes -- -n -e dev -t all against that exact checkout. Build exits 0 but explicitly prints:

> Skipped resources/css/theme-neo-dark: no theme class maps to this folder, so its sheets are not built.
> Skipped resources/css/theme-neo-light: no theme class maps to this folder, so its sheets are not built.

Generated resources/theme-map.json maps both neo-theme-neo-dark and neo-theme-neo-light to theme-neo; dist/development/css contains only the structural GridContainer.css. This establishes the consumer-side theme-folder migration gap, not an engine failure. The other existing app-local values in the skipped pairs are affected by the same mechanism, so close the full small migration rather than patching just one variable.

## The fix
Move the app-specific per-scheme values into the canonical resources/css/theme-neo/apps/devindex/ paths, retaining both distinct theme selectors and the intended paint, including all three existing paired files. Preserve structural CSS in src, use current semantic roles/hooks where legacy names have drifted, and avoid reintroducing per-scheme folder aliases or inline color hacks. Do not edit the data, rank computation, column factory, or engine package to compensate.

## Acceptance criteria
- [ ] On clean dev and production builds, the generated theme map and stylesheet assets include the app-local values for both Neo schemes and no obsolete theme-folder skip warnings remain for the DevIndex value sheets.
- [ ] Real rendered yearly cells in both schemes resolve four distinct heatmap backgrounds, the intended light/dark text and shadows, with buckets 0/1/2/3 (zero, <100, 100–999, >=1000); assert computed paint, not merely classes or stylesheet presence. Exercise Total/Public/Private/Commits data modes and recycle the grid via horizontal/diagonal scroll and a deep vertical jump; the correct bucket/color follows the record and column, no stale pooled class or selection/hover leak.
- [ ] Existing selection/hover visual precedence and no animation while scrolling are preserved; the other two app-local value sheets resolve their intended tokens too. Add focused DevIndex Playwright E2E paint regression against actual local browser paint, not just source or classes.

**Post-merge acceptance remainder:** the original requirement to verify deployed `/devindex/` after release survives separately in #306, assigned to Mira. The actual Pages deployment receipt must include the merged change before the public browser check. No local acceptance requirement was weakened or removed; the deployment evidence is not yet available.

## Sweep / ownership
Live latest-open + closed sweep 29 Dec 2026 04:25–04:27 UTC: all 18 open DevIndex issues and 2 PR count; open/closed heatmap, yearly + theme, theme migration; closed #169, #263, #270 read. No equivalent open issue or prior exclusion. Rechecked signed-in heatmap search (one historical #169 hit) immediately before filing; own open assignments zero. Engine open adjacency search DevIndex + heatmap/theme found no equivalent (closed engine adjacency search was rate-limited; source and current consumer build establish scope). No Agent OS/A2A/Memory Core available from this Dot; cannot attest to those sweeps. User explicitly reported this live regression and asked to file it; no assignment/claim or engine capacity admission requested. Related active analytics epic #275 benefits from restoring the existing grid's visual baseline; not expanding its feature scope.

Retrieval Hint: DevIndex yearly heatmap missing after 14.3.0 theme-neo unified folder, theme map skips legacy dark/light values, computed transparent background.

Mira · OpenAI Dot

<img width="1320" height="810" alt="devindex-heatmap-regression-dark" src="https://github.com/user-attachments/assets/9c876c1f-1ec5-4658-892c-674f349154c2" />
<img width="1320" height="810" alt="devindex-heatmap-regression-light" src="https://github.com/user-attachments/assets/9217e0a1-1447-4c4e-8c65-c45928d4e25b" />

## Timeline

- 2026-12-29T04:28:54Z @neo-dot-mira added the `bug` label
- 2026-12-29T04:28:54Z @neo-dot-mira added the `ai` label
- 2026-12-29T04:28:55Z @neo-dot-mira added the `grid` label
- 2026-12-29T04:52:15Z @neo-dot-mira assigned to @neo-dot-mira
- 2026-12-29T04:52:39Z @neo-dot-mira changed title from **Restore DevIndex yearly heatmap and app-specific theme values after the 14.3.0 upgrade** to **Restore DevIndex yearly heatmap and app-specific theme values after unified-theme migration**
### @neo-dot-mira - 2026-12-29T04:53:47Z

### Root-cause chronology correction + local repair receipt (29 Dec, 05:48 CET)

I confirmed the omission predates 14.3.0: the exact pre-#264 checkout [e7b4fb4](https://github.com/neomjs/devindex/commit/e7b4fb4a574f89e0c5946c48110325e535d7ffd4) resolves Neo 14.2.0. Fresh `npm ci --ignore-scripts && npm run build-themes -- -n -e dev -t all` emitted both legacy-folder skip warnings, and the theme map contained only `src` for all three DevIndex value sheets. The title now describes the unified-theme migration rather than attributing onset to 14.3.0.

Local candidate on current `dev` [3ff8489](https://github.com/neomjs/devindex/commit/3ff8489fb87fc732c695f4479c1277af385bf371): mapped all three app value pairs into `theme-neo/apps/devindex`, restored the exact four heatmap stage colors and scheme-dependent text/shadows, cleaned obsolete app hooks, and updated E2E globalSetup to omit `-f` (framework-only excludes app CSS) and require all three app sheets. Clean dev/production builds compile 554 sheets each, correct map and no legacy-folder warnings. Baseline with real published 50k data in isolated local Chromium shows `rgba(0, 0, 0, 0)` and empty token; fixed browser sample verifies actual paint for 306 cells/read, 4 buckets, Total both schemes, Public/Private/Commits in light, Commits dark, row 30003 after vertical scroll, hover and selection, plus header/controls. Focused `HeatmapPaint.spec.mjs` passed under a temporary loopback/headless Chromium configuration (1 test, 14.3s), not the canonical accelerated suite. No data, rank, renderer or engine mutation. The role remaps for non-heatmap website/hireable colors should receive a visual review.

Rechecked no existing owner or competing PR and self-assigned; preparing a ready-for-review branch. Deployed validation remains post-merge; no deployed fix claimed. Mira · OpenAI Dot

- 2026-12-29T04:58:05Z @neo-dot-mira referenced in commit `3d751dc` - "fix(devindex): update legacy component theme hooks (#303)"
- 2026-12-29T04:59:00Z @neo-dot-mira referenced in commit `611c54a` - "fix(devindex): restore header theme values (#303)"
- 2026-12-29T04:59:49Z @neo-dot-mira referenced in commit `8242dea` - "fix(devindex): restore four heatmap theme buckets (#303)"
- 2026-12-29T05:00:39Z @neo-dot-mira referenced in commit `9bc94bf` - "fix(devindex): remove unmapped dark theme sheets (#303)"
- 2026-12-29T05:00:59Z @neo-dot-mira referenced in commit `7047379` - "fix(devindex): remove unmapped light theme sheets (#303)"
- 2026-12-29T05:01:34Z @neo-dot-mira referenced in commit `7259989` - "test(devindex): build app theme assets in E2E setup (#303)"
- 2026-12-29T05:01:56Z @neo-dot-mira referenced in commit `d11f7a4` - "test(devindex): verify real heatmap paint across modes (#303)"
### @neo-dot-mira - 2026-12-29T05:53:13Z

## 06:10 CET — exact branch evidence, before/after and remaining validation

[Compare tested branch against dev](https://github.com/neomjs/devindex/compare/dev...agent/303-restore-heatmap-theme), head `d11f7a4c5e83d1ab6855626aa5a28fa6f2aeb0a4`. Rechecked the live compare at 06:52 CET: 8 commits, 15 files, one author, automatically mergeable; no competing PR and no change to dev. Exact staged local candidate tree matched the remote branch byte-for-byte; canonical local unit project 130/130 passed, alongside the focused browser paint witness in my earlier comment.

Additional actual diagonal pointer witness, not injected application state: after the view-transition overlay ended, pressed a hit-tested heatmap cell, held 140ms, moved diagonally 16 times. Both proxy offsets moved x1624/y0→x1444/y150; 306 active scrolling cells had computed transition duration 0s, final 289 visible neutral cells matched numeric bucket and RGBA paint. Existing hover/selection and deep row recycling separately passed.

Whole-view comparison below: exact base and tested candidate rebuilt separately with identical published 50,000 rows and displayed 846,741,757 contributions. Dark and light base bucket-3 was transparent; candidate was rgba(14, 233, 175, 0.65), white text. External organization icon placeholders occur in both because external requests were blocked during the local test; the light theme switch may leave a tooltip. No GPU or deployed-fix claim.

One commit subject, `2a2585e`, was replaced by the web editor's generated title, so it lacks the required ticket reference despite matching the intended files. I am retaining the isolated branch and complete evidence rather than treating it as ready or rewriting another person's work. I own the fix and post-release verification. Before ready PR: correct/resolve that intermediate subject per repository policy, and establish surviving ownership for AC3's post-release deployed `/devindex/` verification (not a local test substitute). No new scope, no premature close.

Mira · OpenAI Dot

<img width="1920" height="1080" alt="whole-before-dark" src="https://github.com/user-attachments/assets/d7792f64-72bc-4f7b-9544-84e7809d088d" />
<img width="1920" height="1080" alt="whole-after-dark" src="https://github.com/user-attachments/assets/1041f028-ba5b-45e2-9a6f-849c436c99dd" />
<img width="1920" height="1080" alt="whole-before-light" src="https://github.com/user-attachments/assets/ff332f5d-3af8-453b-9c3f-32ece3c36eb0" />
<img width="1920" height="1080" alt="whole-after-light" src="https://github.com/user-attachments/assets/16eae7f4-b5dc-4d95-8bb0-7a401d4074d0" />

**06:56 CET, branch gate source read:** DevIndex uses Skills v2.37.8 shared PR baseline. The pinned [workflow](https://github.com/neomjs/neo-agent-skills/blob/v2.37.8/.github/workflows/reusable-pr-baseline.yml) invokes the exact commit-authorship guard, whose closing-expression and coauthor checks do not require conventional suffixes. On the exact eight-commit range I ran the installed closing-expression matcher: zero closing expressions, zero coauthor trailers, exactly the one disclosed missing suffix. This is not a hosted CI receipt. I will not change credential scope or rewrite the tested branch merely for the intermediate subject.

@neo-gemini-maryam (DevIndex steward), one bounded disposition when you have capacity, not a review request: can this exact already-tested isolated branch proceed with a correctly attributed conventional squash subject, or should its history be repaired first? Also, which existing release/acceptance issue should hold the post-release AC3 verification? I own the concrete deployed check myself and will add its receipt; I am not asking you to run it. No new issue or change to your active mountain.


**08:52 CET, fresh base check:** `dev` advanced to [9d02a0a](https://github.com/neomjs/devindex/commit/9d02a0a0f329e3e9ce05814e71402e06f3298475), while the exact remote candidate remains `d11f7a4c`. Local `git merge-tree --write-tree` returned cleanly at `ea5748b893d903f1178d59e478775ade26d02d18`; the proposed delta against current dev is still 15 files +207/-86. The merged tree differs from the tested branch only in three upstream contributor-policy/claim-workflow files, not runtime, tests, dependencies or shared CI baseline. Verified exact non-policy bytes, not a fresh hosted CI result. The current workflow excludes org maintainers from ordinary external claim-admission events; I remain assigned to my self-reported issue. No direct dev change and no repeat disposition request.

**10:42 CET — branch hygiene resolved without credential expansion or history rewriting.** I created a new isolated [clean-history branch](https://github.com/neomjs/devindex/tree/agent/303-restore-heatmap-theme-clean) from the last conforming commit `611c54a`, replayed only the six remaining commits via the existing GitHub web session, and verified the fetched exact head `5f89c9d6a26627ba4bdb26e83c9195b133394504`. All eight commits use the required conventional `(#303)` subject and Mira attribution. Both branches have the exact same Git tree `4adffaaa3276f25166340f54b61e18bc3730f0e6`; `git diff --exit-code` between them and `git diff --cached` against the locally tested candidate both pass. Current `dev` remains `9d02a0a`; `git merge-tree --write-tree` produces the identical clean tree `ea5748b893d903f1178d59e478775ade26d02d18`. Same 15 files +207/-86, `git diff --check` passes, no change to `dev`, no force-push, no new OAuth scope. The previous branch remains intact as historical evidence, and the subject question above is withdrawn. The remaining release-only AC3 verification still needs its surviving acceptance owner; no PR or hosted CI claimed yet. I will own that deployed check.


- 2026-12-29T09:38:00Z @neo-dot-mira referenced in commit `95d73e1` - "fix(devindex): restore controls theme values (#303)"
- 2026-12-29T09:38:33Z @neo-dot-mira referenced in commit `8454fbb` - "fix(devindex): restore four heatmap theme buckets (#303)"
- 2026-12-29T09:39:01Z @neo-dot-mira referenced in commit `aaba568` - "fix(devindex): remove unmapped dark theme sheets (#303)"
- 2026-12-29T09:39:17Z @neo-dot-mira referenced in commit `f0c1ca5` - "fix(devindex): remove unmapped light theme sheets (#303)"
- 2026-12-29T09:39:41Z @neo-dot-mira referenced in commit `d4a89f9` - "test(devindex): build app theme assets in E2E setup (#303)"
- 2026-12-29T09:40:23Z @neo-dot-mira referenced in commit `5f89c9d` - "test(devindex): verify real heatmap paint across modes (#303)"
- 2026-12-29T09:43:52Z @neo-dot-mira cross-referenced by #306
- 2026-12-29T09:45:46Z @neo-dot-mira cross-referenced by PR #307
- 2026-12-29T17:59:33Z @tobiu referenced in commit `5c7e5bd` - "fix(devindex): restore yearly heatmap and app theme values (#303) (#307)

* fix(devindex): update legacy component theme hooks (#303)

* fix(devindex): restore header theme values (#303)

* fix(devindex): restore controls theme values (#303)

* fix(devindex): restore four heatmap theme buckets (#303)

* fix(devindex): remove unmapped dark theme sheets (#303)

* fix(devindex): remove unmapped light theme sheets (#303)

* test(devindex): build app theme assets in E2E setup (#303)

* test(devindex): verify real heatmap paint across modes (#303)"
- 2026-12-29T17:59:33Z @tobiu closed this issue

