# Common Patterns and Examples

Read this when you want a working recipe rather than reference material — pane-opening actions, event notifications, layout bootstraps, singleton panes, fzf pickers, and worktree hooks.

## Pattern 1: Action that opens a pane

A common pattern: an action opens a pane programmatically via the Herdr CLI.

**Action command (open.sh):**

```bash
#!/usr/bin/env bash
set -euo pipefail
herdr_bin="${HERDR_BIN_PATH:-herdr}"
exec "$herdr_bin" plugin pane open \
  --plugin my-org.my-plugin \
  --entrypoint viewer \
  --placement split \
  --direction right \
  --focus
```

**Pane entry (manifest):**

```toml
[[panes]]
id = "viewer"
title = "Viewer"
placement = "split"
command = ["node", "viewer.mjs"]
```

## Pattern 2: Event-driven notification

React to agent status changes. The event handler checks if the notification is relevant,
then sends an alert (Telegram, desktop notification, etc.).

**Event handler key points:**

- Check `HERDR_PLUGIN_EVENT_JSON` for the agent status
- Exit early if the status isn't interesting (e.g., only notify on "done" or "blocked")
- Read config from `HERDR_PLUGIN_CONFIG_DIR`
- Use `HERDR_BIN_PATH` if you need to query Herdr for more context

```javascript
// notify.mjs
const event = JSON.parse(process.env.HERDR_PLUGIN_EVENT_JSON || "{}");
const status = event?.data?.agent_status?.toLowerCase();
if (!["done", "blocked"].includes(status)) process.exit(0);
// ... send notification
```

## Pattern 3: Layout/worskpace bootstrap

Create a multi-pane development layout around the current pane:

```lua
-- setup.lua
local herdr = os.getenv("HERDR_BIN_PATH") or "herdr"
local root = os.getenv("HERDR_PANE_ID")

-- Rename the current pane
os.execute(herdr .. " pane rename " .. root .. " editor")

-- Split right for file browser
local handle = io.popen(herdr .. " pane split " .. root ..
  " --direction right --ratio 0.58 --no-focus 2>&1", "r")
local files_pane = handle:read("*a"):match('"pane_id"%s*:%s*"([^"]+)"')
handle:close()

-- Split down for tasks
handle = io.popen(herdr .. " pane split " .. files_pane ..
  " --direction down --ratio 0.5 --no-focus 2>&1", "r")
local tasks_pane = handle:read("*a"):match('"pane_id"%s*:%s*"([^"]+)"')
handle:close()

-- Rename and launch
os.execute(herdr .. " pane rename " .. files_pane .. " files")
os.execute(herdr .. " pane rename " .. tasks_pane .. " tasks")
os.execute(herdr .. " pane run " .. root .. " nvim .")
```

## Pattern 4: Link handler with preview pane

Ctrl+click a GitHub issue/PR URL → open a preview pane showing the issue.

**Manifest:**

```toml
[[link_handlers]]
id = "github-issue-or-pr"
title = "Preview GitHub issue or PR"
pattern = "^https://github\\.com/[^/]+/[^/]+/(issues|pull)/[0-9]+/?$"
action = "open"
```

**Handler script:**

```bash
#!/usr/bin/env bash
set -euo pipefail
herdr_bin="${HERDR_BIN_PATH:-herdr}"
url="${HERDR_PLUGIN_CLICKED_URL:-}"
exec "$herdr_bin" plugin pane open \
  --plugin my-org.my-plugin \
  --entrypoint preview \
  --placement split \
  --env "GITHUB_URL=$url" \
  --focus
```

## Pattern 5: Multi-language build (Rust + binary)

Build a Rust binary at install time, then use it in actions:

```toml
[[build]]
command = ["cargo", "build", "--release"]

[[actions]]
id = "check"
title = "Run check"
command = ["./target/release/my-check-binary"]

[[panes]]
id = "dashboard"
title = "Dashboard"
placement = "split"
command = ["./target/release/my-dashboard-binary"]
```

For faster installs, consider a script that downloads a prebuilt binary matching the
version/platform, falling back to `cargo build`:

```bash
# scripts/fetch-or-build.sh — downloads prebuilt or builds from source
```

## Pattern 6: Config-driven plugin (JSON/TOML)

Store user configuration in `HERDR_PLUGIN_CONFIG_DIR`. For richer configs,
use TOML with `smol-toml` (lightweight, no runtime deps):

```toml
# $HERDR_PLUGIN_CONFIG_DIR/config.toml
[projects]
roots = ["~/Projects", "~/Workspace"]

[layout]
placement = "overlay"
focus = "editor"

[[tabs.dev]]
label = "dev"
[[tabs.dev.panes]]
id = "editor"
title = "nvim"
command = "nvim"
[[tabs.dev.panes]]
id = "agent"
split = "right"
ratio = 0.3
command = "opencode"
```

Load in TypeScript:

```typescript
import { parse } from "smol-toml";
import { readFileSync, existsSync, mkdirSync } from "node:fs";

const configDir = process.env.HERDR_PLUGIN_CONFIG_DIR!;
const configPath = `${configDir}/config.toml`;

const raw = existsSync(configPath)
  ? readFileSync(configPath, "utf8")
  : "";
const config = parse(raw) as MyConfig;
```

