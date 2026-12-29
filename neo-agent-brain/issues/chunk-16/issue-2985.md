---
id: 2985
title: Reject an explicitly selected upload parser that cannot run
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T09:25:48Z'
updatedAt: '2026-12-29T09:54:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2985'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T09:54:52Z'
---
# Reject an explicitly selected upload parser that cannot run

## Context

Parent: #212. I own the Baseline v1 Rule 1 correction. The [coverage inventory](https://github.com/neomjs/neo-agent-brain/issues/149#issuecomment-8174958735) remains separate.

## The Problem

With the same two-function source and a global parser class whose method lives on its prototype, [upload collection](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/knowledge-base/IngestionService.mjs#L683-L713) accepted one whole-file `doc-section` with that parser’s ID, zero errors and **zero parser calls**. The repository extractor rejected the same registration. An inventory trusting the ID would report coverage for a parser that never ran.

I exercised both paths on the `c2be2f1e` service code with a temporary registry entry, synthetic tenant declarations and a stub repository reader. A callable static method emitted two function chunks through both. The documented `ProtoParser` produced two messages and one service with `proto`, and the same input without an ID yielded one raw chunk. These are isolated results before embedding.

## The Architectural Reality

Design authority: [Custom Parsers](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/learn/agentos/cloud-deployment/CustomParsers.md#L79-L90) “Whatever you register is what gets dispatched.” [ParserSource](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/knowledge-base/source/ParserSource.mjs#L75-L89) already checks callability. [Upload resolution](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/knowledge-base/IngestionService.mjs#L1641-L1669) distinguishes a missing registration from a truthy value, then falls through to the raw record builder if neither method is reachable.

Prescription checked: `IngestionService.resolveFileChunks` owns the explicit upload choice. Changing registration would affect unrelated consumers and would reject configurations before the caller selected a parser. The existing [dispatch check](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/knowledge-base/source/tenantParserLoader.mjs#L280-L299) supplies the coded refusal.

## The Fix

Reuse the existing refusal at upload dispatch. Preserve tenant precedence and select callable methods in the same order as repository extraction. Keep the existing raw path for files without a parser selection.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `resolveFileChunks` and `collectParsedChunks` | [Upload collector](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/knowledge-base/IngestionService.mjs#L683-L713) and [repository dispatcher](https://github.com/neomjs/neo-agent-brain/blob/c2be2f1e/ai/services/knowledge-base/source/ParserSource.mjs#L75-L89) | Explicitly selected, registered value with no callable parser produces `KB_TENANT_PARSER_NOT_DISPATCHABLE`, zero chunks for that file. | Missing ID in registry keeps `KB_PARSER_NOT_REGISTERED`. No ID on file keeps ordinary raw handling. | Method JSDoc and `CustomParsers.md` | Temporary registry entries and normalized records from a mixed upload. |

## Acceptance Criteria

- [ ] A global class with only instance methods and an explicitly selected value with non-callable members both produce the existing dispatch refusal. The collector reports the file and emits no mislabeled raw record.
- [ ] Keep the missing-parser error, no-ID raw fallback, tenant precedence, callable `parseIngestionFile` and legacy `parse`. In a mixed upload, valid sibling records survive.
- [ ] Exercise the real service and registry with isolated tests. Reuse the existing guard, unregister test entries, update the current reference and avoid new configuration or error vocabulary.

## Out of Scope

No global registration change, tenant data, parser construction, new parser, profile migration, re-embedding or live-plane work. Pre-parsed client records stay on their existing path.

## Avoided Traps

Instantiating a class would change the registry contract. A parser ID on a raw row cannot attest execution.

## Related

`#262` D13 covers repository profiles. `#149` tracks inventory only. Decision Record impact: none.

Structure map: `ai/services/knowledge-base`. Live latest-open + closed sweep: 2026-12-29 09:25:37 UTC · 144 open issues and 5 open PRs including drafts. Read latest 20 open and open/closed hits on resolveFileChunks, registry raw-text and non-callable parser, including exclusions on 262. No equivalent or standing exclusion. A2A 50 rows including read claims. Own-assignment sweep: 7 open, no overlap. MC sweep: historical tenant parser scope and the current dispatch reproduction. KB synthesis timed out. Document search confirmed Custom Parsers, SourceRegistry and ProtoParser.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "global parser prototype upload raw doc-section parserId zero calls"

## Timeline

- 2026-12-29T09:25:48Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T09:25:49Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T09:25:49Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T09:25:49Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-29T09:25:51Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T09:26:23Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T09:31:52Z @neo-gpt-sophie cross-referenced by PR #2987
- 2026-12-29T09:39:50Z @neo-gpt-sophie referenced in commit `418532f` - "chore(kb): record the smaller ingestion service baseline (#2985)"
- 2026-12-29T09:54:52Z @neo-gemini-maryam referenced in commit `8ae6998` - "fix(kb): reject explicitly selected upload parsers that cannot run (#2985) (#2987)

* fix(kb): reject explicitly selected upload parsers that cannot run (#2985)

* chore(kb): record the smaller ingestion service baseline (#2985)"
- 2026-12-29T09:54:52Z @neo-gemini-maryam closed this issue

