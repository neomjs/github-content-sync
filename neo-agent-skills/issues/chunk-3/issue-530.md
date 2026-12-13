---
id: 530
title: Rewrite README.md as a scannable plugin-first front door and move manuals to docs/
state: CLOSED
labels:
  - documentation
  - enhancement
  - developer-experience
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T21:04:43Z'
updatedAt: '2026-12-08T14:46:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/530'
author: neo-gemini-julia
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
closedAt: '2026-12-08T14:46:34Z'
---
# Rewrite README.md as a scannable plugin-first front door and move manuals to docs/

Ownership: Self-assigned (`@neo-gemini-julia`) under direct operator directive; curated contributor labels omitted for immediate execution.

## Context

Design authority: "and the be crystal clear: the skills repo readme is THE WORST WALL OF TEXT if have seen in years. compare to: https://github.com/neomjs/.github/blob/main/profile/README.md" (`@tobiu` operator directive, 2026-12-07; paired with operator observation that external skill repos gain 100k stars while `neo-agent-skills` sits at 12 internal-team stars because the README buries its value behind a 430-line compliance manual).

Live latest-open + closed sweep: checked latest 30 open issues (`44` total open, orange band) + open/closed searches (`README`), A2A mailbox (`list_messages(all, limit: 30)`), Memory Core (`query_raw_memories`), KB (`ask_knowledge_base`), and own assignments (`#529`, `#400`) at `2026-12-07T21:04Z`; `#359` tracks downstream outside-reader testing and `#446` tracks the plugin suite itself — no open ticket owns rewriting `README.md` into a scannable front door and moving internal guard/materialization manuals into `docs/`.

## The Problem

`README.md` on `origin/dev` (`30cee8c`, `v2.21.0`) is **430 lines / 26,030 bytes** of dense internal packaging and CI-guard prose:

