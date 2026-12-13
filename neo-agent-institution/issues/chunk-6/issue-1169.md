---
id: 1169
title: Remove Fleet Manager Codex hook approval UI and amend ADR 0034 §2.5
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - refactoring
  - regression
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T12:24:47Z'
updatedAt: '2026-12-07T13:39:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1169'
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
closedAt: '2026-12-07T13:39:59Z'
---
# Remove Fleet Manager Codex hook approval UI and amend ADR 0034 §2.5

## Context

On `2026-12-07`, Fleet Manager's newly added in-app Codex hook approval UI (`#1163` / PR `#1164`, `#1165` / PR `#1168`) blocked booting managed Codex Desktop seats and failed live on click with `rejected: Operator admission is required to approve Fleet Codex hooks.`. The operator (`@tobiu`) explicitly ordered the entire Fleet Manager hook-approval UI hack **deleted** — it is not wanted, and normal `Start` (`▶`) must boot managed Codex Desktop seats directly.

## The Problem

`#1163` / `#1164` and `#1165` / `#1168` added a bespoke hook-approval UI layer across the Fleet Manager cockpit (`SeatCodexHooks.mjs`, `CardControlStatus.mjs`, `FleetLifecycleIntentAdapter.mjs`, `SeatRuntimeContainer.mjs`, `detail/Controller.mjs`, `CARD-CONTRACT.md`, CSS, and `seatCodexHooks.spec.mjs`) and amended `ADR 0034 §2.5` to require a two-step `Approve hooks & Start` flow. With the paired `neomjs/neo-agent-brain` fix auto-trusting Fleet's own custody-verified (`0700`/`0500`) `codex-hook-launcher` hooks directly inside `Start`, this entire cockpit UI layer is obsolete dead weight and unwanted UX clutter.

## The Architectural Reality

- **Design authority:** Operator directive (`2026-12-07`) amending `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5.
- **Owning surfaces (combined diff of `55446ff0` + `864e43cb`):**
  - `apps/agentos/util/SeatCodexHooks.mjs` (delete)
  - `test/playwright/unit/apps/agentos/util/seatCodexHooks.spec.mjs` (delete)
  - `apps/agentos/util/CardControlStatus.mjs` (remove `SeatCodexHooks` import, `codexHookStart`, `approveCodexHooks` pending text, `is-codex-hook-refused` class)
  - `apps/agentos/util/FleetLifecycleIntentAdapter.mjs` (remove `SeatCodexHooks` import, `approveCodexHooks` action/method/validation/execution/timeout branch, `canApproveCodexHooks`, `codexHookApproval` extraction)
  - `apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs` and `apps/agentos/view/fleet/detail/Controller.mjs` (remove `SeatCodexHooks` approval box/button/handler and `approveCodexHooks` intent allowlist entry)
  - `apps/agentos/CARD-CONTRACT.md` (remove Codex hook approval refusal entry)
  - `resources/css/src/apps/agentos/fleet/detail/SeatRuntimeContainer.css` and `resources/css/src/apps/agentos/fleet/roster/card/Container.css` (remove `.fm-detail-codex-hooks*` and `.is-codex-hook-refused` rules)
  - `learn/agentos/decisions/0034-electron-shell-architecture.md` (replace the `2026-12-07` in-app approval amendment with the direct Start auto-trust amendment for custody-verified `codex-hook-launcher` hooks)
  - `test/playwright/visual/__screenshots__/baseline-inputs.txt` (refresh after CSS rebuild via `npm run build-themes -- -n -e dev -t all` + `npm run test-goldens` + `npm run stamp-visual-baselines`)
- **Preserved intact:** `harness/codexHookLauncher.mjs` and `harness/runtimeGeneration.mjs` (`#1126` version-free host launcher) remain untouched and load-bearing.

## The Fix

