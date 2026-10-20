---
name: opencode-pty
description: Interactive PTY management for OpenCode — spawn background processes, send interactive input, read output with regex filtering, and manage multiple terminal sessions simultaneously.
license: MIT
---

# OpenCode PTY Plugin - Comprehensive Skill Guide

**Purpose**: Provides interactive PTY (pseudo-terminal) management for OpenCode, enabling AI agents to run background processes, send interactive input, read output with regex filtering, and manage multiple terminal sessions simultaneously.

**Plugin Name**: `opencode-pty`

---

## Core Concepts

### What Problems Does This Solve?

OpenCode's built-in `bash` tool runs commands **synchronously**—the agent waits for completion. This plugin solves this limitation for:

- **Dev servers** (`npm run dev`, `cargo watch`, `python manage.py runserver`)
- **Watch modes** (`npm test -- --watch`, `jest --watch`)
- **Long-running processes** (database servers, tunnels, background jobs)
- **Interactive programs** (REPLs, prompts, interactive CLIs)
- **Multiple concurrent tasks** (run tests while dev server stays alive)

### Session Model

The plugin manages **PTY (Pseudo-Terminal) Sessions**—independent terminal-like environments that run in the background.

**Session Lifecycle**:

```
spawn → running → [exited | killed]
                       ↓
               (stays in list until cleanup=true in pty_kill)
```

**Key Properties**:

- **ID**: Unique session identifier (e.g., `pty_a1b2c3d4`)
- **Status**: `running`, `exited`, or `killed`
- **PID**: Process ID of the running command
- **Output Buffer**: Rolling line buffer (ring buffer) storing recent output
- **Exit Code**: Available after process finishes

### Session Persistence

Sessions **remain in the list after exit** so the agent can:

- Read final output
- Check exit code
- Compare logs between multiple runs
- Restart if needed

Use `pty_kill` with `cleanup=true` to fully remove a session.

---

## Quick Start

Spawn a dev server, watch it, talk to it, stop it. Spawn returns the session ID used by every other tool:

```
pty_spawn: command="npm", args=["run", "dev"], title="Dev Server", notifyOnExit=true
→ pty_a1b2c3d4

pty_read:  id="pty_a1b2c3d4", limit=20
pty_write: id="pty_a1b2c3d4", data="rs\n"
pty_read:  id="pty_a1b2c3d4", pattern="error|ready", ignoreCase=true
pty_write: id="pty_a1b2c3d4", data="\x03"
pty_kill:  id="pty_a1b2c3d4", cleanup=true
```

Rules of thumb: always end text input with `\n` to submit, use `\x03` to stop, and read before you kill with `cleanup=true`.

---

## Tool Cheat Sheet

| Tool | What it does | Key arguments |
|------|--------------|---------------|
| `pty_spawn` | Start a background process in a new PTY session | `command`, `args`, `title`, `workdir`, `env`, `notifyOnExit`, `timeoutSeconds` |
| `pty_write` | Send input / control keys to a session | `id`, `data` (`\n`, `\x03`, `\x04`, `\x1b[A`) |
| `pty_read` | Read the output buffer, with pagination and regex filtering | `id`, `offset`, `limit`, `pattern`, `ignoreCase` |
| `pty_list` | List all sessions with status, PID, and line count | none |
| `pty_kill` | Terminate a session, optionally cleaning up its buffer | `id`, `cleanup` |

Slash commands: `/pty-open-background-spy` opens the web monitor, `/pty-show-server-url` prints the server URL.

---

## Reference Map

| File | Read this when… |
|------|-----------------|
| `references/tools.md` | you need the exact parameter table, return shape, escape sequences, or best practices for any `pty_*` tool |
| `references/usage.md` | you want a worked end-to-end recipe: background task, exit notifications, watch mode, concurrent sessions, long builds, stream-like reads |
| `references/interaction.md` | you are driving a REPL or interactive CLI, stopping a process gracefully, or filtering and paginating output |
| `references/monitoring.md` | you want the browser UI, WebSocket streaming, the REST API, or control over env vars, workdir, titles, and buffer size |
| `references/configuration.md` | you are installing the plugin, updating it, setting environment variables, or writing permission rules |
| `references/troubleshooting.md` | a session hangs, produces no output, is permission-denied, the Web UI will not connect, or you need session-naming guidance |
| `references/reference.md` | you want the one-line answer for a common operation, or links to the upstream project and related docs |

---

## License

MIT - Same as opencode-pty repository

---

**Last Updated**: 2024 | **Plugin Version**: 0.3.6+