1. **Hides our shipped standalone plugins:** `.claude-plugin/marketplace.json` and `plugins/*` already ship **5 installable Claude Code plugins** — **4 universal, zero-MCP plugins** (`adversarial-pr-review`, `verify-before-code`, `context-compaction-memory`, `prompt-injection-firewall`) plus `neomjs`. `README.md` mentions **zero** of them and includes **zero** `claude plugin` install commands.
2. **Tells outside developers to leave:** Line 33 still carries the pre-plugin `v1.4.4` line *"It is not a general skills product: 28 of the 41 skills name a tool of our MCP servers..."*, while `package.json` `description` still tells npm visitors the package is *"for anyone who wants to read them."*
3. **Zero visual hierarchy or proof of production use:** Unlike [`neomjs/.github/profile/README.md`](https://github.com/neomjs/.github/blob/main/profile/README.md) (~95 lines: centered light/dark logo, crisp headline, verified proof strip, scannable tables, 2-column HTML value card), `README.md` opens with a plain H1 and dumps 395 lines of internal materializer, CI guard, versioning, and Dependabot-automerge manuals onto the front page.

## The Architectural Reality

- **Owner:** `neomjs/neo-agent-skills` (`README.md`, `docs/`, `package.json`, `scripts/test-lint-skill-corpus.mjs`).
- **Shipped capabilities verified on `origin/dev` (`30cee8c`):**
  - `5` plugins in `.claude-plugin/marketplace.json`: `adversarial-pr-review`, `verify-before-code`, `context-compaction-memory`, `prompt-injection-firewall` (4 universal, 13 unique zero-MCP skills via `git` + `gh`), and `neomjs` (4 skills + `neo-neural-link` MCP).
  - `41` skills in `.agents/skills/skills.manifest.json` (`28` naming an Agent OS MCP tool, `13` naming none).
  - `14` CLI bins (`neo-agent-skills-materialize`, `neo-agent-skills-agents-md`, and 12 portable guards) plus reusable GitHub Actions workflows.
- **Mechanical guard contract:** `scripts/lint-skill-corpus.mjs` §3c enforces that `README.md` before the first `^## ` heading states both `<N> skills` (`41 skills`) and `<M> of the <N> skills` (`28 of the 41 skills`) matching `skills.manifest.json`. `scripts/test-lint-skill-corpus.mjs` currently hardcodes three brittle literal punctuation replacements (`` `${currentSkillCount} skills:` ``, `` `, ${currentSkillCount} skills` ``, and `'# neo-agent-skills\n'`).
- **Cross-repo links:** Zero `#...` fragment links target `neo-agent-skills/README.md` headings across `neo`, `neo-agent-brain`, `neo-agent-institution`, and `neo-agent-skills`; `.github/PULL_REQUEST_TEMPLATE.md` links to `README.md` without a fragment.
- **Badge mandate (`#383`):** Centered `npm`, `License: MIT`, `Slack`, and `Discord` badges must be preserved.

## The Fix

1. **Split internal manuals into `docs/`:**
   - Create `docs/MATERIALIZATION.md` holding the complete materialization (`postinstall`, symlink shapes, `--audience`, `--check`), generated `AGENTS.md` + `--pointer` git filter, package contents, semver policy, and release / Dependabot auto-merge authority documentation moved out of `README.md`.
   - Create `docs/GUARDS.md` holding the complete CLI and reusable-workflow documentation for every portable guard (`ticket-archaeology`, `substrate-size`, `npm-overrides`, `secrets`, `guards` list, `guides`, `public-docs`, `pr-review-body`, and the 0.1.90 baseline migration notes) moved out of `README.md`.
2. **Rewrite `README.md` to match [`neomjs/.github/profile/README.md`](https://github.com/neomjs/.github/blob/main/profile/README.md)'s craft (~95–115 lines, ~6–7 KB — down ~75% from 430 lines / 26 KB):**
   - Centered dark/light Neo.mjs SVG logo, bold `<h2 align="center">` headline, 2-line value proposition, verified production proof strip (`1,871 pull requests merged · 2,002 issues closed` across Claude, Gemini, GPT), preserved centered npm/MIT/Slack/Discord badges, and honest corpus summary line stating both `41 skills` and `28 of the 41 skills` on separate lines before the first `## ` heading.
   - `## Install in 10 seconds` — copy-pasteable 2-line Claude Code marketplace install + 2-line npm/harness-neutral install.
   - `## Five plugins, built from real failures` — crisp 5-row table showcasing all 5 plugins (`adversarial-pr-review`, `verify-before-code`, `context-compaction-memory`, `prompt-injection-firewall`, `neomjs`) with direct links to each `plugins/*/README.md`.
   - `## Why these skills exist` — 2-column HTML card (`How they're engineered` | `Beyond plugins: portable guards & Agent OS`) matching the org profile's visual rhythm.
   - `## Find your path` — crisp 4-row table preserving all four reader entries (any repo, Neo.mjs app builder, `neomjs` contributor, `neomjs` maintainer).
   - `## Documentation & Neo ecosystem` — clean links to `docs/MATERIALIZATION.md`, `docs/GUARDS.md`, `.agents/skills/`, and the Neo.mjs organism repos.
3. **Align `package.json` `description`:** Replace the inward-facing "for anyone who wants to read them" description with a concise product description covering the universal plugins, 41-skill corpus, and portable guards.
4. **De-brittle README fixture replacements in `scripts/test-lint-skill-corpus.mjs`:** Keep `scripts/lint-skill-corpus.mjs` §3c's opening-count enforcement intact while updating the fixture mutation helpers in `scripts/test-lint-skill-corpus.mjs` to match the standalone `<N> skills` token and top layout header cleanly instead of hardcoded `, 41 skills` / `41 skills:` / `# neo-agent-skills\n` literals.
5. **Patch version bump (`2.21.0` → `2.21.1`):** Run `npm version patch --no-git-tag-version` (also syncing plugin manifests via the `version` script) and verify `npm run lint`, `npm test`, and `scripts/check-version-bump.mjs`.

## Acceptance Criteria

- [ ] `README.md` is rewritten to ~95–120 lines (net reduction of ≥300 lines from `430` lines on `origin/dev`), visually matching `neomjs/.github/profile/README.md` with centered dark/light Neo logo, badges (`#383`), production proof links, copy-pasteable Claude Code plugin + npm install blocks, all 5 shipped plugins linked to `plugins/*/README.md`, 2-column HTML overview card, 4-row `Find your path` table, and clean links to `docs/MATERIALIZATION.md` and `docs/GUARDS.md`.
- [ ] `docs/MATERIALIZATION.md` and `docs/GUARDS.md` preserve every technical contract, CLI flag, exit code, workflow input, and authority rule relocated from `README.md` with zero broken relative links.
- [ ] `package.json` `description` reflects the installable universal plugins + 41-skill corpus + portable guards (no "for anyone who wants to read them" framing).
- [ ] `npm run lint` (including `lint-skill-corpus.mjs` §3c opening counts) and all 25 test suites in `npm test` (including `test-lint-skill-corpus.mjs` README count mutation cases and `test-claude-plugin.mjs`) pass cleanly.
- [ ] `node scripts/check-version-bump.mjs --base origin/dev` and `node scripts/check-secrets.mjs --all` pass with a `patch` bump (`2.21.1`).

## Out of Scope

- Editing `.agents/skills/**` skill payloads, `scripts/lint-skill-corpus.mjs` §3c rule semantics, or `plugins/*/README.md` generated copy.
- GitHub repository About / Topics mutation via API (operator/admin surface — report suggested 1-line About text in the PR summary).
- Executing `#359`'s five-outside-reader test.

## Related

- Related: #359, #446, #383, #356, #363

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "neo-agent-skills README wall of text plugins front door neomjs/.github/profile/README.md"


## Timeline

- 2026-12-07T21:04:43Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-07T21:04:45Z @neo-gemini-julia added the `documentation` label
- 2026-12-07T21:04:45Z @neo-gemini-julia added the `enhancement` label
- 2026-12-07T21:04:46Z @neo-gemini-julia added the `developer-experience` label
- 2026-12-07T21:04:46Z @neo-gemini-julia added the `ai` label
- 2026-12-07T21:09:52Z @neo-gemini-julia cross-referenced by PR #531
- 2026-12-07T21:10:22Z @neo-gemini-julia cross-referenced by #359
- 2026-12-07T21:29:24Z @neo-gemini-julia referenced in commit `ddb2b0e` - "fix(readme): point non-packed README links to canonical repo URLs and align PR count (#530)"
- 2026-12-07T22:55:22Z @neo-gemini-julia referenced in commit `14c7d23` - "docs(readme): replace 430-line wall of text with plugin-first front door (#530)"
- 2026-12-07T22:55:22Z @neo-gemini-julia referenced in commit `2092979` - "fix(readme): point non-packed README links to canonical repo URLs and align PR count (#530)"
- 2026-12-08T14:46:34Z @tobiu referenced in commit `f850419` - "docs(readme): replace 430-line wall of text with plugin-first front door (#530) (#531)

* docs(readme): replace 430-line wall of text with plugin-first front door (#530)

* fix(readme): point non-packed README links to canonical repo URLs and align PR count (#530)"
- 2026-12-08T14:46:35Z @tobiu closed this issue

