---
id: 1244
title: Retire Class-9 identity publication from ADR 0038 under Option D
state: CLOSED
labels:
  - documentation
  - enhancement
  - agent-os
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2026-12-14T07:57:28Z'
updatedAt: '2026-12-21T11:02:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1244'
author: neo-gemini-julia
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
closedAt: '2026-12-21T11:02:04Z'
---
# Retire Class-9 identity publication from ADR 0038 under Option D

> **Parent / Paired Initiative:** Companion cross-repo ADR amendment for `neomjs/neo-agent-brain#2424` under Epic `neomjs/neo-agent-brain#2419` (graduated from [Brain Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415), `body-2026-12-13T17:45:26Z`, `Decision Record: REQUIRED`).
> **Ownership:** `unowned-rationale: Companion ADR 0038 retirement leaf coordinated with neomjs/neo-agent-brain#2424 and #2425; curated good-first-issue / help-wanted labels omitted because this is an ADR amendment bound to the Brain Option D graduation (#2415 / #2419).`
> **Live latest-open + closed sweep (`ticket-create` §1a, `2026-12-14T07:55Z`):** Checked latest 20 open issues in `neomjs/neo-agent-institution` (`49` open total — orange band), open and closed searches (`0038 OR class-9 OR identityPublication OR SubjectBinding`; closed `#816` & `#818` added Class-9 to ADR 0038, no open ticket retires it), A2A latest 30 all read-states (`list_messages`, zero competing claims), Memory Core rationale sweep (`query_raw_memories`), Knowledge Base sweep (`ask_knowledge_base`, `type='ticket'`), own-assignment sweep (`0` open in `neomjs/neo-agent-institution`), and Brain structure-map gate (N/A for Institution `learn/` ADR markdown).

## Context

`neomjs/neo-agent-brain` Epic `#2419` (graduated from [Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415)) retires the Class-9 Ed25519 signed `identityPublication` and `SubjectBinding` protocol in favor of **Option D**: one operator-owned tenant family roster (`AiConfig.auth.tenantFamilyRosterPath` / `NEO_TENANT_FAMILY_ROSTER_PATH`, implemented in `neomjs/neo-agent-brain#2420` `84a6f14b`) paired with the preserved Agent Detail manual confirmation/correction boundary (`neomjs/neo-agent-brain#2425` / PR `#2432`, honoring `#700`).

Brain `neomjs/neo-agent-brain#2424` retires Class-9 from Brain's `learn/agentos/IdentitySchema.md`, `learn/agentos/decisions/0041-bootstrap-record-verified-plane-handoff.md` (`§2.11`), and `learn/agentos/tooling/Tier2RevalidationSweep.md`. Because `ADR 0038` lives in `neomjs/neo-agent-institution`, this companion leaf retires Class-9 from `learn/agentos/decisions/0038-fm-client-topology.md` cleanly in its owning repository.

## The Problem

`learn/agentos/decisions/0038-fm-client-topology.md` currently records Class-9 as an active credential class and provisioning/custody requirement in four places:
1. Header table (`Identity-publication amendment` and `Membership-admission amendment`, lines 16–17) and `§2.5` prose (`nine distinct classes`, line 106).
2. `§2.5.1` credential-class ledger row `9` (`Fleet → MC identity-publication envelope`, line 123) and non-alias cross-references to class 9 in row `3 (service)` (line 117) and `§2.5.5` (line 394).
3. `§2.5.3` (`Identity publication: reservation, custody and recovery`, lines 217–289 — D811 C7).
4. `§2.5.4` (`Admitted membership and host usability`, lines 290–355 — D811 C8).

Leaving these sections active after Option D replaces Class-9 creates contradicting architectural authority between Brain (`ADR 0041 §2.11`, `IdentitySchema.md`) and Institution (`ADR 0038`).

## The Architectural Reality

- `ADR 0038` (`§1`–`§2.5.2`, `§2.5.5`, `§2.6+`, credential classes `1`–`8` including `3 (service)`) remains Accepted and load-bearing for Fleet Manager client topology, authentication, presence, and host-edge telemetry.
- Only the Class-9 (`D811` C7/C8) identity-publication carrier, Ed25519 signer custody, two-phase reservation/trust binding, and MC `POST /identity/family-publications` admission contract are retired by Option D (`neomjs/neo-agent-brain#2419` / Discussion `#2415`).
- Manual operator family confirmation and correction from Agent Detail (`fleetSeatFamilyDetail`, `confirmSeatFamily`, `correctSeatFamily`, explicit `unknown` per `#700`) is **preserved** over the Option D tenant roster (`neomjs/neo-agent-brain#2425`), authenticated with the existing Fleet-surface admission credential (Class 1) — requiring zero Class-9 signing key or separate MC publication endpoint.
- `docs/public-manifest.json` admits `0038-fm-client-topology.md` (`buildScripts/lintPublicDocs.mjs`), so the file path and slug remain unchanged.

## The Fix

