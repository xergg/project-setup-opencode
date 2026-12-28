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

Design work goes to the `designer`, which works through impeccable: `/impeccable <request>`, or switch to the designer agent for a longer session. One session covers one surface, and that surface still gets three or four standalone comps to pick from before any route or shared component changes. A request that spans several surfaces is split, one session per surface.

The `scout` does the searching for the planner. If the coder fails the same brief twice, the planner stops and reports the open findings instead of escalating to another model.

## Adding a skill of my own

Create `.opencode/skills/<name>/SKILL.md` with `name` and `description` in its frontmatter. Every project sees it. The coder, reviewer, scout and designer see only the skills their agent files allow, so add an `allow` rule there when one of them needs it.

## Adding a project

- A project that is one git repo keeps its rules in its own `AGENTS.md`: its checks, its traps, where its tickets and worktrees go. Nothing changes here, apart from an optional line under "Projects" in `AGENTS.md`.
- A project that is a folder of several repos keeps its rules in `<project>/AGENTS.md`, tracked here. Add three lines for it to `.gitignore`, following the existing example.

## Changing models

Edit the `model:` line in the agent's file, or the entries in `.opencode/opencode.jsonc`. No command pins a model.

| Role | Model |
| --- | --- |
| planner, builder, coder, reviewer, orchestrator, `/final-review` | `deepseek-v4.1-flash#max` |
| scout, explore, general | `deepseek-v4.1-flash#low` |
| designer | `glm-5.3#max` |

Almost every role is pinned to DeepSeek V4.1 Flash on Go; only the designer runs on GLM-5.3, reserved for design work. Go has one shared meter, charged by price: GLM-5.3 costs roughly 7 to 9 times DeepSeek Flash per token, so designer sessions are the expensive ones. To give one session a stronger model, pick it in opencode's model picker for that session and start a new session afterwards.

## What a change costs

Measured on toy repos on 2026-12-04, from each run's token counts at Go's listed prices:

| Path | Cost |
| --- | --- |
| `/build`, small change | about 2 cents |
| Trivial change through the planner | under 1 cent |
| `/quick` | under 1 cent |

With almost every role on DeepSeek V4.1 Flash (the designer excepted, on GLM-5.3), Go's limits are $20 per 5 hours, $50 per week and $100 per month; its per-model costs match the listed prices. An earlier reading of $4.00 at 78%, 31% and 15% worked out to about $5, $13 and $27 because the roles then used Kimi and Qwen, whose lower per-model limits fill the shared meter faster. DeepSeek counts at 2× on weekdays from 01:00–04:00 and 06:00–10:00 UTC, so a long morning session (06:00–10:00 in Lisbon in winter) uses the allowance twice as fast. Go Plus doubles the DeepSeek limit to $200 for four times the price, so it is not worth it while every role stays on Flash; use Extra Usage for an occasional overflow.

The first routing had the planner on Kimi and the designer on Qwen Max. One evening's redesign on a real project then made 451 requests and cost $3.13, about 60% of a 5-hour window and 12% of a month under that mix. Those two roles made a quarter of the requests and were 87% of the cost. On the all-DeepSeek routing the same evening is about 16% of a 5-hour window and 3% of a month. Request size still counts as much as the model: scouts and the designer carried 100,000 to 200,000 tokens of context into every request.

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
