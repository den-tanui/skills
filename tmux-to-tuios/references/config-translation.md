# Translating a tmux config to tuios

Read this when turning `~/.tmux.conf` (and anything it sources) into tuios
`config.toml`. The goal is a working config, not a line-by-line transcription:
tuios defaults already cover much of tmux's defaults, and some tmux options have no
equivalent by design.

---

## 1. Find the real config

tmux loads `/etc/tmux.conf` if present, then **one** user file: `~/.tmux.conf` or
`$XDG_CONFIG_HOME/tmux/tmux.conf` (usually `~/.config/tmux/tmux.conf`). It does not
load both user files. Check both paths, plus anything pulled in with `source-file`:

```bash
ls -l /etc/tmux.conf ~/.tmux.conf ~/.config/tmux/tmux.conf "${XDG_CONFIG_HOME:-$HOME/.config}/tmux/tmux.conf" 2>/dev/null
rg -n '^\s*(source-file|source)\b' ~/.tmux.conf ~/.config/tmux/tmux.conf 2>/dev/null
```

Then ask the running server what is actually in effect:

```bash
tmux show-options -g
tmux show-options -gw
tmux show-options -g -v status-right
tmux list-keys
tmux show-hooks -g
```

The file can be conditional (`%if`), platform-specific, or overridden later. The
server output is the truth; the file explains intent.

tuios side:

```bash
tuios config files            # every file, merge order, read-only marked
tuios config origin <table>   # which file sets each key under a table
```

`config.toml` can name more files in a top-level `include = [...]`; `config.d/*.toml`
next to it is read too, and `config.toml` wins. Edit the file that owns the table
(`tuios config origin` tells you), not `config.toml` by reflex.

---

## 2. Classify directives before translating

Walk the config once and bucket every line:

| tmux directive | Bucket | Destination |
|---|---|---|
| `set -g`, `setw -g` | option | tuios option, or "no equivalent" |
| `bind-key`, `unbind-key` | binding | `[keybindings.*]` (see `keybindings.md`) |
| `set-hook` | hook | `[hooks]` |
| `set-environment` | environment | explicit args / file / hook |
| `run-shell` at load | startup action | manual step, hook, or plugin `[[startup]]` |
| `if-shell` | conditional | resolve now; tuios config has no conditionals |
| `source-file` | include | `include = [...]` or `config.d/` |
| `status-left/right`, `#()` | dock | `[dock]` + `[dock.custom.*]` |
| `set -g @plugin`, `@plugin-option` | plugin | Step 4 of the skill |
| `set -g default-terminal`, `terminal-overrides` | terminal | usually no equivalent; verify |

Only port what differs from tuios defaults. For each option:

```bash
tuios list-options | rg -i '<concept>'
tuios list-options --json | jq -r '.options[] | select(.path|test("<concept>";"i")) | "\(.path)\t\(.default)\t\(.description)"'
```

If `list-options` has nothing, the honest answer is "no equivalent" — do not invent a
key.

---

## 3. Common option translations

Verified against tuios 0.13.3. Re-check on the target version; option names move.

| tmux | tuios | Notes |
|---|---|---|
| `set -g prefix C-a` | `[keybindings] leader_key = "ctrl+a"` | `prefix2` has no equivalent |
| `set -g history-limit 50000` | `appearance.scrollback_lines = 50000` | per pane; new panes take it |
| `set -g mouse on` | — | tuios handles the mouse natively; map behaviours below |
| `set -g set-clipboard on` | `appearance.selection.osc52_write = "on"` | values: `off`, `ask`, `focused`, `on` |
| `set -g focus-events on` | — | tuios tracks focus itself; no option |
| `set -g escape-time 10` | — | input timing is the daemon's; no option |
| `set -g base-index 1` | — | tuios workspaces start at 1 |
| `setw -g pane-base-index 0` | — | no equivalent |
| `set -g renumber-windows on` | — | no equivalent |
| `set -g default-terminal "tmux-256color"` | — | tuios panes are `xterm-256color`; check terminfo |
| `set -g status-position top` | `appearance.dockbar_position = "top"` | also `bottom`, `hidden` |
| `set -g status-interval 5` | — | set each dock component's `refresh` instead |
| `set -g status-style ...` | dock `fg`/`bg` + theme | colours follow the theme vocabulary |
| `set -g window-status-format ...` | `appearance.dock_workspace_tab_format` | `{index}`, `{name}`, `{icon}`, `{zoom}` |
| `set -g set-titles on` | `appearance.host_title = "{title}"` | template supports `{title}`, `{index}`, `{cwd}`, `{session}`, `{workspace}` |
| `setw -g mode-keys vi` | — | copy mode is vi-style by default |
| `setw -g synchronize-panes on` | — | use multifocus / `tuios xpanes` at runtime |
| `set -g visual-activity on` | `notifications.bell` | values include `toast`; check `list-options` |
| `set -g destroy-unattached on` | — | the tuios daemon persists sessions by design |
| `set -g automatic-rename on` | `appearance.window_title_format` | title shape, not automatic naming |

