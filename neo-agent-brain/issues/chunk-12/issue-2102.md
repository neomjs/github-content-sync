---
id: 2102
title: Claude Desktop probe rejects builds since 6.28899.2 on templated plist path
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T13:30:09Z'
updatedAt: '2026-12-05T14:51:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2102'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1531
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-05T14:51:29Z'
---
# Claude Desktop probe rejects builds since 6.28899.2 on templated plist path

Parent: #1531.

## Context

Observed on the local Fleet Manager (`2026-12-05T12:58:17Z`, Brain `cfb469dc` / `d5d59f8f`): every Claude Desktop candidate release since `6.28899.2` (`2026-11-20`) through `18.35363.2` (`2026-12-05`) has been rejected by `probeClaudeDesktopRuntime`:

```text
[fleet] harness acquisition claude-desktop: checked rejected (candidate 18.35363.2, selected 6.6395.1): probe-refused:app-contract-marker-missing:/Library/Managed Preferences/com.anthropic.claudefordesktop.plist
```

All five `claude-desktop` seats have been frozen on `6.6395.1` (admitted `2026-11-18T23:49:41Z`) for 17 days, while the machine-wide Managed Preferences profile (`disableAutoUpdates = true`) prevents self-updates by design.

## The Problem

`probeClaudeDesktopRuntime.mjs` enforces the enterprise-policy updater contract by scanning `Claude.app/Contents/Resources/app.asar` for the single concatenated literal `CLAUDE_DESKTOP_MANAGED_PLIST` (`'/Library/Managed Preferences/com.anthropic.claudefordesktop.plist'`).

Direct byte inspection of the admitted `6.6395.1` bundle vs. the latest official `18.35363.2` bundle (`Claude-46c892d3651cef29a7cebafbbdd8b13e91f4be30.zip`) proves Anthropic did **not** drop the managed-preferences contract — they refactored the bundle identifier into a helper function:

- **`6.6395.1` (admitted):**
  `machine:{path:"/Library/Managed Preferences/com.anthropic.claudefordesktop.plist",scope:"machine"}`
- **`18.35363.2` (rejected):**
  `dh=()=>"com.anthropic.claudefordesktop"`
  `machine:{path:\`/Library/Managed Preferences/${dh()}.plist\`,scope:"machine"}`

