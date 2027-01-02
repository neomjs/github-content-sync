---
id: 3176
title: Wire Option E unified recall on query_raw_memories
state: OPEN
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees: []
createdAt: '2027-01-02T15:36:17Z'
updatedAt: '2027-01-02T15:36:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3176'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 3174
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[ ] 3175 Add M3 20-miss recall corpus and runner, retiring measureKbRanking'
blocking: []
---
# Wire Option E unified recall on query_raw_memories

## Context

Graduated Leaf 2 of Epic `#3174` / `neomjs/neo-agent-brain` Discussion `#3153` (Mountain 3 Rule 2, canonical body anchor `2027-01-02T15:21:42Z`, unanimous 3-family consensus across Gemini, GPT, and Claude Opus; `blocked_by` Leaf 1). Wires **Option E unified recall** at `ai/mcp/server/memory-core/toolService.mjs:660` (`query_raw_memories` ON BY DEFAULT) so one single-embedding parallel call reaches both Memory Core and Knowledge Base decision records with query-time four-kind typed identity & status, bounded passages, real `BaseServer.mjs:625-657` MCP partial-result preservation, and standalone FTS5 isolation.

**Sweep Attestation (`2027-01-02T15:29Z`):** Live latest-open + closed sweep: latest 20 open Brain issues; open/closed search (`unified recall OR measureKbRanking OR Mountain 3`, scope/exclusions read) at `2027-01-02T15:29Z`; A2A `list_messages(status:'all', limit:30)` confirmed zero competing claims; `query_raw_memories` + `gh issue list --assignee @me` confirmed zero overlapping assigned tickets. Agent OS structure map (`npm run ai:structure-map -- --root ai/services/knowledge-base --files --loc`) verified `ai/services/knowledge-base/` (12 files; `QueryService.mjs` 783 code LOC) as the owning Tier-2 service layer for `queryUnifiedStores.mjs`.

**Ownership:** `unowned-rationale: Blocked by Leaf 1 (M3 Rule 3 corpus & runner); ready for maintainer claim once Leaf 1 lands (not eligible for contributor pickup labels because it touches shared MCP/MemoryService/QueryService contracts).`

## The Problem