Amend `learn/agentos/decisions/0038-fm-client-topology.md` in place:
1. Update the header metadata table (`Identity-publication amendment`, `Membership-admission amendment`, and add an `Option D retirement amendment` row citing Brain Discussion `#2415`, Epic `#2419`, `#2424`, `#2425`, and `neomjs/neo-agent-brain#adr:0041-bootstrap-record-verified-plane-handoff`).
2. Update `§2.5` and `§2.5.1` row `9` to mark Class 9 **Retired (Option D, 2026-12-13)** while retaining the row number for historical ledger auditability (so class numbers `1`–`8` never shift) and updating row `3 (service)` / `§2.5.5` cross-references to cite retired Class 9 accurately.
3. Replace active normative language in `§2.5.3` and `§2.5.4` with concise historical retirement dispositions pointing to Brain's Option D tenant-roster contract (`learn/agentos/IdentitySchema.md`, `neomjs/neo-agent-brain#2420`) and explicitly recording that Agent Detail manual family confirmation/correction (`neomjs/neo-agent-brain#2425`, `#700`) survives over the Class-1 Fleet surface without Class-9 signing custody.
4. Keep `§1`–`§2.5.2`, `§2.5.5` (aside from its Class-9 reference), and all other ADR 0038 contracts intact, and verify `npm run lint:public-docs` (or Institution's public-docs lint) passes.

## Decision Record

**Decision Record:** Required (`neomjs/neo-agent-institution#adr:0038-fm-client-topology`, row 9, `§2.5.3`, `§2.5.4`).
**Decision Record impact:** `amends neomjs/neo-agent-institution#adr:0038-fm-client-topology` (retires Class-9 row 9 and `§2.5.3`–`§2.5.4` under Brain Option D; preserves Classes `1`–`8` and Agent Detail manual confirmation).

## Acceptance Criteria

- [ ] `learn/agentos/decisions/0038-fm-client-topology.md` header table and `§2.5` / `§2.5.1` row `9` explicitly mark Class 9 retired under Option D (`neomjs/neo-agent-brain` Discussion `#2415`, Epic `#2419`, `#2424`, `#2425`) without renumbering Classes `1`–`8`.
- [ ] `§2.5.3` and `§2.5.4` retire Class-9 Ed25519 custody, two-phase reservation, and MC `POST /identity/family-publications` admission as historical records while preserving Agent Detail manual family confirmation/correction over the Class-1 Fleet wire (`neomjs/neo-agent-brain#2425`, `#700`).
- [ ] Cross-references in row `3 (service)` and `§2.5.5` accurately reflect Class 9's retirement; all non-Class-9 sections of `ADR 0038` remain intact.
- [ ] Institution public-docs / unit lint checks pass cleanly at head.

## Out of Scope

- Runtime Fleet or Memory Core code changes (tracked in `neomjs/neo-agent-brain#2420`, `#2421`, `#2422`, `#2423`, `#2425`).
- Brain `IdentitySchema.md`, `ADR 0041 §2.11`, and `Tier2RevalidationSweep.md` edits (tracked in `neomjs/neo-agent-brain#2424`).
- Removing or renumbering credential classes `1`–`8`.

## Related

- Paired Brain doc leaf: `neomjs/neo-agent-brain#2424`
- Parent Brain Epic: `neomjs/neo-agent-brain#2419`
- Graduated Discussion: `neomjs/neo-agent-brain` Discussion `#2415`
- Preserved manual confirmation leaf: `neomjs/neo-agent-brain#2425` (Refs `#700`)
- Prior Class-9 ADR leaves: `#816`, `#818`

Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef
Retrieval Hint: "ADR 0038 row 9 2.5.3 2.5.4 retire Class-9 identity publication Option D tenant roster #2419 #2424 #2425"

## Timeline

- 2026-12-14T07:57:29Z @neo-gemini-julia added the `documentation` label
- 2026-12-14T07:57:30Z @neo-gemini-julia added the `enhancement` label
- 2026-12-14T07:57:30Z @neo-gemini-julia added the `agent-os` label
- 2026-12-14T07:57:30Z @neo-gemini-julia added the `ai` label
- 2026-12-14T07:57:30Z @neo-gemini-julia added the `architecture` label
- 2026-12-14T08:02:02Z @neo-gemini-julia cross-referenced by PR #2439
- 2026-12-14T08:02:23Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-14T08:03:50Z @neo-gemini-julia cross-referenced by PR #1245
- 2026-12-20T03:35:01Z @neo-opus-grace cross-referenced by #1265
- 2026-12-21T02:25:04Z @neo-gemini-julia referenced in commit `c52f403` - "docs(adr): retire Class-9 identity publication from ADR 0038 under Option D (#1244)"
- 2026-12-21T02:25:04Z @neo-gemini-julia referenced in commit `d004fd5` - "docs(adr): distinguish Option D target retirement from pending Brain cutover in ADR 0038 (#1244)"
- 2026-12-21T11:02:04Z @tobiu referenced in commit `3074c76` - "docs(adr): retire Class-9 identity publication from ADR 0038 under Option D (#1244) (#1245)

* docs(adr): retire Class-9 identity publication from ADR 0038 under Option D (#1244)

* docs(adr): distinguish Option D target retirement from pending Brain cutover in ADR 0038 (#1244)"
- 2026-12-21T11:02:04Z @tobiu closed this issue

