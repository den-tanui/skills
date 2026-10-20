# Full Example: A Complete Plugin

Read this when you want to see one plugin wiring actions, events, panes, and link handlers together in a single manifest.

Here's a complete, working plugin that demonstrates everything together:

**Directory:**

```
my-herdr-plugin/
├── herdr-plugin.toml
├── notify.mjs        # Event handler
├── open.js           # Link handler action
├── preview.sh        # Pane command
└── lib.mjs           # Shared utilities
```

**herdr-plugin.toml:**

```toml
id = "my-org.my-herdr-plugin"
name = "My Herdr Plugin"
version = "0.2.0"
min_herdr_version = "0.7.0"
description = "A full-featured example plugin"
platforms = ["linux", "macos"]

# --- Actions ---

[[actions]]
id = "open-viewer"
title = "Open viewer pane"
contexts = ["workspace"]
command = ["node", "open.js"]

# --- Events ---

[[events]]
on = "pane.agent_status_changed"
command = ["node", "notify.mjs"]

# --- Panes ---

[[panes]]
id = "preview"
title = "Preview"
placement = "split"
command = ["bash", "preview.sh"]

# --- Link Handlers ---

[[link_handlers]]
id = "github-link"
title = "Preview GitHub URL"
pattern = "^https://github\\.com/[^/]+/[^/]+/.+$"
action = "open-viewer"
```
