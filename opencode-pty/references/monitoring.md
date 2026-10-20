# Monitoring & Advanced Features

Read this when you want a live browser view of sessions, the WebSocket/REST surface, or control over env vars, workdir, titles, and buffer size.

## Web UI & Monitoring

### Opening the Web UI

**Via Slash Command** (in OpenCode chat):

```
/pty-open-background-spy
```

This will:
1. Start the WebSocket server (if not running)
2. Open browser at the server URL
3. Display all active PTY sessions with live output

### Web UI Features

- **Session List**: View all active sessions with status indicators
- **Real-time Output**: Live streaming of process output
- **Interactive Input**: Send commands directly from the UI
- **Session Management**: Kill sessions from the UI
- **Connection Status**: Visual indicator of WebSocket connection

### Getting the Server URL

**Via Slash Command**:

```
/pty-show-server-url
```

**Example Output**:
```
PTY Web Server: http://localhost:5174
```

Use this to connect external tools or multiple browser windows.

### WebSocket Streaming (for custom clients)

Connect to `/ws` for real-time updates:

```javascript
const PORT = 5174;  // Or whatever port is shown
const ws = new WebSocket(`ws://localhost:${PORT}/ws`);

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  
  if (data.type === 'raw_data') {
    console.log('New output:', data.rawData);
  } else if (data.type === 'session_list') {
    console.log('Sessions:', data.sessions);
  } else if (data.type === 'session_update') {
    console.log('Session update:', data.session);
  }
};

ws.onerror = (error) => console.error('WebSocket error:', error);
```

### REST API for Session Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/sessions` | List all PTY sessions |
| `POST` | `/api/sessions` | Create a new PTY session |
| `GET` | `/api/sessions/:id` | Get session details |
| `POST` | `/api/sessions/:id/input` | Send input to a session |
| `DELETE` | `/api/sessions/:id` | Kill a session (no cleanup) |
| `DELETE` | `/api/sessions/:id/cleanup` | Kill and cleanup |
| `GET` | `/api/sessions/:id/buffer/plain` | Get output (plain text) |
| `GET` | `/api/sessions/:id/buffer/raw` | Get output (raw) |
| `DELETE` | `/api/sessions` | Clear all sessions |
| `GET` | `/health` | Server health check |

**Example: Create a session via API**:

```bash
curl -X POST http://localhost:5174/api/sessions \
  -H "Content-Type: application/json" \
  -d '{
    "command": "bash",
    "args": ["-c", "echo hello && sleep 10"],
    "description": "Test session",
    "timeoutSeconds": 15
  }'
```

---

## Advanced Features

### Environment Variables in Sessions

```
pty_spawn: 
  command="python", 
  args=["-m", "http.server", "8000"],
  env={"PYTHONUNBUFFERED": "1", "DEBUG": "true"}
```

**Useful env vars**:

- `PYTHONUNBUFFERED=1` - Python: flush output immediately
- `NODE_ENV=development` - Node: dev mode
- `RUST_LOG=debug` - Rust: debug logging
- `DEBUG=*` - Node/JS: enable debug output
- `NO_COLOR=1` - Disable colored output

### Working Directory

```
pty_spawn:
  command="npm",
  args=["run", "build"],
  workdir="/path/to/project"
```

Useful when:
- Project isn't in current working directory
- Running multiple projects concurrently
- Need to ensure correct context

### Custom Session Titles

```
pty_spawn: 
  command="npm", 
  args=["run", "dev"],
  title="Frontend Dev Server (port 3000)"
```

**Best Practices**:

- Include port number in title (`Dev Server (port 5173)`)
- Include project name (`MyApp API Server`)
- Include version if managing multiple (`API v1 Dev`, `API v2 Dev`)

### Output Buffer Management

The plugin maintains a **rolling line buffer** for each session:

- **Default max**: 50,000 lines per session
- **Configurable**: Set `PTY_MAX_BUFFER_LINES` environment variable
- **Behavior**: Oldest lines are dropped when buffer fills up

**Set custom buffer size**:

```bash
export PTY_MAX_BUFFER_LINES=100000
opencode
```
