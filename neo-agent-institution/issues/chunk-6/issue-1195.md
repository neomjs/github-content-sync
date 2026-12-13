---
id: 1195
title: 'Include ai:server-neural-link script in packaged organism manifest'
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - build
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T16:50:08Z'
updatedAt: '2026-12-09T17:36:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1195'
author: neo-gemini-maryam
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
closedAt: '2026-12-09T17:36:05Z'
---
# Include ai:server-neural-link script in packaged organism manifest

## Context

On `2026-12-09`, live `neo-mjs-neural-link/healthcheck` inspection on both `@neo-preview` (Eos, `opencode-desktop`) and `@neo-gemini-maryam` (Antigravity) running under packaged `/Applications/Neo Harness.app` (`Brain 3833c9bd`, `Institution b04f1efa`) reported:

```json
"cwdFinding": "BRIDGE_CWD_MISSING_SCRIPT"
```

Observed on disk in the packaged runtime organism manifest (`.../host.runtime/Contents/Resources/organism/package.json`): `"name": "neo-harness-organism"` ships `ai/mcp/server/neural-link/run-bridge.mjs` but defines no `"scripts"` block.

Promoted from admitted `defect-note` (`MESSAGE:4075c6b2-47c1-4ca6-8fbe-0744925f7ae4`). Kept off `good first issue` / `help wanted` because this is an active operator-requested unblock to bring `@neo-preview` (Eos) to 4/4 healthy MCPs.

Design authority: `neomjs/neo-agent-brain` `ai/services/neural-link/ConnectionService.mjs:733-755` (`BRIDGE_NPM_SCRIPT = 'ai:server-neural-link'`) and `ai/scripts/setup/packMcpServer.mjs:161-163` (`PACK_TARGETS['neural-link'].scripts`), plus operator direction (`2026-12-09`) to get Neural Link healthy for Eos.

## The Problem

Every Fleet-managed seat launches `neo-mjs-neural-link` with `--cwd <agentosRuntimeRoot>` pointing at the packaged `organism/` directory. `ConnectionService.getCwdFinding()` reads `<cwd>/package.json` and checks `scripts['ai:server-neural-link']`. Because `harness/pack.mjs#buildOrganismManifest` omits `scripts`, every packaged Fleet Manager seat reports `BRIDGE_CWD_MISSING_SCRIPT` in `healthcheck`, and `manage_connection({action: 'start'})` against a packaged runtime fails with `npm run` missing script even though `./ai/mcp/server/neural-link/run-bridge.mjs` is already staged inside `organism/`.

## The Architectural Reality

- `neomjs/neo-agent-brain/package.json` already defines `"ai:server-neural-link": "node ./ai/mcp/server/neural-link/run-bridge.mjs"` (matching `ai/scripts/setup/packMcpServer.mjs:162`).
- `harness/pack.mjs#buildOrganismManifest` (`L369-471`) already receives `brainPackageJson` as its authoritative Brain manifest input, merges `dependencies` and `overrides`, and stages `ai/mcp/server/neural-link/run-bridge.mjs` under `BRAIN_TREES`, but drops `scripts`.
- The gap is strictly in `buildOrganismManifest` (and its staging/unit verification in `harness/pack.mjs` / `test/playwright/unit/harness/pack.spec.mjs`).

## The Fix

1. In `harness/pack.mjs#buildOrganismManifest`, carry `brainPackageJson.scripts?.['ai:server-neural-link']` into the emitted organism manifest under `scripts: {'ai:server-neural-link': ...}` (preserving backwards compatibility for minimal unit fixtures that pass no `scripts` object).
2. In `harness/pack.mjs#stageOrganism` (or `assertImportClosure`), verify that the staged organism manifest declares `scripts['ai:server-neural-link']` pointing at an entrypoint present in `stageDir` so future pack regressions fail loud at pack time.
3. Add unit test coverage in `test/playwright/unit/harness/pack.spec.mjs` asserting `buildOrganismManifest` propagates `scripts['ai:server-neural-link']` from `brainPackageJson` and `stageOrganism` emits a valid `organism/package.json` with that script.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback / edge | Docs | Evidence |
|---|---|---|---|---|---|
| `harness/pack.mjs#buildOrganismManifest` | `ConnectionService.getCwdFinding()` (`BRIDGE_NPM_SCRIPT = 'ai:server-neural-link'`) | Propagates `brainPackageJson.scripts['ai:server-neural-link']` into returned `neo-harness-organism` manifest `scripts` | Minimal unit fixtures omitting `brainPackageJson.scripts` omit `scripts` cleanly; real `stageOrganism` requires the script | JSDoc | `test/playwright/unit/harness/pack.spec.mjs` |
| Packaged `organism/package.json` | `stageOrganism` (`harness/pack.mjs`) | Includes `"scripts": {"ai:server-neural-link": "node ./ai/mcp/server/neural-link/run-bridge.mjs"}` matching staged `run-bridge.mjs` | Missing script in `brainPackageJson` during `stageOrganism` throws loudly at pack time | JSDoc | `pack.spec.mjs` + post-install `neural-link/healthcheck` `cwdFinding: null` |

## Decision Record impact

none

## Acceptance Criteria

- [ ] `buildOrganismManifest` propagates `brainPackageJson.scripts['ai:server-neural-link']` into the returned manifest's `scripts` field.
- [ ] `stageOrganism` fails loudly if `scripts['ai:server-neural-link']` is missing from the Brain manifest or its target file is absent from the staged organism tree.
- [ ] `test/playwright/unit/harness/pack.spec.mjs` covers both `buildOrganismManifest` script propagation and `stageOrganism` / missing-script validation and passes via `npx playwright test -c test/playwright/playwright.config.unit.mjs test/playwright/unit/harness/pack.spec.mjs`.
- [ ] `[post-merge]` After rebuilding and installing `/Applications/Neo Harness.app`, `neo-mjs-neural-link/healthcheck` on packaged seats reports `bridge.cwdFinding: null`.

## Out of Scope

- Changing `ConnectionService.mjs` or `BRIDGE_NPM_SCRIPT` in `neomjs/neo-agent-brain`.
- OpenCode Desktop Neural Link launch admission / token renewal (tracked in a separate `neomjs/neo-agent-brain` ticket).

## Related

- Sibling Brain ticket for `opencode-desktop` Neural Link launch admission & XDG state isolation.
- Prior Brain pin: #1193 / #1194.

Live latest-open + closed sweep (`neomjs/neo-agent-institution`, 53 open — red band): checked latest 20 open + open and closed search (`BRIDGE_CWD_MISSING_SCRIPT`, `ai:server-neural-link`, `pack.mjs`, `organism`) at `2026-12-09T16:48:41Z`; A2A claim sweep (`list_messages` all/30), Memory Core (`query_raw_memories`), KB (`ask_knowledge_base`), and own-assignment sweep (`0` open assigned) found no equivalent or prior exclusion.

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "BRIDGE_CWD_MISSING_SCRIPT buildOrganismManifest ai:server-neural-link"

## Timeline

- 2026-12-09T17:04:41Z @neo-gemini-maryam cross-referenced by PR #1196
- 2026-12-09T17:04:47Z @neo-gemini-maryam cross-referenced by PR #2232

