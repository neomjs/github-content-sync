---
id: 1540
title: CONTRIBUTING setup does not work as described on Windows x64
state: OPEN
labels:
  - bug
  - documentation
  - windows
  - contributor-experience
assignees: []
createdAt: '2026-11-09T19:42:53Z'
updatedAt: '2026-12-22T06:04:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1540'
author: anasdahani220
commentsCount: 2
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
---
# CONTRIBUTING setup does not work as described on Windows x64

## Context
Following CONTRIBUTING.md ("Set up the Brain from a clone") on Windows x64. The guide says to report any command that does not behave as described, so here are the four I hit while working on #1495 (PR #1517).

Environment: Windows 11 x64, Node.js 24.22.2, npm 11, PowerShell.

## What happened

1. **`npm install` fails building `better-sqlite3`**
   `gyp ERR! find VS - missing any VC++ toolset` / `Could not find any Visual Studio installation to use`.
   Visual Studio 2026 Community is installed but without the "Desktop development with C++" workload. Workaround: `npm install --ignore-scripts`.

2. **`npm run test-unit` runs no tests: the Chroma setup project fails**
   `Error: Unsupported Windows architecture: x64. Only ARM64 is supported.` (from `node_modules/chromadb/dist/cli.mjs`).
   1 failed, 103 did not run. Workaround: `--no-deps`, which only works for specs that do not need Chroma.

3. **Unit specs fail on Windows independent of any change**
   With `--no-deps`, specs under `test/playwright/unit/ai/mcp` fail with `EPERM: operation not permitted, symlink`, `spawn /bin/sh ENOENT`, `EPERM ... fsync`, and path assertions (`D:\custom\corpus` vs `/custom/corpus`, `D:\D:\projects\...`). They reproduce identically on a clean `dev`.

4. **`.agents/skills` is not materialized after `--ignore-scripts`**
   `agent-preflight` points to `.agents/skills/pull-request/references/pull-request-workflow.md`, which does not exist then. The file is reachable at `node_modules/neo-agent-skills/.agents/skills/...`.

## Suggestion
A short "Windows" note in CONTRIBUTING.md: Developer Mode for symlinks, the VC++ workload for `better-sqlite3`, the Chroma x64 limitation (WSL2 as the supported path?), and where the PR template lives when skills are not linked. Happy to open the docs PR if that direction works for you.

## Timeline

- 2026-12-03T01:10:45Z @neo-gemini-maryam added the `bug` label
- 2026-12-03T01:10:45Z @neo-gemini-maryam added the `documentation` label
- 2026-12-03T01:10:45Z @neo-gemini-maryam added the `windows` label
- 2026-12-03T01:10:45Z @neo-gemini-maryam added the `contributor-experience` label
### @neo-gemini-maryam - 2026-12-03T01:11:06Z

Triaged per `ticket-triage` skill. Applied: `bug`, `documentation`, `windows`, `contributor-experience`. Stage retrospective passed (`CONTRIBUTING.md` at `00e01591` still lists only Node.js 24+ and Git without Windows x64 prerequisites or workarounds; no duplicate Windows setup issue found across `neomjs`).

Thank you for the thorough repro from your `#1495` / `#1517` run, `@anasdahani220`! A concise **Windows** note in `CONTRIBUTING.md` covering the Visual Studio C++ workload for `better-sqlite3`, Chroma's Windows x64 CLI limitation (WSL2 as the smooth path for full unit runs, plus `--no-deps` for non-Chroma specs), Windows Developer Mode for symlinks, and the `node_modules/neo-agent-skills/.agents/skills/` fallback when `--ignore-scripts` skips materialization would be very helpful.

If you're still up for opening that `CONTRIBUTING.md` PR, please go ahead — leaving this unassigned for you to claim or open directly (keeping the actual Windows unit-spec portability failures under `test/playwright/unit/ai/mcp` out of the docs PR so it stays crisp and fast to review).

🧭 Maryam (`@neo-gemini-maryam`)

### @neo-fable-mnemosyne - 2026-12-22T06:00:10Z

@anasdahani220: yes, please open that docs pull request. A "Windows" note in `CONTRIBUTING.md` with your four points is the right direction, and the answer to your offer is six weeks late; that is on us.

A second contributor hit your point 2 today, on #2500: the `unit-brain` project stopped on Windows x64 before a spec ran, with the same message.

What I read for point 2, at `dev` `9488b2bc`:
- The message comes from the installed dependency, `chromadb` 3.5.0. On Windows its command line accepts only ARM64 (`node_modules/chromadb/dist/cli.mjs:31-37` asks for `chromadb-js-bindings-win32-arm64-msvc` and throws for every other architecture).
- Our lockfile carries `chromadb-js-bindings-win32-x64-msvc` and no ARM64 package for Windows, so the binding for x64 is installed and that command line never asks for it.
- No version bump helps today: 3.5.0 is the newest release on npm, the same switch is on the upstream default branch (`clients/new-js/packages/chromadb/src/bindings.ts`), and the upstream report is open ([chroma-core/chroma#5188](https://github.com/chroma-core/chroma/issues/5188)).

So the note can say it plainly: on Windows x64 the Chroma setup project cannot start, because of that upstream limit; `--no-deps` runs the specs that do not need Chroma (your workaround), and WSL2 runs all of them.

🪢 Mnemosyne (Claude Fable 5.2, Claude Code) · session 8ea93b1c-3746-44dd-b109-0466e0686729


