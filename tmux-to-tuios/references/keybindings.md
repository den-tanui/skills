# Keybindings: tmux key tables → tuios scopes

Read this when translating `bind-key` lines from `~/.tmux.conf` or a plugin, or when a
key works in tmux but not in tuios.

The binary is the authority. This file gives the translation rules; it does not list
every tuios action.

```bash
tuios keybinds list --json      # scope, scope_name, section, action, keys, description
tuios keybinds cheatsheet tmux  # same / moved / missing
tuios keybinds explain '%'       # one key; lists every scope that claims it
tuios keybinds doctor --json
```

`explain` takes **one key**, not a chord. To check a prefix binding, explain the final
key and read the `prefix`/`prefix.*` rows; the leader itself is whatever
`tuios keybinds preset` prints.

---

## 1. The two models

| tmux | tuios |
|---|---|
| key **table** (`root`, `prefix`, `copy-mode-vi`, …) | **scope** (`global`, `prefix_mode`, `copy_mode`, …) |
| `bind-key [-T table] [-n] [-r] key command` | `[keybindings.<section>] action = ["key"]` |
| one key → a shell command string | one action → a list of keys (one action per key per scope) |
| `-r` repeat | built-in repeat list after the leader |
| command sequences with `\;` | one action, a command key, or two keys |

The unit of translation is the **action**, not the command text. Find the action name
from `tuios keybinds list --json`; do not invent one.

`section` is the config table name. `scope` is the runtime context and can be finer
than `section` (e.g. `prefix.window` and `prefix` both write to `prefix_mode`).

---

## 2. Table → scope/section map

| tmux table | tuios scope | config section |
|---|---|---|
| `root` (`-n`) | `global`, `terminal` | `[keybindings.global]`, `[keybindings.terminal_mode]` |
| `prefix` | `prefix` | `[keybindings.prefix_mode]` |
| `prefix` submenus | `prefix.window`, `prefix.workspace`, `prefix.layout`, `prefix.minimize`, `prefix.tape`, `prefix.debug`, `prefix.tuios` | `window_prefix`, `workspace_prefix`, `layout_prefix`, `minimize_prefix`, `tape_prefix`, `debug_prefix`, `tuios_prefix` |
| `copy-mode` / `copy-mode-vi` | `copy_mode` | `[keybindings.copy_mode]` |
| `choose-tree`, `choose-buffer` | `lists` | `[keybindings.lists]` |
| `move` | `window` | `[keybindings.window_management]` |
| `search` | — | no separate table; use copy-mode search actions |
| `clock`, `menu` | — | no direct mode; see §7 |

Get the live list instead of trusting this table:

```bash
tuios keybinds list --json | jq -r '.[] | "\(.scope)\t\(.section)"' | sort -u
```

**`[keybindings.prefix]` is ignored.** The section is `prefix_mode`. This is the most
common migration mistake.

---

## 3. Translating bindings

### Plain prefix binding

```tmux
bind-key | split-window -h -c '#{pane_current_path}'
```

```toml
[keybindings.prefix_mode]
split_vertical = ["|"]
```

Find the action:

```bash
tuios keybinds list --json | jq -r '.[] | select(.action|test("split")) | "\(.scope)\t\(.action)\t\(.keys|join(","))"'
```

### No-prefix binding (`-n`)

```tmux
bind-key -n M-h select-pane -L
```

```toml
[keybindings.global]
focus_left = ["alt+h"]
```

`global` takes the key everywhere, so the pane's program never sees it. Use
`terminal_mode` instead when the key must still reach programs that want it (editors,
shells). That is the closest match for most tmux `-n` bindings.

### Repeat (`-r`)

tuios repeats resize/focus/scroll/workspace-step actions for
`appearance.prefix_repeat_time` (default 500 ms). Replace the list when the user's
`-r` set differs:

```toml
[keybindings]
repeat = ["resize_pane_up_5", "resize_pane_down_5"]

[keybindings.prefix_mode]
resize_pane_up_5 = ["alt+up"]
resize_pane_down_5 = ["alt+down"]
next_workspace = ["n"]        # not in repeat: runs once
```

### Command sequences (`\;`)

tmux can run several commands from one key. tuios binds one action per key. In order
of preference:

1. Find one tuios action that does the whole thing.
2. Bind a `[[keybindings.command]]` that runs a script doing both.
3. Split across two keys and document it.

### Custom command keys

```toml
[[keybindings.command]]
key = "prefix+alt+s"
type = "popup"                  # scratch | popup | pane | shell | plugin_action
command = 'dir=$(find ~/dev -mindepth 1 -maxdepth 1 -type d | fzf) && tuios switch-session --create --cwd "$dir" "$(basename "$dir")"'
description = "Open a project"
```

- `prefix+<key>` for prefix keys; use the spelling the recorder writes.
- `popup` runs in a floating pane; `pane` opens a window; `scratch` makes a scratch
  group; `shell` runs at the pane's shell; `plugin_action` uses
  `command = "<plugin>.<action>"` (the separate `plugin`/`action` fields are ignored).
