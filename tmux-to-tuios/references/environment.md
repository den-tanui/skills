# Environment: what each tmux and tuios context actually receives

Read this when a migrated script works in a pane but not in the status line, a plugin
cannot find its pane, or a hook behaves differently from `run-shell`.

The matrices below were observed on tmux 3.8 and tuios 0.12.1, not inferred from prose.
tuios 0.13.3 was current when this was written; re-run the probes at the bottom on the
target version before trusting a difference.

---

## 1. Why this matters

tmux and tuios run user code in several different places:

| tmux | tuios |
|---|---|
| pane shell | pane shell |
| `run-shell` | `[hooks]` command |
| status `#()` | `[dock.custom.NAME]` command |
| `display-popup` | `tuios popup` |
| TPM plugin script (at load) | plugin `[[actions]]` / `[[events]]` / `[[panes]]` / `[[build]]` |

Each context gets a different subset of variables, a different working directory, and
sometimes a different `TERM`. A script that reads `$TMUX_PANE` or relies on session
environment will break when moved to a context that lacks it.

---

## 2. tmux contexts

| Context | Identity vars | Session env | `TERM` | cwd |
|---|---|---|---|---|
| **Pane** | `TMUX`, `TMUX_PANE` | yes (global + session) | `tmux-256color` | pane's cwd |
| **`run-shell`** | `TMUX`, **no `TMUX_PANE`** | yes (global + current session) | inherits server | server cwd |
| **Status `#()`** | `TMUX=…,-1`, **no `TMUX_PANE`** | **no** — global only | inherits server | server cwd |
| **`display-popup`** | `TMUX=…,0`, **no `TMUX_PANE`** | yes (global + session) | inherits server | server cwd |

Consequences:

- A status script cannot discover the focused pane from `TMUX_PANE`; it must ask tmux
  (`tmux display-message -p '#{pane_id}'`) and even that runs without a client context.
- `run-shell` sees `set-environment -g` and the current session's variables, but not
  `TMUX_PANE`.
- `display-popup` sees session env but not the pane id; pass the pane in explicitly
  (`display-popup -E "script #{pane_id}"`).
- `set-environment -g` reaches new sessions/windows and `run-shell`.
  `set-environment -t <session>` reaches that session's new windows but not other
  sessions.
- `TMUX_PLUGIN_MANAGER_PATH` is set by TPM, not by tmux. A non-TPM install will not
  have it.

Probe:

```bash
tmux new-session -d -s probe 'sleep 300'
tmux run-shell 'env | sort > /tmp/tmux-run-shell.env'
tmux set -g status-right '#(env | sort > /tmp/tmux-status.env)'
tmux display-popup -E 'env | sort > /tmp/tmux-popup.env'
tmux display-message -p '#{pane_id}'
```

`display-popup` and status `#()` need an attached client; headless tests silently do
nothing.

---

## 3. tuios contexts

### Pane

Full pane identity:

| Variable | Meaning |
|---|---|
| `TUIOS_ENV=1` | this process is inside a tuios pane |
| `TUIOS_PANE_ID` | this pane |
| `TUIOS_WINDOW_ID` | this pane's window |
| `TUIOS_SESSION` | session name |
| `TUIOS_SOCKET` | daemon socket |
| `TUIOS_HOST` | host name |
| `TUIOS_PANE_TOKEN` | capability token for pane-scoped calls |
| `TUIOS_PANE_GRANTS` | grants this pane holds |
| `TUIOS_PANE_TTY` | the pane's tty |
| `TUIOS_RESTORED=1` | sometimes, when the pane came from a restored session |
| `HERDR_ENV=1` | herdr compatibility layer is active |
| `HERDR_PANE_ID` | herdr's pane id (`w<session>:p<window>`) |
| `HERDR_TAB_ID` | this pane's workspace |
| `HERDR_WORKSPACE_ID` | this pane's session |
| `HERDR_SOCKET_PATH` | herdr-compatible socket |
| `HERDR_BIN_PATH` | `herdr` link to tuios |

