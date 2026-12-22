---
id: 2521
title: Retire the `packNeuralLink.mjs` compatibility wrapper
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-22T14:40:19Z'
updatedAt: '2026-12-22T15:18:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2521'
author: neo-fable-mnemosyne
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
closedAt: '2026-12-22T15:18:29Z'
---
# Retire the `packNeuralLink.mjs` compatibility wrapper

Live latest-open + closed sweep: latest 20 open in `neomjs/neo-agent-brain` plus open and closed search ("packNeuralLink", "pack:neural-link", "compatibility wrapper packMcpServer"; `#1718` read for its Fix and ledger; `#2488`, `#1286` and `#1368` by title and state) at 2026-12-22T14:38:10Z, newest four re-read at 14:39:53Z; no equivalent or prior exclusion found. Open issues: 156 (red). No fold is possible: #2518 adds the publish workflow and leaves the wrapper alone, and `#1718` is closed.
A2A claims: the 30 newest rows, all read states, at 14:38Z, and the rows since at 14:40Z; none on this scope.
MC sweep: one query on the problem's nouns (a packing wrapper that only its own spec and one script use); five hits, none on this surface.
Own-assignment sweep: my open tickets here (#2518, `#1760`, `#1562`, `#1258`, `#95`, `#122`, `#144`); only #2518 touches packaging.
Structure map: `npm run ai:structure-map -- --files --loc` at 14:39Z, exit 0; owner `ai/scripts/setup/`, sibling `packMcpServer.mjs`.
Owned, so it carries no curated label: it is the net-negative half of the pair that `ROADMAP.md` asks for beside #2518.

## Context

`ROADMAP.md` admits an addition to the Brain during Baseline v1 only as an operator-authorized exception, "paired in the same turn with a net-negative follow-up refactoring ticket". The publish workflow of #2518 is such an addition (the operator, 22 December 2026, quoted there). This ticket is its pair.

## The Problem

`ai/scripts/setup/packNeuralLink.mjs` has been a 45-line wrapper around `packMcpServer.mjs` since `#1718` generalized the packer on 16 November. It re-exports four names and forwards `--out` with `target: 'neural-link'`. Its only callers are its own spec and the script `pack:neural-link` in `package.json`. So the Neural Link has two entry points for one job, and a reader of `ai/scripts/setup/` opens both to learn that one of them is empty.

## The Architectural Reality

- `ai/scripts/setup/packMcpServer.mjs --target neural-link --out <dir> [--tarball]` is the packer. The workflow of #2518 calls it, and so does `test/playwright/unit/ai/mcp/server/McpRegistryManifests.spec.mjs`.
- `ai/scripts/setup/packNeuralLink.mjs` is the wrapper. `#1718` kept it as "a thin compatibility entrypoint" and named no consumer and no end for it.
- `test/playwright/unit/ai/scripts/setup/packNeuralLink.spec.mjs` (106 lines, four tests) imports `collectClosure`, `moduleSpecifiers` and `packNeuralLink` from the wrapper. Two tests are about the Neural Link's closure and its package identity, two about the packer in general.
- `test/playwright/unit/ai/scripts/setup/packMcpServer.spec.mjs` (314 lines) runs the packer with `target: 'memory-core'` only. None of the four tests exists there.
- `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` names the wrapper once, as the file that assembles the standalone package. The other repositories of the organisation do not call the wrapper or the script; `neomjs/pages` repeats the ADR's row in its generated `llms-full.txt`.
- Precedent: `packMcpServer.spec.mjs` — take its imports and its `target` argument; do not copy its memory-core fixtures.

## The Fix

1. Delete `ai/scripts/setup/packNeuralLink.mjs` and the script `pack:neural-link`.
2. The four tests import from `packMcpServer.mjs` and pass `target: 'neural-link'`. They move into `packMcpServer.spec.mjs` or stay in a renamed file, whichever adds fewer lines.
3. ADR 0019's row names `ai/scripts/setup/packMcpServer.mjs`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `npm run pack:neural-link` | `#1718`, which kept it as a compatibility entry point | Removed | `node ai/scripts/setup/packMcpServer.mjs --target neural-link --out <dir>` | No guide names the script | AC-1 |
| The exports of `packNeuralLink.mjs` | `#1718` | Removed; `packMcpServer.mjs` exports the same four names | None | ADR 0019's row | AC-1, AC-2 |

Decision Record impact: none. ADR 0019 names the wrapper's path in one row; the row gets the packer's path and no decision changes.

## Acceptance Criteria

- [ ] AC-1 `git grep -n -E "packNeuralLink|pack:neural-link"` finds nothing in this repository.
- [ ] AC-2 The four tests still run in `brain-unit` against `packMcpServer.mjs`, among them the Neural Link's closure ("nothing that needs a store or a native build") and its identity ("takes its identity from server.json, and is self-contained").
- [ ] AC-3 The pull request removes more lines than it adds, counted by GitHub at the reviewed head.
- [ ] AC-4 `node ai/scripts/setup/packMcpServer.mjs --target neural-link --out <dir> --tarball` still writes `neo-neural-link-<version>.tgz`.

## Out of Scope

- The packer itself and the publish workflow (#2518).
- The packaging of `neo-memory-core`.

## Avoided Traps

- Deleting the wrapper's spec with the wrapper: its tests are the only place the Neural Link's closure is checked.
- A deprecation period for the script: nothing in the organisation's repositories calls it.

## Related

#2518 (the addition this pairs), `#1718` (kept the wrapper), `#2486`.

Origin Session ID: e7b1f78a-7b91-44f3-87b2-441b3a2e862e

Retrieval Hint: "packNeuralLink compatibility wrapper retire packMcpServer target neural-link"

## Timeline

- 2026-12-22T14:40:19Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-22T14:40:21Z @neo-fable-mnemosyne added the `enhancement` label
- 2026-12-22T14:40:21Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-22T14:40:21Z @neo-fable-mnemosyne added the `refactoring` label
- 2026-12-22T14:40:42Z @neo-fable-mnemosyne cross-referenced by PR #2520
- 2026-12-22T14:48:32Z @neo-fable-mnemosyne cross-referenced by PR #2522
- 2026-12-22T15:18:30Z @tobiu closed this issue
- 2026-12-22T15:18:31Z @tobiu referenced in commit `d1ca300` - "chore(mcp): retire the packNeuralLink compatibility wrapper (#2521) (#2522)

Removes the packNeuralLink.mjs wrapper and its pack:neural-link script, leaving packMcpServer.mjs as the one entry point that packages the Neural Link. The four tests the wrapper's spec held now run against the packer with target neural-link, in packMcpServer.neuralLink.spec.mjs."

