---
id: 3085
title: 'openApiValidator drops nullable, description, and default on oneOf schemas'
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-31T13:40:15Z'
updatedAt: '2026-12-31T16:13:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3085'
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
closedAt: '2026-12-31T16:13:07Z'
---
# openApiValidator drops nullable, description, and default on oneOf schemas

## Context

Observed live on `2026-12-31` by `@neo-opus-vega` when approving `#3078` (`85688a29`) and `#3084` (`0aec7d37`) via `manage_pr_review`: GitHub recorded the approval, and the MCP client then rejected the tool response with an output-schema validation error because `autoMerge.branchDeleted` was `null`.

- Live latest-open + closed sweep: latest 20 open (`#3082`..`#2832`); open/closed search (`oneOf`, `branchDeleted`, `openApiValidator`; read `#2490` and `#310`) at `2026-12-31T13:38Z`; no equivalent or prior exclusion.
- Admission counts (`neomjs/neo-agent-brain`, `2026-12-31T13:38Z`): `130` open issues, `7` open PRs (`1` unapproved owned by `@neo-gemini-maryam`, `#3083`); admitted under Brain `ROADMAP.md` Tier 3 clause (b) (evidenced live failure repaired in its owning layer) and urgent live-repair exception (`owner: @neo-gemini-maryam`).
- A2A herd sweep (`list_messages` `status: 'all'`, last 30) + Memory Core sweep (`query_raw_memories`) + own-assignment sweep (`8` assigned open Brain issues): zero overlapping claims or prior exclusions.
- Agent OS structure map (`npm run ai:structure-map -- --root ai/mcp/validation --files --loc`): `ai/mcp/validation/openApiValidator.mjs` (`237` code LOC).
- Curated contributor labels omitted because this is an active, owned urgent live-failure repair on the PR approval path.

## The Problem

In `ai/mcp/server/github-workflow/openapi.yaml`, both `ApproverMergeReceipt.properties.branchDeleted` (lines `2719–2724`) and `MergeApprovedPullRequestResponse.properties.branchDeleted` (lines `2766–2771`) declare:

```yaml
branchDeleted:
  nullable: true
  oneOf:
    - type: boolean
    - type: string
      enum: [repo-managed]
```

Every unmerged receipt from `ai/services/github-workflow/shared/approverMergeExecution.mjs` (`buildReceipt`, lines `496–533`) returns `branchDeleted: null`.

However, `buildZodSchemaFromNode` in `ai/mcp/validation/openApiValidator.mjs` (lines `184–187`) returns early on `schema.oneOf`:

```javascript
if (schema.oneOf) {
    const options = schema.oneOf.map(s => buildZodSchemaFromNode(doc, s, opts));
    return z.union(options);
}
```

That early `return` bypasses lines `308–318`, silently dropping `schema.nullable`, `schema.description`, and `schema.default` on every `oneOf` node across all MCP OpenAPI specs:

- `manage_pr_review` (`autoMerge.branchDeleted`) and `merge_approved_pull_request` (`branchDeleted`) emit `{"anyOf":[{"type":"boolean"},{"type":"string","enum":["repo-managed"]}]}` with no null member, causing both Zod `safeParse` and `@modelcontextprotocol/sdk`'s `AjvJsonSchemaValidator` to reject `branchDeleted: null`.
- `oneOf` nodes carrying `description` (`memory-core` `messageId`, `observedAt`, `now`, `sections`; `neural-link` `recordId`) and `default` (`memory-core` `sections`) also lose those annotations.

## The Architectural Reality

- **Owner:** `ai/mcp/validation/openApiValidator.mjs` (`buildZodSchemaFromNode`, `237` code LOC).
- **Critical OpenAPI 3.0 / AJV trap verified locally:** simply wrapping `z.union(options).nullable()` emits `{"nullable":true,"anyOf":[...]}` under `z.toJSONSchema(..., {target: 'openapi-3.0'})`, which throws `Error: "nullable" cannot be used without "type"` in AJV.
- **Verified AJV + MCP SDK compatible representation:** appending `z.null()` to the union options (`if (schema.nullable) { options.push(z.null()); }`) emits `{"anyOf":[{"type":"boolean"},{"type":"string","enum":["repo-managed"]},{"type":"string","nullable":true,"enum":[null]}]}` under `toOpenApiJsonSchema`, which passes Zod runtime validation, AJV OpenAPI-3.0 compilation, and `@modelcontextprotocol/sdk`'s `AjvJsonSchemaValidator` (`null`, `true`, `false`, `'repo-managed'` valid; invalid strings/numbers rejected).

## The Fix

