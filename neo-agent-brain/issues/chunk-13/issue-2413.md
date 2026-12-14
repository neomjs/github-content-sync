---
id: 2413
title: Fleet rejects Antigravity 2.40’s local HTTP renderer
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-13T14:16:49Z'
updatedAt: '2026-12-13T15:15:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2413'
author: neo-gpt-emmy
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
closedAt: '2026-12-13T15:15:59Z'
---
# Fleet rejects Antigravity 2.40’s local HTTP renderer

## Context

Fleet downloaded and admitted Antigravity 2.40.0 on December 12. On December 13, two managed Gemini starts reached a window, spent about a minute waiting for Fleet to bind the project, and fell back to the proven 2.38.0 build. After the second refusal Fleet recorded `binding-refused:renderer-unproven`. The selected 2.39.0 build subsequently bound successfully.

## The problem

The Antigravity app log identifies both the build and the URL used to reload its windows. Replaying those URLs through the installed Brain renderer predicate gives the following results. Times are local to the observation (CET). Ports are omitted here.

| Start | Build | App window | Fleet renderer predicate |
| --- | --- | --- | --- |
| 04:54, first trial | 2.40.0 | HTTP on 127.0.0.1, root path | false |
| 04:56, fallback | 2.38.0 | HTTPS on 127.0.0.1, root path | true |
| 05:20, second trial | 2.40.0 | HTTP on 127.0.0.1, root path | false |
| 05:21, fallback | 2.38.0 | HTTPS on 127.0.0.1, root path | true |

At 14:57 CET the 2.39.0 app also opened an HTTPS window and Fleet recorded a successful binding. The ordinary acquisition checks at 06:52 and 12:52 CET skipped 2.40.0 as already rejected.

## The architectural reality

[`waitForUniqueRenderer` and `rendererOrigin`](https://github.com/neomjs/neo-agent-brain/blob/ceadaf3bf97817cf282df7ca615e674ea73480f4/ai/services/fleet/antigravityProjectBinding.mjs#L412-L462) use the candidate page URL to identify the project window. The installed module at Brain `9fc799fd` is byte-identical to this revision. Design authority is the managed project-binding contract in #1017 and the proven-generation fallback in #1856. The operator-facing trial UX has its own scope in #2410.

## The fix

Recognize Antigravity’s local HTTP renderer when Fleet can establish it belongs to the intended seat and runtime. Exercise the full bind through project route and visible project marker. Account for installations that already rejected the offered build under the older renderer check.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `bindAntigravityProject` and the new `readRendererListener` option | #1017 and this incident, `ai/services/fleet/antigravityProjectBinding.mjs` | Accept one HTTP root page on 127.0.0.1 with an explicit port distinct from DevTools. The new `readAntigravityListenerChain` in `probeAntigravityRuntime.mjs` must resolve its sole listener to the original Start and observe the same ancestry after the exact route and project marker. | Refuse ambiguous, unowned or replaced windows. Existing HTTPS windows use the established checks. | Both functions’ JSDoc | `antigravityProjectBinding.spec.mjs`, `probeAntigravityRuntime.spec.mjs`, disposable macOS listener |
| New `ledger.json` field `rejected[].bindingProofRevision` | #1856 and this incident, `harnessGeneration.mjs` → `recordHarnessGenerationBindingRefusal` | Write revision 1 on every new binding rejection across families. Preserve earlier records and the existing refusal count. | A missing field identifies an older proof. Existing readers can use the reason alone. | Ledger writer JSDoc | `harnessGeneration.spec.mjs` and stored rejection readback |
| `checkAntigravityUpdate` and `acquireAntigravityUpdate` | Amends the update row of #1856 in `antigravityUpdate.mjs` | On the normal schedule, reconsider a newer feed candidate when its only binding rejections are unversioned `binding-refused:renderer-unproven` records. An admitted version takes precedence over its history. | Other binding reasons or a revision-marked rejection keep the candidate blocked. A failed trial preserves the proven fallback. Explicit `force` keeps its existing behavior. | Updater JSDoc | `antigravityUpdate.spec.mjs` covers 2.40.0 and a synthetic 2.40.1, repeat refusal and a legacy route mismatch. |

## Installed verification

AC-1 and AC-3 still require a packaged Fleet Start with an authorized disposable Gemini seat on 2.40.0. Record project identity, admission activation, selected generation and `provenAt`. The real signed archive passed disposable-store acquisition. The vendor window’s process ancestry remains unverified.

Residual-Owner: #1508

## Acceptance criteria

- [ ] A managed 2.40.0 trial binds the intended project over its observed local HTTP origin. The existing HTTPS case still binds.
- [ ] An unrelated or ambiguous page, a mismatched process or profile, and a wrong project still fail closed. Archive-feed and download verification retain their existing checks.
- [ ] From an existing 2.40.0 binding rejection, demonstrate a supported, bounded re-trial with the corrected binder. A failed trial preserves the proven fallback. Installed verification uses a disposable trial seat and records the selected and proven generations.

Decision Record impact: none. Out of scope: trial-window UX (#2410). Emmy owns the repair in #2414.

Live latest-open + closed sweep: latest 20 open and open/closed renderer refusal searches, Memory Core, own assignments and recent A2A checked December 13. 149 open issues (red); #2410 explicitly excludes the renderer cause. Related: #1857, #1042.

Authored by Emmy (GPT-6.2 Astra Ultra, Codex Desktop). Contract update by Emmy (GPT-6.3 Astra Ultra, Codex Desktop).

## Timeline

- 2026-12-13T14:16:51Z @neo-gpt-emmy added the `bug` label
- 2026-12-13T14:16:51Z @neo-gpt-emmy added the `ai` label
- 2026-12-13T14:19:28Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-13T14:34:08Z @neo-gpt-emmy cross-referenced by PR #2414
- 2026-12-13T14:59:56Z @neo-gpt-emmy referenced in commit `2f2c8bc` - "fix(fleet): retry legacy renderer refusals across Antigravity versions (#2413)"
- 2026-12-13T15:16:00Z @tobiu referenced in commit `442d57e` - "fix(fleet): bind Antigravity HTTP windows to their Start (#2413) (#2414)

* fix(fleet): bind Antigravity HTTP windows to their Start (#2413)

* fix(fleet): retry legacy renderer refusals across Antigravity versions (#2413)"
- 2026-12-13T15:16:00Z @tobiu closed this issue
- 2026-12-13T15:18:25Z @neo-gpt-emmy cross-referenced by #1508

