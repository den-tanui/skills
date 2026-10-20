# Skills Index System

This directory contains an automated system for maintaining an index of all skills.

## How It Works

1. **Generator Script** (`generate-index.js`)
   - Scans all subdirectories for `SKILL.md` files
   - Parses YAML frontmatter (name, description)
   - Generates `README.md` and `SKILL_INDEX.md` with formatted index

2. **Git Hook** (`.git/hooks/pre-commit`)
   - Automatically runs generator when SKILL.md files are modified
   - Stages the updated index files
   - Ensures index is always up-to-date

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
- Ensure the hook is executable: `chmod +x .git/hooks/pre-commit`
- Check for errors in the hook output during commit

**Index not updating?**
- Verify the SKILL.md file has proper YAML frontmatter
- Check that the file was staged before commit

**Missing dependencies?**
- Nothing to install. The hook loads `js-yaml` with `npx --package=js-yaml` into
  npm's own cache and points `require()` at it, so it never writes into the
  working tree. The first run after a cache miss needs network; if `js-yaml` is
  already resolvable locally (`node -e "require('js-yaml')"` succeeds), the hook
  uses that instead and skips `npx` entirely.
- To run it by hand without the hook:
  `npx --yes --package=js-yaml -c 'NODE_PATH=$(dirname "$(dirname "$(command -v js-yaml)")") && export NODE_PATH && node generate-index.js'`

## Files Generated

- `README.md` - Main index (human-readable)
- `SKILL_INDEX.md` - Alternative index file

Both files contain the same content and are kept in sync.

## Disabling the Hook

To temporarily disable the hook:
```bash
mv .git/hooks/pre-commit .git/hooks/pre-commit.disabled
```

To re-enable:
```bash
mv .git/hooks/pre-commit.disabled .git/hooks/pre-commit
```