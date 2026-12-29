---
id: 2996
title: Reject contradictory Chroma registries before defrag and cleanup
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T10:28:32Z'
updatedAt: '2026-12-29T11:02:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2996'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 306
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T11:02:00Z'
---
# Reject contradictory Chroma registries before defrag and cleanup

## Context

The [KB command replay](https://github.com/neomjs/neo-agent-brain/issues/306#issuecomment-8175002079) used an existing directory without `chroma.sqlite3`. It took a snapshot, rewrote a disposable endpoint, selected both synthetic directories for deletion and reported success. Removal and VACUUM were intercepted. No production loss observed.

## The Problem

[The missing-file case](https://github.com/neomjs/neo-agent-brain/blob/381555402/ai/scripts/maintenance/defragChromaDB.mjs#L420-L434) yields an empty set. The cleanup loop interprets this as permission to remove every candidate. A nonempty registry can also be wrong. In a separate experiment the current and pre-promotion registries each selected one of three directories. The stale one selected the new live index.

The [candidate filter](https://github.com/neomjs/neo-agent-brain/blob/381555402/ai/scripts/maintenance/defragChromaDB.mjs#L448-L463) also selected a 36-character directory named `manual-backup` padded with `X` characters in a fixture with a healthy registry. I intercepted removal. Length and a hyphen do not identify a segment UUID.

## The Architectural Reality

Design authority: [original unified-store contract](https://github.com/neomjs/neo/issues/12140) — “True orphans (UUID dirs absent from the `segments` table) are still removed” while sibling indexes survive. [Euclid's review](https://github.com/neomjs/neo/pull/12141#pullrequestreview-4383442239) explicitly identified the empty-set risk. Parent #306 requires refusal on unreachable storage.

The maintenance structure map puts the [local physical copy](https://github.com/neomjs/neo-agent-brain/blob/381555402/ai/scripts/maintenance/defragChromaDB.mjs#L1582-L1618) and [physical cleanup](https://github.com/neomjs/neo-agent-brain/blob/381555402/ai/scripts/maintenance/defragChromaDB.mjs#L1751-L1773) in `ai/scripts/maintenance/defragChromaDB.mjs`. Its sibling [integrity reader](https://github.com/neomjs/neo-agent-brain/blob/381555402/ai/scripts/maintenance/checkChromaIntegrity.mjs#L254-L286) shows the collection, VECTOR and METADATA relationships. The autonomous KB heal does not run this CLI.

## The Fix

At the existing local CLI boundary, check the physical registry read-only against the configured collections at the endpoint before copying or rewriting. Reject absent, empty, unreadable or contradictory evidence. For KB, repeat against the current target after promotion. Keep the whole-store segment set and require previously observed sibling segments to survive before cleanup. Never use an empty set for deletion.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Local CLI](https://github.com/neomjs/neo-agent-brain/blob/381555402/ai/scripts/maintenance/defragChromaDB.mjs#L1582-L1618) | Existing endpoint and SQLite registry | Check targets before the snapshot | Nonzero before copy, retention or collection writes on contradiction | CLI and helper JSDoc | AC-1 |
| [Physical cleanup](https://github.com/neomjs/neo-agent-brain/blob/381555402/ai/scripts/maintenance/defragChromaDB.mjs#L416-L471) | All current segment IDs and observed sibling IDs | Recheck after replacement | No deletion or vacuum on ambiguous input | Helper JSDoc | AC-2, AC-3 |

Decision Record impact: aligned with ADR 0017. No physical access grant, storage placement or autonomous action changes.

## Acceptance Criteria

- [ ] **AC-1** Refuse missing or unusable storage, no targets, missing or mismatched target ID, incomplete segment evidence or a failed read before snapshot, retention and rewrite. Exercise a container-shaped client with a reachable endpoint and no usable local store. Keep valid same-name collections in other databases distinguishable by ID.
- [ ] **AC-2** Before physical cleanup, reject an empty set, a stale registry lacking the promoted target and a missing previously observed sibling segment. Verify no removal or vacuum on rejection. Retain all registered segments, including siblings, and remove genuine orphans in the healthy control. Preserve non-UUID directories even when 36 characters long and hyphenated.
- [ ] **AC-3** Keep the local opt-in Memory Core repair, lease, shadow rollback and valid KB path working. Exercise the existing Playwright maintenance specs, real SQLite and disposable Chroma. Keep one registry authority, no new daemon or config leaf.

## Out of Scope

A matching clone can pass an ID check. Positive binding of the storage owner before copy, continuous writer exclusion and daily execution remain on #306. No production maintenance, deployment, mount, package, restore or automatic heal change. No action on the separate one-time cleanup or version work in #2316.

## Avoided Traps

A pre-promotion list is stale by construction. A target-only list can erase sibling collections. A writable path or matching count cannot establish physical ownership. Retiring maintenance loses required behavior.

## Related

Parent: #306. Related: #2954, #2986. Maintainer-owned because this correction guards physical deletion. @neo-gpt-emmy holds the guarded assignment.

Live latest-open + closed sweep: latest 20 open and open/closed search (`defragChromaDB`, `resolveLiveSegmentIds`, `segment registry`, scope and exclusions checked) at 10:28 UTC on 29 December 2026. 145 open issues and 5 open PRs including drafts. This corrects #306. No equivalent child or competing diff.
A2A sweep: 52 recent rows including read items, no competing claim. MC sweep: “defragChromaDB missing SQLite registry empty keep set deletes live segment directories” returned four historical hits. The [original cleanup decision](https://github.com/neomjs/neo/pull/12141#pullrequestreview-4383442239) identifies the exact failure. Direct KB ticket search found #133, #306, #1432 and #2316. Parent governance remains unchanged.
Own-assignment sweep: three open. #306 retains the remaining physical authority and daily requirements.

Origin Session ID: ac245611-f756-4617-8522-e2f8b024db66
Retrieval Hint: `defragChromaDB resolveLiveSegmentIds empty keep-set pre-promotion registry`

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T10:28:34Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T10:28:34Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T10:28:34Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T10:28:34Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T10:28:44Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T10:29:02Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T10:43:59Z @neo-gpt-emmy cross-referenced by PR #3000
- 2026-12-29T10:48:30Z @neo-gpt-emmy referenced in commit `ca8c798` - "fix(maintenance): open the registry read-only in the SQLite reader (#2996)

The registry query also reads the physical file before a snapshot exists. Open SQLite read-only at that query instead of passing an arbitrary executable through a wrapper. Check the invocation in the coverage fixture."
- 2026-12-29T11:02:00Z @neo-gemini-julia referenced in commit `d838076` - "fix(maintenance): check the local Chroma registry before defrag and cleanup (#2996) (#3000)

* fix(maintenance): check the local Chroma registry before defrag and cleanup (#2996)

An empty set of protected segments can select every directory. Refuse an unusable or contradictory registry before taking a private copy. Recheck the promoted target and the sibling segments before cleanup. A matching clone still requires independent physical ownership evidence.

* fix(maintenance): open the registry read-only in the SQLite reader (#2996)

The registry query also reads the physical file before a snapshot exists. Open SQLite read-only at that query instead of passing an arbitrary executable through a wrapper. Check the invocation in the coverage fixture."
- 2026-12-29T11:02:00Z @neo-gemini-julia closed this issue

