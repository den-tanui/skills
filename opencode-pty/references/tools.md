# Tools Reference

Read this when you need the exact parameters, return shape, or best practices for any `pty_*` tool.

## Available Tools

### 1. `pty_spawn` - Create a New Session

**Description**: Spawns a new background process in a PTY session.

**Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `command` | string | Yes | Command to execute (e.g., `npm`, `python`, `cargo`) |
| `args` | array | - | Arguments for the command (e.g., `["run", "dev"]`) |
| `workdir` | string | - | Working directory (defaults to current directory) |
| `env` | object | - | Environment variables to set |
| `title` | string | - | Descriptive name for the session (e.g., "Dev Server") |
| `notifyOnExit` | boolean | - | If `true`, send chat notification when process exits (default: `false`) |
| `timeoutSeconds` | number | - | Auto-kill session after N seconds (useful for tests) |

**Returns**:

```json
{
  "id": "pty_a1b2c3d4",
  "command": "npm",
  "args": ["run", "dev"],
  "title": "Dev Server",
  "status": "running",
  "pid": 12345
}
```

**Best Practices**:

- Use descriptive `title` values so the agent knows which session is which
- Set `notifyOnExit=true` for long-running processes (builds, tests, deployments)
- Use `timeoutSeconds` for tests to prevent infinite hangs
- Set relevant environment variables if needed (e.g., `PYTHONUNBUFFERED` for Python)

---

### 2. `pty_write` - Send Input to a Session

**Description**: Sends keyboard input (text, Ctrl+C, arrow keys, etc.) to a running PTY session.

**Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Yes | Session ID (e.g., `pty_a1b2c3d4`) |
| `data` | string | Yes | Input to send (text or escape sequences) |

**Escape Sequences**:

| Escape | Meaning | Use Case |
|--------|---------|----------|
| `\x03` | Ctrl+C | Stop running process |
| `\x04` | Ctrl+D | EOF / Exit |
| `\x1b[A` | Arrow Up | Navigate REPL history |
| `\x1b[B` | Arrow Down | Navigate REPL history |
| `\n` | Enter / Return | Submit input |

**Best Practices**:

- Always include `\n` at the end of text input to "submit" the command
- Use escape sequences for control signals (Ctrl+C, Ctrl+D)
- Send input only to sessions you know exist and are running

---

### 3. `pty_read` - Read Session Output

**Description**: Reads the output buffer from a PTY session with optional pagination and regex filtering.

**Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Yes | Session ID |
| `offset` | number | - | Starting line offset (0 = oldest, default: from current position) |
| `limit` | number | - | Max lines to return (default: all remaining) |
| `pattern` | string | - | Regex pattern to filter lines (e.g., `error\|ERROR\|warning`) |
| `ignoreCase` | boolean | - | Case-insensitive regex matching (default: `false`) |

**Returns**:

```json
{
  "lines": [
    "1 | > dev",
    "2 | Vite v5.0.0 building for production...",
    "3 | ✓ 1234 modules transformed.",
    "4 | built in 3.45s"
  ],
  "totalLines": 150,
  "offset": 0,
  "limit": 4,
  "byteLength": 340
}
```

**Best Practices**:

- Use `limit` to avoid huge responses for long-running processes
- Use `pattern` to extract relevant information (errors, warnings, success messages)
- Use `offset` + `limit` for pagination through large output
- Always set `ignoreCase=true` when searching for common keywords (Error, WARNING, Failed)

---

### 4. `pty_list` - List All Sessions

**Description**: Lists all PTY sessions with their status, PID, and line count.

**Parameters**: None (no parameters)

**Returns**:

```json
{
  "sessions": [
    {
      "id": "pty_dev_server",
      "title": "Dev Server",
      "command": "npm",
      "args": ["run", "dev"],
      "status": "running",
      "pid": 12345,
      "lineCount": 250,
      "exitCode": null,
      "startedAt": "2024-01-15T10:30:00Z"
    }
  ]
}
```

**Best Practices**:

- Use at the start of a task to understand the current state
- Check `status` before sending input to a session
- Monitor `lineCount` to detect if output buffer is growing unexpectedly

---

### 5. `pty_kill` - Terminate a Session

**Description**: Terminates a PTY session, optionally cleaning up the output buffer.

**Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Yes | Session ID |
| `cleanup` | boolean | - | If `true`, remove session from list entirely (default: `false`) |

**Returns**:

```json
{
  "id": "pty_dev_server",
  "status": "killed",
  "cleaned": true,
  "finalLineCount": 250
}
```

**Best Practices**:

- Use `cleanup=false` (default) to preserve output after killing
- Read output with `pty_read` **before** killing with `cleanup=true` if you need the logs
- For one-off tests, use `cleanup=true` to free memory
- For important builds, keep output for debugging failed runs
