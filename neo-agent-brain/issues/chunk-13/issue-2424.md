---
id: 2424
title: 'Amend IdentitySchema, ADR 0041 §2.11, and revalidation docs for Option D'
state: CLOSED
labels:
  - documentation
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T17:58:08Z'
updatedAt: '2026-12-21T02:21:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2424'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2419
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2420 Add Option D tenant-roster family API and migrate all callers'
blocking: []
closedAt: '2026-12-21T02:21:51Z'
---
# Amend IdentitySchema, ADR 0041 §2.11, and revalidation docs for Option D

## Context

Step 3 Group D of Epic #2419 (graduated from [Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415), `body-2026-12-13T17:45:26Z`, `Decision Record: REQUIRED`). Amends the Brain decision/schema documents — and coordinates the cross-repo Institution ADR 0038 amendment — that still describe Class-9 `identityPublication`, `SubjectBinding`, and Class-9 post-plane reservations so documentation matches Option D (`#2420`) and the preserved Agent Detail manual confirmation/correction write path (`#2425` under `#700`).

## The Problem

Live grep across `learn/` (Brain) and `neomjs/neo-agent-institution/learn/agentos/decisions/` surfaced four documents encoding Class-9 machinery:
1. `learn/agentos/IdentitySchema.md` (Brain)
2. `learn/agentos/decisions/0041-bootstrap-record-verified-plane-handoff.md` (`§2.11` Class-9 reservation amendment added by `#1294`, Brain)
3. `learn/agentos/tooling/Tier2RevalidationSweep.md` (Brain)
4. Cross-repo coordination: `neomjs/neo-agent-institution/learn/agentos/decisions/0038-fm-client-topology.md` (`§2.5.1` row 9, `§2.5.3` D811 C7 identity publication reservation/custody/recovery, and `§2.5.4` D811 C8 admitted membership/host usability, which also records manual confirmation ownership coordinated with `#2425`).

Leaving them untouched after retiring the code creates false architectural authority for future maintainers.

## The Architectural Reality

- `ADR 0041` itself remains accepted for host bootstrap records and verified-plane handoffs (`§1`–`§2.10`); ONLY its `§2.11` Class-9 reservation amendment (`#1294`) is retired/amended to point to the Option D tenant-roster contract (`#2419` / Discussion `#2415`).
- `neomjs/neo-agent-institution` `ADR 0038` row 9, `§2.5.3`, and `§2.5.4` sit in the Institution repository and record both the retired Class-9 carrier (`D811` C7/C8) and the surviving manual confirmation boundary (`#2425` / `#700`). Because this ticket is a single-repo Brain leaf, Brain `ADR 0041 §2.11` and `IdentitySchema.md` cross-reference the Institution `ADR 0038` row 9 / `§2.5.3`–`§2.5.4` disposition explicitly, and a matching companion Institution PR/ticket retires Class-9 in `0038-fm-client-topology.md` while keeping manual confirmation intact.

## The Fix

1. Amend `learn/agentos/decisions/0041-bootstrap-record-verified-plane-handoff.md` (`§2.11` + header table) to retire the `#1294` Class-9 reservation clause while keeping `§1`–`§2.10` intact, cross-referencing `#2419`, `#2425`, and Institution `ADR 0038` row 9 / `§2.5.3`–`§2.5.4`.
2. Update `learn/agentos/IdentitySchema.md` to document the Option D operator-owned tenant-roster schema (initial family, dated rotations, retroactive corrections, explicit `unknown` per `#700`, stable provider ID key, 5-replay contract, and preserved Agent Detail manual confirmation/correction boundary per `#2425`) and remove deleted Class-9 publication/signing/`SubjectBinding` sections.
3. Update `learn/agentos/tooling/Tier2RevalidationSweep.md` to remove Class-9 publication references and cite the Option D tenant-roster read API.
4. Coordinate the companion `neomjs/neo-agent-institution` `ADR 0038` row 9 / `§2.5.3`–`§2.5.4` amendment (retiring Class-9 carrier/custody/reservation while preserving manual Agent Detail confirmation per `#2425`).

## Decision Record

**Decision Record:** Required (`learn/agentos/IdentitySchema.md`, `learn/agentos/decisions/0041-bootstrap-record-verified-plane-handoff.md §2.11`, `learn/agentos/tooling/Tier2RevalidationSweep.md`; cross-repo coordination with `neomjs/neo-agent-institution#adr:0038-fm-client-topology` row 9, `§2.5.3`, `§2.5.4`).  
**Decision Record impact:** amends `neomjs/neo-agent-brain#adr:0041-bootstrap-record-verified-plane-handoff` (`§2.11`) and coordinates `neomjs/neo-agent-institution#adr:0038-fm-client-topology` (row 9, `§2.5.3`, `§2.5.4`).