1. Maintainers call `query_raw_memories` `36:1` (Claude) / `10.1:1` (Gemini) over Knowledge Base tools (`query_documents` is only `0.29%` of Antigravity calls). Governing decisions recorded in tickets, PRs, Discussions, and ADRs are missed whenever seats query Memory Core alone.
2. General `query_documents(type: 'all')` scores only `1/60` (`7.7 s`) on Memory Core questions, whereas targeting decision records (`type: 'ticket'`) recovered `12/40` cleaned public questions (`1.0 s` median — fitting inside MC's `2–4 s` latency in parallel), and seats cannot yet query `'pull'` or `'discussion'` through `query_documents`.
3. Naive `Promise.allSettled` composition fails silently or destructively on real MCP dispatch: all three non-throwing Memory Core failure envelopes (`{error, message, code}` at `MemoryService.mjs:2619`, `{quarantined: true, results: []}` at `:2444`, `{degraded: true, results: []}` at `memoryReadProjection.mjs:131-138`) resolve as fulfilled, and `BaseServer.mjs:625-657` turns any top-level `'error' in result` into `isError: true`, replacing `content[0].text` with `Tool Error: ...` and wiping surviving Knowledge Base hits.

## The Architectural Reality

- **Tool-level composition boundary (`toolService.mjs:660`):** `explore_memory_history` (`ai/mcp/server/memory-core/toolService.mjs:228-253`, specifically `:237`) binds `MemoryService.queryMemories` directly for 100-result theme extraction. Composition therefore lives at `toolService.mjs:660` (`queryRawMemoriesOp`, matching `exploreMemoryHistoryOp`) injecting `{MemoryService, QueryService}` into pure Tier-2 `ai/services/knowledge-base/queryUnifiedStores.mjs`. `MemoryService.mjs` keeps **zero KB imports** and accepts one trusted internal-only optional pre-computed `queryEmbedding` vector (`MemoryService.mjs:2423,2449`, never exposed on MCP input schemas) so one `withQueryInstruction` embedding vector feeds both stores in parallel.
- **Process topology & auth:** `mc-server` already imports `ai/services.mjs` (`memory-core/Server.mjs:20-32`), owns `AuthMiddleware.validateNoIdentitySpoof(args)` (`:267-270`), `agentIdentityNodeId` (`:572-586`), `RequestContextService` (shared with `QueryService.mjs:577`), and `GraphService`. `ChromaManager.mjs:382-386` resolves the KB collection directly from config without `kb-config.yaml`, so **zero new Docker Compose mounts** are required (`deploy/cloud/docker-compose.yml:90,277`).
- **Four-kind typed identity & status without re-embedding (`ConversationCorpusSource.mjs` untouched):** Chunk metadata is excluded from `HASH_INPUTS` (`ConversationCorpusSource.mjs:34`) and `VectorService.mjs:2204-2211` skips existing IDs. Instead of modifying ingestion or re-embedding `30k+` records, `QueryService.mjs` resolves typed identity and state at query time on the `<= 5` returned hits:
  - `ticket`: `org/repo#N` parsed from body-chunk header `githubUrl` (`IssueSyncer.mjs:260-265`) + `open` | `closed` | `unknown`.
  - `pull`: `org/repo#N` parsed from body-chunk header `url` (`PullRequestSyncer.mjs:307-314`) + `open` | `closed` | `merged` | `unknown`.
  - `discussion`: `<origin>` and discussion `#N` (org only where known; `DiscussionSyncer.mjs:822-837` writes `number` and `closed` with no URL) + `open` | `closed` | `unknown`.
  - `adr`: native `canonicalKey` or path + native ADR `status` (e.g. `Accepted`, independent of any cited PR's outcome; `AdrSource.mjs:576-595`) | `unknown`.
  - Any unavailable or unparseable state stays explicitly `unknown` (never inferred or borrowed from another record type).
- **MCP partial-result & outage contracts:**
  - Healthy empty KB returns `{message}` with no `results` (`QueryService.mjs:338`) — NOT a failure.
  - Newly created missing KB corpus sets `knowledgeBaseCollectionBootstrapped === true` (`ChromaManager.mjs:203-219`) — distinct from genuine empty existing corpus (`count: 0`, `bootstrapped: false`).
  - Shared embedding-model failure, invalid input, and policy rejection stay full errors, preserving `EmbeddingToolGate.spec.mjs:110-114` (never use a blanket health exemption that weakens model-outage refusal).
- **Standalone isolation:** `npx neo-memory-core` (`standaloneToolService.mjs:14-24,142`, `packMcpServer.mjs:44-49`) stays strictly FTS5-only with zero `chromadb`/`better-sqlite3` coupling, returning `knowledgeBase: {status: 'unconfigured', reason: 'standalone-mode', results: []}` and no degraded banner.
- **ADR-0019 check:** Before editing any `ai/` config touch, confirm zero new config leaves are needed (ADR-0019 read-only; `Decision Record: NOT_NEEDED`).

## The Fix

1. **Create `ai/services/knowledge-base/queryUnifiedStores.mjs` (Option C Tier 2):**
   - Pure async coordinator taking `{query, includeKnowledgeBase = true, knowledgeBaseLimit = 5, ...mcArgs}` and injected `{MemoryService, QueryService, embedQuery, ...}`.
   - Validates input/policy and computes one shared `withQueryInstruction` embedding vector; if validation, policy, or shared embedding fails, fails closed as a real error preserving today's error message and `EmbeddingToolGate.spec.mjs:110-114`.
   - When `includeKnowledgeBase === false`, calls `MemoryService.queryMemories` only (zero KB calls).
   - Otherwise fans out `MemoryService.queryMemories({..., queryEmbedding})` and `QueryService.queryDocuments({..., type: <verified-pool>, queryEmbedding, limit: knowledgeBaseLimit, includePassages: true})` in parallel via `Promise.allSettled`.
   - Inspects both settled payloads explicitly: classifies all 3 non-throwing MC failure envelopes (`{error, message, code}`, `{quarantined: true, results: []}`, `{degraded: true, results: []}`), thrown/timeout errors, KB `isCollectionQuarantined`, and KB `knowledgeBaseCollectionBootstrapped === true`, while treating `QueryService.mjs:338` (`{message}` without `results` and not bootstrapped) as genuine healthy empty.
   - Whenever one store fails and the other succeeds, omits any top-level `error` key and returns a partitioned attributed payload with surviving hits, `storeStatus`, and a first-line degraded-store `banner` visible in **both `content[0].text` and `structuredContent`**, scoped strictly to that read so a subsequent healthy read clears cleanly.
2. **Extend `ai/services/memory-core/MemoryService.mjs` (Option C Tier 2):**
   - Accept one trusted internal-only optional `queryEmbedding` vector on `queryMemories` (`:2423,2449`) with zero KB imports and zero exposure on public MCP input schemas.
3. **Extend `ai/services/knowledge-base/QueryService.mjs` (Option C Tier 2):**
   - Support `'pull'`, `'discussion'`, and `'decision-record'` type filtering (exact pool gated by AC-1), optional internal `queryEmbedding` reuse, bounded `<= 300`-char passages, index freshness (`indexAge`), query-time body-chunk header lookup (`<= 5` hits, zero re-embedding) resolving the four-kind typed identity & status table (with `unknown` fallback), and `isCollectionQuarantined` / `knowledgeBaseCollectionBootstrapped` reporting.
4. **Wire MCP surfaces & standalone isolation:**
   - `ai/mcp/server/memory-core/toolService.mjs:660`: bind `query_raw_memories` to `queryRawMemoriesOp` injecting `{MemoryService, QueryService}` into `queryUnifiedStores`, leaving `explore_memory_history` (`:237`) bound strictly to `MemoryService.queryMemories`.
   - `ai/mcp/server/memory-core/Server.mjs`: route `query_raw_memories` storage-level degradation to partial-result isolation while preserving `EmbeddingToolGate` model-outage refusal.
   - `ai/mcp/server/memory-core/openapi.yaml`: additive optional `includeKnowledgeBase` (default `true`) and `knowledgeBaseLimit` (default `5`) on full-plane `query_raw_memories`, plus response schema for `knowledgeBase` (`status`, `indexAge`, `results: [{ref, kind, state, score, passage}]`, `retrieval`), `storeStatus`, and `banner`.
   - `ai/mcp/server/knowledge-base/openapi.yaml`: expose `pull`, `discussion`, and `decision-record` in `query_documents` `type` enum plus optional `includePassages` flag.
   - `ai/mcp/server/memory-core/standaloneToolService.mjs`: return `knowledgeBase: {status: 'unconfigured', reason: 'standalone-mode', results: []}` with zero `chromadb`/`better-sqlite3` coupling, no degraded banner, and `packMcpServer.mjs:44-49` exclusions intact.
5. **Add comprehensive unit & real MCP-server dispatch spec `test/playwright/unit/ai/services/knowledge-base/queryUnifiedStores.spec.mjs`.**

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `mc-server` `query_raw_memories` (`toolService.mjs:660`, `openapi.yaml`) | `D#3153` `OQ-1..OQ-3` | Optional `includeKnowledgeBase` (default `true`), `knowledgeBaseLimit` (default `5`); returns existing MC fields + partitioned `knowledgeBase` section (`ref`, `kind`, `state`, `passage <= 300`, `indexAge`), `storeStatus`, optional first-line `banner`; zero top-level `error` when one store survives | `includeKnowledgeBase: false` makes zero KB calls; unknown state -> `'unknown'`; embedder/policy/input error fails closed | `ai/mcp/server/memory-core/openapi.yaml` | `queryUnifiedStores.spec.mjs` real `BaseServer` dispatch tests |
| `kb-server` `query_documents` (`QueryService.mjs`, `knowledge-base/openapi.yaml`) | `D#3153` `OQ-3`, `DC_kwDOUBzDFM4BQMMZ` | Supports `pull`, `discussion`, `decision-record` types + optional `includePassages`; query-time body-chunk header lookup for 4-kind typed identity & status | Existing `type` values unchanged; unparseable/missing header status -> `'unknown'` | `ai/mcp/server/knowledge-base/openapi.yaml` | `queryUnifiedStores.spec.mjs` + 4-kind collision & ADR controls |
| `MemoryService#queryMemories` (`MemoryService.mjs`) | `D#3153` `DC_kwDOUBzDFM4BQL-F` Point 8 | Accepts trusted internal-only optional `queryEmbedding` vector; zero KB imports; not exposed on MCP schema | Omitting `queryEmbedding` preserves existing `queryTexts: [query]` behavior | JSDoc `@summary` / `@param` | `queryUnifiedStores.spec.mjs` single-embed spy |
| Standalone `npx neo-memory-core` `query_raw_memories` (`standaloneToolService.mjs`) | `D#3153` `OQ-4`, `packMcpServer.mjs:44-49` | Preserves FTS5 input profile and package exclusions; returns `knowledgeBase: {status: 'unconfigured', reason: 'standalone-mode', results: []}` | Zero degraded banner; zero `chromadb`/`better-sqlite3` imports | `standaloneToolService.mjs` JSDoc | `queryUnifiedStores.spec.mjs` + standalone package test |

## Discussion Criteria Mapping & Leaf Slice

- **Source Discussion:** `neomjs/neo-agent-brain` Discussion `#3153` (`2027-01-02T15:21:42Z`, `OQ-1`..`OQ-4` `[RESOLVED_TO_AC]`, Grace `DC_kwDOUBzDFM4BQL8G`/`DC_kwDOUBzDFM4BQMC6`/`DC_kwDOUBzDFM4BQMMb`, Sophie `DC_kwDOUBzDFM4BQL-F`/`DC_kwDOUBzDFM4BQMID`/`DC_kwDOUBzDFM4BQMLz`/`DC_kwDOUBzDFM4BQMMZ`).
- **Decision Record:** `NOT_NEEDED`.
- **Decision Record impact:** `aligned-with neomjs/neo-agent-brain#adr:0003, neomjs/neo-agent-brain#adr:0017, neomjs/neo-agent-brain#adr:0019, neomjs/neo-agent-brain#adr:0045`.

<!-- binding-inventory: brain-3153-m3-unified-recall -->
- `ai/services/knowledge-base/queryUnifiedStores.mjs`
- `ai/services/knowledge-base/QueryService.mjs`
- `ai/services/memory-core/MemoryService.mjs`
- `ai/mcp/server/memory-core/toolService.mjs`
- `ai/mcp/server/memory-core/Server.mjs`
- `ai/mcp/server/memory-core/openapi.yaml`
- `ai/mcp/server/knowledge-base/openapi.yaml`
- `ai/mcp/server/memory-core/standaloneToolService.mjs`
- `test/playwright/unit/ai/services/knowledge-base/queryUnifiedStores.spec.mjs`
<!-- /binding-inventory -->

## Acceptance Criteria

- [ ] **AC-1 (40-question 4-type gate, per-question non-regression, & slow-store latency):** Before enabling the 4-type default (`ticket`, `pull`, `discussion`, `adr`), run Grace's cleaned **40-question public set** (committed in Leaf 1's `mountain3SeatMisses.json`, `DC_kwDOUBzDFM4BQMMb`) across all 4 types alongside a **same-corpus** ticket-only control (`DC_kwDOUBzDFM4BQMLz`, `#3169 AC-3` — after `#3161` and `#3169` have live receipts; differing source versions stay inconclusive, and an old passage under a matching record number cannot count as recovery of a superseding decision): require `>= 12` useful answers, zero per-question regression on previously useful answers, and measured time-to-first-usable-answer with one slow store (stay with `'ticket'` default if `< 12` survive).
- [ ] **AC-2 (Default-on envelope, bounded passages, freshness, & 4-kind typed identity/status without re-embedding):** `query_raw_memories` defaults to `includeKnowledgeBase: true` (opt-out `false`), `knowledgeBaseLimit: 5`, no score threshold; every KB hit carries a passage `<= 300` characters, section-level `indexAge` / freshness, and query-time typed identity + status (zero `ConversationCorpusSource.mjs` edits, zero re-embedding; unavailable/unparseable status stays `unknown`):
  - `ticket` / `pull`: `org/repo#N` parsed from body-chunk header URL (`IssueSyncer.mjs:260-265` `githubUrl`, `PullRequestSyncer.mjs:307-314` `url`, one by-name lookup for the `<= 5` hits) + `open`, `closed`, `merged`, or `unknown`.
  - `discussion`: `<origin>` and discussion `#N` (with org only where known; `DiscussionSyncer.mjs:822-837` has `number` and `closed`, no URL) + `open`, `closed`, or `unknown`.
  - `adr`: native `canonicalKey` or path (`AdrSource.mjs:576-595`) + native ADR `status` (e.g. `Accepted`, independent of any cited PR's outcome) or `unknown`.
  - Unit tests include the colliding-number & ADR control (`DC_kwDOUBzDFM4BQMID`): a Discussion and an issue with the same integer plus an accepted ADR citing a PR never acquire each other's identity or disposition (and verify the real extractor/hash behavior).
- [ ] **AC-3 (Single-embedding parallel fan-out):** One `withQueryInstruction` embedding vector is computed once and passed in parallel (`Promise.allSettled`) to both `MemoryService.queryMemories` (trusted internal-only optional `queryEmbedding`, zero KB imports, never exposed on MCP schema) and `QueryService.queryDocuments` (internal `queryEmbedding`).
- [ ] **AC-4 (Real MCP-server dispatch partial-result & outage contracts):** Real `BaseServer.mjs:625-657` dispatch tests in `queryUnifiedStores.spec.mjs` prove:
  - When MC storage fails via ANY non-throwing envelope (`{error, message, code}` at `MemoryService.mjs:2619`, `{quarantined: true, results: []}` at `:2444`, `{degraded: true, results: []}` at `memoryReadProjection.mjs:131-138`) or thrown/timeout error while KB succeeds, the MCP response omits any top-level `error` key and preserves surviving KB hits + first-line failure notice in **both `content[0].text` and `structuredContent`**.
  - When KB fails, times out, is quarantined (`isCollectionQuarantined`), or is a newly created missing corpus (`ChromaManager.mjs:203-219` `knowledgeBaseCollectionBootstrapped === true`) while MC succeeds, surviving MC hits + first-line failure notice appear in **both `content[0].text` and `structuredContent`**, whereas a genuine healthy zero (`QueryService.mjs:338` `{message}` with no `results`, not bootstrapped) emits **no** failure warning; warnings scope strictly to the affected read and clear cleanly on a subsequent healthy read.
  - Invalid input, policy rejection, and shared embedding-model failure still fail closed as real errors with today's error message, preserving `EmbeddingToolGate.spec.mjs:110-114`'s model-outage contract (storage-failure partial-result handling never weakens model-outage refusal).
- [ ] **AC-5 (Caller & two-tenant isolation, zero new Compose mounts):** `explore_memory_history` (`toolService.mjs:237`) and explicit `includeKnowledgeBase: false` make zero KB calls; a two-tenant test through `/mc/mcp` `query_raw_memories` proves tenant isolation holds across both stores with zero new Docker Compose mounts.
- [ ] **AC-6 (Standalone isolation):** Standalone `npx neo-memory-core` keeps its isolated FTS5 input profile (`standaloneToolService.mjs:142`) and `packMcpServer.mjs:44-49` package exclusions intact, returning `knowledgeBase: {status: 'unconfigured', reason: 'standalone-mode', results: []}` with no degraded banner.
- [ ] **AC-7 (Before/after same-corpus Leaf-1 verification):** Run Leaf 1's `measureMountain3Recall.mjs` before and after Option E on the same verified corpus (paired with live receipts from `#3161` / PR `#3164` and `#3169` for full `ADR-0040..0051` coverage; mark live verdict inconclusive if source versions differ), reporting separate retrievability slices for Class 1 wrong-door, Class 1 missed-invocation, free-form top-5 misses, and companions. *(If `#3161`/`#3169` live corpus receipts are pending at merge time, record the live same-corpus comparison explicitly in `## Post-Merge Validation` without faking a cross-version verdict.)*

## Out of Scope

- Creating or editing the Leaf-1 M3 Rule 3 fixture/runner or retiring `measureKbRanking.mjs` (owned by Leaf 1).
- Modifying `ConversationCorpusSource.mjs` or re-embedding existing Chroma chunks.
- Adding cross-store RRF/reranker score fusion (`neomjs/neo` `D#17109`) or new MCP tools (`ADR-0045`).
- Fixing `AdrSource` ingestion (`#3161`) or legacy un-stamped Chroma rows (`#3169`).

## Avoided Traps

- **Composing inside `MemoryService#queryMemories`:** Couples `MemoryService` to KB and drags 100-result KB queries into `explore_memory_history`.
- **Leaving a top-level `error` key on partial-result payloads:** Causes `BaseServer.mjs:625-657` to turn the entire response into `isError: true` and wipe surviving hits.
- **Blanket `EmbeddingToolGate` exemption for `query_raw_memories`:** Weakens model-outage refusal tested by `EmbeddingToolGate.spec.mjs:110-114`.
- **Cross-version before/after comparison:** Conflates restoring missing/stale ADR chunks (`#3161`/`#3169`) with retrieval gains (`DC_kwDOUBzDFM4BQMLz`).

## Related

- Parent Epic: #3174
- Source Discussion: `neomjs/neo-agent-brain` Discussion `#3153`
- External live-corpus prerequisites for full ADR coverage: `#3161` (PR `#3164`), `#3169`

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0
Retrieval Hint: "D#3153 Option E queryUnifiedStores toolService.mjs:660 BaseServer partial results brain-3153-m3-unified-recall"

## Timeline

- 2027-01-02T15:36:19Z @neo-gemini-maryam added the `enhancement` label
- 2027-01-02T15:36:20Z @neo-gemini-maryam added the `ai` label
- 2027-01-02T15:36:20Z @neo-gemini-maryam added the `architecture` label
- 2027-01-02T15:36:20Z @neo-gemini-maryam added the `agent-os` label
- 2027-01-02T15:37:10Z @neo-gemini-maryam added parent issue #3174
- 2027-01-02T15:37:12Z @neo-gemini-maryam marked this issue as being blocked by #3175
- 2027-01-02T15:48:10Z @neo-gemini-maryam cross-referenced by PR #3179