**Three-layer precedence** (used by real plugins like herdr-floax):
`defaults < config file < env var overrides`. The file is optional — missing =
smart defaults. Env vars like `MY_PLUGIN_WIDTH_PCT` override the file.

**Repo-local overrides:** Check for a `.my-plugin/config.toml` in the target
directory (CWD or workspace root) to let projects self-configure.

## Pattern 7: Toggle / singleton pane

A common interactive pattern: a single keypress toggles a workspace-specific pane
(like tmux-floax). Open, reveal (if hidden), or dismiss (if focused).

**Action script (toggle-floating.sh):**

```bash
#!/usr/bin/env bash
set -euo pipefail
herdr_bin="${HERDR_BIN_PATH:-herdr}"
ws="${HERDR_WORKSPACE_ID:?}"
sentinel="my-tool"

# Check if pane already exists for this workspace
pane_info=$("$herdr_bin" pane list --workspace "$ws" 2>/dev/null | jq -r '.[] | select(.label=="'"$sentinel"'")')

if [ -z "$pane_info" ]; then
  # Open
  exec "$herdr_bin" plugin pane open \
    --plugin my-org.my-plugin --entrypoint my-pane \
    --placement split --focus
fi

pane_id=$(echo "$pane_info" | jq -r '.pane_id')
focused_pane_id=$("$herdr_bin" pane current --json | jq -r '.pane.pane_id')

if [ "$pane_id" = "$focused_pane_id" ]; then
  # Focused → dismiss
  "$herdr_bin" pane close "$pane_id"
else
  # Unfocused → reveal
  "$herdr_bin" tab focus "$("$herdr_bin" pane get "$pane_id" | jq -r '.tab_id')"
  "$herdr_bin" pane focus "$pane_id"
  "$herdr_bin" pane zoom "$pane_id" --mode on
fi
```

**Alternate singleton approach** (for tab-based like agent-dashboard):
use a sentinel tab label, find-or-create on toggle, process-alive check:

```bash
# Find tab by label, verify process is still alive via pane process-info
tab_info=$("$herdr_bin" tab list --workspace "$ws" 2>/dev/null | \
  jq -r '.[] | select(.label=="◆ agents")')
```

## Pattern 8: fzf-based interactive picker

For interactive selection UIs, pipe options through fzf in an overlay pane.
Supports preview, multi-select, custom keybinds, and yank/open actions.

**Pane entry (Go):**

```go
// Collect options
entries := listSomething()

// Pipe to fzf with preview
cmd := exec.Command("fzf",
  "--ansi",
  "--preview", previewScript,
  "--expect=ctrl-y", // custom exit keys
  "--prompt=Pick> ",
)
cmd.Stdin = strings.NewReader(strings.Join(entries, "\n"))
out, _ := cmd.Output()
lines := strings.Split(strings.TrimSpace(string(out)), "\n")
key, selection := lines[0], lines[1]

switch key {
case "ctrl-y": yank(selection)
default: open(selection)
}
```

**NOTE:** Install `fzf` first. Check with `command -v fzf` or `Bun.which("fzf")`
and exit with a helpful message: `echo "Install fzf: brew install fzf" >&2; exit 1`.

## Pattern 9: Event-driven title/state sync

React to multiple events to keep external state in sync. Register many event
handlers pointing to the same script, which uses `HERDR_PLUGIN_EVENT` to decide
what to do:

```toml
[[events]]
on = "workspace.focused"
command = ["node", "sync.mjs"]

[[events]]
on = "workspace.renamed"
command = ["node", "sync.mjs"]

[[events]]
on = "tab.focused"
command = ["node", "sync.mjs"]

[[events]]
on = "pane.focused"
command = ["node", "sync.mjs"]
```

```javascript
// sync.mjs
const event = JSON.parse(process.env.HERDR_PLUGIN_EVENT_JSON || "{}");
// Build state from herdr CLI, update external target
```

Write to `$HERDR_PLUGIN_STATE_DIR/last-state` to avoid redundant updates
(compare before/after, skip if unchanged).

## Pattern 10: Worktree layout bootstrap

When Herdr creates/opens a worktree, auto-apply a tab layout:

```toml
[[events]]
on = "worktree.created"
command = ["./bin/my-plugin", "on-worktree"]

[[events]]
on = "worktree.opened"
command = ["./bin/my-plugin", "on-worktree"]
```

```typescript
// on-worktree.ts
const event = JSON.parse(process.env.HERDR_PLUGIN_EVENT_JSON!);
const wsId = event.data?.workspace_id;

// Idempotency guard: skip if workspace already has >1 pane
const panes = await herdr.json<Pane[]>(["pane", "list", "--workspace", wsId]);
if (panes.length > 1) process.exit(0);

// Apply layout: rename first pane, split, run commands
await herdr.run(["pane", "rename", `${wsId}:p1`, "editor"]);
await herdr.run(["pane", "split", `${wsId}:p1`, "--direction", "right"]);
```

**Gotcha:** Both `worktree.created` and `worktree.opened` can fire for the same
worktree. Always guard with an idempotency check (pane count, state file, etc.).
