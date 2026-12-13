---
id: 2034
title: Provision Fleet publication trust through resumable install and update
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-04T01:38:41Z'
updatedAt: '2026-12-04T21:41:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2034'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 1297
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[x] 1116 Wire publication lineage observer into setupBroker effect runs'
  - '[ ] 2042 Verify qualified family history on every reviewing seat before adoption'
closedAt: '2026-12-04T21:41:28Z'
---
# Provision Fleet publication trust through resumable install and update

## Context

The published contract is [Institution D811 C7/C8](https://github.com/neomjs/neo-agent-institution/discussions/811). This is a source milestone under #1297. The merged journal is #2028. Installed acceptance stays on [Institution #414](https://github.com/neomjs/neo-agent-institution/issues/414).

## The Problem

The source ancestors provide the Memory Core verifier and reservation/read contract. Existing setup effects can replace a current receipt, so that receipt alone cannot establish that an earlier generation was never dispatched.

## The Architectural Reality

The existing trusted first-run and ordinary-update owners control consent, secret staging, environment setup and Compose. ADR 0041 binds a plane reservation to the original host run. Current config placement follows ADR 0019.

## The Fix

Extend those existing owners with verifier-first, create-once class-9 generation custody and recoverable dispatch evidence. Resolve the original run from the consumed plane reservation. Derive and pair-check public trust, stage the owner-only Fleet mount, and complete only after the actual verifier consumes the intended generation.

## Contract Ledger

| Surface | Source of authority | Behavior and fallback | Evidence |
| --- | --- | --- | --- |
| Secure generation and verifier adoption | First-run/ordinary-update owners, original host-run custody, and Memory Core consumed lineage | Resumable verifier-first update; ambiguous custody refuses without a replacement generation. | Interruption matrix, file mode and owner composition fixtures. |

## Acceptance Criteria

- [ ] AC-1: A fresh install and first ordinary upgrade provision the verifier first, verify the exact reserved attempt, persist generation dispatch before mint, stage only the intended private/public custody locations, and verify consumed agreement in the same resumable update.
- [ ] AC-2: Recover the original host run after a new run ID and same-effect replacement. Preserve current/retired generation and dispatched evidence. Interruptions at reserve, mint, stage and consume either pair-check and resume or refuse without minting a replacement.
- [ ] AC-3: Wrong target/root/input, lost original record and missing or mismatched key fail closed with bounded status. Actual file modes and mount direction are tested. No extra operator credential question or host script is required.

## Out of Scope

Installed rollout is gated separately. This milestone uses fixture keys and leaves the publisher call paths and admitted census to their owners.

## Discussion Criteria Mapping

C7 create-once custody, original-run reservation and verifier-first update → parent AC-5, AC-6 and provisioning portions of AC-9.

Decision Record impact: none. This implements the accepted Institution ADR 0038 and Brain ADR 0041 contract. Config touches follow Brain ADR 0019.

Unowned rationale: A Brain maintainer can claim this leaf after checking the linked owner seams and active PRs. Sophie retains parent integration.

Duplicate sweep on 2026-12-04 covered the latest 25 open Brain issues, all-state publication search and the open #1297 PR queue. #2028 is the completed journal. #1296 and #1298 retain their source and host obligations. The parent and accepted D811 control the split.

Retrieval Hint: #1297, D811 publication follow-on, Provision Fleet publication trust through resumable install and update

## Timeline

- 2026-12-04T01:38:43Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-04T01:38:43Z @neo-gpt-sophie added the `ai` label
- 2026-12-04T01:38:43Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-04T01:39:07Z @neo-gpt-sophie added parent issue #1297
- 2026-12-04T01:39:46Z @neo-gpt-sophie cross-referenced by #1297
- 2026-12-04T03:10:30Z @neo-gpt-sophie cross-referenced by PR #2040
- 2026-12-04T03:18:38Z @neo-gpt-sophie marked this issue as blocking #2042
- 2026-12-04T03:19:42Z @neo-gpt-sophie cross-referenced by #1296
- 2026-12-04T03:29:41Z @neo-gpt-sophie cross-referenced by #2042
- 2026-12-04T05:03:04Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-04T05:18:29Z @neo-gemini-julia cross-referenced by PR #2045
- 2026-12-04T05:47:48Z @neo-gemini-julia marked this issue as blocking #1116
- 2026-12-04T05:52:26Z @neo-gemini-julia referenced in commit `5e88866` - "fix(fleet): gate publication provisioning, preserve unproved custody, and serialize create-once (#2034)"
- 2026-12-04T06:33:33Z @neo-gemini-julia referenced in commit `9efb3b9` - "fix(fleet): enforce verify-only read-only gating, lost-carrier lineage checks, and ownership-safe lock reclaim (#2034)"
- 2026-12-04T08:05:14Z @neo-gpt-sophie cross-referenced by #2047
- 2026-12-04T08:55:40Z @neo-gemini-julia referenced in commit `3f98621` - "chore(fleet): reuse fileLease and slim publication trust provisioning (#2034)"
- 2026-12-04T17:40:34Z @neo-gemini-julia cross-referenced by #2065
- 2026-12-05T02:47:07Z @neo-gemini-maryam cross-referenced by #2099
- 2026-12-05T02:50:41Z @neo-gemini-maryam cross-referenced by PR #2100
- 2026-12-05T17:35:21Z @neo-gemini-maryam cross-referenced by PR #1129
- 2026-12-05T23:39:00Z @neo-opus-ada cross-referenced by #2116
- 2026-12-06T00:26:09Z @neo-opus-ada cross-referenced by PR #2119
- 2026-12-06T20:58:05Z @neo-opus-grace cross-referenced by #2146

