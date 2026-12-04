---
name: tmux-to-tuios
description: >-
  Migrate a real tmux installation to tuios by reading the user's actual config and plugin
  files, not by copying feature lists. Use this skill whenever the user wants to move from tmux
  to tuios, translate ~/.tmux.conf to tuios config, keep their keybindings, or decide what to do
  with each installed tmux plugin (popup, status-line, dock, hook, or a tmux-specific rewrite).
  It checks the tmux and tuios binaries first, uses their own capability output as the source of
  truth, translates config directives and bindings, then classifies every discovered plugin and
  recommends a migration path. Not for authoring a herdr plugin from scratch — use
  herdr-plugin-dev for that.
license: MIT
metadata:
  verified_against: tmux 3.8 / tuios 0.13.3 (Dec 2026); environment matrices probed on 0.12.1
---

# tmux → tuios Migration

This skill works from the **installed binaries and the user's files**. It does not
re-document tmux or tuios. The tuios binary ships its own skill (`tuios --skill all`);
read that for tuios behaviour instead of duplicating it here.

The job is three things:

1. Read and translate the user's tmux config.
2. Translate the keybindings that matter.
3. Find every installed tmux plugin, classify what it actually is, and recommend
   migration (config-only, popup, dock/status-line, hook, or full rewrite).

---

## Step 0 — Preflight: binaries, versions, capabilities

Never assume either binary exists or has a feature. Check first.

```bash
for b in tmux tuios; do
  if command -v "$b" >/dev/null 2>&1; then
    printf '%s\t%s\n' "$b" "$("$b" --version 2>&1 | head -1)"
  else
    printf 'MISSING\t%s\n' "$b"
  fi
done
```

If **tmux** is missing, install it (`sudo pacman -S tmux` on Arch). If **tuios** is
missing, install it by its documented method (release binary, AUR, or cargo), then
re-run the check. Do not continue with a guessed feature set.

Capture the capability surface from the binaries themselves:

```bash
tuios --help
tuios --skill all > /tmp/tuios-skill.md      # the binary's own documentation
tuios keybinds list --json                   # scopes, actions, keys
tuios keybinds cheatsheet tmux --json        # same / moved / missing vs tmux
tuios run-command --list                     # named actions
tuios list-options                           # every settable option
tuios plugins --help
tuios list-hooks
tmux -V
tmux list-commands | head
```

Rules:

- Prefer `tuios list-options <prefix>` over remembered option names.
- Prefer `tuios keybinds list --json` over remembered action names.
- Prefer `tuios --skill all` over this skill for tuios semantics.
- Record the versions in the migration report; behaviour differs across releases.

**Output:** a short capability note: tmux version, tuios version, whether the tuios
skill is available, and any missing binary.

---

## Step 1 — Discover the tmux configuration

Read files *and* ask the running server for the effective result. Files can be
conditional, sourced, or overridden.

```bash
# tmux picks ONE user file: ~/.tmux.conf or $XDG_CONFIG_HOME/tmux/tmux.conf
ls -l ~/.tmux.conf ~/.config/tmux/tmux.conf "${XDG_CONFIG_HOME:-$HOME/.config}/tmux/tmux.conf" 2>/dev/null
tmux show-options -g | head -50
tmux show-options -gw
tmux list-keys
tmux show-hooks -g
```

Follow `source-file` directives by hand:

```bash
rg -n '^\s*(source-file|source)\b' ~/.tmux.conf ~/.config/tmux/tmux.conf 2>/dev/null
```

Build an inventory with one line per directive:

```bash
rg -n '^\s*(set|setw|bind|unbind|set-hook|set-environment|run-shell|if-shell|status-|set -g @)' \
  ~/.tmux.conf ~/.config/tmux/tmux.conf 2>/dev/null
```

**Output:** a directive list, a binding list, a hook list, a status-line list, and a
plugin list. Everything else is tmux defaults you do not need to port.

---

