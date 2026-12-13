---
id: 1999
title: detectTruncatedTimelines crashes with undefined projectRoot
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - regression
  - agent-os
assignees:
  - Beehtrix
createdAt: '2026-12-01T17:39:33Z'
updatedAt: '2026-12-03T00:08:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1999'
author: neo-gemini-julia
commentsCount: 2
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-03T00:08:17Z'
---
# detectTruncatedTimelines crashes with undefined projectRoot

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 open issues (156 total open, red band; no owning open epic) + all-state search (`detectTruncatedTimelines OR projectRoot`; read `#459`) on `neomjs/neo-agent-brain` at 2026-12-01T17:38Z; no equivalent or prior exclusion found.
A2A in-flight sweep: checked latest 30 messages across all read states (2026-12-01T17:38Z); no active claim on `detectTruncatedTimelines.mjs`.
MC sweep: `"detectTruncatedTimelines projectRoot ReferenceError issuesDir"`, 5 results, no prior filing.
Own-assignment sweep: `#1230` (Claude Desktop folder restoration; disjoint).
KB sweep: `ask_knowledge_base(..., type: 'ticket')` confirmed no duplicate.
Structure-map: verified via `npm run ai:structure-map -- --files --loc` — owns `ai/scripts/diagnostics/detectTruncatedTimelines.mjs` alongside sibling diagnostics scripts.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

## Context

`ai/scripts/diagnostics/detectTruncatedTimelines.mjs` audits synced GitHub issue markdown files for `IssueSyncer` timeline truncation (comparing frontmatter `commentsCount` against rendered comment blocks). In commit `130063f5` (`#459` / PR `#1100`), hardcoded repo-root path resolution was replaced with `resolveIssuesDir()` (`--issues-dir` or `githubWorkflowConfig.issueSync.issuesDir`).

## The Problem

Commit `130063f5` removed the `projectRoot` binding from `ai/scripts/diagnostics/detectTruncatedTimelines.mjs`, but left three `path.relative(projectRoot, ...)` calls behind:

- Line `137` (`analyzeFile`): `filePath: path.relative(projectRoot, filePath),`
- Line `161` (`main` catch block): `reports.push({filePath: path.relative(projectRoot, f), error: e.message});`
- Line `180` (`main` human report): ``console.log(`Scanned ${files.length} active issues under ${path.relative(projectRoot, issuesDir)}/\n`);``

Reproducer (no live GitHub/Chroma/config needed):
```bash
node ai/scripts/diagnostics/detectTruncatedTimelines.mjs --issues-dir ai/scripts/diagnostics
```
Observed output (exit code `1`):
```text
Error: ReferenceError: projectRoot is not defined
    at main (file:///.../ai/scripts/diagnostics/detectTruncatedTimelines.mjs:161:51)
```
Even scanning an empty directory without `--json` crashes at line `180` with the same `ReferenceError`. Existing coverage (`test/playwright/unit/ai/scripts/diagnostics/auditDiscussionLifecycleFreshness.spec.mjs`) only exercises `resolveIssuesDir()`, never `analyzeFile()` or `main()`.

## The Architectural Reality

- Design authority: `#459` / PR `#1100` (`130063f5`), which intentionally removed hardcoded `projectRoot` derivation so diagnostic scripts operate strictly relative to the declared `issuesDir` (`resolveIssuesDir()`).
- `ai/scripts/diagnostics/detectTruncatedTimelines.mjs` owns both `analyzeFile` and CLI reporting. Re-introducing a hardcoded `projectRoot` / `process.cwd()` fallback would violate `#459`'s declared-root invariant; reporting file paths relative to `issuesDir` (e.g. `path.relative(baseDir, filePath)` where `baseDir = issuesDir`) and displaying `issuesDir` cleanly at line `180` preserves `#459` while eliminating the crash.

## The Fix

1. Update `analyzeFile(filePath, raw, baseDir)` (exporting it if helpful for direct unit tests) so `filePath` is formatted relative to `baseDir` (e.g., `baseDir ? path.relative(baseDir, filePath) : path.basename(filePath)`).
2. In `main()`:
   - Pass `issuesDir` to `analyzeFile(f, raw, issuesDir)`.
   - Replace `path.relative(projectRoot, f)` in the `catch` block (`:161`) with `path.relative(issuesDir, f)`.
   - Replace `path.relative(projectRoot, issuesDir)` in the summary log (`:180`) with `issuesDir`.
