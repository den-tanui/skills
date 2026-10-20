# Agent Instructions — Skills Repository

## First-time setup in a fresh clone

The index pre-commit hook lives in the tracked `.githooks/` directory; git only
runs it once this clone points at it:

```bash
git config core.hooksPath .githooks
```

`git config --get core.hooksPath` should print `.githooks`. Without this, commits
go through unvalidated and `README.md` / `SKILL_INDEX.md` silently drift.

## When modifying skills

After any **major edit, addition, or deletion** of a skill (SKILL.md, references, or scripts):

1. **Commit with a descriptive message** — the index regeneration runs automatically in CI/CD.

   ```
   feat(skill-name): what changed and why
   ```

2. **Only run `generate-index.js` manually** if the CI/CD pipeline fails:

   ```bash
   npx --yes --package=js-yaml -c 'NODE_PATH=$(dirname "$(dirname "$(command -v js-yaml)")") && export NODE_PATH && node generate-index.js'
   ```

   Then commit the index update separately with `chore(skill-name): regenerate index`.

## Commit message format

Use imperative mood, describe the *what* and *why*:

```
feat(<scope>): <short description>

- <detail bullet, optional>
- <detail bullet, optional>
```

Examples:

```
feat(herdr-plugin-dev): add manifest reference tables
feat(tmux-herdr-plugin): create new porting skill

- tmux→herdr command mapping for 40+ tmux commands
- spec template and analysis workflow
- ast-grep CLI patterns for complex plugin parsing
```

## Why

The index (`README.md` / `SKILL_INDEX.md`) is the repo's API surface — agents and users
scan it to discover what skills exist. A stale index means skills are invisible. Descriptive
commits make `git log` useful for understanding what evolved, when, and why.