## Step 2 — Translate the config

Use `references/config-translation.md` for the directive table and the
"find the tuios equivalent" procedure. The short version:

```bash
# For each tmux option, ask tuios what exists:
tuios list-options | rg -i 'scrollback|mouse|focus|clipboard|history|bell|title'
```

Translate in this order:

1. **Behaviour options** (`set -g`, `setw -g`) → tuios options, or a documented
   "no equivalent" note.
2. **Hooks** (`set-hook`) → `[hooks]` in `config.toml`.
3. **Status line** (`status-left`, `status-right`, `#()`) → dock components.
4. **Environment** (`set-environment`) → explicit arguments, a file, or a hook; tuios
   has no session-environment equivalent.
5. **Plugins** (`set -g @plugin`) → Step 4.

Do not port defaults. Do not port options whose tuios default already matches the
user's value; check with `tuios list-options`.

Write the translation into the user's tuios config only after showing the diff. The
config is watched; a bad write takes effect immediately.

---

## Step 3 — Translate keybindings

Apply the preset first, then port only what the user customised.

```bash
tuios keybinds preset tmux
tuios keybinds preset              # prints the effective leader (config can override it)
tuios keybinds cheatsheet tmux
tuios keybinds doctor --json
tuios keybinds list-custom
```

Then use `references/keybindings.md` for the translation rules. Core mapping:

- tmux key **table** → tuios **scope/section** (`prefix` → `prefix_mode`, `root` →
  `global`/`terminal_mode`, `copy-mode-vi` → `copy_mode`).
- `bind-key` → `[keybindings.<section>] action = ["key"]`.
- `bind-key -n` → `[keybindings.global]` or `[keybindings.terminal_mode]`.
- `bind-key -r` → the built-in repeat list (`keybindings.repeat`).
- command sequences (`\;`) → one action, a command key, or two keys.
- `copy-pipe` → `[[keybindings.copy_pipe]]`.
- `display-popup` → `tuios popup` or a command key `type = "popup"`.

Find the action name from the binary, never invent it:

```bash
tuios keybinds list --json | jq -r '.[] | select(.action|test("split|focus|copy";"i")) | "\(.scope)\t\(.action)\t\(.keys|join(","))"'
```

Verify with `doctor` and by pressing the keys in a real attached client.

---

## Step 4 — Find every installed tmux plugin

Search the default locations and anything TPM knows about:

```bash
printf 'TMUX_PLUGIN_MANAGER_PATH=%s\n' "${TMUX_PLUGIN_MANAGER_PATH:-}"
for d in "${TMUX_PLUGIN_MANAGER_PATH:-}" ~/.tmux/plugins ~/.config/tmux/plugins; do
  [ -n "$d" ] && [ -d "$d" ] && find "$d" -maxdepth 1 -mindepth 1 -type d -printf '%p\n'
done
```

Also read the plugin declarations from the config:

```bash
rg -n '^\s*set(-option)?\s+-g\s+@plugin\b|run\s+.*/tpm' ~/.tmux.conf ~/.config/tmux/tmux.conf 2>/dev/null
```

For each plugin directory, find its entry script and classify it:

```bash
p=~/.tmux/plugins/example
find "$p" -maxdepth 2 -type f \( -name '*.tmux' -o -name '*.sh' -o -name '*.bash' \) -printf '%p\n' | head -20
rg -n 'bind-key|run-shell|set-hook|status-|#\(|display-popup|display-menu|send-keys -X|\btmux\b|#\{' "$p" | head -80
```

**Output:** one row per plugin: path, entry script, mechanisms used, whether it calls
tmux directly, and whether it needs a client/tty.

---

## Step 5 — Classify and recommend

Use `references/plugins.md` for the full decision tree and report template. The
classification is mechanical:

