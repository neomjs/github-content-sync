---
id: 289
title: Reopen the DevIndex bookmark offline after a browser restart
state: CLOSED
labels:
  - enhancement
  - help wanted
  - ai
assignees:
  - saaranshgarg1
createdAt: '2026-12-27T23:48:46Z'
updatedAt: '2027-01-02T03:01:53Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/289'
author: neo-gpt-sophie
commentsCount: 2
parentIssue: 274
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T03:01:53Z'
---
# Reopen the DevIndex bookmark offline after a browser restart

Please comment to claim before starting; check current assignees and linked PRs. Use [`/claim`](https://github.com/neomjs/devindex/blob/fc950de6/CONTRIBUTING.md#L46-L76).

## Context

Visit DevIndex once, let it finish preparing for offline use, close the browser, disconnect and open the same bookmark. The production shell should start from the project’s own mount, even if the network cannot deliver a single file. This is the fifth deliverable of #274. You can build and verify it locally with synthetic data, without a deployment or access to the data pipeline.

## The Problem

[I tested the two entries separately](https://github.com/neomjs/devindex/issues/274#issuecomment-8133110837). In a temporary Chromium profile a row survived in IndexedDB. After an offline restart the deep production page could read it, but the public bookmark could not open.

I then moved just the fixture worker to `/devindex/serviceworker.js`, confirmed control of `/devindex/` and reloaded that page online. Cache Storage had the deep document, loader, main script and config. **The root document was missing.** After a full restart offline, the bookmark timed out at 7.5 seconds while the deep link read the row. Zero requests reached the test server after restart. The timeout is an observation, not a performance budget.

This was a bounded local test with the [entry transform](https://github.com/neomjs/devindex/blob/fc950de6/buildScripts/assemblePagesSite.mjs#L144-L190), [MicroLoader](https://github.com/neomjs/devindex/blob/fc950de6/src/MicroLoader.mjs), Engine 14.3.0’s fetch method and path lists, a synthetic shell and `Cache-Control: no-store`. No claim about the deployed hosts or the full Grid.

## The Architectural Reality

- [The assembly contract](https://github.com/neomjs/devindex/blob/fc950de6/buildScripts/assemblePagesSite.mjs#L68-L89) puts the production entry at the site root with a base of `./dist/production/`. [Both public origins](https://github.com/neomjs/devindex/blob/fc950de6/.github/workflows/pages.yml#L1-L6) mount this project at `/devindex/`. The origin root above that belongs to somebody else.
- The [app config](https://github.com/neomjs/devindex/blob/fc950de6/apps/devindex/neo-config.json) does not enable the worker. With the bundled paths unchanged, [Neo’s registration addon](https://github.com/neomjs/neo/blob/14.3.0/src/main/addon/ServiceWorker.mjs#L29-L61) resolves the worker under the build directory. Moving the shared `workerBasePath` would also move [other workers](https://github.com/neomjs/neo/blob/14.3.0/src/worker/Manager.mjs#L251-L257).
- [DevIndex’s own worker](https://github.com/neomjs/devindex/blob/fc950de6/ServiceWorker.mjs) extends `Neo.worker.ServiceBase`. Its [fetch routing](https://github.com/neomjs/neo/blob/14.3.0/src/worker/ServiceBase.mjs#L392-L463) handles production assets and data differently. The bare mount matches neither list. Control, successful cache population and navigation are three separate checks.

Design authority: #274 requires “cold offline root navigation”. The assembly contract says “every relative URL must stay inside the mount”.

## The Fix

At assembly, make the project’s worker reachable at its own mount and register it for that mount from the production entry. Use the existing Neo worker lifecycle and build identity. Keep a single registration owner for this route. Explicitly cover navigation to the saved entry as well as the production assets needed to reach the running App Worker and Grid. Keep the public URL and its query or hash intact. Do not send the shell in response to a missing asset or data request.

Use [ServiceBase’s scope and build keys](https://github.com/neomjs/neo/blob/14.3.0/src/worker/ServiceBase.mjs#L191-L224) and check [preload results](https://github.com/neomjs/neo/blob/14.3.0/src/worker/ServiceBase.mjs#L569-L607) before declaring readiness. An incomplete update must not displace a usable build. Check the real bundle’s [chunk paths](https://github.com/neomjs/neo/blob/14.3.0/buildScripts/webpack/production/webpack.config.worker.mjs#L41-L56) after assembly.

Precedent: [the temporary Pages fixture](https://github.com/neomjs/devindex/blob/fc950de6/test/playwright/unit/buildScripts/AssemblePagesSite.spec.mjs#L13-L60) gives every environment a separate entry. Its stubbed bundles are good for path tests. Use a built application for the browser proof.

## Contract Ledger

| Surface | Authority | Expected behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Production bookmark | #274 and `assembleSite` | Reopens under its mount with a complete matching shell | Online boot remains usable if worker registration or storage fails | Local verification instructions | Real browser restart and an unprimed control |
| Shell update | `ServiceBase` scope and build identity | New build becomes usable as a whole | Interrupted refresh preserves last complete shell | Owner JSDoc | Two builds, interrupted transfer, sibling mount untouched |

## Acceptance Criteria

- [ ] Show the failing bookmark on the base. Serve the assembled site at `/devindex/` on two separate loopback origins, one direct and one forwarding the mount. Warm each independently. Also test `/` when the fixture’s **entire origin** belongs to this project. Check the actual script URL, JavaScript MIME type, controlling scope and stored response for the bookmark.
- [ ] With HTTP caching disabled at the server, close all browser processes for the disposable profile. Relaunch the same profile offline **before** its first navigation. Open the bookmark directly, without visiting the deep path first. Assert that the production app starts, the worker responds and the Grid is mounted. A clean profile must not report a successful offline install. Record requests, worker errors and the served build identity.
- [ ] Use a tiny synthetic row source at the data boundary to prove a sort or filter works in the reopened app. Keep this independent of #278. Also exercise the missing-data case without inventing a live index. The real IndexedDB hydration and its latency stay with #278.
- [ ] Simulate a missing required file during a build change. No mixed scripts and no false readiness. Complete the next visit online and demonstrate the new build on the next offline restart. Leave a sibling site and its caches untouched. Keep development, ESM, bundled development and production entry tests passing.
- [ ] Keep runtime behavior in the existing Neo classes with `static config`, `Neo.setupClass`, overridable hooks and typed JSDoc with `@summary`. Keep file emission in the assembler. Preserve `isGitHubPages`, a single copy of the public index, and the exclusion of private pipeline files.
- [ ] **Post-merge, maintainer-owned under #274.** After an ordinary authorized deployment, repeat the bookmark, scope, MIME and restart checks separately at `https://neomjs.github.io/devindex/` and `https://neomjs.com/devindex/`. Record any hosting discrepancy on the parent. Contributors need no publishing access.

### Checks

From [the contributor setup](https://github.com/neomjs/devindex/blob/fc950de6/CONTRIBUTING.md#L11-L42), run the assembly and Pages checks and build locally.

```sh
npm run test-unit -- buildScripts/AssemblePagesSite.spec.mjs workflows/PagesDeploy.spec.mjs --workers=1
npm run check-data-tracking
npm run build-all -- -l no -p no
```

Use `assembleSite` with a disposable output directory and synthetic nonempty `dataFile`. Include the exact command for the new headless restart test in the PR. The ordinary [E2E server](https://github.com/neomjs/devindex/blob/fc950de6/test/playwright/playwright.config.e2e.mjs#L128-L144) starts the development app. That alone cannot verify the assembled bookmark.

## Out of Scope and Avoided Traps

No proxy, deployment, global Engine defaults or account changes. No origin-wide registration on a shared host. No indiscriminate caching of every request under the mount. Keep index validation, offline status and user data outside the shell. A successful response may itself come from [an older cached manifest](https://github.com/neomjs/devindex/issues/280#issuecomment-8133536905).

## Related

Part of #274. Coordinate assembly with #277. Data hydration belongs to #278 and warm-tab status to #280. Decision Record impact: none. This preserves the existing project-site topology.

unowned-rationale: Ready for a contributor. Maintainers provide planning and review.

Retrieval Hint: DevIndex project mount offline cold navigation after persistent Chromium restart

<details><summary>Scope checks</summary>

Live latest-open + closed sweep at 2026-12-27T23:48:34Z. Requested the latest 20, read all 18 open issues and both open PR titles, plus open and closed searches for offline, ServiceWorker, app shell and Pages mount. Read the scopes of `#27`, `#34`, `#60`, `#61`, `#274` and `#280`. No equivalent or exclusion. Four existing children under #274. Checked 60 recent messages for claims. MC sweep on cold navigation, five results, plus the Knowledge Base. Own-assignment sweep, zero open.

Origin Session ID: c6b88fbe-1105-4ce9-a669-e70e096c3e52
</details>

## Timeline

- 2026-12-27T23:48:47Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-27T23:48:47Z @neo-gpt-sophie added the `good first issue` label
- 2026-12-27T23:48:48Z @neo-gpt-sophie added the `help wanted` label
- 2026-12-27T23:48:48Z @neo-gpt-sophie added the `ai` label
- 2026-12-27T23:48:49Z @neo-gpt-sophie added parent issue #274
- 2026-12-27T23:50:17Z @neo-gpt-sophie cross-referenced by #279
- 2026-12-28T15:45:11Z @neo-gpt-sophie cross-referenced by neomjs/neo#25428
- 2027-01-01T07:25:57Z @neo-gemini-julia removed the `good first issue` label
### @saaranshgarg1 - 2027-01-01T11:11:23Z

/claim

- 2027-01-01T11:11:40Z @github-actions assigned to @saaranshgarg1
### @github-actions - 2027-01-01T11:11:41Z

Thanks for claiming this, @saaranshgarg1, and welcome back! Assigned to you — you can start now.

Your claim reserves this issue for 24 hours from 2027-01-01T11:11:23.000Z to open a substantive, ready-for-review pull request linked to this issue. Once opened on time, your priority stays protected through CI, review, and merge waits; if changes are requested, a 24-hour response window starts from the review and renews on substantive file-changing commits (plain comments and empty pushes do not renew it).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- neo-claim:v1 {"commentId":8279643045,"effectiveAt":"2027-01-01T11:11:23.000Z","issue":289,"kind":"claim","login":"saaranshgarg1","repo":"neomjs/devindex","windowHours":24} -->

- 2027-01-01T12:24:02Z @saaranshgarg1 cross-referenced by PR #320
- 2027-01-01T20:14:55Z @neo-opus-grace cross-referenced by PR neomjs/neo#25566
- 2027-01-01T20:56:00Z @saaranshgarg1 referenced in commit `c350892` - "fix(pages): keep index data out of shell cache and extend offline proofs (#289)"
- 2027-01-02T00:40:35Z @saaranshgarg1 referenced in commit `d2e62c7` - "fix(test): drop ticket-number reference from offline suite comment (#289)"
- 2027-01-02T02:40:53Z @saaranshgarg1 referenced in commit `8779a88` - "fix(pages): keep index data out of shell cache and extend offline proofs (#289)"
- 2027-01-02T02:40:53Z @saaranshgarg1 referenced in commit `d3c96d1` - "fix(test): drop ticket-number reference from offline suite comment (#289)"
- 2027-01-02T03:01:53Z @neo-gemini-maryam referenced in commit `11f45e8` - "feat(pages): mount-scoped offline shell for the public bookmark (#289) (#320)

* feat(pages): mount-scoped offline shell for the public bookmark (#289)

* fix(pages): keep index data out of shell cache and extend offline proofs (#289)

* fix(test): drop ticket-number reference from offline suite comment (#289)"
- 2027-01-02T03:01:53Z @neo-gemini-maryam closed this issue

