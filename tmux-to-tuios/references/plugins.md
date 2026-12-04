# Plugins: find them, classify them, recommend a migration

Read this after the config is inventoried. The question is not "how do I port this
plugin" but **"what is this plugin actually, and does it need tmux at all?"**

Most tmux plugins are one of five things: keybindings, a popup command, a status-line
renderer, a background hook, or a panel UI. Only the last one needs a herdr plugin.
The others are config, a popup, a dock component, or a hook.

---

## 1. Where to find plugins

Check every default location and whatever TPM was told to use:

```bash
printf 'TMUX_PLUGIN_MANAGER_PATH=%s\n' "${TMUX_PLUGIN_MANAGER_PATH:-}"
for d in "${TMUX_PLUGIN_MANAGER_PATH:-}" ~/.tmux/plugins ~/.config/tmux/plugins; do
  [ -n "$d" ] && [ -d "$d" ] && find "$d" -maxdepth 1 -mindepth 1 -type d -printf '%p\n'
done
```

Read the declarations too — a plugin can be installed but not loaded, or loaded from a
path outside the defaults:

```bash
rg -n '^\s*set(-option)?\s+-g\s+@plugin\b|/tpm' ~/.tmux.conf ~/.config/tmux/tmux.conf 2>/dev/null
```

For each directory, find the entry script:

```bash
p=~/.tmux/plugins/example
find "$p" -maxdepth 2 -type f \( -name '*.tmux' -o -name '*.sh' -o -name '*.bash' \) -printf '%p\n' | head -20
```

TPM convention: `*.tmux` is sourced at server start; `main.tmux` / `<name>.tmux` is the
usual entry. Some plugins only ship a `scripts/` directory and a single bind in the
entry file.

---

## 2. Read the plugin's mechanism

Scan for the constructs that decide the verdict:

```bash
rg -n 'bind-key|unbind-key|run-shell|set-hook|status-(left|right)|#\(|display-popup|display-menu|send-keys -X|set -g @|\btmux\b|#\{' "$p" | head -100
```

Then read the entry script itself. The comments usually state the intended feature.

| Signal | Mechanism | Likely verdict |
|---|---|---|
| only `bind-key` / `unbind-key` | keybindings | config translation, no plugin |
| `run-shell` with fzf, gum, fzf-links, a menu | popup | `tuios popup` or command key `type="popup"` |
| `status-left`, `status-right`, `#(script)` | status line | `[dock.custom.NAME]` component |
| `set-hook`, `run-shell -b`, a watcher loop | background | `[hooks]`, plugin `[[events]]` only if distributing |
| `display-popup` | popup | `tuios popup` |
| `display-menu` | menu UI | command palette or popup; plugin pane if stateful |
| `send-keys -X`, `copy-pipe` | copy mode | `[keybindings.copy_mode]` / `[[keybindings.copy_pipe]]` |
| opens its own pane/sidebar | panel UI | herdr plugin `[[panes]]` |
| `set -g @option` | user config | plugin config or tuios config |
| theme colours/styles | theme | `tuios theme` / `import-theme`; do not port |
| direct `tmux` CLI calls, `#{...}` formats | tmux-specific | rewrite or shim; see §3 |

---

## 3. Does it require tmux specifically?

This is a code question. Count the hard dependencies:

```bash
rg -n 'TMUX_PANE|\bTMUX\b|\btmux\b|#\{[a-z_]+\}|send-keys -X|display-message -p|if-shell -F|set -g @' "$p"
```

| Hit | Weight | Why |
|---|---|---|
| `tmux <verb>` calls in the main path | **high** | tuios has different verbs and a partial shim |
| `#{...}` format strings | **high** | tmux format language; no tuios equivalent in scripts |
| `send-keys -X` / copy-mode commands | **high** | copy mode ignores remote keys |
| `TMUX_PANE` / `TMUX` in a pane script | **medium** | tuios uses `TUIOS_PANE_ID` / `HERDR_PANE_ID` |
| `TMUX_PANE` in status/`run-shell` | **low** | it was already absent in those tmux contexts |
| `display-popup` / `display-menu` | **medium** | popup exists; menus need a different UI |
| `bind-key` only | **low** | direct translation |
| `run-shell` with external tools | **low** | same shell, different launcher |

Verdict:

- **High, core path** → recommend a rewrite against tuios verbs, or the tmux shim
  (`tuios tmux …`) as a temporary bridge. A rewrite is usually smaller than it looks
  because tuios already provides the feature.
- **High, optional path** → recommend the smaller mechanism and drop the tmux-only
  branch.
- **Low / medium** → recommend config, popup, dock, or hook as below.

Also check whether it needs an attached client or a tty:

```bash
rg -n 'client_tty|display-popup|display-message|tty|/dev/tty|fzf|gum|whiptail|dialog' "$p"
```

A popup plugin usually does; a status renderer does not; a hook does not.

---

## 4. Recommendation matrix

| Verdict | Recommend | Effort | Risks |
|---|---|---|---|
| Keybindings only | `[keybindings.*]` / `[[keybindings.command]]`; do not install | minutes | key collisions, preset wins |
| Popup command | `tuios popup` or command key `type="popup"` | minutes | needs attached client; tty assumptions |
| Status-line / dock | `[dock.custom.NAME]` + `refresh` | tens of minutes | client-side, no session env, hidden on empty/failure |
| Background hook | `[hooks]` entry | minutes | daemon vs client hooks; restart for daemon hooks |
| Panel/TUI | herdr plugin `[[panes]]` + `[[actions]]` | hours | env contract, placement, focus |
| tmux-specific core | Rewrite against tuios verbs, or shim temporarily | hours | format strings, copy mode, CLI differences |
| Theme/status styling | `tuios theme`, dock colours; do not port | minutes | none |
| Already built in | Drop the plugin | none | verify with `tuios --skill all` |

Before recommending a port, check whether tuios already has the feature:

```bash
tuios --skill all | rg -i '<feature>'
tuios run-command --list | rg -i '<feature>'
tuios keybinds list --json | jq -r '.[] | select(.description|test("<feature>";"i"))'
tuios list-options | rg -i '<feature>'
```

Copy-pipe, paste buffers, session restore, sidebar, agent state, themes, command
palette, pane navigator, scratch pads, link handling, and mouse selection are built in.
Recommending a plugin for one of those is a migration bug.

---

## 5. Recommendation details

### Popup plugins

tmux popup plugins usually do: bind a key → `run-shell` → fzf/gum/menu in a popup,
often passing `#{client_tty}`. In tuios:

```toml
[[keybindings.command]]
key = "prefix+F"
type = "popup"
command = "~/.config/tuios/scripts/fzf-menu.sh"
description = "fzf menu"
```

- `tuios popup` is a real pane, so it has a tty and pane identity; the
  `#{client_tty}` dance is unnecessary.
- The popup closes when the command exits; `--wait` returns its status,
  `--capture-stdout` returns its stdout.
- A popup needs an attached client. A hook or daemon job does not.

Recommend popup when the plugin is one-shot and interactive. Do not build a plugin for
it.

### Status-line / dock plugins

tmux `status-right '#(script)'` becomes a dock component:

```toml
[dock]
right = ["custom/agents", "cpu", "ram", "session-controls"]

[dock.custom.agents]
command  = "~/.config/tuios/dock/agents.sh"
refresh  = "event:after-agent-state"
on-click = "tuios list-windows"
```

- `refresh` is `once`, `push`, `event:<hook-event>`, or a duration like `30s`.
- The first line of stdout is the cell; empty output or a failure hides the component.
- The component runs in the **client** and dies with it. Anything that must run with
  no client attached is a hook.
- The dock gets `TUIOS_DOCK_COMPONENT`, `TUIOS_SERVER`, `TUIOS_SESSION`,
  `TUIOS_SOCKET`; it does **not** get a pane id or session env. Query what you need.
- `tuios list-dock-components --json` needs an attached client.
- Do not translate a whole status format string; split it into cells and map each to a
  built-in or custom component.

Recommend a dock component for anything that only renders text. Recommend a hook for
anything that must *do* something.

### Background hooks

```toml
[hooks]
after-new-window = ["~/.config/tuios/hooks/on-new.sh"]
after-agent-state = ["~/.config/tuios/hooks/alert.sh"]
```

Daemon hooks: `after-new-window`, `after-close-window`, `after-focus-change`,
`after-workspace-switch`, `after-agent-state`, `after-command-finished`,
`after-new-worktree`, `after-settle`.
Client hooks: `after-attach`, `after-detach`, `after-resize`,
`after-layout-change`, `after-theme-change`.