Behaviour options with close tuios equivalents:

| tmux | tuios |
|---|---|
| mouse selection copies | `appearance.copy_on_select` |
| focus follows mouse | `appearance.focus_follows_mouse`, `..._pause` |
| scroll amount | `appearance.scroll_lines` |
| new window cwd | `appearance.new_window_inherit_cwd` |
| copy command | `appearance.selection.copy_command` |
| popup dim | `appearance.popup_dim` |
| pane borders/titles | `appearance.window_title_style`, `..._align`, `border_*` |

When an option has no equivalent, write it in the migration report under
"accepted differences". Do not build a plugin to emulate a cosmetic option.

---

## 4. Hooks

tmux `set-hook` → `[hooks]` in tuios config:

```tmux
set-hook -g after-new-window 'run-shell "~/.config/tmux/on-new.sh"'
set-hook -g client-attached 'run-shell "~/.config/tmux/on-attach.sh"'
```

```toml
[hooks]
after-new-window = ["~/.config/tuios/hooks/on-new.sh"]
after-attach     = ["~/.config/tuios/hooks/on-attach.sh"]
```

Names are **not** identical. Get the real list from the binary:

```bash
tuios list-hooks
tuios --skill all | rg -n -A20 '^## Hooks'
```

Known tuios hook events (0.13.3):

| Runs in | Events |
|---|---|
| daemon | `after-new-window`, `after-close-window`, `after-focus-change`, `after-workspace-switch`, `after-agent-state`, `after-command-finished`, `after-new-worktree`, `after-settle` |
| client | `after-attach`, `after-detach`, `after-resize`, `after-layout-change`, `after-theme-change` |

Approximate tmux → tuios hook mapping:

| tmux hook | tuios hook |
|---|---|
| `after-new-window`, `after-split-window` | `after-new-window` / `after-layout-change` |
| `after-kill-pane`, `pane-exited` | `after-close-window` |
| `pane-focus-in` | `after-focus-change` |
| `after-select-window` | `after-workspace-switch` |
| `client-attached` | `after-attach` |
| `client-detached` | `after-detach` |
| `after-resize-pane` | `after-resize` |
| `session-created`, `session-closed` | no config hook; use a plugin event or a wrapper |

If `tuios list-hooks` has no row, the event name is wrong. A daemon hook needs
`tuios restart-server` after a config edit; client hooks are read per client.

---

## 5. Environment and startup lines

tmux:

```tmux
set-environment -g EDITOR nvim
set-environment -t work API_URL http://localhost:3000
run-shell "~/.tmux/plugins/tpm/tpm"
```

tuios has **no session-environment table**. Options:

- Put the value in the shell profile, or in the pane's command:
  `tuios new-window -s work api -- env API_URL=... ./serve`.
- Write a file and read it in the script.
- Use a `[hooks]` entry or a plugin `[[startup]]` if it must happen on session start.

`tuios display-env` prints the display-related environment as export lines for
`eval`; it is not a general environment store.

`run-shell` at config load has no direct tuios config equivalent. Move it to:

- a one-time manual step during migration,
- a `[hooks]` event that actually matches when it should run,
- a plugin `[[startup]]` entry if it must run whenever tuios starts.

---

## 6. Status line → dock

Do not translate format strings literally. Split the tmux status line into cells and
map each cell to a component:

| tmux | tuios |
|---|---|
| `status-left` static text | `[dock] left = ["session", ...]` |
| `status-right` `#{...}` | built-in component or `[dock.custom.NAME]` |
| `#(script)` | `[dock.custom.NAME]` with `command` |
| `status-interval` | each component's `refresh` (`30s`, `once`, `push`, `event:...`) |
| `window-status-format` | `appearance.dock_workspace_tab_format` |

Details and examples are in `references/plugins.md` (status-line/dock section); the
dock is a plugin mechanism, not a separate config language.

---

## 7. Verification

```bash
tuios config files
tuios config origin <table>
tuios list-options | rg -i '<option>'
tuios keybinds doctor --json
tuios list-hooks
tuios --skill all | rg -n '<concept>'
```

Then start a scratch session with a temporary config root so a bad edit does not
touch the user's setup:

```bash
export XDG_CONFIG_HOME=/tmp/tcfg-migrate
mkdir -p "$XDG_CONFIG_HOME/tuios"
cp ~/.config/tuios/config.toml "$XDG_CONFIG_HOME/tuios/" 2>/dev/null
tuios --server migrate new migrate --detach
tuios --server migrate list-options | rg -i '<option>'
tuios --server migrate kill-server
```

If a translated option does not appear in `list-options` or has no effect, it is not
a real option. Revert it rather than leaving a dead key in the config.
