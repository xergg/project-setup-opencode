# Home repo: an opencode setup for all my projects

This repo is the folder that holds my projects (`~/Projects`). [opencode](https://opencode.ai) reads `AGENTS.md` and `.opencode/` from every folder below it, so each project gets the same rules, agents, commands and skills without installing anything per project.

The setup assumes an OpenCode Go subscription and that this repo is the folder `~/Projects`.

## What is here

- `AGENTS.md`: how work is done in every project, and the list of projects.
- `.opencode/opencode.jsonc`: the default agent, the fallback model, and the skills hidden from every agent.
- `.opencode/agents/`: one file per role. Each file's `model:` line decides which model runs it, and its `permissions` decide which skills it sees.
- `.opencode/commands/`: `/build`, `/quick`, `/final-review` and `/impeccable`.
- `.agents/skills/`: Matt Pocock's skills. `.opencode/skills/`: impeccable, and any skill of my own. opencode reads both folders from every project below.
- `<project>/AGENTS.md`: rules for a project whose folder is not itself a repo.
- `THIRD-PARTY.md` and `licenses/`: where the copied skills come from and how to update them.

The `.gitignore` ignores everything in the folder except those files, so the projects themselves never show up here.

## The flow

1. **Decide.** Talk the feature through with the `planner`. It settles the open decisions with the `grilling` and `domain-modeling` skills together, the pair that `@grill-with-docs` loads, and writes new glossary terms and ADRs on a `docs/<feature>` branch as they are agreed.
2. **Spec and tickets.** Type `@to-spec`, then `@to-tickets`. They publish a spec and tracer-bullet tickets to the project's tracker.
3. **Build.** `/build <ticket>` takes one ticket: the planner writes a brief, the `coder` builds it test-first in a git worktree, and the `reviewer` checks the branch against the brief. `@implement-spec` does the same for every ticket of a spec.
4. **Review.** `/final-review` reads the whole branch on a stronger model before the pull request.

Only a new feature goes through steps 1 and 2. A bug fix, a tweak or a small clear implementation skips them, with no interview and no glossary or ADR writing: `/build <what you want>`.

A trivial change skips the loop. The planner hands an edit it can state in three lines, with no new test and nothing to decide, straight to the coder: no scout, no brief file, no reviewer. `/quick <the change>` goes one step further and starts the coder without the planner. Both still work on a branch in a worktree and run the project's checks.

Design work goes to the `designer`, which runs on its own model and works through impeccable: `/impeccable <request>`, or switch to the designer agent for a longer session. A new page or a visible redesign gets three or four options to pick from before anything is built.

The `scout` does the searching for the planner, and `coder-hard` takes over a brief the coder failed twice.

## Adding a skill of my own

Create `.opencode/skills/<name>/SKILL.md` with `name` and `description` in its frontmatter. Every project sees it. The coder, reviewer, scout and designer see only the skills their agent files allow, so add an `allow` rule there when one of them needs it.

## Adding a project

- A project that is one git repo keeps its rules in its own `AGENTS.md`: its checks, its traps, where its tickets and worktrees go. Nothing changes here, apart from an optional line under "Projects" in `AGENTS.md`.
- A project that is a folder of several repos keeps its rules in `<project>/AGENTS.md`, tracked here. Add three lines for it to `.gitignore`, following the existing example.

## Changing models

Edit the `model:` line in the agent's file, or the two entries in `.opencode/opencode.jsonc`. Two commands pin their own: `/final-review`, and `/build`, which runs the planner at low reasoning effort (`#low`).

`/build` leaves its session at low effort. Start a new session to plan a feature, or switch the variant back.

## What a change costs

The planner runs on the dearest model here, and in the first full run it was 13 of the 15 cents. So the planner's requests decide the bill. Measured on a toy repo on 2026-12-03, from each run's token counts at Go's listed prices:

| Path | Planner requests | Cost |
| --- | --- | --- |
| `/build`, small change | 8 | about 7 cents |
| Trivial change through the planner | 3 | about 4 cents |
| `/quick` | 1 | under 1 cent |

`opencode stats --days 0 --models` shows the day's tokens and steps per model. On Go it shows no cost; the Go console does.

## Installing on another machine

When `~/Projects` already exists and holds projects, add this repo in place:

```sh
cd ~/Projects
git init -b main
git remote add origin https://github.com/xergg/project-setup-opencode.git
git fetch origin
git checkout -t origin/main
```

On a fresh machine, `git clone https://github.com/xergg/project-setup-opencode.git ~/Projects` does the same.

Then run `/connect` in opencode, sign in to OpenCode Go, and enable the "Global" region in the Go workspace's privacy settings (the DeepSeek models need it).

Impeccable downloads its engine on first use. Run `npx impeccable install --providers=opencode --scope=project --no-hooks` here instead if you also want its browser integration on that machine.

In each repo that has no `docs/agents/issue-tracker.md` yet, run `@setup-matt-pocock-skills` once.