All other required contract markers (`disableAutoUpdates`, `'Auto-updates disabled by enterprise policy'`, `com.anthropic.claudefordesktop`, and Chromium's `user-data-dir`) remain present and active in `18.35363.2`.

## The Architectural Reality

- **Owner:** `ai/services/fleet/probeClaudeDesktopRuntime.mjs` (lines 14–21, 65–73) + `ai/services/fleet/inspectAppBundle.mjs` (`scanBundleMarkers`).
- **Sibling precedent:** `ai/services/fleet/manageCodexDesktopRuntime.mjs` (`#1530`) already solved the same minifier/refactor-fragility class using `scanBundleMarkers`'s built-in `{windowMarker, windowRadius, windowPredicate}` bounded-window matcher so refactored syntax passes while an actually-removed contract still fails closed.
- **Important trap to preserve:** `18.35363.2`'s `app.asar` also embeds Claude Code's separate literal `"/Library/Managed Preferences/com.anthropic.claudecode.plist"`. A naive check for `/Library/Managed Preferences/` + `.plist` alone would false-positive on `claudecode.plist`; the predicate must match either the literal `com.anthropic.claudefordesktop.plist` path OR the dynamic template/concatenation shape under `/Library/Managed Preferences/` (while independently requiring `com.anthropic.claudefordesktop`, `disableAutoUpdates`, and `'Auto-updates disabled by enterprise policy'`).
- **Design authority:** `ai/services/fleet/probeClaudeDesktopRuntime.mjs` `@summary`: *"Probes a Claude Desktop bundle for the contracts the Fleet's seats rely on, statically and without a version allowlist: the updater's gate on the `disableAutoUpdates` policy, read from the managed-preference file the Fleet's profile writes, and Chromium's `--user-data-dir` switch…"* (and `#1531` Terminal Predicate).

## The Fix

1. Update `ai/services/fleet/probeClaudeDesktopRuntime.mjs` to keep the required markers (`disableAutoUpdates`, `'Auto-updates disabled by enterprise policy'`, `'com.anthropic.claudefordesktop'`, and Chromium `'user-data-dir'`) while validating the managed-plist path through `scanBundleMarkers`'s bounded window around `'/Library/Managed Preferences/'`:
   - Accept the legacy literal `/Library/Managed Preferences/com.anthropic.claudefordesktop.plist` (≤ `6.6395.1`).
   - Accept the refactored dynamic template/concatenation path `` `/Library/Managed Preferences/${<expr>}.plist` `` (≥ `6.28899.2`, including `18.35363.2`) — rejecting unrelated hardcoded bundle IDs such as `com.anthropic.claudecode.plist` when neither the literal desktop plist nor a dynamic desktop plist path is present.
   - Fail closed with a clear named refusal reason when the managed-preferences reader path is genuinely absent or dropped.
2. Expand `test/playwright/unit/ai/services/fleet/probeClaudeDesktopRuntime.spec.mjs` with unit tests covering:
   - legacy literal path (`6.6395.1` shape) → admitted;
   - refactored helper template literal (`18.35363.2` shape, `` dh=()=>"com.anthropic.claudefordesktop" ... `/Library/Managed Preferences/${dh()}.plist` ``) → admitted;
   - false-positive guard: bundle containing only `/Library/Managed Preferences/com.anthropic.claudecode.plist` (and no desktop plist literal or dynamic managed-preferences path) → refused;
   - chunk-boundary split across the 1 MiB scanner window → admitted;
   - missing `disableAutoUpdates`, missing `'Auto-updates disabled by enterprise policy'`, missing `com.anthropic.claudefordesktop`, or missing `user-data-dir` → refused by name.

**Decision Record impact:** aligned-with `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (same generation-admission contract amended by `#1531`).

## Acceptance Criteria

- [ ] `probeClaudeDesktopRuntime` admits both legacy literal (`6.6395.1` shape) and refactored dynamic template (`18.35363.2` shape) Claude Desktop bundles while failing closed when the managed-preferences plist path, `com.anthropic.claudefordesktop`, `disableAutoUpdates`, `'Auto-updates disabled by enterprise policy'`, or Chromium `user-data-dir` is absent.
- [ ] A bundle carrying only `/Library/Managed Preferences/com.anthropic.claudecode.plist` without the desktop managed-preferences reader path is refused.
- [ ] Targeted unit suite passes (`npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/fleet/probeClaudeDesktopRuntime.spec.mjs`).
- [ ] Live verification against the real `18.35363.2` Claude Desktop archive proves `probeClaudeDesktopRuntime` returns `{available: true}` and `acquireClaudeDesktopUpdate` admits it cleanly (post-merge/install: Fleet's next acquisition cycle selects `18.35363.2` and a restarted Claude seat boots with `[updater] Auto-updates disabled by enterprise policy`).

## Out of Scope

- Exposing harness acquisition status/rejections over the Fleet wire or in the cockpit UI (tracked in sibling `#1531` point 7 tickets).
- Modifying `/Library/Managed Preferences/com.anthropic.claudefordesktop.plist` or `/Applications/Claude.app`.

## Related

- Parent epic: #1531
- Original Claude admission leaf: #1584
- Sibling minifier/refactor probe precedent: #1530

**Curated-label note:** `good first issue` / `help wanted` omitted because this is an active P1 regression freezing all Claude Desktop seats under owned epic `#1531`.
**Ownership:** `unowned-rationale: Filed from 2026-12-05 post-reboot recovery triage; ready for immediate pickup once operator confirms execution order.`

Live latest-open + closed sweep: checked latest 20 open (backlog 145 open, red band — folded under existing epic #1531) + open and closed search (`claude OR harness OR probe OR acquisition`, `probeClaudeDesktopRuntime OR claude-desktop OR harnessGeneration`) at 2026-12-05T13:25Z; no equivalent open ticket found.
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T13:25Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` (`"probeClaudeDesktopRuntime claude-desktop app-contract-marker-missing harness acquisition"`, `"Claude Desktop stuck old version updates rejected silent cockpit visibility"`), 10 results each, no prior decision found for the `6.28899.2+` refactor.
Own-assignment sweep: 4 open in Brain (`#2092`, `#2080`, `#1230`, `#26`), body of `#1230` read, none overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` run; owning folder `ai/services/fleet` (173 files; sibling `manageCodexDesktopRuntime.mjs`).

Origin Session ID: bd2ab169-37ce-4af6-8459-9fa8e9aa30cc
Retrieval Hint: "probeClaudeDesktopRuntime app-contract-marker-missing Managed Preferences dh().plist 18.35363.2"

## Timeline

- 2026-12-05T13:39:10Z @neo-gemini-julia cross-referenced by PR #2105
- 2026-12-05T19:16:48Z @neo-opus-ada cross-referenced by #1531

