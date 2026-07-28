# claude-project-astrzelecka

Your **personal projects monorepo** — the private, per-member layer of the Syniti DQ CoE's
three-layer project model:

| Layer | Repo | Who |
|---|---|---|
| **Personal monorepo** | this repo (`claude-project-astrzelecka`) | just you |
| **Estate projects** | `syniti-dq-coe-projects` | the whole team |
| **Products** | standalone repos (e.g. `syniti-methodology-studio`) | the team, shipped tools |

Everything here is early-stage, exploratory, or genuinely individual work — not yet team-shared.
When something you're working on here becomes ongoing team-shared work, it graduates into
`syniti-dq-coe-projects` (move the folder, update both registries — see that repo's README for the
migration pattern).

## Naming convention

Repo name: `claude-project-astrzelecka` (lowercase, hyphenated) — private, one per person, cloned
to `~/repos/claude-project-astrzelecka`.

## Conventions

- **One subfolder per project**: `<project-name>/`, each with its own `README.md` and
  `HANDOFF.md` (current state, open TODOs, resume-here notes) — read `HANDOFF.md` first when
  picking a project back up.
- **Register every project** in `.vala/projects.json` (`name`, `aliases`, `repoFolder`,
  `vaultFolder`, `handoffRepo`, `primaryDoc`, `notes`) so `/vula`/`/vala` can find it.
- **A plain folder, not a nested git repo** — this monorepo is already a git repo; don't `git
  init` inside a project subfolder.
- **Secrets never enter this repo** — see `.gitignore` and the shared `secrets-and-safety`
  convention: API keys, tokens, and credentials go in `~/.claude/settings.local.json`
  (gitignored), never here — even though this repo is private.

## See also

- `~/repos/syniti-dq-coe-projects` — the shared estate projects monorepo
- `~/repos/syniti-dq-coe-estate-hub` — the team's config baseline + estate dashboard
