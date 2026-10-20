# Testing and Debugging

Read this when you are linking a plugin locally, invoking actions, opening panes, reading logs, keybinding, or unlinking.

## Linking a local plugin

```bash
herdr plugin link /path/to/my-plugin
# Output: Plugin linked successfully
```

Unlike `herdr plugin install`, `plugin link` does NOT run build commands — build manually.

## Listing and invoking actions

```bash
# List all registered plugins
herdr plugin list

# List actions for your plugin
herdr plugin action list --plugin my-org.my-plugin

# Invoke an action
herdr plugin action invoke my-org.my-plugin.hello

# Pass context to test an action
herdr plugin action invoke --context '{"workspace_id":"w-xxx"}' my-org.my-plugin.hello
```

## Opening panes

```bash
# Open a pane
herdr plugin pane open --plugin my-org.my-plugin --entrypoint board

# With placement override
herdr plugin pane open --plugin my-org.my-plugin --entrypoint board --placement split --direction right

# With environment
herdr plugin pane open --plugin my-org.my-plugin --entrypoint board --env "MY_VAR=value"
```

## Viewing logs

```bash
# List log files
herdr plugin log list --plugin my-org.my-plugin

# View specific log
herdr plugin log view --plugin my-org.my-plugin <log-id>
```

## Getting config and state directories

```bash
herdr plugin config-dir my-org.my-plugin
# Prints: /home/user/.local/share/herdr/plugins/my-org.my-plugin/config
```

## Keybinding an action in herdr config

In `~/.config/herdr/config.toml`:

```toml
[[keys.command]]
key = "prefix+l"
type = "plugin_action"
command = "my-org.my-plugin.hello"
description = "Run my plugin action"
```

## Unlinking

```bash
herdr plugin unlink my-org.my-plugin   # Unregisters, leaves files
herdr plugin uninstall my-org.my-plugin # Unregisters + removes checkout (GitHub installs)
```
