# Home

This folder is the home repo. Each folder inside it is a project with its own git repo or repos. This file and `.opencode/` hold what every project shares: how work is done, the agents, the commands and the skills.

A project's own `AGENTS.md` or `CLAUDE.md` holds what is particular to it: its layout, its checks, its traps. Where a project's rules differ from these, the project's rules win.

## Projects

- `alter/`: one git repo — private avatar storage (Rails API + Tauri/SvelteKit app in `api/` and `app/`).
- `cave/`: one git repo — Rails API and Next.js frontend on PostgreSQL (`api/` and `www/`).
- `cellar/`: one git repo — private media library on Backblaze B2 (Rails API + Tauri/SvelteKit client).
- `frutiger-ocean/`: one local git repo with no remote — design spec, research and mockups (`docs/` only).
- `guita/`: one git repo — shared couple activities, agenda and memories (`api/` and `www/`).
- `rewind/`: one git repo — private movie and show tracking.
- `savepoint/`: one git repo — private game tracking.
- `tankobon/`: one git repo — private anime and manga tracking.
- `TheRPGClub/`: three repos (`api/`, `www/`, `bot/`) under one folder. Rules in `TheRPGClub/AGENTS.md`.
- `xergasa/`: git repo at the top folder, with separate `api/`, `www/` and `desktop/` repos nested inside it — personal game-tracking site.

In a session started here, read a project's rules before touching it.

## How work is done

- **Ponytail.** Coding, explanations, questions and reports follow the [`ponytail`](https://github.com/DietrichGebert/ponytail) skill at `full` (loaded as a plugin in `.opencode/opencode.jsonc`): smallest complete change — reuse what exists before writing anything new, no unasked features, options or abstraction — and plain words a busy reader gets in one read, no jargon. `/ponytail lite|ultra|off` overrides for a session. Never cut validation, security, accessibility, data-loss handling, or a test for risky logic to save lines, and keep required facts (check output, decisions, risks, what was skipped) — shorten the wording, not the facts.
- **Entry point.** A plain request runs on `builder`: one session, no brief, no sub-agents, and it edits in place. `/build` hands the request to the planner and the pipeline below; `/quick` makes a throwaway change through a coder with no planner. The planner's sizes of work and briefs apply to `/build` and to anything the user starts with a planning command. An `orchestrator` session is the exception for multi-ticket waves: it may fan tickets out to sub-agents across parallel lanes/worktrees (see `.opencode/agents/orchestrator.md`).
- **Branch and worktree.** `/build` changes code on a branch in a git worktree; a project's main checkout stays on its default branch, and worktrees go where the project's rules say, or in `~/Projects/.worktrees/<project>-<slug>/`. A plain request works directly in the project's own checkout: a quick change may be made and committed on `main`, and anything larger gets a branch there, not a worktree.
- **Tickets.** Specs and tickets live in the project's tracker. A repo's `docs/agents/issue-tracker.md` says which tracker; a repo without one gets it from `@setup-matt-pocock-skills`, run once.
- **Briefs.** Before a ticket is built, the planner writes the coder a brief: `.scratch/<feature>/briefs/NN-<slug>.md` in the project's top folder, unless its rules name another place.
- **Decisions and reporting.** The orchestrator (and planner, in `/build`) surfaces every open decision a ticket depends on — product, design, security, scope — to the user before building on it: one question at a time, options plus a recommendation, answer recorded where the ticket lives. A "decided default" in a prompt or brief settles only what the user (or the ticket itself) has decided; an open decision discovered mid-build stops the lane as BLOCKED and goes back to the user as one question. No lane starts, builds, or merges while a decision it depends on is unasked — park that lane and run the others. Report back at every gate rather than letting outcomes surface on their own: lanes launched, each coder's DONE/FAIL/BLOCKED with check output, review verdicts, integration conflicts and their resolutions, and merge readiness. The user hears decisions and results from the agent first.
- **Progress.** Keep the user posted while you work, not only at the end: one short line for each notable step (what you found, what you are about to change, what a check or sub-agent said). One line per step, not per tool call. A sub-agent's report still goes to its caller in its own format.
- **Done.** A change is done when the project's checks pass, run by you in this session. The project's rules list them. Where they do not, take them from its CI workflow or package scripts and say which you ran. Report each command with the last lines of its output, and a check you did not run as "not run".
- **Pull requests.** Open the pull request and stop there. The user merges, deploys and runs every production command. Hand those over as commands to run. Exception: in an `orchestrator` session, when the user explicitly asks for merges in-session, the orchestrator merges after its integration checks pass, fixing conflicts on the feature branches first (its `gh pr merge` permission stays on `ask`).
- **Worktree cleanup.** Once everything on a branch is merged, remove its worktree and delete the local and remote branch as part of the same job — merged means the branch tip is reachable from the default branch (or its PR shows merged) and the tree has no tracked changes. Untracked throwaway artifacts (`.scratch/` copies, `node_modules/`, build output) may go with `--force`; untracked content that looks like yours (design comps, notes) stays until you say otherwise. In a multi-ticket wave this runs when the wave's merges land, and the wave report names what was removed.
- **New UI.** Before building a new page or a visible redesign, show the user three or four options for each surface and wait for the pick. Produce them as standalone comps with the `impeccable` skill's own flow, in the surface's real Theme and type, not as changes to the routes or shared components. Look at every option rendered before showing it. Give each option its own concept, carried through every control. When the surface already exists, the current build is a reference comp, not one of the options. Only the picked option is implemented. Work one surface per session: that surface's options, the pick, then its build. Split a request that spans several surfaces into one session each.
- **Preview board.** Every options round ends with `index.html` beside the option folders: the surface, the fixed rules, one article per option with its concept, exactly three preview shots from the same states across options, the full frame list, and one recommendation. It is set in the project's real type and tokens and served from the design root; a comp opens whole with no query or one frame with `?shot=<name>`. Start from `.opencode/templates/design-board.html`. This board is what the user sees before the pick — link it, don't paste screenshots.

## Testing devices

- **Owner's phone: Samsung Galaxy A52s 5G (SM-A528B).** For browser/device emulation use CSS viewport **384 × 853px**, DPR **2.8125**, touch on, and an Android user agent; landscape is **853 × 384px**. The physical panel is 1080 × 2400px (~405 ppi) — media queries see CSS pixels, so enter 384, not 1080. This assumes the default screen zoom; if display zoom has been changed, trust `window.innerWidth` on the real phone (360px or 412px). Browser chrome reduces the visible height below 853px; a full-screen app (e.g. a Tauri WebView) gets the full height.
