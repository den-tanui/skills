# The Manifest (`herdr-plugin.toml`)

Read this when you are writing, reviewing, or debugging any `herdr-plugin.toml` field, entrypoint type, or platform override.

The manifest is the contract between Herdr and the plugin. Herdr validates it, injects runtime
context, starts declared commands, and records logs.

## Top-level fields

```toml
id = "my-org.my-plugin"       # Required. Dotted kebab-case. Max 64 chars.
name = "My Plugin"            # Required. Human-readable.
version = "0.1.0"             # Required. Semantic version.
min_herdr_version = "0.7.0"   # Required. Oldest Herdr that supports your plugin's APIs.
description = "..."           # Optional. Shown in plugin list.
platforms = ["linux", "macos", "windows"]  # Optional. Item-level overrides exist.
```

**Plugin IDs** use ASCII letters, digits, dot, colon, underscore, and hyphen.  
**Local IDs** (action ids, pane ids, link handler ids) use the same chars **but not dots**.
Each local id type must be unique inside a plugin. Herdr qualifies action IDs as
`plugin-id.action-id` when it needs a globally unique name.

**`min_herdr_version`** is critical: Herdr refuses to link/install a plugin when its min version
is newer than the current binary. Set it to the oldest version that supports the APIs, event names,
and manifest fields your plugin uses.

## Platform overrides

`platforms` at the top level provides defaults. Every item type (build, action, event, pane, link
handler) can declare its own `platforms` to override:

```toml
platforms = ["linux", "macos"]

[[build]]
command = ["npm", "ci"]

[[build]]
command = ["npm", "run", "build:win"]
platforms = ["windows"]
```

## [[build]] — Build commands

Run during `herdr plugin install` after confirmation, before registration. If a build fails,
install aborts. `herdr plugin link` does **not** run builds — local authors build
manually.

```toml
[[build]]
command = ["npm", "ci"]

[[build]]
command = ["cargo", "build", "--release"]
platforms = ["linux", "macos"]
```

**Gotchas:**

- Build commands do NOT receive runtime plugin context env vars (no `HERDR_SOCKET_PATH`, etc.)
- Changing `herdr-plugin.toml` during a build aborts install
- Herdr does not install missing toolchains — document requirements
- Build commands are plain argv arrays — no shell expansion

## [[actions]] — Entrypoints

Actions are the primary way users interact with a plugin — they appear in Herdr's action menu and
can be bound to keys.

```toml
[[actions]]
id = "list-workspaces"      # Required. Unique within the plugin (no dots).
title = "List workspaces"   # Required. Display name.
description = "..."         # Optional. Shown in action menu.
contexts = ["workspace"]    # Optional. When this action is available.
command = ["node", "index.js"]  # Required. argv array.
platforms = ["linux", "macos"]  # Optional. Inherits top-level if omitted.
```

**`contexts`** controls when the action appears:

- `"workspace"` — available when a workspace is open
- `"pane"` — available when a pane is focused
- `"global"` — always available
- Omit for default behavior (check minimal plugin scope)

**Action invocation** receives these additional env vars:

- `HERDR_PLUGIN_ACTION_ID` — the action id being invoked
- `HERDR_PLUGIN_CONTEXT_JSON` — structured context (workspace, tab, pane, etc.)

## [[events]] — Event hooks

Plugins react to Herdr events. When the event fires, Herdr runs the command.

```toml
[[events]]
on = "worktree.created"
command = ["node", "notify.mjs"]

[[events]]
on = "pane.agent_status_changed"
command = ["bash", "on-agent-status.sh"]
```

**Available events (from the Herdr socket API):**

*Workspace lifecycle:*

- `workspace.created` — a workspace was created
- `workspace.focused` — a workspace gained focus
- `workspace.renamed` — a workspace was renamed
- `workspace.updated` — workspace metadata changed
- `workspace.closed` — a workspace was closed

*Tab lifecycle:*

- `tab.focused` — a tab gained focus
- `tab.renamed` — a tab was renamed

*Pane lifecycle:*

