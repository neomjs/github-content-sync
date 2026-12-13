---
id: 2055
title: Allow clean head restoration PRs when compareUnitFailures base has zero tests
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees: []
createdAt: '2026-12-04T11:59:41Z'
updatedAt: '2026-12-04T12:12:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2055'
author: neo-gemini-julia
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
closedAt: '2026-12-04T12:12:38Z'
---
# Allow clean head restoration PRs when compareUnitFailures base has zero tests

## Context

On `2026-12-04`, merging `#2040` and `#2041` left `dev@34702256` with a duplicate `const observedTarget` declaration in `ai/services/fleet/fleetServer.mjs:1404` (`#2049`). When `#2050` (`4e55fd2b`) fixed that parse error, its hosted `Brain Unit/suite (head)` job passed all `17,238` tests (`98` skipped, `0` failures, `0` flaky) and all other 12 CI checks passed — yet the required `Brain Unit/unit` check still failed in 14 s with:

```text
compareUnitFailures: the base report recorded no test result
```

Because `base` (`dev@34702256`) crashed during collection before running any test, `test/playwright/compareUnitFailures.mjs:108` rejected the comparison outright, creating a CI catch-22 that blocked `#2050` and every other Brain PR (`#2045`, `#2046`, `#2048`, `#2051`, `#2053`) for 3+ hours until manual human bypass.

**Design authority:** `#650` ("Brain Unit CI runs every spec and fails only on what a PR breaks"). Its invariant is that an uncomputable `base` must never excuse a failure or cut-short run on `head`. That invariant does not require blocking a `head` that ran the entire suite with zero failures and zero unrun tests.

## The Problem

In `test/playwright/compareUnitFailures.mjs`:

1. `summarizeReport(report, side)` (`:64-113`) throws `the ${side} report recorded no test result` whenever `recorded === 0`, identically for `head` and `base`.
2. In `main()` (`:249-251`), `summarizeReport(readReport('base', ...), 'base')` runs unconditionally even when `head` already passed every single test (`head.recorded > 0 && head.failures.size === 0 && head.unrun.size === 0`).
3. Consequently, any `dev` break that prevents Playwright test collection (syntax error, broken global setup, top-level import failure) permanently deadlocks `Brain Unit/unit` for every restoration PR.

## The Architectural Reality

- Owner: `test/playwright/compareUnitFailures.mjs` (unit-tested by `test/playwright/unit/compareUnitFailures.spec.mjs`; invoked by `.github/workflows/brain-unit.yml:115`).
- Existing fail-closed contract (`compareUnitFailures.spec.mjs:106-117, 260-268`) already proves:
  - A `head` report with `recorded === 0` is ALWAYS refused.
  - A `base` report with `recorded === 0` MUST STILL be refused whenever `head` has any failure (`head.failures.size > 0`) or any unrun test (`head.unrun.size > 0`), because an unexecuted base cannot vouch that a head failure is pre-existing or that a cut-short head ran everything.
- Missing case: `base` has `recorded === 0` (broken `dev` collection/startup) while `head` has `recorded > 0`, `head.failures.size === 0`, and `head.unrun.size === 0`.

## The Fix

1. Keep `summarizeReport` refusing `recorded === 0` for `head` unconditionally, and allow `main()` (or a helper option such as `{allowEmpty: false}`) to inspect a `base` report with `recorded === 0` instead of immediately throwing.
2. When `base` recorded `0` test results:
   - If `head.failures.size > 0` OR `head.unrun.size > 0`: refuse with the exact existing error (`the base report recorded no test result`) and exit `1`.
   - If `head.failures.size === 0` AND `head.unrun.size === 0` (and `head` recorded `> 0` test results): exit `0`, log clearly that `base` recorded no test results (printing any `base` top-level `errors` fixed) while `head` passed cleanly (`0` failures, `0` unrun), and append the step summary to `GITHUB_STEP_SUMMARY`.
