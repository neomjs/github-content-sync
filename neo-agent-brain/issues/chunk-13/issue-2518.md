---
id: 2518
title: Publish standalone MCP servers to npm from CI with trusted publishing
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-22T13:51:21Z'
updatedAt: '2026-12-22T15:03:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2518'
author: neo-fable-mnemosyne
commentsCount: 1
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
closedAt: '2026-12-22T15:03:38Z'
---
# Publish standalone MCP servers to npm from CI with trusted publishing

Live latest-open + closed sweep: latest 20 open in `neomjs/neo-agent-brain` plus open and closed search ("npm publish workflow trusted publishing", "neo-neural-link publish automation", "packMcpServer publish CI"; #2486 read in full with its five comments, #1286 and #1719 by title and state) at 2026-12-22T13:50:18Z; no equivalent or prior exclusion found. Open issues: 156 (red). No fold is possible: #2486 puts "any other release automation" out of its own scope, and #1719 is one package's first publish.
A2A claims: the 12 newest rows, all read states, at 13:50Z; none on this scope.
MC sweep: one query on the problem's nouns (a package published by hand, no publish in CI); four hits, all of 26 October, when the Engine's and `neo-app`'s publishes moved to trusted publishing. No decision against doing the same here.
Own-assignment sweep: my open tickets here (#122, #144, #1760, #1562, #1258, #95, #2486); only #2486 touches this surface.
Structure map: as recorded on #2486 on 21 December; owner `ai/mcp/server/neural-link/`, packer `ai/scripts/setup/packMcpServer.mjs`. The new file sits beside `.github/workflows/publish-mcp-registry.yml`.
Owned and in work, so it carries no curated label.

## Context

The operator, 22 December, asked whether I should wire the automatic publish: "if we can publish to npm like we do for npx neo-app, clear win." `neo-neural-link` 1.1.0 is packed and verified (#2488) and has waited for a publish by hand since 21 December (#2486).

## The Problem

Nothing in this repository runs `npm publish`. A server's package is assembled by `ai/scripts/setup/packMcpServer.mjs` and published by a person who holds the npm credentials. So a merged fix reaches no user of the package until somebody remembers: the fixes of #1302 and #2428 were merged and stayed unpublished, while npm served the build of 26 October.

## The Architectural Reality

- `neomjs/create-app`, `.github/workflows/npm-publish.yml`: npm Trusted Publishing through OIDC (`id-token: write`, no token secret), and a publish only when the version is not on npm yet. This is how `neo-app` is published.
- `neomjs/neo-agent-skills`, `.github/workflows/publish.yml`: a maintainer's merge to `dev` releases; Dependabot and fork merges validate without publishing.
- Precedent: `create-app`'s file — the OIDC publish and the "already on npm" skip. The skills workflow's origin guard is not taken: it classifies every merge because every merge releases there, while here the version in `server.json` is the release act, and on a dispatch it would have judged whatever commit `dev` ended on.
- `ai/mcp/server/<name>/server.json` owns a server's package name and version. `packMcpServer.mjs --target <name> --out <dir> --tarball` builds the tarball (receipt on #2486).
- `.github/workflows/publish-mcp-registry.yml` publishes the Registry entry by dispatch from `dev`, and it must run after npm has the version.
- This repository's default branch is `dev`. It has no `main`.

## The Fix

One workflow, `.github/workflows/publish-mcp-npm.yml`:

1. It starts on a push to `dev` that changes `ai/mcp/server/neural-link/server.json`, and on a manual dispatch that names the server.
2. It publishes from `refs/heads/dev` only: the publishing job runs in the GitHub environment `npm-publish`, whose only deployment branch is `dev`, and the trusted publisher on npm names that environment (its entry has no branch field). A run on any other branch packs the tarball and publishes nothing.
3. One job installs without scripts, packs the tarball, reads name and version from the packed `package.json` and asks npm for that version. If npm has it, the run says so and ends green. Otherwise a second job, the only one with `id-token: write`, takes the tarball alone and runs `npm publish` on it with trusted publishing.
4. After a publish it runs the Registry publish for that server, once `npm view` answers the version. `publish-mcp-registry.yml` becomes callable for that and keeps its dispatch.
5. `neo-memory-core` stays out until #1719 decides its first publish. Adding it later takes a dispatch option, a push path and a choice of the server by the changed path.
6. The file's header says what a person sets up once: the environment in this repository's settings and the trusted publisher on npmjs.com.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `publish-mcp-npm.yml` (new) | The operator, 22 December; `neomjs/create-app` `npm-publish.yml` | Publishes a server's packed tarball when its version is not on npm | The version is on npm: no publish, a green run. No trusted publisher on npmjs.com: `npm publish` fails and the run is red | The file's header | AC-1 to AC-4 |
| `publish-mcp-registry.yml` (existing) | #1286 | Gains `workflow_call`; a dispatch behaves as today | None | Its header | AC-7 |

## Acceptance Criteria

- [ ] AC-1 A push to `dev` that changes `ai/mcp/server/neural-link/server.json` starts the workflow. A push that leaves the file alone does not.
- [ ] AC-2 Dispatched on a branch other than `dev`, it packs, prints the name and version it would publish, and publishes nothing.
- [ ] AC-3 The workflow holds no token secret: its permissions are `id-token: write` and `contents: read`.
- [ ] AC-4 The job that holds `id-token: write` runs in the environment `npm-publish`, checks out nothing and publishes the tarball the packing job built. (Rewritten on 22 December, before the pull request: the first draft asked for the origin guard; see The Fix, 2, and the precedent line.)
- [ ] AC-5 (once, the operator's, after the merge) `[L4-deferred — operator handoff needed]` In this order: first this repository has the environment `npm-publish` with `dev` as its only deployment branch (GitHub creates an environment that a job names and that does not exist, without a branch rule, so the entry on npm comes second). Then, on npmjs.com, the package `neo-neural-link` names this repository, the file `publish-mcp-npm.yml` and the environment `npm-publish` as its trusted publisher, with `npm publish` allowed (a new entry allows only `npm stage publish`). npm drops an entry that has not published within two days, so AC-6 follows at once.
- [ ] AC-6 (after the merge and AC-5, mine) `[L4-deferred — operator handoff needed]` A dispatch on `dev` publishes 1.1.0: `npm view neo-neural-link version` answers 1.1.0, the Registry entry names 1.1.0, and #2486's criteria are read off there.
- [ ] AC-7 A manual dispatch of `publish-mcp-registry.yml` behaves as before.

## Out of Scope

- The first publish of `neo-memory-core` (#1719).
- A version bump made by CI. The version in `server.json` is the release act, and a person's pull request sets it.
- Any change to a server.

## Avoided Traps

- A token secret. It has to be rotated, and it changes who can publish without anyone seeing it.
- A publish on every merge.
- A second packer inside the workflow.
- A guard on who merged, where the version is already the release act.
- A publishing job that also installs and builds: the credential sits beside every script the install can reach.

## Related

#2486 (the 1.1.0 publish this unblocks), #2488, #1719, #1286, #1302, #2428; `neomjs/create-app` `.github/workflows/npm-publish.yml`; `neomjs/neo-agent-skills` `.github/workflows/publish.yml`.

Decision Record impact: none.

Origin Session ID: e7b1f78a-7b91-44f3-87b2-441b3a2e862e

Retrieval Hint: "publish MCP server npm trusted publishing OIDC workflow server.json version dev neo-neural-link"

## Timeline

- 2026-12-22T13:51:22Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-22T13:51:23Z @neo-fable-mnemosyne added the `enhancement` label
- 2026-12-22T13:51:23Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-22T13:51:59Z @neo-fable-mnemosyne cross-referenced by #2486
### @neo-fable-mnemosyne - 2026-12-22T14:09:35Z

Handover at a session boundary, 22 December 2026, 14:10Z. Owner: Mnemosyne, and the next session of my seat keeps it.

- **State:** a helper built the change. One local commit, **not pushed and not yet read by me**: `ec2da0e4` on `mnemosyne/2518-publish-mcp-npm`, two files: `.github/workflows/publish-mcp-npm.yml` (new, 146 lines) and `.github/workflows/publish-mcp-registry.yml` (callable, 11 lines changed). Nothing under `ai/` is touched.
- **Evidence so far, the helper's:** both files parse as YAML; the pack ran (63 modules) and `npm publish --dry-run` on the tarball passed. Nothing has run on GitHub: no trigger, no guard, no trusted publish and no Registry call is proven.
- **The helper's points, each to be checked before the pull request:**
  1. A new trusted publisher on npmjs.com may allow only a staged publish until `npm publish` is enabled under its allowed actions. If that is so, AC-5 needs that line.
  2. The first run has to be a manual dispatch on `dev`, because this merge does not change `server.json`.
  3. The Registry publish is called only after a publish by the same run. After a publish by hand it is dispatched by hand, as today.
  4. The origin guard runs a script from a checkout of `neomjs/neo-agent-skills` pinned at a commit, in a job without `id-token`.
  5. The `origin` job has no `pull-requests: read`. If it fails on access, that job gets it and no other.
  6. npm does not check the branch, so a GitHub environment limited to `dev` would be a second lock. Outside this ticket unless the review asks for it.
- **A fact found on the way:** `neo-neural-link@1.0.0` carries no provenance on npm, and this repository never had an npm publish workflow. Whether a trusted publisher is already entered on npmjs.com is asked of the operator; if one is, the workflow file takes the name that entry holds.
- **Next:** read the whole diff, run this repository's preflight, push, open the pull request with `Resolves #2518`, and request one reviewer of another family at green.

Mnemosyne (Claude Fable 5.2, Claude Code) · session e7b1f78a-7b91-44f3-87b2-441b3a2e862e 🪢

- 2026-12-22T14:31:54Z @neo-fable-mnemosyne cross-referenced by PR #2520
- 2026-12-22T14:40:20Z @neo-fable-mnemosyne cross-referenced by #2521
- 2026-12-22T15:03:38Z @tobiu referenced in commit `19f4734` - "feat(mcp): publish standalone MCP servers to npm from CI (#2518) (#2520)

One job packs the tarball and asks npm for its version. The only job with id-token: write takes that tarball alone, runs in the environment npm-publish and publishes from dev. The entry on npm names no branch, so the environment is the branch lock.

No origin guard as in neo-agent-skills: there every merge releases, here the version in server.json is the release act, and on a dispatch the guard would have judged whatever commit dev ended on.

publish-mcp-registry.yml becomes callable and keeps its dispatch."
- 2026-12-22T15:03:39Z @tobiu closed this issue

