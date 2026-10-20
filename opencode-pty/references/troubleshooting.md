# Troubleshooting & Session Naming

Read this when a session hangs, produces no output, is denied by permissions, or the Web UI will not connect.

## Troubleshooting

### Session Not Responding / Hung Process

**Symptom**: Process started but `pty_read` returns old output.

**Solutions**:

1. Check if process is actually running:
   ```
   pty_list:
   → Check status is "running"
   ```

2. Try sending Ctrl+C:
   ```
   pty_write: id="pty_process", data="\x03"
   ```

3. Force kill if needed:
   ```
   pty_kill: id="pty_process", cleanup=true
   ```

### No Output Appearing

**Symptom**: Process started but `pty_read` returns no lines.

**Possible causes**:

1. Process hasn't output anything yet (normal for startup)
   - Wait a moment and try again
   
2. Output is buffered (common in compiled languages)
   - Set `PYTHONUNBUFFERED=1` for Python
   - Use `--verbose` or `--debug` flags
   
3. Output is going to stderr (not captured by default in some shells)
   - Redirect: `args=["run", "dev", "2>&1"]`

4. Session exited immediately
   - Check exit code: `pty_list: → exitCode: 1`
   - Read output for errors: `pty_read: id="pty_process", limit=50`

### Permission Denied Errors

**Symptom**: `pty_spawn` fails with permission error.

**Solution**:

1. Check your `permission.bash` configuration
2. Ensure the command pattern matches and is set to `"allow"`
3. Look for "ask" patterns that default to deny
4. Review the toast notification for details

### Web UI Not Connecting

**Symptom**: Browser shows "Disconnected" or can't load UI.

**Solutions**:

1. Verify server is running:
   ```
   /pty-show-server-url
   → Should show URL like http://localhost:5174
   ```

2. Check firewall/network:
   - Open `http://localhost:5174` directly in browser
   - On remote systems, use SSH tunnel: `ssh -L 5174:localhost:5174 user@host`

3. Restart the plugin:
   - Kill OpenCode
   - Clear cache: `rm -rf ~/.cache/opencode/node_modules/opencode-pty`
   - Restart OpenCode

### Session Cleanup Not Working

**Symptom**: Old sessions still in list after `pty_kill`.

**Solution**:

```
# Make sure you use cleanup=true to fully remove
pty_kill: id="pty_old_session", cleanup=true
```

Sessions without `cleanup=true` persist for output inspection. This is intentional.

### Out of Memory / Buffer Growing

**Symptom**: Multiple sessions using excessive memory.

**Solution**:

1. Reduce buffer size:
   ```bash
   export PTY_MAX_BUFFER_LINES=10000
   opencode
   ```

2. Clean up old sessions:
   ```
   pty_list:
   → Find exited sessions
   
   pty_kill: id="pty_old_1", cleanup=true
   pty_kill: id="pty_old_2", cleanup=true
   ```

3. Monitor sessions:
   ```
   pty_list:
   → Check lineCount for each session
   ```

---

## Session Name Best Practices

When instructing the coding agent to run background processes, **use the word "session"** in your command:

**Good**:
```
"Run the dev server as a background SESSION"
"Start the test watcher in a SESSION"
```

**Avoid**:
```
"Run the dev server as a background task"  (might use & instead)
"Start the test watcher as a process"       (might use & instead)
```

The agent will consistently use PTY sessions when you use the word "session".
