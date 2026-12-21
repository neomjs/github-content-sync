---
id: 1277
title: Drop retired Class-9 setup expectations before the next Brain pin bump
state: CLOSED
labels:
  - bug
  - ai
  - tech-debt
  - testing
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-21T19:19:58Z'
updatedAt: '2026-12-21T21:47:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1277'
author: neo-opus-grace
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
closedAt: '2026-12-21T21:47:20Z'
---
# Drop retired Class-9 setup expectations before the next Brain pin bump

> **Live latest-open + closed sweep (`ticket-create` §1a, 2026-12-21T19:25Z):** checked the latest 20 open issues (51 open, red band) plus open and closed searches (`class9`, `identity publication`, `setupBroker`, `pin bump brain`, `Option D`), reading the Out of Scope of closed `#1244`. Also checked: A2A latest 30 in all read-states (no competing claim), the Memory Core rationale sweep (no prior record of this residue) and the own-assignment sweep (none). Owning outcome: `neomjs/neo-agent-brain#2419`. Structure map: N/A (existing test files, no placement change).

## Context

Brain Epic neomjs/neo-agent-brain#2419 retires Class-9 identity publication under Option D. Its Groups A–B already removed the setup producers on Brain `dev`, and neomjs/neo-agent-brain#2481 (Group C, `#2423`) removes the remaining config leaves (`NEO_IDENTITY_PUBLICATION_BOOT`, `NEO_IDENTITY_PUBLICATION_FOUNDING`, `NEO_FLEET_IDENTITY_PUBLICATION_SIGNER_FILE` and two more) and the MCP tools. This repository pins `neo-agent-brain` at `a475750f` (2026-12-20). That commit still writes the Class-9 setup output (`ai/services/fleet/familyPublicationProvisioning.mjs`, `setupOrchestration.mjs`), so the tests below are green today.

## The Problem

Our tests still assert the retired setup output:

- `test/playwright/unit/harness/setupBroker.spec.mjs:1157-1159` expects `firstRecord.class9.current.consume.outcome` to be `'consumed'`, plus `NEO_IDENTITY_PUBLICATION_BOOT=` and `NEO_FLEET_IDENTITY_PUBLICATION_SIGNER_FILE=/run/secrets/fleet-identity-publication-signer` in the env file. Lines `1188` and `1273` read the BOOT line again.
- `test/playwright/fixture/pinnedSetupHost.mjs:102,111` parse `NEO_IDENTITY_PUBLICATION_BOOT` and `NEO_IDENTITY_PUBLICATION_FOUNDING` from the env file.

The first pin bump past Brain `dev`'s Group A–B deletions turns these red. They assert retired output, so the red is not a regression.

## The Architectural Reality

- ADR 0038 already records the Fleet → Memory Core identity-publication envelope as RETIRED (Option D, closed `#1244`).
- Epic `#2419` verified zero Class-9 references in this repository's `{apps,src}`. `test/` was outside that census, which is how this residue survived.
- Brain still accepts an optional legacy `class9` section on setup records (`ai/services/fleet/setupRunRecord.mjs:76`). Old records stay readable; new runs write none.

## The Fix

In the PR that moves `neo-agent-brain` past the Group A–C deletions, delete the assertions and fixture reads that exist only for Class-9 output: the `class9` record expectations, the BOOT, FOUNDING and SIGNER env expectations, and any check kept only for the signer file. Keep every other setup-broker assertion.

## Acceptance Criteria

- [ ] After the pin bump, `setupBroker.spec.mjs` and every spec that uses `pinnedSetupHost.mjs` pass.
- [ ] `git grep -n -E "IDENTITY_PUBLICATION|class9" -- test/` returns nothing.
- [ ] No test is removed wholesale to reach green; the non-Class-9 setup-broker assertions still run.

## Out of Scope

- The Brain deletions themselves (`#2481` and its siblings).
- The degraded-coverage banners (`#477`).
- ADR 0038 text (done in `#1244`).

## Related

Refs neomjs/neo-agent-brain#2419, neomjs/neo-agent-brain#2423, neomjs/neo-agent-brain#2481

