# Languages and Runtime Environment

Read this when you are picking an implementation language, or you need the `HERDR_PLUGIN_*` variables, the context JSON shape, or the storage rules.

## Choosing a Language

Herdr plugins work with any argv command. Choose based on what the plugin needs:

| Use case | Good choices |
|----------|-------------|
| Simple CLI wrappers, shell integration | **Bash** — no runtime deps, works everywhere |
| File manipulation, data processing | **Python** — rich stdlib, `pip` installable |
| Event-driven, HTTP, config files | **Node.js/TypeScript** — npm ecosystem, good for event handlers |
| TUI, performance-sensitive | **Rust** — binary, zero deps at runtime, great for TUIs |
| CLI that calls back to Herdr heavily | **Go** — compiles to single binary, good stdlib |
| Quick layout/tooling scripts | **Lua** — lightweight, embedded in system tools |

**Key principle:** Herdr injects env vars for context. Your language choice only affects how you
read `process.env` (or equivalent) and call the Herdr CLI. Everything else is the same.

## Runtime Environment

Herdr injects these environment variables when running plugin commands:

### Always available

| Variable | Description |
|----------|-------------|
| `HERDR_ENV=1` | Confirms this is a Herdr plugin context |
| `HERDR_BIN_PATH` | Path to the running Herdr binary (use this for CLI calls) |
| `HERDR_SOCKET_PATH` | Socket path for raw JSON API calls |
| `HERDR_PLUGIN_ID` | The plugin's manifest id |
| `HERDR_PLUGIN_ROOT` | Plugin directory (installed or linked) |
| `HERDR_PLUGIN_CONFIG_DIR` | User-editable config directory (persists across reinstalls) |
| `HERDR_PLUGIN_STATE_DIR` | Runtime state directory (plugin owns lifecycle) |
| `HERDR_PLUGIN_CONTEXT_JSON` | Structured JSON with workspace, tab, pane, agent, etc. |
| `HERDR_PLUGIN_CLICKED_URL` | Link handler: the clicked URL |
| `HERDR_PLUGIN_LINK_HANDLER_ID` | Link handler: which handler matched |

### Context-dependent

| Variable | When set |
|----------|----------|
| `HERDR_WORKSPACE_ID` | When invoked from a workspace context |
| `HERDR_TAB_ID` | When a tab is active |
| `HERDR_PANE_ID` | When a pane is focused |
| `HERDR_PLUGIN_ACTION_ID` | During action invocation |
| `HERDR_PLUGIN_EVENT` | During event hook |
| `HERDR_PLUGIN_EVENT_JSON` | During event hook (full payload) |
| `HERDR_PLUGIN_ENTRYPOINT_ID` | During pane command |

### `HERDR_PLUGIN_CONTEXT_JSON` shape

The context JSON can include these fields (only the ones relevant to the invocation):

```json
{
  "workspace_id": "w-xxx",
  "workspace_label": "my-project",
  "tab_id": "t-yyy",
  "tab_label": "terminal",
  "focused_pane_id": "p-zzz",
  "focused_pane_agent": "my-agent",
  "focused_pane_status": "done",
  "agent_status": "done",
  "invocation_source": "link_click",
  "clicked_url": "https://github.com/...",
  "link_handler_id": "github-issue-or-pr"
}
```

### Storage guidance

- **`HERDR_PLUGIN_ROOT`** — Do NOT store user credentials or durable state here.
  GitHub-installed roots are managed source checkouts that get replaced on reinstall.
- **`HERDR_PLUGIN_CONFIG_DIR`** — User-editable config (`.env` files, configs, user prefs).
  Herdr creates this directory but does not touch its contents. The plugin owns the file format
  and lifecycle.
- **`HERDR_PLUGIN_STATE_DIR`** — Local runtime state (caches, temp data, generated files).
  Plugin owns lifecycle.

There is no Herdr-managed storage API in v1. Plugins that need durable state own their files.
