# My Skills Index

This is an automatically generated index of all skills in this repository.

## Install

Skills install with the GitHub CLI's `gh skill` command (preview). It copies a
skill into the directory your agent reads; `--agent` chooses the target and
`--scope user` makes it available outside the current project.

```bash
# Pick a skill interactively (prints the list when piped)
gh skill install den-tanui/skills

# Install one skill into the current project
gh skill install den-tanui/skills rust-cli

# Install user-wide for a specific agent
gh skill install den-tanui/skills rust-cli --agent claude-code --scope user

# Install every skill in this repository
gh skill install den-tanui/skills --all

# Pin a release, or read a skill before installing it
gh skill install den-tanui/skills rust-cli@v1.0.1
gh skill preview den-tanui/skills rust-cli
```

`gh skill list` shows what is installed and `gh skill update --all` refreshes
it. These commands need the preview `gh skill` command (gh 2.102+); without it,
clone this repository and copy the skill directory into your agent's skills
folder.

---

## Skills List

### [fzf](fzf/SKILL.md)

Comprehensive patterns and documentation for building advanced, interactive CLI tools using fzf in shell scripts. Updated description for testing.

### [fzf-advanced](fzf/skill-fzf/SKILL.md)

Advanced fzf patterns and techniques for building robust shell scripts with interactive selection.

### [fzf-advanced](fzf-advanced/SKILL.md)

Production-grade fzf patterns for robust, defensive shell scripts

### [fzf-to-bash-refactor](fzf-to-bash-refactor/SKILL.md)

Convert fzf workflows into portable Bash scripts using numbered menus and read input, removing TUI dependencies while maintaining functionality.

### [gnu-parallel](gnu-parallel/SKILL.md)

Master GNU Parallel for running jobs in parallel — from the official GNU Parallel 2018 manual. Use when the user asks to parallelize commands, process input in parallel, use --pipe/--pipepart, run jobs remotely over SSH, control output/ordering/buffering, retry/fail-fast/termination, use semaphores, use profiles, debug parallel commands, or when the user mentions GNU Parallel, parallel, --pipe, --pipepart, --xargs, --joblog.

### [go-tui-architecture](go-tui-architecture/SKILL.md)

Scaffold a Go TUI application with clean layered architecture — Bubbletea + tview, config, persistence, plugin system, themes, and CI/CD. Use when starting a new Go TUI project, scaffolding a Bubbletea app, or creating a terminal UI with separation of concerns.

### [herdr](herdr/SKILL.md)

Control herdr from inside it. Manage workspaces and tabs, split panes, spawn agents, read output, and wait for state changes — all via CLI commands that talk to the running herdr instance over a local unix socket. Use when running inside herdr (HERDR_ENV=1).

### [herdr-cli](herdr-cli/SKILL.md)

Reference for the Herdr CLI — every command, flag, and output format. Use this skill whenever the user asks how to do something with the herdr command: construct a specific command invocation, control workspaces/tabs/panes/agents programmatically, script Herdr automation, parse JSON output, install or link plugins, understand available flags, or figure out the right command for a task. Also use when the user wants to pipe herdr output, filter workspace/pane/agent lists, invoke plugin actions from scripts, send keys or text to panes, create worktrees, wait for agent status, attach the terminal directly, or configure integrations. Do NOT use this skill for plugin development questions — that is the herdr-plugin-dev skill's domain.

### [herdr-plugin-dev](herdr-plugin-dev/SKILL.md)

Develop, modify, test, and publish Herdr plugins from scratch. Use this skill whenever the user wants to create a new Herdr plugin, add actions/events/panes/link handlers to an existing plugin, understand or write a herdr-plugin.toml manifest, build or test a plugin with `herdr plugin link`, debug plugin logs, troubleshoot plugin env vars or HERDR_BIN_PATH issues, learn how plugins call back into Herdr via the CLI or socket, or publish a plugin to the Herdr marketplace. Also use when asked about herdr-plugin.toml fields, plugin directory structure, plugin build commands, [[actions]]/[[events]]/[[panes]]/[[link_handlers]] manifest sections, or the HERDR_PLUGIN_* environment variables. Do NOT use this skill for general Herdr usage questions — that's the Herdr docs domain.

