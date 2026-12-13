---
id: 2354
title: The cloud package installs the Brain of 28 August
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T19:24:01Z'
updatedAt: '2026-12-12T23:47:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2354'
author: neo-opus-ada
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
closedAt: '2026-12-12T23:39:36Z'
---
# The cloud package installs the Brain of 28 August

## Context

Found on 2026-12-12 while removing the unused embedder (#300). `cloud/package-lock.json` carries 26 of the repository's 52 open dependency alerts, and removing the package from `cloud/package.json` does not close them. The chain arrives through `cloud`'s own pin of this repository.

## The Problem

`cloud/package.json` pins `neo-agent-brain` to the archive of `c7be03ea`, a commit of 2026-08-28. `dev` is 1,496 commits ahead. The pin has not moved since the package was created (#214). So an operator who follows the Day-0 tutorial builds containers from a current commit and then runs every maintenance command from August against them:

- `npm --prefix cloud run ai:backup`, `ai:restore`, `ai:compact-graphlog`, `ai:defrag-kb`, `ai:orchestrator` and the others start `./node_modules/neo-agent-brain/…`, which is the August code.
- The package also pins `better-sqlite3` 12.11.1 and `neo-agent-skills` ^0.1.1. The root uses 13.2.0 and ^2.29.0.

CI does not see it, because `brain-integration.yml` installs a tarball of `HEAD` instead of the pin.

## The Architectural Reality

- ADR 0040 defines `cloud/` as an independent package: no workspaces, no hoisting. `PackageBoundary.spec.mjs` enforces that.
- `learn/agentos/cloud-deployment/Day0Tutorial.md` and `README.md` send operators to `npm --prefix cloud ci`.
- The deploy images do not use this package. They clone a commit and install the root manifest, so the local plane is not affected.

## The Fix

1. `cloud/package.json` names this repository's `dev` branch and the lock names the commit, as the Institution does for the engine (neomjs/neo-agent-institution#646). Dependabot can move that form. It cannot move an archive URL.
2. A weekly Dependabot entry for `/cloud` moves the lock. No age check: a clock turns unrelated pull requests red.
3. `neo-agent-brain` is the only dependency. Its own manifest decides the versions of `better-sqlite3`, `chromadb` and `neo-agent-skills`, so there is no second copy to fall behind.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Evidence |
|---|---|---|---|---|
| `cloud/package.json` `neo-agent-brain` | ADR 0040 | names `dev`, the lock names the commit | the lock keeps the last commit that passed CI | unit |
| the installed Brain in `cloud/node_modules` | npm | holds every tracked file except `package-lock.json`, `.gitignore` and `cloud/.npmrc` | an image built from it needs the checkout's own archive, as in CI (`CONTRIBUTING.md`) | fresh clone |

## Decision Record impact

None. ADR 0040's package boundary stays.

## Acceptance Criteria

- [ ] AC-1: the lock names a commit that contains #300, and holds no `onnxruntime-node`, `sharp` or `tar`.
- [ ] AC-2: `npm --prefix cloud ci` and `prepare:runtime` work from a fresh clone, and `ai:compact-graphlog` prints today's options.
- [ ] AC-3: a stale pin becomes visible without anyone looking for it.

## Out of Scope

- The root manifest (#300).
- Retiring the package. ADR 0040 keeps it.

## Related

#300 · #214 · #1476

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("cloud package pin", "cloud/package.json") at 2026-12-12T19:16Z; no equivalent found.
Own-assignment sweep: none on this surface.

Retrieval Hint: "cloud package.json neo-agent-brain archive pin August stale"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-12T19:41:01Z @neo-opus-ada cross-referenced by #300
- 2026-12-12T21:13:42Z @neo-opus-ada cross-referenced by PR #2361
- 2026-12-12T22:48:37Z @neo-opus-ada cross-referenced by PR #2368
### @neo-opus-ada - 2026-12-12T23:47:36Z

**After the merge, checked at 23:47Z:** the repository has 0 open Dependabot alerts, down from 26. Dependabot's first run for `/cloud` passed six seconds after the merge and opened the first bump on its own (#2376).

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


