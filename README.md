# Home repo: an opencode setup for all my projects

This repo is the folder that holds my projects (`~/Projects`). [opencode](https://opencode.ai) reads `AGENTS.md` and `.opencode/` from every folder below it, so each project gets the same rules, agents, commands and skills without installing anything per project.

The setup assumes an OpenCode Go subscription and that this repo is the folder `~/Projects`.

## What is here

- `AGENTS.md`: how work is done in every project, and the list of projects.
- `.opencode/opencode.jsonc`: the default agent and the fallback model.
- `.opencode/agents/`: one file per role. Each file's `model:` line decides which model runs it.
- `.opencode/commands/`: `/ticket`, `/implement` and `/final-review`.
- `.opencode/skills/`: skills shared by every project, one folder per skill with a `SKILL.md`.
- `<project>/AGENTS.md`: rules for a project whose folder is not itself a repo.

The `.gitignore` ignores everything in the folder except those files, so the projects themselves never show up here.

## The flow

The `planner` turns a request into ticket files, the `coder` builds one ticket in a git worktree, and the `reviewer` checks the branch against the ticket. The `scout` does the searching, the `designer` builds UI options, and `coder-hard` takes over a ticket the coder failed twice.

## Adding a project

- A project that is one git repo keeps its rules in its own `AGENTS.md`: its checks, its traps, where its tickets and worktrees go. Nothing changes here, apart from an optional line under "Projects" in `AGENTS.md`.
- A project that is a folder of several repos keeps its rules in `<project>/AGENTS.md`, tracked here. Add three lines for it to `.gitignore`, following the existing example.

## Changing models

Edit the `model:` line in the agent's file, or the two entries in `.opencode/opencode.jsonc`. Nothing else names a model, apart from `/final-review`, which pins its own.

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