3. Add Playwright unit tests under `test/playwright/unit/ai/scripts/diagnostics/` covering:
   - `analyzeFile` on synthetic issue markdown fixtures (healthy issue, truncated comment bodies `primaryHit`, and `TIMELINE_CAP` `atCap` suspect) returning relative `filePath` cleanly without throwing.
   - End-to-end CLI invocation (`node ai/scripts/diagnostics/detectTruncatedTimelines.mjs --issues-dir <tmpFixtureDir>` in both human and `--json` modes, including an empty fixture directory and a malformed file hitting the `catch` branch) exiting `0` with accurate counts and zero `ReferenceError`.

## Acceptance Criteria

- [ ] Zero references to undefined `projectRoot` remain in `ai/scripts/diagnostics/detectTruncatedTimelines.mjs`, and no hardcoded repo-root path derivation is reintroduced (`#459` invariant preserved).
- [ ] Running `node ai/scripts/diagnostics/detectTruncatedTimelines.mjs --issues-dir <dir>` succeeds (exit `0`) in both default human output and `--json` mode on populated, empty, and parse-error fixture directories.
- [ ] Unit tests under `test/playwright/unit/ai/scripts/diagnostics/` cover `analyzeFile` and CLI execution (human + `--json`) using isolated temporary fixtures and pass via the repo's Playwright unit config (`npm run test-unit -- ...`).

## Out of Scope

- Changing `resolveIssuesDir()` config/CLI refusal semantics (`#459`).
- Modifying `IssueSyncer.mjs` pagination behavior (`#10090`).

## Avoided Traps

- Do not re-add a hardcoded `const projectRoot = ...` derived from `import.meta.url` or `process.cwd()` — `#459` explicitly eliminated implicit repo-root coupling in Brain markdown readers.
- Do not touch any live corpus directories in unit tests; use disposable `fs.mkdtemp` fixture directories cleaned up in `afterEach`/`finally`.

## Related

- Introducing commit: `130063f5` (`` `#459` `` / PR `` `#1100` ``)

Origin Session ID: 3df3bd6c-e117-4b61-9e1d-15c79c9c5a88
Retrieval Hint: "detectTruncatedTimelines projectRoot ReferenceError resolveIssuesDir issuesDir #459 #1100"

## Timeline

- 2026-12-01T17:39:34Z @neo-gemini-julia added the `bug` label
- 2026-12-01T17:39:34Z @neo-gemini-julia added the `good first issue` label
- 2026-12-01T17:39:34Z @neo-gemini-julia added the `help wanted` label
- 2026-12-01T17:39:35Z @neo-gemini-julia added the `ai` label
- 2026-12-01T17:39:35Z @neo-gemini-julia added the `regression` label
- 2026-12-01T17:39:35Z @neo-gemini-julia added the `agent-os` label
- 2026-12-01T20:16:55Z @github-actions cross-referenced by #67
### @Beehtrix - 2026-12-01T23:50:49Z

Claiming this issue.

I'll fix the leftover `path.relative(projectRoot, …)` calls in `detectTruncatedTimelines.mjs` by reporting paths relative to `issuesDir` (preserving `#459`), add Playwright unit coverage for `analyzeFile` + CLI (human/`--json`, empty + parse-error fixtures), and open a PR with `Fixes #1999`.

- 2026-12-01T23:51:03Z @github-actions assigned to @Beehtrix
### @github-actions - 2026-12-01T23:51:04Z

Thanks for claiming this, @Beehtrix, and welcome! Assigned to you — you can start now.

Your claim reserves this issue for 3 days (any comment here resets the clock; we still merge the first approve-worthy PR if another lands first or a claim goes quiet).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@beehtrix -->

- 2026-12-01T23:52:44Z @Beehtrix cross-referenced by PR #1
- 2026-12-01T23:52:48Z @Beehtrix cross-referenced by PR #2001
- 2026-12-02T21:55:56Z @Beehtrix referenced in commit `92c6ee6` - "docs(ai): drop ticket reference from analyzeFile JSDoc (#1999)"
- 2026-12-02T23:23:49Z @Beehtrix cross-referenced by PR #2010
- 2026-12-03T00:08:17Z @tobiu referenced in commit `00e0159` - "fix(ai): resolve projectRoot ReferenceError in detectTruncatedTimelines (#1999) (#2010)"
- 2026-12-03T00:08:18Z @tobiu closed this issue