`TERM=xterm-256color`, `TERM_PROGRAM=ghostty`,
`TERM_PROGRAM_VERSION` (the tuios version; 0.12.1 in the original probe, and it
follows the binary). cwd is the
focused pane's cwd.

### Popup (`tuios popup`)

Gets the full pane environment with a **new** `TUIOS_PANE_ID` and
`TUIOS_PANE_TOKEN`; no `TUIOS_RESTORED`. cwd is the focused pane's cwd. This is the
closest tuios analogue of `display-popup`, but it is a real pane with pane identity.

### Plugin action

| Variable | Present |
|---|---|
| `HERDR_PLUGIN_ID`, `HERDR_PLUGIN_ROOT`, `HERDR_PLUGIN_CONFIG_DIR`, `HERDR_PLUGIN_STATE_DIR` | yes |
| `HERDR_PLUGIN_ACTION_ID`, `HERDR_PLUGIN_CONTEXT_JSON` | yes |
| `HERDR_PANE_ID` | yes (focused pane) |
| `TUIOS_PANE_ID`, `TUIOS_PANE_TOKEN`, `TUIOS_WINDOW_ID`, `TUIOS_SESSION` | **no** |
| cwd | plugin root |
| `TUIOS_SERVER` | set when tuios was started with `--server` |

An action that needs a pane must use `HERDR_PANE_ID` or
`HERDR_PLUGIN_CONTEXT_JSON.focused_pane_id`. Do not fall back to `TUIOS_PANE_ID`.

### Plugin pane

Full pane environment (including `TUIOS_PANE_ID`, `TUIOS_PANE_TOKEN`,
`TUIOS_WINDOW_ID`, `TUIOS_SESSION`) **plus** `HERDR_PLUGIN_*`, including
`HERDR_PLUGIN_ENTRYPOINT_ID`. cwd is the plugin root. This is the only plugin context
with full pane identity.

### Plugin event

Daemon context plus `HERDR_PLUGIN_EVENT` and `HERDR_PLUGIN_EVENT_JSON`. No pane token
and no `TUIOS_SESSION`. cwd is the plugin root. The event payload is the source of
truth for what happened.

### Plugin build

No runtime `HERDR_PLUGIN_*`. Observed: `PWD`, `TUIOS_RESTORED=1`, `TUIOS_SERVER` (when
named). cwd is the plugin root. Resolve nothing at build time that only exists at
runtime.

### Dock custom component

Runs in the **client**, inherits the client's environment, and receives:

| Variable | Meaning |
|---|---|
| `TUIOS_DOCK_COMPONENT` | the component name |
| `TUIOS_SERVER` | daemon selector, when named |
| `TUIOS_SESSION` | session shown by the client |
| `TUIOS_SOCKET` | daemon socket |
| `TUIOS_RESTORED=1` | observed in the dock context |

A clean client has **no** `TUIOS_PANE_ID` and no `HERDR_*`. Launching the client from
inside another tuios pane leaks that outer pane's `TUIOS_*`/`HERDR_*` into the dock;
test from a clean terminal.

There is a size guard on the dock environment: a component whose environment exceeds
**256 KiB** is not run (observed string). Do not stuff large state into env vars; use a
file or `TUIOS_SERVER` queries.

### Hooks

A hook runs a shell command on an event, with `TUIOS_*` facts for that event. Daemon
hooks run with nobody attached; client hooks run in the client. Event-specific
variables include:

| Event | Extra variables |
|---|---|
| `after-agent-state` | `TUIOS_AGENT_STATE`, `TUIOS_AGENT_PREV_STATE`, `TUIOS_AGENT_HARNESS`, `TUIOS_AGENT_MESSAGE`, `TUIOS_WINDOW_ID`, `TUIOS_WINDOW_NAME`, `TUIOS_SESSION_ID` |
| `after-new-worktree` | `TUIOS_WORKTREE_PATH`, `TUIOS_WORKTREE_BRANCH`, `TUIOS_WORKTREE_REPO_ROOT`, `TUIOS_WORKTREE_CREATED_BRANCH` |
| `after-settle` | `TUIOS_SETTLE_REASON` |
| `after-theme-change` | `TUIOS_THEME`, `TUIOS_THEME_BG`, `TUIOS_THEME_LIGHT` |