`tuios list-hooks` is the ground truth. A daemon hook needs `tuios restart-server`
after a config edit.

### Panel/TUI plugins (full rewrite)

Only when the plugin owns a persistent panel the user interacts with. Minimum manifest:

```toml
id = "you.plugin"
name = "Plugin"
version = "0.1.0"
min_herdr_version = "0.7.0"

[[actions]]
id = "open"
title = "Open"
contexts = ["pane", "global"]
command = ["bash", "open.sh"]

[[panes]]
id = "board"
title = "Board"
placement = "overlay"
command = ["bash", "board.sh"]
```

Bind the action:

```toml
[[keybindings.command]]
key = "prefix+B"
type = "plugin_action"
command = "you.plugin.open"
description = "Open plugin"
```

Install from outside a tuios pane:

```bash
tuios plugins link ~/src/plugin
tuios plugins build you.plugin
tuios plugins enable you.plugin
tuios plugins info you.plugin
```

Manifest fields, event names, and runtime APIs belong to `herdr-plugin-dev`. Do not
re-document them here.

### tmux-specific plugins

If the core path calls `tmux` or uses `#{...}` formats, the honest recommendation is a
rewrite. Use the shim only as a bridge while the rewrite lands:

```bash
tuios tmux list-windows
tuios tmux display-message -p '#{pane_id}'
```

The shim answers common commands, not every option or format. A plugin that depends on
exact tmux output will still break.

---

## 6. Report template

One row per plugin, then a short recommendation:

```markdown
## Plugin inventory

| plugin | path | entry | mechanism | tmux-specific hits | needs tty/client | recommendation | effort |
|---|---|---|---|---|---|---|---|
| tmux-fzf | ~/.tmux/plugins/tmux-fzf | main.tmux | bind + run-shell + fzf | client_tty | yes | popup command key | 15 min |
| tmux-yank | ~/.tmux/plugins/tmux-yank | yank.tmux | copy-mode binds + copy-pipe | send-keys -X | no | copy-pipe config, drop plugin | 10 min |
| tmux-continuum | ~/.tmux/plugins/tmux-continuum | continuum.tmux | status #() + hooks | status formats | no | resurrect + hook | 30 min |
| ... | | | | | | | |

## Recommendations

1. **<plugin>** — <verdict>. Why: <evidence lines>. Do: <smallest mechanism>.
   Risk: <env/client/format>.
2. ...
```

Rules for the report:

- Cite the file and line that decided the verdict.
- State the mechanism, not the plugin's marketing description.
- Give the smallest mechanism first; a plugin is the last resort.
- Mark "already built in" explicitly, with the tuios feature name.
- Put accepted differences (cosmetic/theme/clock) in a separate list.

---

## 7. Gotchas

1. **Plugin actions have no `TUIOS_PANE_ID`/`TUIOS_PANE_TOKEN`.** Use `HERDR_PANE_ID`
   or `HERDR_PLUGIN_CONTEXT_JSON`. Plugin **panes** do get full pane identity.
2. **Plugin builds get no runtime env.** Do not resolve `HERDR_*` at build time.
3. **`link` does not build.** Run `tuios plugins build ID`, or use `install`.
4. **Event names differ from hook names.** Plugin `[[events]]` use herdr names
   (`pane.agent_status_changed`, `workspace.created`); `[hooks]` use tuios names
   (`after-agent-state`, `after-new-window`).
5. **A plugin event needs the plugin enabled.** A hook is config-level.
6. **Lifecycle commands refuse inside tuios.** `TUIOS_ENV=1` blocks
   `link/enable/disable/uninstall/unlink`; run them from outside, or unset `TUIOS_*`.
7. **Dock components are client-side.** They die with the client and inherit its
   environment; a client launched from inside a pane leaks that pane's `TUIOS_*`.
8. **Status `#()` in tmux had global env only.** A plugin that relied on pane identity
   there was already broken; do not reproduce the bug in a dock component.
9. **Do not port theme/status styling.** `tuios theme` and dock components are the
   supported path; a plugin that paints the status line fights the dock.
10. **`tuios plugins install` needs a source it can clone/build.** Local development is
    `link` + manual `build`.
