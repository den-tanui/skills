# Gotchas (full list)

Read this when something behaves unexpectedly and you want the complete hazard list — these are the traps that cost the most debugging time.

- **No shell expansion**: `command` values are argv arrays. Herdr does NOT run them through
  a shell. `command = ["echo", "$HOME"]` prints literal `$HOME`, not the variable value.
  Use a shell (`bash -c "..."`) when you need expansion.

- **Build commands ≠ runtime commands**: Build commands run in a different environment.
  They don't receive `HERDR_SOCKET_PATH`, `HERDR_BIN_PATH`, or any plugin context env vars.
  Don't rely on plugin env vars in your build scripts.

- **Manifest mutability during install**: Changing `herdr-plugin.toml` during the build step
  aborts the installation. The manifest preview is captured before builds run.

- **Plugin root is a managed checkout**: On GitHub-installed plugins, `HERDR_PLUGIN_ROOT` is a
  git checkout. Reinstalling replaces it. Store user data in `HERDR_PLUGIN_CONFIG_DIR`.

- **Link handlers match in order**: Herdr checks link handlers in manifest order across ALL
  installed plugins. Put more specific patterns before general ones.

- **Environment variable injection**: Herdr injects env vars before running the command, but
  the command's own child processes inherit them. If your command starts a long-lived process,
  it will inherit Herdr env vars — be aware of env var namespace pollution.

- **Windows pane commands**: On Windows, pane commands use Herdr's normal Windows pane launcher
  and must be valid Windows argv commands. `npm.cmd`, `bun.cmd`, `pnpm.cmd` resolve correctly
  when on PATH.

- **Event handlers should be fast and idempotent**: Herdr does not wait for event handlers to
  complete. A slow handler doesn't block Herdr, but it may get killed if it takes too long.
  Design handlers to be safe to run multiple times.

- **Link handler actions receive extra context**: In addition to `HERDR_PLUGIN_CONTEXT_JSON`,
  link handler actions set `HERDR_PLUGIN_CLICKED_URL` and `HERDR_PLUGIN_LINK_HANDLER_ID` as
  separate env vars for shell script convenience.

- **Testing pane opening**: When testing a pane-opening action locally, the action's command
  runs with the plugin directory as cwd. If your pane binary isn't on PATH, use the full path
  or `$HERDR_PLUGIN_ROOT/bin/...` to reference it.

- **Logs are your friend**: Use `herdr plugin log list --plugin <id>` to see output and errors.
  Both stdout and stderr from plugin commands are captured.