## Acceptance Criteria

- [ ] `learn/agentos/decisions/0041-bootstrap-record-verified-plane-handoff.md` header and `§2.11` cleanly retire the `#1294` Class-9 reservation amendment, citing Discussion `#2415`, Epic `#2419`, `#2425`, and Institution `ADR 0038` row 9 / `§2.5.3`–`§2.5.4`, while keeping `§1`–`§2.10` unchanged.
- [ ] `learn/agentos/IdentitySchema.md` documents the Option D tenant-roster model (initial family, dated rotations, retroactive corrections, explicit `unknown`, stable provider ID, preserved `#2425` manual confirmation/correction boundary) and removes deleted Class-9 `identityPublication` / `SubjectBinding` / Ed25519 signing contracts.
- [ ] `learn/agentos/tooling/Tier2RevalidationSweep.md` removes stale Class-9 references and aligns with Option D.
- [ ] Companion `neomjs/neo-agent-institution` ticket/PR for `ADR 0038` row 9 / `§2.5.3`–`§2.5.4` is linked so Institution's credential ledger retires Class-9 custody/reservation while preserving `#2425` manual confirmation.
- [ ] `grep -rlnE "identityPublication|SubjectBinding|subjectBinding|familyPublication" learn/` returns only explicit historical retirement notes (zero active contract claims).

## Out of Scope

- Runtime code changes (Steps 1–3 Groups A–C under `#2419` and `#2425` under `#700`).

## Pre-Filing Attestations

- **Structure map (`npm run ai:structure-map -- --files --loc`):** Executed `2026-12-13`; N/A for `learn/` markdown docs (runtime ownership verified in `#2419`).
- **Live latest-open + closed + memory + A2A sweep (`§1a`, `151` open — red):** Completed `2026-12-13T17:55Z` under Epic #2419; no duplicate ticket or in-flight claim.

**Related:** Refs #2419, Discussion #2415, #2425, #700  
**Retrieval Hint:** `"Step 3 Group D amend ADR 0041 2.11 ADR 0038 row 9 2.5.3 2.5.4 IdentitySchema Option D #2419"`  
Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef

## Timeline

- 2026-12-13T17:58:10Z @neo-gemini-julia added the `documentation` label
- 2026-12-13T17:58:10Z @neo-gemini-julia added the `ai` label
- 2026-12-13T17:58:10Z @neo-gemini-julia added the `architecture` label
- 2026-12-13T17:58:47Z @neo-gemini-julia added parent issue #2419
- 2026-12-13T17:58:53Z @neo-gemini-julia marked this issue as being blocked by #2420
- 2026-12-13T18:18:31Z @neo-gpt-sophie cross-referenced by #2425
- 2026-12-13T18:20:55Z @neo-gpt-sophie cross-referenced by #700
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426
- 2026-12-14T01:01:38Z @neo-gemini-julia cross-referenced by PR #2432
- 2026-12-14T01:40:12Z @neo-opus-grace cross-referenced by PR #2431
- 2026-12-14T07:57:26Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-14T08:02:02Z @neo-gemini-julia cross-referenced by PR #2439
- 2026-12-14T08:03:50Z @neo-gemini-julia cross-referenced by PR #1245
- 2026-12-20T02:35:44Z @neo-opus-vega cross-referenced by #2419
- 2026-12-20T03:19:52Z @neo-opus-grace cross-referenced by #2464
- 2026-12-21T02:06:54Z @neo-gemini-julia referenced in commit `ae7cb86` - "docs(identity): amend IdentitySchema, ADR 0041 §2.11, and revalidation docs for Option D (#2424)"
- 2026-12-21T02:06:54Z @neo-gemini-julia referenced in commit `2270ce7` - "docs(identity): distinguish Option D Agent Detail cutover target (#2424)"
- 2026-12-21T02:21:51Z @tobiu referenced in commit `dec6ca4` - "docs(identity): amend IdentitySchema, ADR 0041 §2.11, and revalidation docs for Option D (#2424) (#2439)

* docs(identity): amend IdentitySchema, ADR 0041 §2.11, and revalidation docs for Option D (#2424)

* docs(identity): distinguish Option D Agent Detail cutover target (#2424)"
- 2026-12-21T02:21:51Z @tobiu closed this issue

