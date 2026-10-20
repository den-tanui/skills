# Calling Back Into Herdr

Read this when your plugin needs to invoke Herdr itself — list workspaces, split panes, open its own panes — over the CLI or the raw socket.

Plugins communicate with Herdr through two channels:

## 1. CLI (recommended) — `HERDR_BIN_PATH`

Use `HERDR_BIN_PATH` for portability across platforms (Unix socket vs Windows named pipe).
The entire Herdr CLI is available.

**Bash:**

```bash
herdr_bin="${HERDR_BIN_PATH:-herdr}"
"$herdr_bin" workspace list
"$herdr_bin" pane split "$HERDR_PANE_ID" --direction right --ratio 0.5
"$herdr_bin" plugin pane open --plugin my-plugin --entrypoint board
```

**Node.js:**

```javascript
const { spawnSync } = require("node:child_process");
const herdr = process.env.HERDR_BIN_PATH ?? "herdr";
const result = spawnSync(herdr, ["workspace", "list"], { encoding: "utf8" });
```

**Python:**

```python
import subprocess, os
herdr = os.environ.get("HERDR_BIN_PATH", "herdr")
result = subprocess.run([herdr, "workspace", "list"], capture_output=True, text=True)
```

**Lua:**

```lua
local herdr = os.getenv("HERDR_BIN_PATH") or "herdr"
local handle = io.popen(herdr .. " workspace list 2>&1", "r")
local output = handle:read("*a")
handle:close()
```

**Go:**

```go
import "os/exec"
herdr := os.Getenv("HERDR_BIN_PATH")
if herdr == "" { herdr = "herdr" }
cmd := exec.Command(herdr, "workspace", "list")
```

## 2. Socket API (advanced) — `HERDR_SOCKET_PATH`

For raw JSON requests directly over the Herdr socket. Unix: Unix domain socket.
Windows: named pipe. Use the CLI approach unless you need the raw transport.

See the [Herdr socket API docs](https://herdr.dev/docs/api/) for request shapes.
