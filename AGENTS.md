# Home

This folder is the home repo. Each folder inside it is a project with its own git repo or repos. This file and `.opencode/` hold what every project shares: how work is done, the agents, the commands and the skills.

A project's own `AGENTS.md` or `CLAUDE.md` holds what is particular to it: its layout, its checks, its traps. Where a project's rules differ from these, the project's rules win.

## Projects

- `TheRPGClub/`: three repos (`api/`, `www/`, `bot/`) under one folder. Rules in `TheRPGClub/AGENTS.md`.

In a session started here, read a project's rules before touching it.

## How work is done

- **Branch and worktree.** Change code on a branch, in a git worktree. A project's main checkout stays on its default branch. Worktrees go where the project's rules say, or in `~/Projects/.worktrees/<project>-<slug>/`.
- **Tickets.** Specs and tickets live in the project's tracker. A repo's `docs/agents/issue-tracker.md` says which tracker; a repo without one gets it from `@setup-matt-pocock-skills`, run once.
- **Briefs.** Before a ticket is built, the planner writes the coder a brief: `.scratch/<feature>/briefs/NN-<slug>.md` in the project's top folder, unless its rules name another place.
- **Done.** A change is done when the project's checks pass, run by you in this session. The project's rules list them. Where they do not, take them from its CI workflow or package scripts and say which you ran. Report each command with the last lines of its output, and a check you did not run as "not run".
- **Pull requests.** Open the pull request and stop there. The user merges, deploys and runs every production command. Hand those over as commands to run.
- **New UI.** Before building a new page or a visible redesign, show the user three or four options for each surface and wait for the pick. Produce them as standalone comps with the `impeccable` skill's own flow, in the surface's real Theme and type, not as changes to the routes or shared components. Look at every option rendered before showing it. Give each option its own concept, carried through every control. When the surface already exists, the current build is a reference comp, not one of the options. Only the picked option is implemented. Work one surface per session: that surface's options, the pick, then its build. Split a request that spans several surfaces into one session each.