`TUIOS_SESSION_ID` is the session's **name**. Use `tuios list-hooks` to see whether an
event fired and what it returned.

---

## 4. Side-by-side porting rules

| If the tmux script… | In tuios… |
|---|---|
| reads `$TMUX_PANE` in a pane | keep: `TUIOS_PANE_ID` (or `HERDR_PANE_ID`) |
| reads `$TMUX_PANE` in `run-shell` | it never worked; pass the pane explicitly |
| reads `$TMUX_PANE` in status `#()` | it never worked; use a dock component and `TUIOS_SESSION`, then query panes |
| reads session env set by `set-environment` | no equivalent; pass arguments or write a file |
| assumes cwd = pane cwd | true in panes and popups; **false** in hooks, dock, plugin actions (plugin root / server cwd) |
| assumes `TERM=tmux-256color` | tuios panes are `xterm-256color`; check terminfo and `$TERM_PROGRAM` |
| runs in a popup and needs a tty | `tuios popup` is a pane with a tty; `capture-pane`/`send-keys` work |
| uses `$TMUX` to detect nesting | use `$TUIOS_ENV=1`; `$TMUX` is absent unless a real tmux runs in the pane |
| uses `$TMUX_PLUGIN_MANAGER_PATH` | no TPM; use `HERDR_PLUGIN_ROOT`/config dir in a plugin |
| needs the daemon after the client exits | use a `[hooks]` entry, not a dock component |
| needs the current session in a plugin action | no `TUIOS_SESSION`; query `tuios session-info` with `TUIOS_SERVER` |

Nested calls: when the user runs `tuios --server NAME`, `TUIOS_SERVER` is set in
plugin actions, builds and dock components so a nested `tuios` call reaches the same
daemon. Use `tuios ${TUIOS_SERVER:+--server "$TUIOS_SERVER"} …` or rely on the
inherited flag where the context provides it.

---

## 5. Probe harness

Run these in a scratch session and diff the files. Use a temp `XDG_CONFIG_HOME` and a
named server so the test does not touch the user's setup.

```bash
export XDG_CONFIG_HOME=/tmp/tcfg-env
mkdir -p "$XDG_CONFIG_HOME/tuios"
tuios --server envtest new envtest --detach
tuios --server envtest new-window probe --no-focus -- sh -c 'env | sort > /tmp/tuios-pane.env; sleep 300'
```

Then, from a real attached client (the dock needs one):

```bash
tuios --server envtest popup -- sh -c 'env | sort > /tmp/tuios-popup.env'
tuios --server envtest plugins link /tmp/tplug
tuios --server envtest plugins enable <id>
tuios --server envtest plugins run <id> <action>     # writes /tmp/tuios-action.env
tuios --server envtest refresh-dock <component>      # component writes its own env
```

Minimal plugin probe:

```toml
id = "probe.env"
name = "env probe"
version = "0.1.0"
min_herdr_version = "0.7.0"

[[actions]]
id = "dump"
title = "Dump env"
command = ["sh", "-c", "env | sort > /tmp/tuios-action.env"]

[[panes]]
id = "dump"
title = "Env"
placement = "overlay"
command = ["sh", "-c", "env | sort > /tmp/tuios-plugin-pane.env; sleep 60"]
```

Compare `TUIOS_PANE_ID`, `TUIOS_SESSION`, `TUIOS_PANE_TOKEN`, `HERDR_*`, `TERM`, and
`PWD` across the files. The differences are the porting contract.

Clean up:

```bash
tuios --server envtest kill-server
rm -rf /tmp/tcfg-env /tmp/tuios-*.env
```