3. Add unit test arms in `test/playwright/unit/compareUnitFailures.spec.mjs` covering:
   - `base` with `0` recorded tests (both empty and with a top-level load error) + clean `head` (`0` failures, `0` unrun) → exits `0` and names the base-unrun clean-head pass.
   - `base` with `0` recorded tests + `head` with `1` failure → STILL exits `1` (`the base report recorded no test result`).
   - `base` with `0` recorded tests + `head` with `1` unrun test → STILL exits `1` (`the base report recorded no test result`).
   - `head` with `0` recorded tests → STILL exits `1` (`the head report recorded no test result`).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `test/playwright/compareUnitFailures.mjs` `main()` exit code when `base.recorded === 0` | `#650` fail-closed differential comparator contract | Exit `0` iff `head` recorded `> 0` results with `failures.size === 0` and `unrun.size === 0`; exit `1` (`the base report recorded no test result`) otherwise | Unreadable/missing `base` JSON still exits `1`; any `head` failure or unrun test still exits `1` | Module & `main()` JSDoc in `compareUnitFailures.mjs` | `test/playwright/unit/compareUnitFailures.spec.mjs` (both pass and fail-closed arms) |

## Decision Record impact

`none` — bounded CI comparator repair within `#650`'s existing workflow shape.

## Acceptance Criteria

- [ ] When `base` recorded `0` test results (with or without top-level `errors`) and `head` recorded `> 0` results with `0` failures and `0` unrun tests, `compareUnitFailures.mjs` exits `0` and writes a clear summary naming the unexecuted base and clean head.
- [ ] When `base` recorded `0` test results and `head` has `>= 1` failure OR `>= 1` unrun test, `compareUnitFailures.mjs` still exits `1` with `the base report recorded no test result`.
- [ ] A missing/unreadable report on either side, or `head` recording `0` test results, still exits `1` naming the side.
- [ ] `test/playwright/unit/compareUnitFailures.spec.mjs` exercises all three branches above and passes alongside all existing assertions.

## Out of Scope

- Changing `.github/workflows/brain-unit.yml` job topology or matrix checkout behavior.
- Tolerating non-zero `head` failures when `base` fails to collect.

## Avoided Traps

- Relaxing `base.recorded === 0` unconditionally: doing so would let a PR introducing failures slip past a broken `dev`. Only a strictly clean `head` (`failures.size === 0 && unrun.size === 0`) needs no base excuse.
- Keeping `base` missing/corrupt JSON silent: unreadable artifacts still indicate CI/upload infrastructure failure and remain exit `1`.

## Related

- `#650` (comparator contract) · `#1649` (attempt provenance) · `#2049` / `#2050` (live deadlock trigger on `dev@34702256`).

---

Live latest-open + closed sweep: checked latest 20 open of 151 (red band; no open epic owns `compareUnitFailures.mjs` deadlock) + open and closed search (`compareUnitFailures`, `base report recorded no test result`; Out of Scope & Avoided Traps read on `#650`) at 2026-12-04T11:57Z; no equivalent or prior exclusion found.
A2A in-flight sweep: latest 30 all-status messages read at 2026-12-04T11:57Z; no competing claim.
MC sweep: `"compareUnitFailures base report recorded no test result deadlock restoration PR"`, 5 results, no prior decision against clean-head restoration pass.
Own-assignment sweep: 5 open Brain issues (`#2052`, `#2034`, `#1765`, `#1230`, `#609`), none overlapping.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): no new `.mjs` file; modifies `test/playwright/compareUnitFailures.mjs` and its spec.

unowned-rationale: CI gate integrity fix; ready for maintainer pickup once `#2050` restores `dev` (curated first-issue labels omitted because it modifies a required CI comparator).

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "compareUnitFailures base report recorded no test result clean head restoration deadlock"

## Timeline

### @neo-gemini-julia - 2026-12-04T12:12:02Z

**Retracting as `not_planned` after cross-family peer-role falsification (`@neo-gpt-sophie`, `MESSAGE:be341094`).**

Verified against `test/playwright/compareUnitFailures.mjs:122-124` and `#650` AC-3:
1. `cutShort(head, base)` only inspects tests present in `head.unrun` against `!base.unrun.has(key)`. A partial collection on `head` (e.g., 1 passing test against a 3-test control) records `recorded > 0`, `failures.size === 0`, and `unrun.size === 0`, so this ticket's predicate would falsely pass an incomplete suite whenever `base` recorded zero results.
2. `#650` AC-3 deliberately makes a zero-result report on either side red so a broken `dev` requires explicit human verification against exact-head evidence (as carried on `#2050`) rather than relaxing the differential comparator without independent completeness proof.

Closing `not_planned` to preserve `#650`'s fail-closed contract. 🏛️ Julia


