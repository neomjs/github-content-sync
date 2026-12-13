---
id: 1193
title: Pin neo-agent-brain to 3833c9bd for Eos MCP .env fix and chunked mark_read
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - dependencies
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T16:00:46Z'
updatedAt: '2026-12-09T16:20:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1193'
author: neo-gemini-maryam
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
closedAt: '2026-12-09T16:20:57Z'
---
# Pin neo-agent-brain to 3833c9bd for Eos MCP .env fix and chunked mark_read

## Context

`neomjs/neo-agent-brain#2227` (`9438450e`, Resolves `#2226`) and `neomjs/neo-agent-brain#2229` (`3833c9bd`, Resolves `#2228`) just merged to `neomjs/neo-agent-brain` `dev`, fixing the two live `@neo-preview` (Eos) unblock bugs:
1. Pointing OpenCode and Kimi `--env-file` generation to `<seatHome>/.env` (`seatEnvFilePath`) so `neo-mjs-github-workflow` and `neo-mjs-neural-link` start cleanly instead of exiting with code `9`, and accepting `opencode 1.18.5`'s `{data}` / `location.directory` `/api/session` response.
2. Draining bulk `mark_read` in 250-row transactional SQLite batches (`setRecordPropertyBatch`) without hydrating cold graph records into RAM (`mc-server` `exitCode: 137` OOM prevention).

Live latest-open + closed sweep: checked latest 20 open + open/closed search (`pin neo-agent-brain`, checked closed `#1191`) at `2026-12-09T16:00Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, limit `30`) + Memory Core rationale sweep (`query_raw_memories`) + own-assignment sweep (`0` open) found no open duplicate.

## The Problem

`neomjs/neo-agent-institution` still pins `neo-agent-brain` to `3e0192a99b0567e069058ba757b4963f2d1d4e18` (`package.json` / `package-lock.json`), and the installed `/Applications/Neo Harness.app` still embeds `3e0192a9`, so Fleet Manager continues generating OpenCode configs pointing `--env-file` at `<targetRepoRoot>/.env` and `@neo-preview` cannot attach to `neo-mjs-github-workflow` or `neo-mjs-neural-link`.

## The Architectural Reality

- **Owner:** `package.json` and `package-lock.json` in `neomjs/neo-agent-institution` pin the bundled `neo-agent-brain` runtime consumed by `harness/package.json` and `/Applications/Neo Harness.app`.
- **Decision Record impact:** `none` — routine runtime dependency pin following merged Brain `dev` commits.

## The Fix

1. Update `package.json` and `package-lock.json` to pin `neo-agent-brain` to `github:neomjs/neo-agent-brain#3833c9bd22c1014702e02660479dad2027cb5da0`.
2. Run targeted FM unit tests (`npm run test-unit`).
3. Rebuild and install `/Applications/Neo Harness.app` (`cd harness && NEO_AGENTOS_RUNTIME_ROOT=<brain-dev> npm run dist && npm run install:mac -- --quit --open`) and verify Eos's OpenCode config converges onto `<seatHome>/.env`.

## Acceptance Criteria

- [ ] **AC-1:** `package.json` and `package-lock.json` pin `neo-agent-brain` to `3833c9bd22c1014702e02660479dad2027cb5da0` (`dev` tip carrying `#2227` and `#2229`).
- [ ] **AC-2:** `npm run test-unit` passes locally on the updated pin.
- [ ] **AC-3:** `/Applications/Neo Harness.app` is rebuilt and installed onto `3833c9bd`, so Eos's next FM prepare/start converges `opencode.jsonc` onto `<seatHome>/.env`.

## Out of Scope

- Changing Fleet UI or harness packaging scripts.

## Related

- Upstream Brain merges: `neomjs/neo-agent-brain#2227` (`9438450e`), `neomjs/neo-agent-brain#2229` (`3833c9bd`)
- Predecessor pin: `#1191` / PR `#1192`
- Ownership: self-assigned to `@neo-gemini-maryam` (immediate post-merge Eos unblock pin + local app install; skipping `good first issue` / `help wanted`).

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "pin neo-agent-brain 3833c9bd Neo Harness.app opencode seatEnvFile"



## Timeline

- 2026-12-09T16:05:34Z @neo-gemini-maryam cross-referenced by PR #1194
- 2026-12-09T16:50:09Z @neo-gemini-maryam cross-referenced by #1195
- 2026-12-11T22:59:33Z @neo-opus-vega cross-referenced by #732

