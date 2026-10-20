# Skills Index System

This directory contains an automated system for maintaining an index of all skills.

## How It Works

1. **Generator Script** (`generate-index.js`)
   - Scans all subdirectories for `SKILL.md` files
   - Parses YAML frontmatter (name, description)
   - Generates `README.md` and `SKILL_INDEX.md` with formatted index

2. **Git Hook** (`.githooks/pre-commit`, tracked in the repository)
   - Automatically runs generator when SKILL.md files are modified
   - Stages the updated index files
   - Ensures index is always up-to-date

   Git does not run hooks from a tracked directory by default — enable it once
   per clone:

   ```bash
   git config core.hooksPath .githooks
   ```

## Usage

### Automatic (Recommended)
Just commit your changes normally. The pre-commit hook will:
- Detect any SKILL.md modifications
- Regenerate the index
- Stage the updated README.md and SKILL_INDEX.md

### Manual
If you need to regenerate the index manually:
```bash
npx --yes --package=js-yaml -c 'NODE_PATH=$(dirname "$(dirname "$(command -v js-yaml)")") && export NODE_PATH && node generate-index.js'
git add README.md SKILL_INDEX.md
```

## Requirements
- Node.js (for the generator script)
- `npx` (ships with npm) — `js-yaml` is fetched into npm's cache on demand, never
  installed into this repository
- The generator writes `README.md` and `SKILL_INDEX.md` next to itself (override
  with the `SKILLS_DIR` environment variable), so clones and worktrees regenerate
  their own index
- The install instructions embed `den-tanui/skills`; set `SKILLS_REPO_SLUG=<owner>/<repo>`
  to emit a different slug. It is a constant on purpose — deriving it from
  `git remote` made the CI freshness check fail in forks and local clones

## SKILL.md Format

Each skill must have a `SKILL.md` file with YAML frontmatter:

```yaml
---
name: skill-name
description: Short description of what this skill does
---

# Skill Title

Full skill documentation...
```

## Troubleshooting

**Hook not running?**
- Enable it in this clone: `git config core.hooksPath .githooks`
  (`git config --get core.hooksPath` should print `.githooks`; a fresh clone
  does not inherit it, since git config is not versioned)
- Ensure the hook is executable: `chmod +x .githooks/pre-commit`
- Check for errors in the hook output during commit

**Index not updating?**
- Verify the SKILL.md file has proper YAML frontmatter
- Check that the file was staged before commit

**Missing dependencies?**
- Nothing to install. The hook resolves `js-yaml` from a local install if one
  exists, otherwise from npm's own `npx` cache (`NODE_PATH` points `require()`
  at it), fetching it with `npx --package=js-yaml` only when that cache is cold.
  It never writes into the working tree and never runs `npm install`. The cold
  cache path is the only one that needs network.
- To run it by hand without the hook:
  `npx --yes --package=js-yaml -c 'NODE_PATH=$(dirname "$(dirname "$(command -v js-yaml)")") && export NODE_PATH && node generate-index.js'`

## Files Generated

- `README.md` - Main index (human-readable)
- `SKILL_INDEX.md` - Alternative index file

Both files contain the same content and are kept in sync.

## Disabling the Hook

Temporarily, for one commit:
```bash
git commit --no-verify
```

For a clone, or permanently:
```bash
git config --unset core.hooksPath
```