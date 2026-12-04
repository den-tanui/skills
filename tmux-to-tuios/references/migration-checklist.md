# Migration checklist

Run this in order. Each phase has a concrete output; do not start the next phase until
the current one has one.

Use a scratch config root for testing so a bad write does not touch the user's setup:

```bash
export XDG_CONFIG_HOME=/tmp/tcfg-migrate
mkdir -p "$XDG_CONFIG_HOME/tuios"
```

---

## Phase 0 — Preflight

- [ ] `command -v tmux` and `tmux -V` succeed.
- [ ] `command -v tuios` and `tuios --version` succeed.
- [ ] `tuios --skill all` runs (the binary's own documentation is available).
- [ ] Record both versions in the report.

```bash
for b in tmux tuios; do command -v "$b" && "$b" --version | head -1; done
tuios --skill all >/dev/null && echo "tuios skill: ok"
```

If either binary is missing, stop and install it. Do not plan against a guessed
version.

---

## Phase 1 — Inventory

- [ ] Config files found, including `source-file` targets.
- [ ] Effective options captured (`show-options -g`, `-gw`).
- [ ] All key tables captured (`list-keys`, including `-T copy-mode-vi`).
- [ ] Hooks captured (`show-hooks -g`).
- [ ] Status lines captured (`status-left`, `status-right`, formats).
- [ ] Plugins captured from config declarations and default directories.
- [ ] Every plugin has an entry script and a mechanism classification.

```bash
ls -l ~/.tmux.conf ~/.config/tmux/tmux.conf 2>/dev/null
tmux show-options -g > /tmp/tmux-options.txt
tmux show-options -gw > /tmp/tmux-window-options.txt
tmux list-keys > /tmp/tmux-keys.txt
tmux show-hooks -g > /tmp/tmux-hooks.txt
for d in "${TMUX_PLUGIN_MANAGER_PATH:-}" ~/.tmux/plugins ~/.config/tmux/plugins; do
  [ -n "$d" ] && [ -d "$d" ] && find "$d" -maxdepth 1 -mindepth 1 -type d
done
```

**Output:** a directive list, a binding list, a hook list, a status-cell list, and a
plugin table with paths.

---

## Phase 2 — Config translation

- [ ] Each `set -g` / `setw -g` has a tuios option or an "accepted difference" note.
- [ ] Each `set-hook` maps to a real tuios hook event.
- [ ] `set-environment` replaced by explicit args / file / hook.
- [ ] `run-shell` at load moved to a manual step, hook, or plugin startup.
- [ ] `source-file` replaced by `include = [...]` or `config.d/`.
- [ ] Status line split into dock cells.
- [ ] No dead option keys left in the config.

```bash
tuios config files
tuios config origin <table>
tuios list-options | rg -i '<option>'
tuios list-hooks
```

**Output:** a translated `config.toml` (or diff), plus a list of accepted differences.

---

## Phase 3 — Keybindings

- [ ] `tuios keybinds preset tmux` applied.
- [ ] Every custom `bind-key` translated or explicitly dropped.
- [ ] `-n` bindings placed in `global` or `terminal_mode` with a reason.
- [ ] `-r` bindings covered by `keybindings.repeat`.
- [ ] `\;` sequences resolved (one action / command key / split).
- [ ] Copy-mode binds and `copy-pipe` translated.
- [ ] `doctor` clean (or every conflict explained).
- [ ] Keys pressed in a real attached client.

```bash
tuios keybinds preset tmux
tuios keybinds doctor --json
tuios keybinds list-custom
tuios keybinds cheatsheet tmux --json | jq '{same:(.same|length), moved:(.moved|length), missing:(.missing|length)}'
tuios keybinds explain '%'
```

**Output:** a key map with no unexplained conflicts, verified by hand.

---

## Phase 4 — Plugins

For each plugin:

- [ ] Entry script read.
- [ ] Mechanism classified (keybinding / popup / status / hook / panel / tmux-specific).
- [ ] tmux-specific hits counted (`tmux`, `#{...}`, `send-keys -X`, `TMUX_PANE`).
- [ ] Client/tty requirement noted.
- [ ] "Already built in?" checked.
- [ ] Smallest mechanism recommended.
- [ ] Effort and risk recorded.

```bash
p=~/.tmux/plugins/example
find "$p" -maxdepth 2 -type f \( -name '*.tmux' -o -name '*.sh' \) -printf '%p\n'
rg -n 'bind-key|run-shell|set-hook|status-|#\(|display-popup|display-menu|send-keys -X|\btmux\b|#\{' "$p"
rg -n 'TMUX_PANE|\bTMUX\b|#\{[a-z_]+\}|send-keys -X|display-message -p' "$p"
tuios --skill all | rg -i '<feature>'
```

**Output:** the plugin table and recommendations from `references/plugins.md`.

---

## Phase 5 — Apply

- [ ] Config translation written to the owning file (`tuios config origin`).
- [ ] Keybindings written to the correct sections.
- [ ] Popup scripts written and bound.
- [ ] Dock components written with a refresh strategy.
- [ ] Hooks written and, for daemon hooks, `tuios restart-server` run.
- [ ] Plugins linked/built/enabled only where a plugin is the right mechanism.
- [ ] Nothing applied inside a tuios pane if it is a lifecycle command.

```bash
tuios keybinds doctor --json
tuios list-hooks
tuios plugins list --json
tuios refresh-dock <component>
tuios list-dock-components --json      # attached client required
```

**Output:** a working scratch session.

---

## Phase 6 — Verify and cut over

- [ ] A new session starts with the translated config.
- [ ] Every migrated key works in an attached client.
- [ ] Every dock component renders; failures are visible in
      `list-dock-components`.
- [ ] Every hook fires at least once (`tuios list-hooks` RUNS > 0).
- [ ] Every migrated popup opens and closes.
- [ ] Every plugin action runs (`tuios plugins run ID ACTION`).
- [ ] No tmux process is required for the migrated setup.

```bash
tuios keybinds doctor --json
tuios keybinds cheatsheet tmux --json | jq '{same:(.same|length), moved:(.moved|length), missing:(.missing|length)}'
tuios list-hooks
tuios plugins list --json
tuios list-dock-components --json
tuios list-windows --json
tuios capture-pane
```

**Output:** a verification log with commands, exit statuses, and observed output.

---

## Rollback

- [ ] Keep the original `~/.tmux.conf` and plugin directory untouched.
- [ ] Keep the translated tuios config in one file or a `config.d/` drop-in so it can
      be removed cleanly.
- [ ] If a daemon hook breaks startup, remove it from the owning file and run
      `tuios restart-server`.
- [ ] If a client hook breaks attach, start with `tuios --standalone` and remove the
      hook.
- [ ] tmux and tuios can coexist; a failed migration does not require uninstalling
      tuios.

---

## Traps

1. **Window/pane inversion.** tmux window = tuios workspace; tmux pane = tuios window.
2. **`[keybindings.prefix]` is ignored.** Use `prefix_mode`.
3. **Preset beats a colliding command key.** Check `doctor`.
4. **Status `#()` had global env only.** Do not assume pane identity in a dock
   component.
5. **Dock components are client-side.** They die with the client and need an attached
   client to exist.
6. **Plugin actions have no `TUIOS_PANE_ID`.** Use `HERDR_PANE_ID` or the context JSON.
7. **Plugin builds have no runtime env.**
8. **`link` does not build.**
9. **Lifecycle commands refuse inside a tuios pane.**
10. **A translated option that is not in `list-options` is not a real option.** Remove
    it instead of hoping.
