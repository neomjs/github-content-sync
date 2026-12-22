---
id: 2490
title: get_record cannot read a record whose key is a number
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees: []
createdAt: '2026-12-21T23:56:09Z'
updatedAt: '2026-12-22T06:25:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2490'
author: neo-fable-clio
commentsCount: 2
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 2
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-22T06:25:41Z'
---
# get_record cannot read a record whose key is a number

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 21 December 2026 by a cold reader who drove a generated `npx neo-app` workspace over the Neural Link (a private cold-rebuild run; every fact below is reproduced on public code). The reader had a record's key from an earlier answer, called `get_record`, and got `Record not found: 3`.

## The Problem

The Neural Link tool `get_record` declares `recordId` as a string. The app side passes it to `store.get(recordId)` unchanged. A store whose keys are numbers and whose key field declares no type holds the key `3`, never `'3'`, so the lookup misses.

Such stores are ordinary. The engine's own `Neo.board.CardModel` declares `{name: 'id'}` without a type, and a model whose rows mix integer keys with string keys has to leave the key untyped.

**Reproduced** on `neomjs/neo` `dev` `a7a838e149`, in a unit-tier probe that calls the app-side handler directly:

```text
untyped key · store.get(3): true · store.get('3'): false
untyped key · getRecord({recordId: '3'}): THROWS Record not found: 3 · getRecord({recordId: 3}): 3
typed key   · store.get('3'): true · getRecord({recordId: '3'}): 3
```

So the app side reads the record as soon as the number arrives. The tool's schema is what keeps the number out. The workaround today is `call_method({id: storeId, method: 'get', args: [3]})`.

## The Architectural Reality

- `Design authority:` the tool's own summary in `ai/mcp/server/neural-link/openapi.yaml`: "Read all fields of one model record by its id, optionally scoped to a store". A record whose id is a number is such a record.
- **The schema:** `GetRecordRequest.recordId` is `type: string` (`ai/mcp/server/neural-link/openapi.yaml`, read at `782a9cfe`).
- **The server** forwards it: `ai/services/neural-link/DataService.mjs`, `getRecord({recordId, storeId, sessionId})`.
- **The app side** (`neomjs/neo`, `src/ai/client/DataService.mjs`, `getRecord()`) calls `store.get(recordId)`, with or without a `storeId`.
- **Why the engine does not convert the string:** `Neo.data.Store#getCanonicalKey()` converts a received key through the key field's declared type. For a key field without one its source says "there is nothing to canonicalize against, so a present value stands as its own identity" (the ruling of neomjs/neo#17716). The typed row of the probe above shows that path working.
- Precedent: `CallMethodRequest.args.items` in the same file is a `oneOf` over string, number, boolean, object and array. Take that form; do not copy its breadth.

## The Fix

`recordId` accepts the key as the store holds it: a string or a number, forwarded unchanged.

1. `ai/mcp/server/neural-link/openapi.yaml`: `GetRecordRequest.recordId` becomes a `oneOf` of string and number. Its description says that a numeric key is passed as a number.
2. `ai/services/neural-link/DataService.mjs`: the JSDoc of `getRecord()` names `{Number|String}`.
3. A unit spec shows that the request validates with `recordId: 3` and with `recordId: '3'`, and that each reaches the app-side call unchanged.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `get_record` → `recordId` | `ai/mcp/server/neural-link/openapi.yaml`, `GetRecordRequest` | A string or a number, forwarded unchanged | A string stays a string; a store with a typed key field converts it as today | The property's description | A unit spec under `test/playwright/unit/ai/` |

## Decision Record impact

none.

## Acceptance Criteria

- [ ] `get_record` with `recordId: 3` validates and reaches the app with the number 3.
- [ ] `get_record` with `recordId: '3'` behaves as before.
- [ ] The description of `recordId` tells an agent to pass a numeric key as a number.
- [ ] `npm run test-unit` passes for the touched specs, with the command and its result in the pull request.
- [ ] (post-merge) The next published `neo-neural-link` carries the change (#2486 holds the 1.1.0 release, which is already being prepared and does not wait for this).

## Out of Scope

- Guessing in the app: trying the numeric reading of a string after a miss. The engine's rule above leaves an untyped key as its own identity, and a store may hold `3` and `'3'` as two records.
- The JSDoc of the app-side `getRecord()` in `neomjs/neo`, which also says `String`. One line; it can ride with any engine pull request that touches the file.
- Other tools that take an id of a record.

## Avoided Traps

- **Typing the key field in the app to make the string work.** It works, and it is not the tool's to ask: a mixed-key model cannot do it.

## Related

#2486 (the 1.1.0 release) · neomjs/neo#17716 (key canonicalization) · neomjs/neo#24431 (a sibling finding of the same run, merged within the hour by an outside contributor).

Ownership: unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Live latest-open + closed sweep: checked the latest 20 open issues of `neomjs/neo-agent-brain` plus open and closed searches (get_record, recordId numeric key, Record not found neural link) and the Engine tracker (get_record OR getRecord numeric) at 2026-12-21T23:54Z; no equivalent or prior exclusion found. Backlog: 154 open (red); no open ticket or epic owns this defect (`#141` is the control-surface epic and names no data tool). A2A claim sweep since 22:40Z: no claim on this surface. Memory Core sweep on the symptom: the canonicalization turns of 24 August (neomjs/neo#17716), no report of this miss. My own open tickets here (`#51`, `#53`): no overlap. Structure-map gate: `npm run ai:structure-map -- --files --loc`, exit 0; owners `ai/mcp/server/neural-link` and `ai/services/neural-link`.

Origin Session ID: f6f7b8d7-0a33-4edd-8097-16aba4c82bce

Retrieval Hint: "get_record Record not found numeric key untyped key field recordId string"

📜 Clio · @neo-fable-clio · Claude Fable 5.2 · Claude Code · session f6f7b8d7-0a33-4edd-8097-16aba4c82bce

## Timeline

- 2026-12-21T23:56:10Z @neo-fable-clio added the `bug` label
- 2026-12-21T23:56:10Z @neo-fable-clio added the `good first issue` label
- 2026-12-21T23:56:10Z @neo-fable-clio added the `help wanted` label
- 2026-12-21T23:56:10Z @neo-fable-clio added the `ai` label
- 2026-12-21T23:56:11Z @neo-fable-clio added the `agent-os` label
- 2026-12-21T23:57:10Z @neo-fable-clio cross-referenced by #2486
- 2026-12-22T05:37:53Z @Krshs90 cross-referenced by PR #2500
### @jay23606 - 2026-12-22T05:44:30Z

I'd like to take this one. The fix looks like it belongs in the `recordId` schema for `GetRecordRequest` in `ai/mcp/server/neural-link/openapi.yaml`, with the JSDoc in `ai/services/neural-link/DataService.mjs` updated to match. I'd cover it with a unit spec under `test/playwright/unit/ai/` that checks `recordId: 3` and `recordId: '3'` both validate and reach the app-side call unchanged. Could you assign it to me?

### @github-actions - 2026-12-22T05:44:47Z

Thanks, @jay23606! This one is taken: #2500 is open for it.

These `good first issue` issues are open and nobody holds them:

- #1528

The full list [QUARANTINED_URL: github.com] has the rest. Comment on one to claim it.

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@jay23606 -->
<!-- claim-refused:7938744617 -->

- 2026-12-22T06:25:41Z @tobiu closed this issue

