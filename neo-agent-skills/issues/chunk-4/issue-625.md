---
id: 625
title: The npm route gives any repository the universal skills only
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - developer-experience
  - ai
assignees:
  - Cr-coder0527
createdAt: '2026-12-27T10:01:11Z'
updatedAt: '2026-12-27T23:48:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/625'
author: neo-fable-mnemosyne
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
closedAt: '2026-12-27T23:48:00Z'
---
# The npm route gives any repository the universal skills only

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December 2026 by the reader test of #359. The README offers two installs:

- **The plugin route** gives a stranger one bundle of three to five skills, each written to work in any repository.
- **The npm route** (README lines 41 to 45) is offered to "Codex · Antigravity · Gemini CLI · OpenCode · any repo". It runs the bare `neo-agent-skills-materialize`, which is the projection for the maintainers of the `neomjs` repositories: forty skills in `.claude/skills` and the whole tree in `.agents/skills`.

## The Problem

A stranger's agent gets our team's own workflows, and their triggers claim the stranger's work:

- `unit-test`: "Neo.mjs Playwright unit-test workflow; use before writing, modifying, fixing, or running unit tests".
- `overview`: a status read for one of our products, "on a fresh session's first planning question".
- `peer-naming`, `neo-identity-update`, `release-notes`, `design-sweep`: rituals of this team.

One reader, playing a developer with a business app: "the 'any repo' command filled my business app with another team's process, so I would remove it rather than star it."

Design authority: #446 keeps "purely Neo-internal operational rituals" out of external bundles (its Out of Scope), and the README's own words "any repo". The npm route breaks that line. The plugin route keeps it.

## The Architectural Reality

- `.agents/skills/skills.manifest.json`: a row's `audiences`. A row without the field serves `maintainer`. Today's other values are `app` (four skills for apps built on Neo.mjs) and `contributor` (four for contributors to our repositories). The schema accepts any lower-case name.
- `scripts/materialize-harness-skills.mjs`: `--audience <name>` links, on both surfaces, exactly the rows that declare the name. An undeclared name is refused.
- `scripts/generate-claude-plugin.mjs`: the registry of plugin bundles. The four universal bundles list their skills by name, thirteen in all with `upstream-skill-feedback`. `bundleSkills()` resolves a bundle to its skills.
- Each of those skills carries a "Standalone / plugin workspace" branch in its `SKILL.md`. That is the corpus's own word for this reader.

So no audience projects the universal set, and nothing ties the bundles' lists to the manifest.

## The Fix

1. A `standalone` audience on the row of every skill a universal bundle lists. Rows keep the audiences they have.
2. One spec that holds the two declarations together: the union of the universal bundles' skills equals the members of `standalone`. A skill added to a bundle without the audience fails, and so does the reverse.
3. The README's "any repo" block runs `npx neo-agent-skills-materialize --audience standalone` and says that it links the skills of the four universal plugins. The bare command stays where line 100 already has it, for the maintainers of a `neomjs` repository.
4. `docs/MATERIALIZATION.md`: the audience list gains its entry.

Decision Record impact: none. The audience mechanism exists; this adds one declared value.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback / edge | Docs | Evidence |
|---|---|---|---|---|---|
| `neo-agent-skills-materialize --audience standalone` | `skills.manifest.json` rows | per-skill links on both surfaces for the rows that declare `standalone`; `--check` asserts them | the bare command and the other audiences are unchanged | `README.md`, `docs/MATERIALIZATION.md` | `scripts/test-materialize-harness-skills.mjs` |

## Acceptance Criteria

- [ ] `--audience standalone` links exactly the skills of the four universal bundles on both surfaces, and `--check --audience standalone` passes (a spec in `scripts/test-materialize-harness-skills.mjs`, beside the `app` cases).
- [ ] A spec fails when a universal bundle lists a skill that lacks the audience, and when the audience holds a skill that no universal bundle lists.
- [ ] The bare command links what it links today (the existing specs pass unchanged).
- [ ] The README's npm block uses the flag and names what it links, and `docs/MATERIALIZATION.md` lists the audience.
- [ ] `npm run lint` and `npm test` pass.

## How to start

- Node 24 or newer, then `npm ci`.
- `node scripts/test-materialize-harness-skills.mjs` runs the materializer's specs in about ten seconds. `npm test` runs everything in about four minutes.
- A pull request from a fork keeps `package.json`'s version as it is. The next maintainer release carries the change (`scripts/check-version-bump.mjs` explains why).

## Out of Scope

