# Third-party skills

This repo includes skills written by other people. They are copied here so that every machine and every project gets the same version.

- **`.agents/skills/`**: Matt Pocock's skills, from [mattpocock/skills](https://github.com/mattpocock/skills) at commit `58af1d77d729`. MIT licence, copyright Matt Pocock: `licenses/mattpocock-skills-MIT.txt`. Installed with `npx skills@latest add mattpocock/skills -a opencode`; `skills-lock.json` records each skill's source. Update with `npx skills@latest update`.
- **`.opencode/skills/impeccable/`** and **`.opencode/commands/impeccable.md`**: Impeccable 4.13.2 (engine 0.1.36) by Paul Bakaus, from [pbakaus/impeccable](https://github.com/pbakaus/impeccable). Apache 2.0 licence: `licenses/impeccable-Apache-2.0.txt`. Installed with `npx impeccable install --providers=opencode --scope=project --no-hooks`. Update with `npx impeccable update`.

One local change: `.opencode/commands/impeccable.md` names `agent: designer` instead of `agent: build`, so design work runs on the designer's model. An update resets that line; set it again afterwards.
