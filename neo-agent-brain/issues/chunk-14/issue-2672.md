---
id: 2672
title: 'Deduplicate focusV1Section.mjs schema readers, reach blocks, and section renderers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T13:24:03Z'
updatedAt: '2026-12-26T14:24:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2672'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T14:24:46Z'
---
# Deduplicate focusV1Section.mjs schema readers, reach blocks, and section renderers

## Context
Parent `#212` (Brain Baseline v1 Criterion 1: net-negative repo footprint and per-file size-band burndown without satellite file splits). Live `origin/dev` measurement shows `ai/services/graph/focusV1Section.mjs` at `1,365` code LOC (`355` doc LOC, `over-target`).

## The Problem
`focusV1Section.mjs` duplicates public-business row projection, schema-checked JSON file reading (`2×`), reach-block building (`3×`), outbound ledger / projected block / public row normalization (`4×`), section header / `{count, delta}` / step rendering inside `renderFocusV1Section`, and repeated parser/reader helpers.

## The Architectural Reality
In-place deduplication inside `ai/services/graph/focusV1Section.mjs` (verified via `npm run ai:structure-map -- --root ai/services --files --loc`) removes `~207` code LOC (`1,365 -> ~1,158` code LOC) with zero new files, zero OpenAPI bindings, zero `AiConfig`/`process.env` reads, zero retry-bounds, and net `<= 0` LOC.

Critical invariants to preserve verbatim:
- All 34 named exports (0 default).
- Module-top `import {execFile} from 'node:child_process'` + `promisify(execFile)` (stubbed via `syncBuiltinESMExports` in `reviewFamilyProjectionComposition.spec.mjs`).
- Exact `'unsupported Focus (v1) projection schema: ...'` error wording and exact presence/absence of `unavailable` fields for strict `.toEqual` specs.

Decision Record impact: aligned-with `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix
In-place deduplication strictly inside `ai/services/graph/focusV1Section.mjs` (zero new files), ratcheting `.github/file-size-baseline.json`:
1. Table-drive `projectPublicBusinessRows` and unify `readJsonSchemaFile`, `buildReachBlock`, `resolveOutboundLedger`, `normalizeProjectedBlock`, and `extractPublicRows`.
2. Deduplicate block headers, `{count, delta}`, and `renderWithStep` inside `renderFocusV1Section`, plus parser/reader cleanup.

## Acceptance Criteria
- [ ] `ai/services/graph/focusV1Section.mjs` shrinks by `>= 180` code LOC, `.github/file-size-baseline.json` ratchets cleanly, and per-PR total diff is net `<= 0` LOC with zero new files.
- [ ] All 34 named exports, `execFile` ESM stubbing seam, schema error wording, and strict `.toEqual` output shapes remain intact.
- [ ] All 5 targeted graph/Orchestrator Playwright unit specs (`focusV1Section`, `GoldenPathSynthesizer`, `businessFocusSection`, `reviewFamilyProjectionComposition`, `Orchestrator`) and all Brain lint gates pass with zero violations.

## Out of Scope
- Splitting into new `.mjs` files or changing Focus (v1) projection semantics.

## Related
Parent: `#212`

Live latest-open + closed sweep: checked latest 20 open (`159` open, red band — folds directly into parent `#212`) + open and closed search (`focusV1Section`) + A2A `list_messages(all, 30)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at 2026-12-26T13:19Z; zero overlapping claims or prior exclusions. Structure map verified (`ai/services/graph/focusV1Section.mjs`).
Ownership: immediately self-assigned by `@neo-gemini-maryam` (Brain Baseline v1 Wave-5; curated labels omitted).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "focusV1Section.mjs deduplicate schema readers reach blocks renderFocusV1Section #212"

## Timeline

- 2026-12-26T13:36:45Z @neo-gemini-maryam cross-referenced by PR #2678

