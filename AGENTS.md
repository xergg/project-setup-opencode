# TheRPGClub workspace

This folder holds three git repos. The folder itself is not a repo.

- `api/`: Rails API. Owns the data, the club-wide `GLOSSARY.md` and the ADRs in `docs/adr/`.
- `www/`: Next.js website.
- `bot/`: Discord bot (TypeScript, discordx).
- `worktrees/<repo>-<slug>/`: one git worktree per branch in progress. Code changes happen in a worktree, on a branch. The `api/`, `www/` and `bot/` checkouts stay on `main`.
- `specs/<feature>/`: working papers for a feature. Tickets are `specs/<feature>/issues/NN-<repo>-<slug>.md`.

Each repo's own `AGENTS.md` or `CLAUDE.md` adds that repo's rules. Follow both files.

## Words

Use the terms in `api/GLOSSARY.md` in code, tests, tickets and UI copy. Before changing an area, read the ADRs in `api/docs/adr/` that touch it. When a change contradicts an ADR, say so and name the ADR.

## Tracker

Issues live in each repo's GitHub tracker (`gh`). A ticket belongs to the repo whose code it changes. Before creating, labelling or linking issues, read that repo's `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md`.

## Done

A change is done when its repo's checks pass, run by you in this session:

- api: `bin/rubocop`, `bundle exec rspec`, `bin/brakeman --no-pager`
- www: `npm run lint`, `npm run typecheck`, `npm test`, and `npx next build` when the change adds or edits a client component
- bot: `npm run lint`, `npm run compile`, `npm test`

Report each command with the last lines of its output. Report a check you did not run as "not run".

## Traps

No check catches the first two until CI or the build.

- **api `db/schema.rb`:** a local `rails db:migrate` rewrites it from a drifted dev database. Without a migration on your branch, restore it: `git checkout origin/main -- db/schema.rb`. With one, commit only the lines your migration causes.
- **api swagger:** a change to `spec/support/openapi_schemas.rb` or to a request spec's rswag block needs `swagger/v1/swagger.yaml` regenerated and committed. The rake task finds no examples locally, so run `bundle exec rspec --pattern 'spec/requests/**/*_spec.rb' --format Rswag::Specs::SwaggerFormatter --dry-run --order defined`.
- **www client and server:** a client component may import a `lib/` module only when that module stays clear of `lib/api.ts` and `lib/api/shared.ts`. Keep pure helpers and types in their own `lib/` file and the fetch in another. Lint, typecheck and tests pass either way; only `npx next build` fails.
- **Deploy order:** when a feature spans repos, the API change merges and deploys first. Write that in each pull request body.

## Pull requests

- Title: `type(scope): description`, with type one of `feat`, `fix`, `perf`, `refactor`, `chore`, `docs`, `test`, `ci`. CI rejects other titles. `feat`, `fix` and `perf` publish a version, so choose the type on purpose. Add `!` only when the user asks for a major version.
- Open the pull request and stop there. The user merges, deploys and runs every production command.
- A production lookup is handed to the user as a command: `fly machine exec <machine-id> -a therpgclub-api --timeout 120 '/rails/bin/rails runner "..."'`, with the machine id from `fly status -a therpgclub-api`.

## New UI

Before building a new page or a visible redesign in www, show the user three or four options for each surface and wait for the pick.

- Build the options in the running local app behind a query param, screenshot them, and look at every screenshot yourself before showing it.
- Give each option its own concept, carried through every control. Include the current build as one option when one exists.
- UI copy uses glossary terms. A Theme other than Monthly Issue keeps each component's job and renders it upright in that Theme's own materials.
