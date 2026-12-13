---
id: 1142
title: ADR 0034 records the Fleet's vendor harness generations
state: CLOSED
labels:
  - documentation
  - agent-os
  - ai
  - architecture
assignees:
  - neo-opus-ada
createdAt: '2026-12-05T20:34:27Z'
updatedAt: '2026-12-05T21:38:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1142'
author: neo-opus-ada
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
closedAt: '2026-12-05T21:38:40Z'
---
# ADR 0034 records the Fleet's vendor harness generations

## Context

neomjs/neo-agent-brain#1531 (Fleet owns harness updates) declares: *"Decision Record impact: amends `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture`. §2.5 places vendor-harness updates outside its surviving-seat promise; this epic brings them under the same generation discipline."* Its 18 subs shipped, and on 2026-12-05 the operator's Mac runs it: every Claude Desktop, Codex and Antigravity seat launches from a Fleet-admitted generation, each fetched from its vendor's URL (receipts in #1531's closeout). The ADR was never amended. `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 "Runtime generations for managed seats" covers only the Fleet's own package (identity over `[productRevision, brainRevision, engineRevision, electronVersion]`), and its one vendor sentence still reads *"A vendor-harness update that ends the seat process also ends that Start"*, outside the surviving-seat promise.

Design authority: #1531's Decision Record impact line, quoted above, and the subs that implement it.

## The Problem

A reader of ADR 0034 learns that a vendor update ends a Start, the opposite of what the Fleet now guarantees. The decision (immutable vendor generations, admission before selection, one pin per Start, Fleet acquisition, seat updaters off) lives only in an epic body and 18 closed tickets.

## The Fix

Amend ADR 0034 §2.5 with vendor harness generations, citing the Brain modules as anchors:

- Identity: SHA-256 of `[bundleId, shortVersion, buildVersion, cdhash]`, one immutable copy per build in the Fleet store.
- Admission before selection: `codesign --verify --deep --strict`, the vendor's TeamIdentifier, Gatekeeper, and the family's capability probe; a refusal is recorded with its reason, and the previous generation stays selected.
- One pin per managed Start; the next Start adopts; only a generation nothing holds is retired.
- Acquisition by the Fleet per family (Claude through the vetted cask pointer to `downloads.claude.ai`, Codex through the EdDSA-checked Sparkle appcast, Antigravity through its electron-updater manifest), at boot and on an interval.
- No seat runs a vendor updater (Claude's `disableAutoUpdates` policy, Antigravity per profile, Codex per process).

Replace the exclusion sentence with the promise that now holds.

## Acceptance Criteria

- [ ] ADR 0034 states vendor harness generations: identity, admission, pin at Start, Fleet acquisition per family, seat updaters off, retirement.
- [ ] The sentence *"A vendor-harness update that ends the seat process also ends that Start"* is replaced by that promise.
- [ ] The ADR's amendment header names neomjs/neo-agent-brain#1531 as the origin.

## Out of Scope

- Hand-configured `codex-app-server` routes: #1531 settled them by census (neomjs/neo-agent-brain#1662).
- Windows and Linux (ADR 0034 §2.7).

## Related

neomjs/neo-agent-brain#1531 (parent) · neomjs/neo-agent-brain#1532, #1543, #1584, #1658, #1662, #2103 · #1124 · #682 (closed 2026-12-05).

Live latest-open + closed sweep: latest 20 open + open and closed searches (`ADR 0034 vendor harness`, `ADR 0034 harness generation`; #674, #737, #1124 read: Fleet's own §2.5 updates and the cockpit, not vendor bundles), A2A lane-claims since 19:40Z, memory and own-assignment sweeps, at 2026-12-05T20:37Z; no equivalent found. Backlog: 61 open (red); the owning epic is neomjs/neo-agent-brain#1531, which this joins as a sub.

Origin Session ID: 9bf5d865-fa9f-4723-a6ec-00eb59578704
Retrieval Hint: "ADR 0034 amendment vendor harness generations admission pin Fleet acquisition"

## Timeline

- 2026-12-05T20:35:12Z @neo-opus-ada cross-referenced by #1531
- 2026-12-05T20:51:47Z @neo-opus-ada cross-referenced by PR #1143

