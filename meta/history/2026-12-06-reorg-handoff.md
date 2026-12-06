# Handoff: make ~/projects/healtoletgo home, split bellsynth

2026-12-06. Written by the Claude session that worked in ~/projects/bellsynth, for the session Shawn starts here.

## What Shawn wants

- **~/projects/healtoletgo is the home working directory.** This is the healtoletgo.github.io repo, served at
  healtoletgo.com. The agent here reaches out to the sibling projects in ~/projects. Three things live here:
  - publishing to the root site;
  - the working agreement (token-frugal roles and habits);
  - design history.
- **~/projects/dharmatiles** is fine as it is (healtoletgo/dharmatiles, dharmatiles.healtoletgo.com).
- **~/projects/bellsynth** is renamed **~/projects/bellandsilence**, to match its repo healtoletgo/bell-and-silence. That
  is the meditation app, served at bell.healtoletgo.com.
- **Phylomorph** (the library) gets **its own GitHub repo** and **~/projects/phylomorph**, and is published properly on
  healtoletgo.com.

## State of things now

**healtoletgo** (this repo):
- Branch main, clean.
- `index.html` links bell.healtoletgo.com, dharmatiles.healtoletgo.com and the GitHub org.
- It has no `phylomorph/` folder locally. The Phylomorph pages at healtoletgo.com/phylomorph/ were pushed to this repo's
  main directly through the GitHub API by `bellsynth/scripts/publish-site.ts`. **Pull before working here.**

**bellsynth:**
- Remote: healtoletgo/bell-and-silence.
- Branch `plant-look` is pushed and is **20 commits ahead of main, not merged**. Those commits are the Phylomorph core
  port, the body shading and the design pages.
- Uncommitted changes:
  - `docs/phylomorph/HANDOFF.md`, edited by Codex. Not ours to touch.
  - Untracked `docs/human-form/body.bin` and `archive/2026-12-05-codex-phylomorph/docs/phylomorph-lab/`. Both must stay out
    of commits; body.bin is derived from licensed mocap/model data.
- The Phylomorph code and pages inside it:
  - **The library core:** `src/ink/` (gl.ts, scene.ts, drops.ts, field.ts, material.ts, divide.ts and others).
  - **The Phylomorph modules:** `src/phylomorph/` (body.ts, growth.ts, plants.ts, nature.ts, sky.ts, scene.ts, main.ts,
    studies/).
  - **Build and publish scripts:** `scripts/phylomorph.ts`, `phylomorph-body.ts`, `phylomorph-bench.ts`, `reference.ts`,
    `ink-light.ts` and `publish-site.ts`.
  - **Design pages:** `docs/phylomorph/` (index, kernel, working, scene, ink, plant, body; body.bin is tracked there),
    `docs/ink/` (core, ink-and-light), `docs/vegetation/` and `docs/human-form/`. The older pages are the visual references
    the port is judged against.
  - **Tests:** `tests/ink.test.ts`.
  - **Handoffs:** `meta/history/`. The latest is `2026-12-06-05-52-phylomorph-matter-and-form-handoff.md`, which holds the
    full design state: matter and form, the one-edge fix, and the order of work.
- The Bell & Silence app also uses the ink core. Check what in `src/` outside `src/ink` and `src/phylomorph` imports it
  before splitting.
- Also present: `AGENTS.md`, for Codex. `.claude/agents/builder.md` (Sonnet) and `runner.md` (Haiku) are committed.
  `.claude/settings.local.json` (gitignored) allows `git push` and `node scripts/publish-site.ts`.

**Claude memory** is keyed by directory:
- `~/.claude/projects/-Users-svincent-projects-bellsynth/memory/` is the bellsynth project's.
- All of it was copied to `~/.claude/projects/-Users-svincent-projects-healtoletgo/memory/` with a new `reorg-plan.md`.
- When bellsynth is renamed, its memory folder name must follow (`-Users-svincent-projects-bellandsilence`), or that
  project loses its memory.
- Sessions there may still want their own copies. The healtoletgo copy is the hub's.

## The working agreement

It is published at https://healtoletgo.com/phylomorph/working.html (source `bellsynth/docs/phylomorph/working.html`):
- Opus is the designer in the main thread. It talks, decides, judges and publishes.
- Sonnet `builder`, Haiku `runner`, and orin on Opus for design review. Never Fable.
- Briefs and results have a fixed shape.
- Gates: concept, implementation, look and publication.
- Continuity comes from handoffs and design pages.

It belongs to all projects, so it should **move here**: for example `working.html` at the site root, with the builder and
runner agent definitions in this repo's `.claude/agents/`. Note that GitHub Pages serves everything in this repo, so a
CLAUDE.md or meta/ folder committed here is public. Decide with Shawn whether that is fine (it holds no secrets), or keep
agent notes outside the served tree.

## Suggested steps (confirm each consequential one with Shawn)

1. **Settle home here.**
   - Pull main.
   - Move the working agreement and agent definitions into this repo.
   - Add a `.claude/settings.local.json` allowing `git push` for the sibling repos and the publish script.
   - Decide public versus private agent notes.
2. **Merge or park `plant-look`** in bellsynth, so main holds the latest Phylomorph before the split. Leave the Codex edits
   uncommitted unless Shawn says otherwise.
3. **Create the Phylomorph repo.** Ask the name (healtoletgo/phylomorph?), visibility, and whether to keep history.
   - Keeping history: `git filter-repo` or `git subtree split` over the Phylomorph paths above, into ~/projects/phylomorph.
   - The new repo needs its own package.json and build (Bun/Node, TypeScript, the checks), and the publish script.
4. **Make Bell & Silence depend on Phylomorph** (a git dependency or a vendored copy, whichever is simplest), then remove
   the moved code from it. Keep bell.healtoletgo.com working throughout.
5. **Rename the directory** bellsynth to bellandsilence. Move its Claude memory folder at the same time, and fix absolute
   paths in its memory files and scripts.
6. **Publish Phylomorph properly** at healtoletgo.com/phylomorph/ from the new repo, either with its own publish script
   aimed at this site or by building into this repo. Link it from the site's index.
7. **Write a handoff** here when done.

## Conventions to keep

- Publish small changes often and give Shawn the link. He watches from his phone.
- Port the originals' look; never approximate it.
- Decided words live on the design pages. Search before renaming.
- No `rm` buried in compound shell commands.
- Delegate per the working agreement.
