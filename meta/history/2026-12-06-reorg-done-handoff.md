# Handoff: the reorganization is done

2026-12-06. Written by the Claude session in ~/projects/healtoletgo, after carrying out `2026-12-06-reorg-handoff.md`.

## Where everything is

| Project | Folder | Repo | Served at |
| --- | --- | --- | --- |
| Home: the site, the working agreement, design history | ~/projects/healtoletgo | healtoletgo/healtoletgo.github.io | healtoletgo.com |
| Bell & Silence | ~/projects/bellandsilence (was bellsynth) | healtoletgo/bell-and-silence | bell.healtoletgo.com |
| Phylomorph | ~/projects/phylomorph | healtoletgo/phylomorph (public) | phylomorph.healtoletgo.com |
| Dharmatiles | ~/projects/dharmatiles | healtoletgo/dharmatiles | dharmatiles.healtoletgo.com |

## What was done

- **Home.** The working agreement is at healtoletgo.com/working.html, the only copy. The builder (Sonnet) and runner
  (Haiku) agent definitions are in `.claude/agents/`. CLAUDE.md and meta/ are committed and public (Shawn's call).
  The home page has a third card for Phylomorph. `.claude/settings.local.json` was not written: auto mode refuses an
  agent widening its own permissions. Shawn can add it by hand if wanted.
- **Phylomorph split** from bell-and-silence's `plant-look` branch with its history (`git filter-repo`; the three tags
  rewritten with it). It holds src/ink, src/phylomorph, the two app helpers they import (engine/math.ts, studio/sky.ts,
  copied), the scripts, the tests and the design pages (docs/phylomorph, ink, vegetation, human-form, explorers,
  landscape), Codex's archived spike, and Codex's last HANDOFF.md edits.
  - `npm run check`: typecheck, lint, build, 41 tests, the light check (local Chrome); about 14 s.
  - A push to main publishes (`.github/workflows/pages.yml`): docs/phylomorph at the site's root, the other design
    folders beside it. CI skips the light check (no Chrome there). `publish-site.ts` is retired.
  - Local only, gitignored: `docs/human-form/body.bin` (built; body.b64.txt is the committed form), the spike's built
    page, `refs/look/` (reference pictures).
  - The body is MakeHuman CC0 (docs/human-form/ASSETS.md). No recorded motion is in the repo.
- **Bell & Silence.** Main lost the Phylomorph paths in one commit; the app imported none of them. Its build and check no
  longer build the ink pages; check passes in about 15 s. `plant-look` is deleted. The folder and its Claude memory folder
  (`-Users-svincent-projects-bellandsilence`) were renamed; the worktrees were repaired. An abandoned Codex app-server
  was stopped to do it.
- **healtoletgo.com** no longer serves `phylomorph/` or `human-form/`. Old links break; Shawn said that is fine.

## Open

- phylomorph.healtoletgo.com has its certificate (until 2027-03-06, renewed by GitHub) and forces HTTPS.
- Bell & Silence keeps about 18 old local branches (boxes, chapters, ux and others), not yet checked or pruned.
- Phylomorph's own design state and order of work: `~/projects/phylomorph/meta/history/2026-12-06-05-52-phylomorph-matter-and-form-handoff.md`
  and `docs/phylomorph/HANDOFF.md`.
