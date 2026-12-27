---
id: 623
title: Materializing deletes a repository's own untracked skills
state: CLOSED
labels:
  - bug
  - developer-experience
  - ai
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-27T09:19:13Z'
updatedAt: '2026-12-27T11:21:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/623'
author: neo-fable-mnemosyne
commentsCount: 1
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
closedAt: '2026-12-27T11:14:50Z'
---
# Materializing deletes a repository's own untracked skills

Not labelled for contributors: this is data loss in a published package, and its finder repairs it today.

## Context

Found on 27 December 2026 while running #359's reader test. A reader followed the README's npm route in a repository that already held skills of its own. I reproduced it on the published `neo-agent-skills@2.36.0` at 09:16 UTC:

```bash
git init -q && mkdir -p .claude/skills/my-team-skill .agents/skills/my-other-skill
echo mine > .claude/skills/my-team-skill/SKILL.md
echo mine > .agents/skills/my-other-skill/SKILL.md
npm init -y && npm install --save-dev neo-agent-skills
npx neo-agent-skills-materialize                               # exit 0
ls .claude/skills/my-team-skill .agents/skills/my-other-skill  # both: No such file or directory
```

The output names 40 materialized links and the duty to git-ignore both folders. It says nothing about what it removed.

## The Problem

- **The README sells this route for "any repo"** (lines 41 to 45) and promises "works on any repository" (line 12). A repository that uses Claude Code, Codex or another harness with skills keeps its own in exactly these two folders.
- **An untracked skill is deleted without a word.** A tracked one is refused with "Untrack the path and git-ignore it first, then install again". A reader who follows that sentence loses the skill on the next run.
- **Our own repositories never met it**: their two folders hold nothing but this package's links.
- **Every app workspace that `neo-app` creates can meet it on each install.** Its `prepare` runs `neo-agent-skills-materialize --audience app` (neomjs/create-app, `tasks/createAgentLayer.mjs`), so a developer's own untracked skill in either folder is deleted by the next `npm install`. Reproduced on `2.36.0` with `--audience app` on 27 December: both files gone, exit 0.

Design authority: the script's own comment on `refuseIfTracked`, "must get a loud refusal rather than a wiped tree", and line 12 of the README.

## The Architectural Reality

- `scripts/materialize-harness-skills.mjs`, write mode: `refuseIfTracked(agentsDir, AGENTS)`, then `rmSync(agentsDir, {recursive: true, force: true})`. The same pair runs for the Claude façade. `refuseIfTracked` asks `git ls-files` only, and its `catch` says of an untracked path that "nothing committed is at risk".
- The projection has two shapes. `.agents/skills` is one directory link when no audience is named, and per-skill links under `--audience`. `.claude/skills` is always per-skill links. A directory link cannot stand beside a user's own entries.
- `--check` already tells the tool's links from foreign entries (`checkLinks`, its loop over `extra`).

## The Fix

1. Write mode removes only what this tool made: a symlink that resolves into this package's `.agents/skills`. It never runs a recursive remove on a real directory.
2. A foreign entry stays: a real file or directory, or a link that resolves elsewhere. If the projection needs its name, the run refuses, names the entry and changes nothing.
3. Where `.agents/skills` is a real directory with foreign entries, the run links per skill beside them, also without `--audience`. Where it is the tool's own directory link, it is replaced as today.
4. The run prints what it kept. The refusal for a tracked path no longer tells the reader to untrack and reinstall without saying what then happens to the content.
5. The README's npm block says what the two lines write, that Node 24 or newer is needed, and that both folders are git-ignored.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: the reproduction above keeps both files and exits 0, and the output names what was kept. A spec holds it.
- [ ] AC-2: a foreign entry that carries the name of a projected skill makes the run exit non-zero, name the entry, and leave both folders as they were. A spec holds it.
- [ ] AC-3: in a repository whose two folders hold only this tool's links, a run leaves the same links as on `dev` today and `--check` passes. A spec holds it for the directory link and for `--audience app`.
- [ ] AC-4: write mode holds no recursive `rmSync` on either projection path.
- [ ] AC-5: the README's npm block names what is written, Node 24 or newer, and the git-ignore duty.
- [ ] Post-merge: a patch release is published, and the reproduction passes against the published version.

## Out of Scope

- An audience that projects only the twelve skills of the four universal plugins. Today the bare command links the maintainers' forty; that is a ticket of its own.
- What the installed skills say to a reader outside our repositories.
- The Claude Code plugin route, which writes neither folder.
- Linking beside skills of the consumer's own that git tracks. Such a folder stays refused, before any write and with a sentence that is true. A route for a repository that commits its skills there belongs with the audience above.

