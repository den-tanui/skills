# Installation, Configuration & Security

Read this when installing the plugin, tuning environment variables, or configuring permission rules.

## Installation & Setup

### Adding to OpenCode Config

Add the plugin to your OpenCode configuration file (`.opencode/config.json` or `opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["opencode-pty"]
}
```

OpenCode will automatically install the plugin on the next run.

### Updating the Plugin

OpenCode checks for plugin updates automatically on startup. No manual action required.

**Force Reinstall (if needed)**:

```bash
rm -rf ~/.cache/opencode/node_modules/opencode-pty
opencode
```

### Loading Local Development Version

For local development, point to the local checkout:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["file:///absolute/path/to/opencode-pty/index.ts"]
}
```

---

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PTY_MAX_BUFFER_LINES` | `50000` | Max lines to keep per session |
| `PTY_WEB_HOSTNAME` | `::1` | Web server hostname (IPv6 loopback) |
| `PTY_WEB_PORT` | `0` (random) | Web server port (0 = auto-assign) |

**Example: Set custom buffer size**:

```bash
export PTY_MAX_BUFFER_LINES=100000
export PTY_WEB_PORT=5555
opencode
```

### Permission Configuration

Add to `opencode.json`:

```json
{
  "permission": {
    "bash": {
      "npm run dev": "allow",
      "npm run build": "allow",
      "npm test *": "allow",
      "cargo build": "allow",
      "python *": "allow",
      "git push": "deny",
      "rm -rf": "deny"
    }
  }
}
```

The plugin respects OpenCode's permission system. Commands matching your permissions will be allowed or denied accordingly.

---

## Permissions & Security

### How Permissions Work

Commands spawned via `pty_spawn` are checked against your `permission.bash` configuration in `opencode.json`.

### Permission Levels

- **`allow`**: Command always allowed
- **`deny`**: Command never allowed
- **`ask`**: (Treated as `deny` by this plugin - cannot trigger UI)
- **`external_directory` with `ask`**: (Treated as `allow` - working directory outside project)

### Example: Safe Development Configuration

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "bash": {
      "npm *": "allow",
      "yarn *": "allow",
      "cargo *": "allow",
      "python *": "allow",
      "git clone": "allow",
      "git pull": "allow",
      "git push": "deny",
      "git reset --hard": "deny",
      "rm -rf": "deny",
      "sudo *": "deny"
    }
  }
}
```

### Important Security Notes

**"ask" permissions are treated as "deny"**: Since plugins cannot trigger OpenCode's permission prompt UI, commands matching an "ask" pattern will be denied. You'll see a toast notification explaining this.

**"external_directory" with "ask" is treated as "allow"**: When the working directory is outside the project and `permission.external_directory` is set to "ask", this plugin allows it (with a notification).