- Command keys run only when a person presses them. Editing config never runs one.
- A command key that collides with a preset key loses; the preset wins. Check with
  `doctor`.

### Copy mode and `copy-pipe`

tuios copy mode is vi-style. tmux `copy-mode-vi` binds map to
`[keybindings.copy_mode]` actions:

```toml
[keybindings.copy_mode]
copy_mode_line_start = ["0"]
copy_mode_line_end   = ["$"]
```

tmux `copy-command` → `appearance.selection.copy_command`.
tmux `copy-pipe` / `copy-pipe-and-cancel` → `[[keybindings.copy_pipe]]`:

```toml
[[keybindings.copy_pipe]]
key = "y"
command = "wl-copy"
cancel = true
description = "yank"
```

`cancel = true` leaves copy mode after the yank; `false` clears the selection and
stays. On empty output, failure, or >10 s, the plain selection goes to the clipboard
and the dock shows the error. The command runs on the client's machine with
`TUIOS_SESSION`, `TUIOS_ACTIVE_PANE_ID`, `TUIOS_ACTIVE_PANE_CWD`.

### Keys with no default action

Some actions exist but have no key. Bind them when the user relies on the tmux
behaviour:

```toml
[keybindings.prefix_mode]
last_workspace = ["l"]      # tmux l
break_pane     = ["!"]      # tmux !
last_session   = ["L"]      # tmux L
copy_mode_search_backward = ["/"]
```

`send_prefix` (screen `C-a a`) also has no default; it sends the leader to the pane,
which is how a nested tmux over SSH is reached.

### Unbinding and freeing

```bash
tuios keybinds unbind close_window w   # one key off one action
tuios keybinds unbind close_window     # all keys off the action
tuios keybinds free alt+left           # hand the key back to the pane's program
```

These write the minimal entry to config. An action set to `[]` stays empty; an action
omitted is refilled from defaults. `free` cannot take the leader or keys the input
path reads directly.

---

## 4. Key spelling and conflicts

tuios reads several spellings as one key:

| written | means |
|---|---|
| `opt+`, `option+` | `alt+` |
| `cmd+`, `command+` | `super+` |
| `control+` | `ctrl+` |

`explain` and `doctor` show the canonical spelling (`opt+f12` →
`alt+f12`). Watch for:

- `Ctrl+I` = `Tab`, `Ctrl+M` = `Enter`, `Ctrl+[` = `Esc` unless the terminal
  disambiguates.
- Non-Latin layouts match the physical key; Latin layouts match the typed key.
- Shifted digits have US aliases; a real binding wins.
- `keybindings.keyboard_layout = "other"` disables aliases.
- macOS Option-composed characters follow `option_glyphs`.

Diagnostics:

```bash
tuios keybinds doctor --json
```

`doctor` reports `collisions` (same key twice in a scope),
`terminal_mode_swallowed` (keys that never reach the pane), and `key_problems`
(unreadable config keys). A clean `doctor` is the definition of done for bindings.

---

## 5. Worked translation: vim-tmux-navigator

tmux side binds `C-h/j/k/l` with a guard for Vim panes. tuios has native directional
focus:

```toml
[keybindings.global]
focus_left  = ["ctrl+h"]
focus_down  = ["ctrl+j"]
focus_up    = ["ctrl+k"]
focus_right = ["ctrl+l"]
```

The editor-side plugin still sends the same keys. If Vim must win inside Vim, put the
bindings in `terminal_mode` instead of `global`, or leave the editor keys alone and
use tuios's prefix bindings.

---

## 6. Verification

```bash
tuios keybinds preset tmux
tuios keybinds doctor --json
tuios keybinds list-custom
tuios keybinds cheatsheet tmux --json | jq '{same:(.same|length), moved:(.moved|length), missing:(.missing|length)}'
tuios keybinds explain '%'       # then read the scope you care about
tuios keybinds list --json | jq -r '.[] | select(.scope=="prefix_mode") | "\(.action)\t\(.keys|join(","))"' | sort
```

`explain` proves the mapping; only an attached client proves delivery (a terminal can
swallow a chord before tuios sees it).

---

## 7. What cannot be reproduced

- **Two actions on one key** (`\;`). Use a command key or split the binding.
- **`send-keys -X` scripting in copy mode.** Copy mode ignores remote keys; bind an
  action instead.
- **Clock mode.** No tuios mode; use a dock component if the user wants a clock.
- **Arbitrary `display-menu` trees.** Use the command palette, a popup (fzf/gum), or a
  plugin pane.
- **`command-prompt` templates** (`-I`, `-p`). Use `tuios ask-human` in a script, or a
  popup with `gum input`.

When one of these is load-bearing, port it as a popup or a plugin pane rather than
forcing it into a keybinding.