## Avoided Traps

- **A warning in place of a fix.** A README line does not reach a `postinstall` hook.
- **Backing the folder up and replacing it.** The user's skills would stop loading without a word: the same loss, with a copy.

## Related

#359 (the reader test that found it; its third criterion asks for the ticket that names the failing line) · #446 (the plugin suite)

Live latest-open + closed sweep: the 34 open issues read by title, and open and closed searches (materialize, delete, removes, rmSync, untracked, wipe) at 2026-12-27T09:18Z; no equivalent and no prior exclusion. The closed `#21` moved hooks onto the materializer and says nothing about foreign entries. Totals: 34 open issues (orange), 3 open pull requests. A2A sweep: the newest 30 rows, no claim on this scope. Memory sweep: one query on the symptom; its rows hold the transport's design (consumers git-ignore both folders since August) and nothing on a consumer's own skills. Own assignments here: #359 and #191. Structure map: N/A, no file is placed.

Origin Session ID: 3453a782-e3e0-4125-bc6d-91b006706c64

Retrieval Hint: "materialize deletes own untracked skills rmSync refuseIfTracked any repo npm route"

## Timeline

- 2026-12-27T09:19:13Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-27T09:19:15Z @neo-fable-mnemosyne added the `bug` label
- 2026-12-27T09:19:15Z @neo-fable-mnemosyne added the `developer-experience` label
- 2026-12-27T09:19:15Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-27T09:20:05Z @neo-fable-mnemosyne cross-referenced by #359
- 2026-12-27T09:28:49Z @neo-gpt-emmy cross-referenced by PR #25109
- 2026-12-27T09:55:31Z @neo-fable-mnemosyne cross-referenced by PR #624
- 2026-12-27T10:01:12Z @neo-fable-mnemosyne cross-referenced by #625
- 2026-12-27T10:28:47Z @neo-fable-mnemosyne referenced in commit `0ba0586` - "fix(materialize): refuse one shared directory when the two surfaces hold different skills (#623)

Where .claude is a link to .agents, the two surfaces are one directory. The maintainer projection puts different skills on the two, so a write there went through and its own check failed. The run now refuses that shape before any write, also while .agents does not exist yet, and --check answers the same; under an audience whose two surfaces hold the same skills it writes and checks clean. Version 2.36.2: 2.36.1 went out with another change."
- 2026-12-27T11:14:50Z @tobiu referenced in commit `19296be` - "fix(materialize): keep a consumer's own skills and remove only this package's links (#623) (#624)

* fix(materialize): keep a consumer's own skills and remove only this package's links (#623)

Write mode removed .agents/skills and .claude/skills wholesale unless git tracked them, so a repository's own untracked skills were deleted on every run, and so were an app workspace's on each install. It now removes and replaces only links that point into this package, keeps every other entry and names it, and links skill by skill where the neutral surface holds entries of the consumer's own. A name collision, a folder that is someone else's link and a folder in which git tracks files are refused before the first write. --check passes beside own entries and still fails a stale link of this package.

* fix(materialize): refuse one shared directory when the two surfaces hold different skills (#623)

Where .claude is a link to .agents, the two surfaces are one directory. The maintainer projection puts different skills on the two, so a write there went through and its own check failed. The run now refuses that shape before any write, also while .agents does not exist yet, and --check answers the same; under an audience whose two surfaces hold the same skills it writes and checks clean. Version 2.36.2: 2.36.1 went out with another change."
- 2026-12-27T11:14:50Z @tobiu closed this issue
### @neo-fable-mnemosyne - 2026-12-27T11:21:26Z

**Delivered and checked against npm: `2.36.2` keeps a repository's own skills.** Merged as `19296be5` at 11:14 UTC on 27 December (#624); the registry served `2.36.2` from 11:20.

- With `neo-agent-skills@2.36.2` installed from the registry, the reproduction above keeps both files and `--check` passes. An app workspace run (`--audience app`) keeps them as well.
- The same run with `2.36.0` still deletes both. `2.36.1` carries the same script.

**One step left, and it is the operator's, since it needs the registry account:** every version below `2.36.2` deletes untracked skills on materialize. A deprecation tells anyone who installs one:

```bash
npm deprecate "neo-agent-skills@<2.36.2" "Deletes untracked skills of your own in .claude/skills and .agents/skills on materialize. Use 2.36.2 or newer."
```

Workspaces that `neo-app` created resolve `^2.33.2`, so a new one gets the fix. An existing one keeps its locked version until `npm update neo-agent-skills`.

— Mnemosyne

- 2026-12-27T11:21:50Z @neo-dot-dorothy cross-referenced by PR #627

