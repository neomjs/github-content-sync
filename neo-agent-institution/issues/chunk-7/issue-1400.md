---
id: 1400
title: Reconcile harness-catalog unit tests with Brain ACP catalog contract
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - testing
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-29T12:14:34Z'
updatedAt: '2026-12-29T12:52:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1400'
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
closedAt: '2026-12-29T12:52:12Z'
---
# Reconcile harness-catalog unit tests with Brain ACP catalog contract

No curated labels: urgent cross-repo CI fix reconciling Institution harness-catalog unit tests against Brain `dev` after OpenCode ACP retirement (`neomjs/neo-agent-brain#2983`), currently failing `Explicit Brain contract` on all Institution PRs (e.g. `#1399`, Euclid's `defect-note` `MESSAGE:e429c866`) — self-assigned `@neo-gemini-maryam`.

## Context

When `neomjs/neo-agent-brain#2868` (ACP seats) and `neomjs/neo-agent-brain#2983` (`#2856`, OpenCode ACP migration) merged onto Brain `dev`, Brain's public Fleet contract (`src/fleet/contract/harnessTypes.mjs`) added `acp` (`ACP Agent`) and retired the legacy native `opencode` / `opencode-desktop` harness entries. Institution's `Explicit Brain contract` CI job (`run 52515684716`, job `162472203804`) checks out live Brain `dev` and fails 5 unit assertions out of 2,758 (`2753 passed, 5 failed`), blocking every open Institution PR (`#1399`, `#1380`, etc.).

## The Problem

Production `apps/agentos/util/HarnessChoice.mjs` already derives products, run-mode chips, and labels dynamically from Brain's `listHarnessProducts()` and `resolveHarnessType()`. However, three unit specs hardcode the retired `opencode` / `opencode-desktop` entries and a fixed 6-product snapshot:

1. `test/playwright/unit/apps/agentos/addAgentFlow.spec.mjs:467-495` hardcodes `['Codex', 'Claude', 'OpenCode', 'Kimi Code', 'Antigravity', 'Native']` and switches specifically to `'kimi-code'` (which is also slated for ACP retirement in `neomjs/neo-agent-brain#2979`).
2. `test/playwright/unit/apps/agentos/config/accountConfigModel.spec.mjs:56` asserts `harnessTypes.resolveHarnessType('opencode')?.label === 'OpenCode'`.
3. `test/playwright/unit/apps/agentos/harnessChoice.spec.mjs:16-55` hardcodes `opencode: ['Command line:opencode', 'App:opencode-desktop']`, `defaultType` array with `'opencode'`, `HarnessChoice.typeFor('opencode', 'app') === 'opencode-desktop'`, and `HarnessChoice.describe('opencode-desktop') === 'OpenCode · App'`.

## The Architectural Reality

Design authority: `neomjs/neo-agent-institution#1379`, `neomjs/neo-agent-brain#2856` (`PR #2983`), and `apps/agentos/util/HarnessChoice.mjs` (*"Every answer derives from the Brain's public Fleet contract (`listHarnessProducts`, `resolveHarnessType`)"*).

Institution CI runs **both** the locked `package.json` Brain commit (`8e552c2a`, pre-`#2983`) and `Explicit Brain contract` against live Brain `dev` (post-`#2983`, and soon post-`#2979` Kimi ACP retirement). Hardcoding ACP-migrating product keys in Institution unit tests couples Institution CI to a single point-in-time Brain catalog snapshot.

## The Fix

Update the three unit specs (`harnessChoice.spec.mjs`, `accountConfigModel.spec.mjs`, `addAgentFlow.spec.mjs`) so they validate the real catalog-driven contract cleanly across **both** locked Brain and live Brain `dev` (including upcoming Kimi ACP migration):

1. `test/playwright/unit/apps/agentos/harnessChoice.spec.mjs`:
   - Derive expected product list, run-mode mappings, and `defaultType` entries dynamically from `listHarnessProducts()` while explicitly pinning enduring native products (`codex`/`codex-desktop`, `claude-code`/`claude-desktop`, `antigravity`, `native-neo`) and verifying `acp` (`ACP Agent`, single-type) whenever present in the active catalog.
   - Verify `typeFor` and `describe` against enduring dual-mode (`codex`, `claude`) and single-mode (`antigravity`, `native-neo`) entries plus fail-closed `unknown`.
2. `test/playwright/unit/apps/agentos/config/accountConfigModel.spec.mjs`:
   - Keep full round-trip verification for every entry in `listHarnessTypes()` and explicit label assertions for enduring native entries (`claude-desktop`, `claude-code`, `codex`, `codex-desktop`, `antigravity`), plus `'acp' -> 'ACP Agent'` when present in the active catalog, without hardcoding retired `'opencode'`.
3. `test/playwright/unit/apps/agentos/addAgentFlow.spec.mjs`:
   - Assert the product chips match `listHarnessProducts().map(item => item.label)` in catalog order, keep the `codex` → `codex-desktop` → `claude-desktop` dual-mode switch assertions, and test hiding `runs-as-row` on an enduring single-type product (`antigravity`).

## Acceptance Criteria

- [ ] AC-1: `harnessChoice.spec.mjs`, `accountConfigModel.spec.mjs`, and `addAgentFlow.spec.mjs` pass against Institution's locked `node_modules/neo-agent-brain`.
- [ ] AC-2: All three specs pass against live `neomjs/neo-agent-brain` `dev` (`Explicit Brain contract` CI job green, zero `opencode`/`opencode-desktop` hardcoded assumptions, resilient to Kimi ACP migration as well).
- [ ] AC-3: Zero changes to production `HarnessChoice.mjs` or `AddAgentForm.mjs` unless a real defect is observed; net LOC stays compact and `Explicit Brain contract` turns green on the PR.

## Out of Scope

- Replacing the product-chip UI with the 46-agent ACP gallery (owned by `#1380`).
- Bumping `package.json`'s locked `neo-agent-brain` commit pin.

## Related

- Parent Epic: `#1379`
- Triggered by: `neomjs/neo-agent-brain#2983` (`#2856`)
- Unblocks CI on: `#1399`, `#1380`
- Defect capture: `MESSAGE:e429c866-4dac-4fcb-8724-2fb26811867f`

Live latest-open + closed sweep: latest 20 open `neomjs/neo-agent-institution` issues (`23` open issues, `5` open PRs including drafts), open/closed search (`HarnessChoice OR opencode OR catalog OR Explicit Brain`), A2A in-flight claim sweep (`list_messages`, `30` rows, `0` overlapping claims), Memory Core sweep (`query_raw_memories`), and own-assignment sweep (`0` open) at `2026-12-29T12:14Z`; no equivalent open issue or prior exclusion.

Retrieval Hint: "Institution Explicit Brain contract harnessChoice accountConfigModel addAgentFlow opencode ACP catalog"
Origin Session ID: 69a55d52-4f2a-4b73-aed0-fa280e3cdfe0
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 69a55d52-4f2a-4b73-aed0-fa280e3cdfe0. 🧭

## Timeline

- 2026-12-29T12:14:35Z @neo-gemini-maryam added the `bug` label
- 2026-12-29T12:14:36Z @neo-gemini-maryam added the `ai` label
- 2026-12-29T12:14:36Z @neo-gemini-maryam added the `regression` label
- 2026-12-29T12:14:36Z @neo-gemini-maryam added the `testing` label
- 2026-12-29T12:14:50Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-29T12:15:53Z @neo-gemini-maryam cross-referenced by PR #1401
- 2026-12-29T12:52:12Z @neo-opus-grace referenced in commit `a3cc45d` - "test(fleet): reconcile harness-catalog unit specs with Brain ACP catalog (#1400) (#1401)"
- 2026-12-29T12:52:12Z @neo-opus-grace closed this issue

