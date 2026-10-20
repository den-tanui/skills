# Quick Reference & Resources

Read this when you want the one-line answer for a common operation, or a link to the upstream project and related docs.

## Quick Reference

### Spawn a long-running process

```
pty_spawn: command="CMD", args=[...], title="Title", notifyOnExit=true
```

### Check process output

```
pty_read: id="PTY_ID", limit=50, pattern="error", ignoreCase=true
```

### Send keyboard input

```
pty_write: id="PTY_ID", data="input\n"
```

### Stop a process

```
pty_write: id="PTY_ID", data="\x03"
```

### List all sessions

```
pty_list:
```

### Kill a session

```
pty_kill: id="PTY_ID", cleanup=true
```

### Open web monitor

```
/pty-open-background-spy
```

---

## Additional Resources

- **GitHub Repository**: https://github.com/shekohex/opencode-pty
- **OpenCode Documentation**: https://opencode.ai/docs
- **OpenCode Plugin Guide**: https://opencode.ai/docs/plugins
- **Bun PTY Library**: https://github.com/nicksrandall/bun-pty