- `pane.created` — a pane was created
- `pane.focused` — a pane gained focus
- `pane.closed` — a pane was closed
- `pane.moved` — a pane moved between tabs/workspaces
- `pane.agent_detected` — an agent was detected in a pane
- `pane.agent_status_changed` — agent status changed (done, blocked, idle, etc.)

*Worktree lifecycle:*

- `worktree.created` — a new git worktree was created and opened as a workspace
- `worktree.opened` — an existing worktree was opened into a workspace
- `worktree.removed` — a worktree checkout was removed

*Note:* Event names are validated at link time. An unrecognised name produces a warning
but the link still succeeds. Check the `warnings` field in the `plugin.link` response.

**Event commands** receive:

- `HERDR_PLUGIN_EVENT` — the event name string
- `HERDR_PLUGIN_EVENT_JSON` — full event payload with context
- `HERDR_PLUGIN_CONTEXT_JSON` — current Herdr state

**Gotchas:**

- Event handlers should be idempotent — they may fire in quick succession
- A handler should no-op if the work is already done (e.g., worktree.created + worktree.opened
  can both fire for the same worktree)
- Keep event handlers fast. Herdr does not wait for them to complete before continuing.
- Do not rely on event ordering. Two near-simultaneous events may arrive in any order.

## [[panes]] — UI panes

Panes open plugin content as a Herdr terminal pane (split, tab, overlay, or zoomed).

```toml
[[panes]]
id = "board"              # Required. Unique within plugin (no dots).
title = "Project Board"   # Required. Shown as pane title.
placement = "overlay"     # Optional. Default: "overlay". One of: overlay, split, tab, zoomed.
command = ["node", "board.mjs"]  # Required. argv array.
platforms = ["linux", "macos"]  # Optional.
```

**Placement options:**

| Placement | Behavior |
|-----------|----------|
| `overlay` (default) | Temporary zoomed overlay over the active pane. Restores focus when closed. |
| `split` | Opens as a split pane beside the current pane. |
| `tab` | Opens as a new tab in the current workspace. |
| `zoomed` | Opens zoomed to full workspace size. |

Panes are opened via:

```bash
herdr plugin pane open --plugin <id> --entrypoint <pane-id> [--placement <type>] [--direction <dir>]
```

**Pane commands** receive `HERDR_PLUGIN_ENTRYPOINT_ID`. Once opened, they're normal Herdr panes —
you can call `pane.move`, `pane.swap`, `pane.resize`, `pane.zoom` through the CLI or socket.

On Windows, pane commands use Herdr's normal Windows pane launcher and must be valid Windows
argv commands.

## [[link_handlers]] — URL click routing

Route modified-clicks (Ctrl+click on every platform) on terminal URLs to a plugin action.

```toml
[[link_handlers]]
id = "github-issue-or-pr"     # Required. Unique within plugin (no dots).
title = "Preview GitHub issue" # Required.
pattern = "^https://github\\.com/[^/]+/[^/]+/(issues|pull)/[0-9]+/?$"  # Rust regex.
action = "open"               # Required. References an action ID in the SAME plugin.
```

**How it works:**

1. User Ctrl+clicks a URL in their terminal
2. Herdr matches the URL against each link handler's `pattern` (in manifest order)
3. On match, Herdr runs the linked action with `invocation_source = "link_click"`,
   `clicked_url`, and `link_handler_id` in `HERDR_PLUGIN_CONTEXT_JSON`
4. Shell plugins can also read `HERDR_PLUGIN_CLICKED_URL` and `HERDR_PLUGIN_LINK_HANDLER_ID`

**Gotchas:**

- `pattern` is a Rust regular expression. Use `\\.` for literal dots, not `\.`
- The pattern is matched against the **full** URL string
- Link handlers are checked in manifest order **within each plugin** — define more specific
  patterns before general ones
- The modified-click modifier is **Ctrl on every platform** (terminal mouse reports don't
  expose Cmd/Super separately from plain clicks)
- The referenced action must be declared by the same plugin (cannot point to another plugin)
