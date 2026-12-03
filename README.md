# opencode setup for the TheRPGClub workspace

A multi-model [opencode](https://opencode.ai) setup that sits in the folder above the project repos (`api/`, `www/`, `bot/`). opencode reads `AGENTS.md` and `.opencode/` from every folder below this one, so the same rules and agents apply in each repo and worktree.

The setup assumes an OpenCode Go subscription and the folder path `~/Projects/TheRPGClub`.

## What is here

- `AGENTS.md`: the rules every agent gets.
- `.opencode/opencode.jsonc`: the default agent and the fallback model.
- `.opencode/agents/`: one file per role. Each file's `model:` line decides which model runs it.
- `.opencode/commands/`: `/ticket`, `/implement` and `/final-review`.

The flow: the `planner` turns a request into tickets under `specs/<feature>/issues/`, the `coder` builds one ticket in a git worktree, and the `reviewer` checks the branch against the ticket. The `scout` does the searching, the `designer` builds UI options, and `coder-hard` takes over a ticket the coder failed twice.

## Changing models

Edit the `model:` line in the agent's file, or the two entries in `.opencode/opencode.jsonc`. Nothing else names a model, apart from `/final-review`, which pins its own.

## Installing on another machine

The folder usually exists already and holds the project repos, so add this repo in place:

```sh
cd ~/Projects/TheRPGClub
git init -b main
git remote add origin https://github.com/xergg/project-setup-opencode.git
git fetch origin
git checkout -t origin/main
```

Then run `/connect` in opencode, sign in to OpenCode Go, and enable the "Global" region in the Go workspace's privacy settings (the DeepSeek models need it).

The `.gitignore` ignores everything in the folder except these files, so the project repos, worktrees and specs never show up here.

If the folder lives at another path, replace `~/Projects/TheRPGClub` in the files under `.opencode/agents/`.