| What the plugin does | Verdict | Recommendation |
|---|---|---|
| Only adds `bind-key` lines | Not a plugin | Translate to `[keybindings.*]`; do not install anything |
| `run-shell` + fzf/gum/menu | Popup | `tuios popup` or command key `type = "popup"` |
| Writes `status-left/right` or `#()` | Status-line/dock | `[dock.custom.NAME]` component |
| `set-hook` / background job | Hook | `[hooks]` entry; a plugin only if distributing |
| `display-popup` | Popup | `tuios popup` |
| `display-menu` tree | UI | Command palette or popup; plugin pane if stateful |
| Owns a panel/TUI | Plugin rewrite | herdr plugin with `[[panes]]` + `[[actions]]` |
| Calls `tmux` CLI, formats, `send-keys -X` | tmux-specific | Rewrite against tuios verbs; shim only as a stopgap |
| Theme/status styling | Config | `tuios theme` + dock; do not port |

"Requires tmux specifically" is a **code** question, not a vibe. Look for:

```bash
rg -n 'TMUX|TMUX_PANE|\btmux\b|#\{[a-z_]+\}|send-keys -X|display-message -p|if-shell -F' "$p"
```

If those hits are core to the plugin, recommend a rewrite (or the tmux shim for a
temporary bridge). If they are only in an optional path, recommend the smaller
mechanism and drop the tmux-only path.

Environment assumptions decide the rest: a plugin that reads `$TMUX_PANE` in a status
script never worked reliably in tmux either, and will not work in a dock component.
See `references/environment.md` for the observed variable matrix per context.

**Output:** a migration table with one recommendation per plugin, an effort estimate
(config edit / script / plugin), and the risks.

---

## Step 6 — Apply, then verify

Apply the recommended mechanism per plugin. Do not build a plugin when a config entry
covers it.

```bash
tuios keybinds doctor --json
tuios keybinds cheatsheet tmux --json | jq '{same:(.same|length), moved:(.moved|length), missing:(.missing|length)}'
tuios list-hooks
tuios plugins list --json
tuios list-dock-components --json      # needs an attached client
tuios list-windows --json
```

Use `references/migration-checklist.md` for the ordered cutover and rollback.

---

## Reference map

| File | Read it for |
|---|---|
| `references/config-translation.md` | finding config files, directive→tuios mapping, option lookup |
| `references/keybindings.md` | table→scope mapping, `-n`/`-r`, command keys, copy-pipe, conflicts |
| `references/plugins.md` | plugin discovery, classification tree, recommendation/report template |
| `references/environment.md` | exact env vars and cwd per tmux/tuios context; why a plugin breaks |
| `references/migration-checklist.md` | ordered cutover, verification, rollback |

---

## Non-negotiables

1. **Check binaries before planning.** No `tmux -V` / `tuios --version`, no migration.
2. **The binary is the source of truth.** Use `tuios --skill all`,
   `tuios list-options`, and `tuios keybinds list --json` instead of remembered
   features.
3. **tmux window = tuios workspace; tmux pane = tuios window.** State this in every
   report.
4. **`[keybindings.prefix]` is ignored.** Use `prefix_mode`.
5. **Do not port defaults.** Port only what the user changed.
6. **Classify plugins before writing code.** Most are config, not plugins.
7. **A status `#()` script gets global env only, no `TMUX_PANE`.** Do not promise it
   will behave like a pane script.
8. **Dock components run in the client and need an attached client.** They are not a
   daemon service.
9. **Plugin actions have no `TUIOS_PANE_ID`.** Use `HERDR_PANE_ID` or the plugin
   context JSON; plugin panes do have full pane identity.
10. **`tuios plugins link/enable/…` refuse inside a tuios pane.** Run lifecycle
    commands from outside tuios.

---

## Boundaries

- tuios behaviour, panes, state, themes: read `tuios --skill all` (the binary ships
  its own skill).
- Authoring a herdr plugin from scratch: `herdr-plugin-dev`.
- Porting one plugin with a full spec/plan/build loop: `tmux-herdr-plugin`.