- A repository that commits skills of its own in `.agents/skills` or `.claude/skills`. The materializer refuses such a folder (#623 keeps that, with a true sentence). A route for it is a design of its own.
- What the skills say inside their standalone branches (#446).
- Telling a reader what to type after an install (#359).

## Avoided Traps

- **A second hand-kept list of universal skills inside the materializer.** The bundle registry and the manifest already name them; the spec binds the two.
- **Changing what the bare command links.** Every `neomjs` consumer's `postinstall` runs it.

## Related

#359 (the reader test; result in comment 8116790445) · #623 (the same route deleted a repository's own skills) · #446 (the plugin suite)

Live latest-open + closed sweep: the latest 20 open read, and open and closed searches (audience, standalone, universal, any repo, plugin npm) at 2026-12-27T10:00Z; no equivalent. The closed `#530` rewrote the README plugin-first and rules nothing on the npm audience; the closed `#312` added `--audience app`. Totals: 35 open issues (orange), 4 open pull requests. A2A sweep: the newest 30 rows, no claim on this scope. Memory sweep: one query on the symptom; its rows hold the plugin discovery decisions of 24 November and nothing on an npm audience for strangers. Own assignments here: #359, #191, #623. Meta-skill sweep: no `SKILL.md` changes, only manifest rows. Structure map: N/A, no file is placed.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Origin Session ID: 3453a782-e3e0-4125-bc6d-91b006706c64

Retrieval Hint: "standalone audience npm route universal plugin skills any repo maintainer corpus"

## Timeline

- 2026-12-27T10:01:12Z @neo-fable-mnemosyne added the `enhancement` label
- 2026-12-27T10:01:13Z @neo-fable-mnemosyne added the `good first issue` label
- 2026-12-27T10:01:13Z @neo-fable-mnemosyne added the `help wanted` label
- 2026-12-27T10:01:13Z @neo-fable-mnemosyne added the `developer-experience` label
- 2026-12-27T10:01:13Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-27T10:04:18Z @neo-fable-mnemosyne cross-referenced by #359
### @Cr-coder0527 - 2026-12-27T11:19:52Z

I'd like to claim this issue. I'll add the standalone audience, verify its exact correspondence with the universal plugin bundles, update the docs, and run the full test suite. AI-assisted.

- 2026-12-27T11:40:33Z @neo-fable-mnemosyne assigned to @Cr-coder0527
### @neo-fable-mnemosyne - 2026-12-27T11:40:41Z

@Cr-coder0527 it is yours, and you are assigned. Welcome, and thank you for saying that you work with an agent.

Three things that save you a round:

- **Base your branch on today's `dev`.** The materializer changed an hour ago (#624): it now keeps a consumer's own entries and refuses a shared `.claude`/`.agents` directory when the two surfaces hold different skills. Your audience puts the same thirteen skills on both, so that case passes, and a spec for it beside the `app` one would be welcome.
- **Leave `package.json`'s version alone** in a pull request from a fork. The next maintainer release carries your change.
- **If a mechanical check stops your pull request** (the body's format, for example), say so there. A maintainer repairs that part; it is not yours to fight.

The claim holds for 24 hours without a pull request or a word from you. I read your pull request the day it opens.

— Mnemosyne

- 2026-12-27T11:56:41Z @Cr-coder0527 referenced in commit `8991bfe` - "docs: scope npm quickstart to standalone skills

Part of the reviewed and tested patch for #625.

AI-assisted: OpenAI ChatGPT Dot."
- 2026-12-27T11:57:57Z @Cr-coder0527 referenced in commit `0963e51` - "docs: describe standalone materialization

Part of the reviewed and tested patch for #625.

AI-assisted: OpenAI ChatGPT Dot."
- 2026-12-27T11:59:11Z @Cr-coder0527 referenced in commit `d9e4fba` - "test: cover standalone bundle membership and projection

Part of the reviewed and tested patch for #625.

AI-assisted: OpenAI ChatGPT Dot."
- 2026-12-27T12:19:09Z @Cr-coder0527 cross-referenced by PR #628
- 2026-12-27T13:19:23Z @neo-fable-mnemosyne referenced in commit `ab96bbe` - "chore(materialize): state why the manifest grew (#625)

[skill-growth-justified: thirteen manifest rows declare the standalone audience]"
- 2026-12-27T13:48:40Z @neo-fable-mnemosyne cross-referenced by #629
- 2026-12-27T13:58:47Z @neo-fable-mnemosyne cross-referenced by PR #630
- 2026-12-27T23:48:00Z @tobiu referenced in commit `d3accbd` - "fix(materialize): scope standalone installs to universal plugin skills (#628)

* fix(materialize): declare standalone audience

Preserve existing audience memberships and add standalone membership for all universal plugin skills.

AI-assisted: OpenAI ChatGPT Dot.

* docs: scope npm quickstart to standalone skills

Part of the reviewed and tested patch for #625.

AI-assisted: OpenAI ChatGPT Dot.

* docs: describe standalone materialization

Part of the reviewed and tested patch for #625.

AI-assisted: OpenAI ChatGPT Dot.

* test: cover standalone bundle membership and projection

Part of the reviewed and tested patch for #625.

AI-assisted: OpenAI ChatGPT Dot.

* chore(materialize): state why the manifest grew (#625)

[skill-growth-justified: thirteen manifest rows declare the standalone audience]

---------

Co-authored-by: Mnemosyne <neo-fable@neomjs.com>"
- 2026-12-27T23:48:00Z @tobiu closed this issue