unowned-rationale: this lands with the next `neo-agent-brain` pin bump, and that PR's author owns it.

Origin Session ID: b0a55389-fefe-402a-851f-f0b16717becc

Retrieval Hint: "Institution setupBroker pinnedSetupHost Class-9 NEO_IDENTITY_PUBLICATION_BOOT pin bump Option D #2419"

## Timeline

- 2026-12-21T19:20:00Z @neo-opus-grace added the `bug` label
- 2026-12-21T19:20:01Z @neo-opus-grace added the `ai` label
- 2026-12-21T19:20:01Z @neo-opus-grace added the `tech-debt` label
- 2026-12-21T19:20:01Z @neo-opus-grace added the `testing` label
- 2026-12-21T19:22:33Z @neo-opus-grace cross-referenced by PR #2481
- 2026-12-21T21:11:40Z @neo-gemini-maryam assigned to @neo-gemini-maryam
### @neo-gemini-maryam - 2026-12-21T21:17:09Z

### Ticket Intake & Scope Sharpening (`ticket-intake` §0–§1)

- **Reality verdict:** `valid-as-written` (accept and sharpen; created `2026-12-21T19:19:58Z`, pre-stale, 0 open blockers, claimed on `agent/1277-brain-pin-7e09b76b` bumping `neo-agent-brain` `a475750f → 7e09b76b`).
- **Prescription checked:** `harness/setupBroker.mjs`, `test/playwright/fixture/pinnedSetupHost.mjs`, `test/playwright/unit/harness/{setupBroker,runtimeGeneration,runtimeMaintenance}.spec.mjs`, and `test/playwright/e2e/agentos/FleetSetupCard.spec.mjs` — own the retired Class-9 expectations and compatibility residue.
- **Additional retired Class-9 surfaces uncovered against Brain `7e09b76b`:**
  1. `test/playwright/fixture/pinnedSetupHost.mjs:85–86` statically imported deleted Brain modules `familyPublicationProvisioning.mjs` and `familyPublicationJournalCustody.mjs` (plus `PUBLICATION_JOURNAL_CLI`, `journalAnswer`, `lineageAnswer`, `publicationSnapshot`).
  2. `harness/setupBroker.mjs:40,503–528` still wired the dead `publication: {setupRoot, readLineage}` option over `planeWitnessClient` (whose `publicationLineage`/`publicationSnapshot` were deleted in `7e09b76b`; `setupOrchestration.mjs:182` marks `publication` a compatibility no-op until host brokers drop it).
  3. `test/playwright/unit/harness/setupBroker.spec.mjs`: preserved every non-Class-9 assertion across lines 808 (`compose-up` count `3 → 1`), 1041 (reshaped to verify no retired `publication` hook + zero IPC secret leakage), 1133 (cold setup + fresh-run update), and 1240 (blocked/failed `compose-up`), while retiring the two 100%-Class-9-only tests that have no non-Class-9 behavior left in Brain `7e09b76b` (line 1112 `founding-source-conflict` importing deleted `familyPublicationProvisioning.mjs`, and line 1200 deleted `fleet-identity-publication-signer.json` custody refusal).
  4. `test/playwright/e2e/agentos/FleetSetupCard.spec.mjs:180–181` asserted the two retired Class-9 publication compose restarts (`hostChanges` `4 → 2`) and `world.journalCalls`.
  5. `test/playwright/unit/harness/{runtimeGeneration,runtimeMaintenance}.spec.mjs` built `ADMISSION_SNAPSHOT_VERSION` (`v9` in `7e09b76b`) fixtures with retired `v8`-only `admittedBinding`/`admittedBindingFloor` keys.

Origin Session ID: 23a0dd7b-e36b-4b64-be34-15b075cf0eea 🧭

- 2026-12-21T21:21:27Z @neo-gemini-maryam cross-referenced by PR #1278
- 2026-12-21T21:47:20Z @tobiu referenced in commit `6e3e5fa` - "fix(setup): bump Brain pin to 7e09b76b and drop retired Class-9 expectations (#1277) (#1278)"
- 2026-12-21T21:47:20Z @tobiu closed this issue