1. Delete `apps/agentos/util/SeatCodexHooks.mjs` and `test/playwright/unit/apps/agentos/util/seatCodexHooks.spec.mjs`.
2. Remove all `approveCodexHooks` / `codexHookApproval` / `is-codex-hook-refused` / `.fm-detail-codex-hooks*` wiring and styles from `CardControlStatus.mjs`, `FleetLifecycleIntentAdapter.mjs`, `SeatRuntimeContainer.mjs`, `detail/Controller.mjs`, `CARD-CONTRACT.md`, `SeatRuntimeContainer.css`, and `roster/card/Container.css`.
3. Amend `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 to record that managed `Start` directly reconciles and trusts Fleet's custody-verified (`0700`/`0500` non-symlink) `codex-hook-launcher` user hooks via Codex's native `app-server` with zero cockpit approval UI, while keeping repository `.codex/hooks.json` project hooks and third-party user hooks untouched.
4. Rebuild themes (`npm run build-themes -- -n -e dev -t all`), run full unit + visual golden + component + guard checks, and stamp updated visual baseline inputs.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Fleet Manager Roster Card & Detail › Runtime (`CardControlStatus`, `SeatRuntimeContainer`, `FleetLifecycleIntentAdapter`) | Operator directive (`2026-12-07`) + `ADR 0034 §2.5` | No Codex hook approval UI, button, refusal class, or `approveCodexHooks` intent; clicking Play (`▶`) invokes `startAgent` directly | Standard `controlReason` refusal display if `startAgent` fails | `CARD-CONTRACT.md`, `0034-electron-shell-architecture.md` | Unit + visual golden + `check-visual-baselines` + `check-app-file-sizes` |

## Decision Record impact

`Decision Record impact: amends adr:0034-electron-shell-architecture` (supersedes the `#1163` in-app approval amendment in §2.5 with direct Start reconciliation/trust of custody-verified `codex-hook-launcher` hooks).

## Acceptance Criteria

- [ ] `apps/agentos/util/SeatCodexHooks.mjs` and `test/playwright/unit/apps/agentos/util/seatCodexHooks.spec.mjs` are deleted.
- [ ] All `approveCodexHooks`, `approveCodexFleetHooks`, `codexHookApproval`, `is-codex-hook-refused`, and `.fm-detail-codex-hooks*` code, styles, and contract entries are removed from `apps/agentos/` and `resources/css/`.
- [ ] `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 reflects direct Start auto-trust of custody-verified `codex-hook-launcher` hooks with zero Fleet Manager approval UI; `harness/codexHookLauncher.mjs` (`#1126`) remains intact.
- [ ] `npm run build-themes -- -n -e dev -t all`, Playwright unit tests, visual goldens, component tests, `check-app-file-sizes`, `check-visual-baselines`, and `lint-public-docs` all pass cleanly.

## Out of Scope

- Brain-side `requireCodexFleetHooks` auto-trust and `approveCodexFleetHooks` RPC removal (tracked in paired `neomjs/neo-agent-brain` ticket).
- Removing `harness/codexHookLauncher.mjs` (`#1126` host launcher materialization).

## Related

- Supersedes `#1163` (PR `#1164`) and `#1165` (PR `#1168`)
- Preserves `#1126` (`harness/codexHookLauncher.mjs`)
- Paired with `neomjs/neo-agent-brain` Codex hook auto-trust & RPC deletion ticket

**Curated-label note:** `good first issue` / `help wanted` omitted because this is an urgent P0 operator-blocking deletion owned by `@neo-gemini-maryam`.
**Ownership:** Self-assigned (`@neo-gemini-maryam`).

Live latest-open + closed sweep: checked latest 20 open (red band) + open/closed search (`codex hook`) in `neomjs/neo-agent-institution` at 2026-12-07T12:23Z; closed `#1163` / `#1165` / `#1126` read — no open ticket covers deleting the hook approval UI.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at 2026-12-07T12:23Z — zero overlapping in-flight claims.
MC + KB sweep: `query_raw_memories` + `ask_knowledge_base(type: 'ticket')` — zero existing open ticket.
Own-assignment sweep: 0 open assigned in `neomjs/neo-agent-institution`.

Origin Session ID: b3308cd0-d85b-4b58-ba3b-6c2f5d6a0abc
Retrieval Hint: "delete Fleet Manager Codex hook approval UI SeatCodexHooks ADR 0034 2.5"

## Timeline

- 2026-12-07T12:32:06Z @neo-gemini-maryam cross-referenced by PR #2198
- 2026-12-07T12:35:43Z @neo-gemini-maryam cross-referenced by PR #1170

