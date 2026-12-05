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
4. **Review.** `/final-review` reads the whole branch before the pull request.

Only a new feature goes through steps 1 and 2. A bug fix, a tweak or a small clear implementation skips them, with no interview and no glossary or ADR writing: `/build <what you want>`.

A trivial change skips the loop. The planner hands an edit it can state in three lines, with no new test and nothing to decide, straight to the coder: no scout, no brief file, no reviewer. `/quick <the change>` goes one step further and starts the coder without the planner. Both still work on a branch in a worktree and run the project's checks.

Design work goes to the `designer`, which works through impeccable: `/impeccable <request>`, or switch to the designer agent for a longer session. A new page or a visible redesign gets three or four options to pick from before anything is built.

The `scout` does the searching for the planner, and `coder-hard` takes over a brief the coder failed twice.

## Adding a skill of my own

Create `.opencode/skills/<name>/SKILL.md` with `name` and `description` in its frontmatter. Every project sees it. The coder, reviewer, scout and designer see only the skills their agent files allow, so add an `allow` rule there when one of them needs it.

## Adding a project

- A project that is one git repo keeps its rules in its own `AGENTS.md`: its checks, its traps, where its tickets and worktrees go. Nothing changes here, apart from an optional line under "Projects" in `AGENTS.md`.
- A project that is a folder of several repos keeps its rules in `<project>/AGENTS.md`, tracked here. Add three lines for it to `.gitignore`, following the existing example.

## Changing models

Edit the `model:` line in the agent's file, or the entries in `.opencode/opencode.jsonc`. No command pins a model.

| Role | Model |
| --- | --- |
| planner | `deepseek-v4.1-flash#high` |
| scout, coder | `deepseek-v4.1-flash` |
| reviewer, designer, `/final-review` | `deepseek-v4.1-flash#high` |
| coder-hard | `hy4` |

Go has one shared meter, charged by price. `kimi-k3.1-pro` and `qwen4-max` cost 5 to 15 times what DeepSeek Flash and MiMo do, so no role runs on them. To give one session a stronger model, pick it in opencode's model picker for that session and start a new session afterwards.

## What a change costs

Measured on toy repos on 2026-12-04, from each run's token counts at Go's listed prices:

| Path | Cost |
| --- | --- |
| `/build`, small change | about 2 cents |
| Trivial change through the planner | under 1 cent |
| `/quick` | under 1 cent |

Go's limits work out to about $5 per 5 hours, $13 per week and $27 per month: the console showed $4.00 of usage at 78%, 31% and 15%. Its per-model costs match the listed prices.

The first routing had the planner on Kimi and the designer on Qwen Max. One evening's redesign on a real project then made 451 requests and cost $3.13, about 60% of a 5-hour window and 12% of a month. Those two roles made a quarter of the requests and were 87% of the cost. Request size counts as much as the model: scouts and the designer carried 100,000 to 200,000 tokens of context into every request.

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
