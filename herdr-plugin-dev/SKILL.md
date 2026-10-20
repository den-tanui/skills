---
name: herdr-plugin-dev
description: >-
  Develop, modify, test, and publish Herdr plugins from scratch. Use this skill whenever the user
  wants to create a new Herdr plugin, add actions/events/panes/link handlers to an existing plugin,
  understand or write a herdr-plugin.toml manifest, build or test a plugin with `herdr plugin link`,
  debug plugin logs, troubleshoot plugin env vars or HERDR_BIN_PATH issues, learn how plugins call
  back into Herdr via the CLI or socket, or publish a plugin to the Herdr marketplace. Also use
  when asked about herdr-plugin.toml fields, plugin directory structure, plugin build commands,
  [[actions]]/[[events]]/[[panes]]/[[link_handlers]] manifest sections, or the HERDR_PLUGIN_*
  environment variables. Do NOT use this skill for general Herdr usage questions — that's the
  Herdr docs domain.
license: MIT
metadata:
  herdr_min_version: "0.7.0"
  herdr_docs_url: https://herdr.dev/docs/plugins/
  herdr_marketplace_url: https://herdr.dev/plugins/
---

# Herdr Plugin Development

A comprehensive guide to creating, testing, and publishing plugins for Herdr. Herdr plugins are
shareable, executable workflow packages — a directory with a `herdr-plugin.toml` manifest and
commands Herdr can launch. **No SDK is required.** The entire Herdr CLI is the plugin API.

Plugins exist so Herdr stays lean. The core focuses on terminal workspaces, panes, agents, and a
stable CLI/socket API. Plugins turn that extension surface into reusable workflows.

Use this skill when you are creating, changing, debugging, or publishing a Herdr plugin. This file
gets you to a linked plugin; everything else is one reference file away — see the
[reference map](#reference-map).

## Quick Start — The Minimal Plugin

A plugin is a directory with two files:

```
my-plugin/
├── herdr-plugin.toml      # manifest (required)
└── index.js               # your executable (any language)
```

**herdr-plugin.toml:**

```toml
id = "my-org.my-plugin"
name = "My Plugin"
version = "0.1.0"
min_herdr_version = "0.7.0"
description = "What it does"
platforms = ["linux", "macos", "windows"]

[[actions]]
id = "hello"
title = "Say hello"
command = ["node", "index.js"]
```

**index.js:**

```javascript
const { spawnSync } = require("node:child_process");
const herdr = process.env.HERDR_BIN_PATH ?? "herdr";
spawnSync(herdr, ["workspace", "list"], { encoding: "utf8", stdio: "inherit" });
```

**Link and test:**

```bash
herdr plugin link /path/to/my-plugin
herdr plugin action invoke my-org.my-plugin.hello
herdr plugin log list --plugin my-org.my-plugin
```

## Plugin Shape — What to Declare Where

Every capability is a manifest section: Herdr validates the manifest, then runs your argv commands
with injected context. Declare only what you need.

| You want to… | Declare | Runs when | Notes |
|---|---|---|---|
| Give users a menu/keybind entrypoint | `[[actions]]` | Action invoked | Globally qualified as `plugin-id.action-id`; `contexts` gates availability |
| React to something happening in Herdr | `[[events]]` | Event fires | Herdr does not wait; handlers must be fast and idempotent |
| Show plugin UI in a terminal pane | `[[panes]]` | `herdr plugin pane open` | `placement`: `overlay` (default), `split`, `tab`, `zoomed` |
| Route Ctrl+click on a terminal URL | `[[link_handlers]]` | URL clicked | Rust regex, matched against the full URL |
| Prepare deps or a binary at install time | `[[build]]` | `herdr plugin install` | Not run by `plugin link`; no plugin env vars |
| Persist config or runtime state | `HERDR_PLUGIN_CONFIG_DIR` / `HERDR_PLUGIN_STATE_DIR` | Any invocation | Never store durable data in `HERDR_PLUGIN_ROOT` |

## Gotchas

The four that cause the most breakage — the full list is in
[`references/gotchas.md`](references/gotchas.md).

- **No shell expansion**: `command` values are argv arrays. Herdr does NOT run them through
  a shell. `command = ["echo", "$HOME"]` prints literal `$HOME`, not the variable value.
  Use a shell (`bash -c "..."`) when you need expansion.
- **Build commands ≠ runtime commands**: Build commands run in a different environment.
  They don't receive `HERDR_SOCKET_PATH`, `HERDR_BIN_PATH`, or any plugin context env vars.
- **Plugin root is a managed checkout**: On GitHub-installed plugins, `HERDR_PLUGIN_ROOT` is a
  git checkout. Reinstalling replaces it. Store user data in `HERDR_PLUGIN_CONFIG_DIR`.
- **Event handlers should be fast and idempotent**: Herdr does not wait for event handlers to
  complete. A slow handler may get killed. Design handlers to be safe to run multiple times.

## Reference Map

| Reference | Read this when… |
|---|---|
| [`references/manifest.md`](references/manifest.md) | you are writing or changing any `herdr-plugin.toml` field, adding an entrypoint type, or fixing a validation error |
| [`references/runtime.md`](references/runtime.md) | you are choosing a language, or need the `HERDR_PLUGIN_*` env vars, the context JSON shape, or storage rules |
| [`references/host-api.md`](references/host-api.md) | your plugin needs to call back into Herdr over `HERDR_BIN_PATH` or the raw socket |
| [`references/testing.md`](references/testing.md) | you are linking locally, invoking actions, opening panes, reading logs, keybinding, or unlinking |
| [`references/publishing.md`](references/publishing.md) | you are ready to publish to the marketplace or ship a multi-plugin repo |
| [`references/patterns.md`](references/patterns.md) | you want a recipe: pane-opening action, event notify, layout bootstrap, singleton pane, fzf picker |
| [`references/examples.md`](references/examples.md) | you want one complete plugin wiring actions, events, panes, and link handlers together |
| [`references/gotchas.md`](references/gotchas.md) | something behaves unexpectedly and you want the full 11-item hazard list |