### [mcp-tui-test](mcp-tui-test/SKILL.md)

Test Terminal User Interface (TUI) applications programmatically using MCP. Like Playwright but for TUIs, supporting both stream mode for CLI tools and buffer mode for full TUI applications.

### [nuclei-template-generation](nuclei-template-generation/SKILL.md)

Use when creating, writing, or generating Nuclei YAML templates for CVE coverage, vulnerability detection, exposure detection, misconfiguration checks, or security scanning workflows

### [opencode-plugin-dev](opencode-plugin-dev/SKILL.md)

Guide for creating OpenCode plugins from scratch — scaffolding, implementing tools/hooks/events, bundling skills and agents, local testing, and publishing to npm. Use when the user asks to create a plugin, extend OpenCode, add custom tools/hooks, develop an extension, or mentions @opencode-ai/plugin.

### [opencode-pty](opencode-pty/SKILL.md)

Interactive PTY management for OpenCode — spawn background processes, send interactive input, read output with regex filtering, and manage multiple terminal sessions simultaneously.

### [rust-cli](rust-cli/SKILL.md)

Build, extend, debug, and review production-grade command-line tools in Rust: clap argument parsing, error reporting, exit codes, stdout/stderr discipline, human vs machine (JSON/JSONL) output, stdin and broken-pipe handling, Ctrl+C signals, config files, integration testing, man pages and shell completions, and release packaging. Use this skill whenever the user asks to create or change a Rust binary — "write a CLI in Rust", "make a Rust command-line tool", "add a --json flag", "add subcommands with clap", "my Rust program panics with Broken pipe", "why does my Rust CLI exit 101", "add shell completions", "generate a man page", "publish this binary", "write a cargo subcommand" — or asks how to structure a clap app, handle errors/exit codes in a Rust executable, detect a TTY, do colors or progress bars, log from a CLI, read stdin, handle Ctrl+C, or distribute prebuilt Rust binaries. Covers both new tools and audits of existing ones.

### [skill-creator](.agents/skills/skill-creator/SKILL.md)

Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill performance with variance analysis, or optimize a skill's description for better triggering accuracy.

### [spec-driven-agentic-engineering](spec-driven-agentic-engineering/SKILL.md)

Governs software design, architectural specification, task decomposition, wave scheduling, and dual-gate quality enforcement for autonomous multi-agent software engineering systems. Transforms raw natural-language requirements (PRDs) into deterministic, machine-readable specifications (Semantic Software Architecture Trees and Task DAGs) before executing code generation across specialized agent swarms.

### [tiki](tiki/SKILL.md)

view, create, update, delete tikis and manage dependencies

### [tmux-herdr-plugin](tmux-herdr-plugin/SKILL.md)

Port tmux plugins to Herdr plugins. Use this skill whenever the user wants to convert or port a tmux plugin to a Herdr plugin — given a tmux plugin GitHub URL or local path, analyze its features, keybindings, tmux commands, configuration options, and dependencies, then produce a spec document, implementation plan, and fully working Herdr plugin. Also use when the user asks how a specific tmux feature maps to Herdr, wants to understand what a tmux plugin does in Herdr terms, or wants to recreate a tmux workflow as a Herdr plugin. Do NOT use this skill for general Herdr plugin authoring — that is the herdr-plugin-dev skill's domain.

### [tmux-to-tuios](tmux-to-tuios/SKILL.md)

Migrate a real tmux installation to tuios by reading the user's actual config and plugin files, not by copying feature lists. Use this skill whenever the user wants to move from tmux to tuios, translate ~/.tmux.conf to tuios config, keep their keybindings, or decide what to do with each installed tmux plugin (popup, status-line, dock, hook, or a tmux-specific rewrite). It checks the tmux and tuios binaries first, uses their own capability output as the source of truth, translates config directives and bindings, then classifies every discovered plugin and recommends a migration path. Not for authoring a herdr plugin from scratch — use herdr-plugin-dev for that.

### [zsh-completions](zsh-completions/SKILL.md)

Write a zsh completion script (_cmd) for a CLI tool from its --help output or man page. Use when the user asks to create, generate, or improve zsh completions for a command.

---

*Generated on 2026-12-04*

*Total skills: 20*
