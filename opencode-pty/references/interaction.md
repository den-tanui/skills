# Interactive Input & Output Reading

Read this when driving a REPL or interactive CLI, stopping a process, or filtering and paginating session output.

## Interactive Input & Control

### Sending Commands to Interactive Processes

#### Example 1: REPL / Python Shell

```
# Start Python REPL
pty_spawn: command="python3", title="Python REPL"
→ pty_python_001

# Send a command
pty_write: id="pty_python_001", data="print('hello world')\n"

# Read output
pty_read: id="pty_python_001", limit=5
→ hello world
```

#### Example 2: npm run dev (with hot reload restart)

```
# Start dev server
pty_spawn: command="npm", args=["run", "dev"], title="Dev Server"
→ pty_dev_001

# When you want to restart (some dev servers support "rs" + Enter)
pty_write: id="pty_dev_001", data="rs\n"

# Check it restarted
pty_read: id="pty_dev_001", limit=10, pattern="restarted|running"
```

#### Example 3: Interactive Git Command

```
# Some git commands are interactive (e.g., git rebase -i)
pty_spawn: command="git", args=["rebase", "-i", "HEAD~5"], title="Git Rebase"
→ pty_git_001

# Editor might open; send input to accept defaults
pty_write: id="pty_git_001", data="\x03"  # Ctrl+C if needed, or :q to close editor

# Better: use non-interactive flags
pty_spawn: command="git", args=["rebase", "--continue"], title="Git Rebase Continue"
```

### Stopping Processes Gracefully

#### Send Ctrl+C (SIGINT)

```
pty_write: id="pty_process", data="\x03"
```

**Use for**:
- Stopping dev servers
- Interrupting watch processes
- Canceling long operations

#### Send Ctrl+D (EOF)

```
pty_write: id="pty_process", data="\x04"
```

**Use for**:
- Exiting REPLs/shells
- Closing stdin

#### Graceful termination followed by kill

```
# Try Ctrl+C first
pty_write: id="pty_process", data="\x03"

# Wait a moment (simulated via other commands)

# Check if it exited
pty_list:
→ Check status of pty_process

# If still running, kill it
pty_kill: id="pty_process", cleanup=false
```

---

## Output Reading & Filtering

### Basic Output Reading

```
# Last N lines
pty_read: id="pty_001", limit=100

# Lines from offset to end
pty_read: id="pty_001", offset=50

# Window: lines 50-75
pty_read: id="pty_001", offset=50, limit=25
```

### Pattern Filtering (Regex)

```
# Find errors
pty_read: id="pty_build", pattern="^error|ERROR|✗"

# Find success
pty_read: id="pty_build", pattern="success|✓|completed"

# Find specific log level
pty_read: id="pty_app", pattern="\[ERROR\]|\[WARN\]"

# Find URLs
pty_read: id="pty_dev", pattern="http://.*:.*"
```

### Case-Insensitive Search

```
# Find "error", "Error", "ERROR", etc.
pty_read: id="pty_001", pattern="error", ignoreCase=true

# Find "warning", "WARNING", etc.
pty_read: id="pty_001", pattern="warning", ignoreCase=true
```

### Multi-Pattern Search

```
# Find lines with error OR warning (regex OR syntax)
pty_read: id="pty_001", pattern="error|warning", ignoreCase=true

# Find lines with "error" AND "database"
pty_read: id="pty_001", pattern="error.*database|database.*error", ignoreCase=true
```

### Pagination for Large Outputs

```
# Session has 10,000 lines total
# Read in chunks:

# First 100
pty_read: id="pty_001", offset=0, limit=100

# Next 100
pty_read: id="pty_001", offset=100, limit=100

# Next 100
pty_read: id="pty_001", offset=200, limit=100

# Continue until done
```