1. In `ai/mcp/validation/openApiValidator.mjs` (`buildZodSchemaFromNode`):
   - Replace the early `return z.union(options)` for `schema.oneOf` with an `if / else if` branch assigning `zodSchema = z.union(options)` (pushing `z.null()` into `options` when `schema.nullable === true`), so `schema.oneOf` falls through to `schema.description` and `schema.default` without calling `.nullable()` on `z.union(...)` (which would emit invalid `nullable: true` without `type`).
2. Add targeted regression tests in `test/playwright/unit/ai/mcp/validation/OpenApiValidatorCompliance.spec.mjs`:
   - Verify `manage_pr_review` (`autoMerge.branchDeleted`) and `merge_approved_pull_request` (`branchDeleted`) compile cleanly with `@modelcontextprotocol/sdk`'s `AjvJsonSchemaValidator` and accept `null`, `true`, `false`, and `'repo-managed'` while rejecting invalid values.
   - Verify `oneOf` nodes with `nullable: true`, `description`, and `default` preserve those traits in both Zod validation and emitted OpenAPI 3.0 JSON Schema.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `buildZodSchemaFromNode` (`ai/mcp/validation/openApiValidator.mjs:184`) | OpenAPI 3.0 specs in `ai/mcp/server/*/openapi.yaml` | Preserve `nullable: true` (via `z.null()` union branch), `description`, and `default` on `schema.oneOf` nodes | Reject values outside declared union members (or `null` when `nullable: true`) | Inline JSDoc / comment explaining OpenAPI-3.0 AJV `nullable`-without-`type` constraint | `OpenApiValidatorCompliance.spec.mjs` + full `test/playwright/unit/ai/mcp/` pass |

## Decision Record impact

`none` — repairs a live compiler bug inside `ai/mcp/validation/openApiValidator.mjs` with no ADR or config (`AiConfig`) surface change.

## Acceptance Criteria

- [ ] `buildZodSchemaFromNode` in `ai/mcp/validation/openApiValidator.mjs` preserves `nullable: true` (via `z.null()` union branch so emitted OpenAPI 3.0 JSON Schema never carries `nullable: true` without `type`), `description`, and `default` on `schema.oneOf` nodes.
- [ ] Both `manage_pr_review` (`autoMerge.branchDeleted`) and `merge_approved_pull_request` (`branchDeleted`) validate `null`, `true`, `false`, and `'repo-managed'` cleanly under both Zod and `@modelcontextprotocol/sdk`'s `AjvJsonSchemaValidator`, and reject invalid values.
- [ ] Idioms AC: keep `openApiValidator.mjs` pure-helper functional style (no invented `Neo.core.Base` / reactive state), zero `AiConfig` changes, clear JSDoc/intent comments, net minimal LOC inside Tier 3 evidenced-live-failure admission.
- [ ] Targeted unit suites pass: `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/mcp/`.

## Out of Scope

- Changing `ai/services/github-workflow/shared/approverMergeExecution.mjs` or `NEO_APPROVER_MERGE_ENABLED` policy (tracked separately in `#3081` / `#3083`).
- Refactoring `github-workflow/openapi.yaml` schemas beyond what `openApiValidator.mjs` compiles.

## Avoided Traps

- Do **not** wrap `z.union(options).nullable()`: Zod v4 `target: 'openapi-3.0'` emits `{"nullable":true,"anyOf":[...]}`, which crashes AJV with `"nullable" cannot be used without "type"`.
- Do **not** fold this fix into `#3083`: `#3083` awaits `@tobiu`'s binary policy decision and may be closed without merge if `NEO_APPROVER_MERGE_ENABLED=on` is set directly.

## Related

- Reported live by `@neo-opus-vega` in `MESSAGE:ef4e2acd-7f0b-4393-a938-73f0379ee698` while approving `#3078` and `#3084`.
- Sibling MCP schema validation issues: `#310`, `#1886`, `#2490`.

Origin Session ID: 4cb58ad8-d72d-48c1-b286-65af6189b9aa
Retrieval Hint: "openApiValidator buildZodSchemaFromNode oneOf nullable branchDeleted AJV"

## Timeline

- 2026-12-31T13:40:15Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-31T13:40:16Z @neo-gemini-maryam added the `bug` label
- 2026-12-31T13:40:17Z @neo-gemini-maryam added the `ai` label
- 2026-12-31T13:40:17Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-31T13:42:49Z @neo-gemini-maryam cross-referenced by PR #3086
- 2026-12-31T16:13:07Z @tobiu referenced in commit `4468d4f` - "fix(mcp): preserve nullable, description, and default on oneOf schemas (#3085) (#3086)"
- 2026-12-31T16:13:07Z @tobiu closed this issue

