---
name: rust-cli
description: >-
  Build, extend, debug, and review production-grade command-line tools in Rust: clap argument
  parsing, error reporting, exit codes, stdout/stderr discipline, human vs machine (JSON/JSONL)
  output, stdin and broken-pipe handling, Ctrl+C signals, config files, integration testing,
  man pages and shell completions, and release packaging. Use this skill whenever the user asks
  to create or change a Rust binary — "write a CLI in Rust", "make a Rust command-line tool",
  "add a --json flag", "add subcommands with clap", "my Rust program panics with Broken pipe",
  "why does my Rust CLI exit 101", "add shell completions", "generate a man page", "publish this
  binary", "write a cargo subcommand" — or asks how to structure a clap app, handle errors/exit
  codes in a Rust executable, detect a TTY, do colors or progress bars, log from a CLI, read
  stdin, handle Ctrl+C, or distribute prebuilt Rust binaries. Covers both new tools and audits
  of existing ones.
license: MIT
metadata:
  source: https://github.com/rust-cli/book (Command Line Applications in Rust, MIT, rust-cli working group)
  verified_against: Rust 1.99 / clap 4.6 / anyhow 1.0 / assert_cmd 2.2 (Oct 2026)
---

# Rust CLI Engineering

A CLI is not just a library with a `main`. It has a contract with the shell: arguments, exit
codes, two output streams, and signals. Most "my Rust CLI is weird" bugs are violations of that
contract, not Rust mistakes — output on the wrong stream, an error type leaking
`Os { code: 2, .. }`, a panic on a closed pipe, a progress bar corrupting JSON.

This skill covers how to build a tool that behaves correctly in a pipeline, on another person's
machine, years after you shipped it.

---

## The CLI contract

Ten rules. Every one of them exists because someone's script broke without them.

1. **stdout is data, stderr is diagnostics.** Piping `mycli > out.json` must produce a file a
   parser can read. Logs, warnings, progress, and prompts go to stderr.
2. **Exit codes are the API.** `0` only for success. `1` for runtime failure, `2` for usage
   errors (clap's default), `126`/`127` are the shell's own, `101` means "Rust panicked" and
   should never be a normal outcome. See `references/errors-and-exit-codes.md`.
3. **Never require a terminal.** If stdin is not a TTY, expect piped input; support `-` as
   stdin. A tool that hangs waiting for input in CI is broken.
4. **Adapt to the context.** Colors, progress bars, spinners, and prompts only when the target
   stream `is_terminal()`. Honor `NO_COLOR` and `CLICOLOR_FORCE`.
5. **`--help` is the documentation.** It must be complete, ordered by importance, with a usage
   example and exit-code notes. Most users never read anything else.
6. **Machine output is opt-in and stable.** `--json` emits one JSON object per line with a
   `type` tag; adding fields is fine, changing meanings is a breaking change.
7. **Errors must be actionable.** Say which input, what went wrong, and what to do:
   `error: could not read \`conf/app.toml\`: No such file or directory`. Not `Error: Os { .. }`.
8. **Pipelines end early.** Handle broken pipes (`head`, `grep -m1`) and Ctrl+C without
   panicking, and clean up temp files/resources.
9. **Quiet by default, verbose on request.** `-v`/`-vv` (via `clap-verbosity-flag`) or
   `RUST_LOG`; normal runs say nothing except what the user asked for.
10. **Test the binary, not just the functions.** The contract lives at the process boundary —
    assert on exit code, stdout, stderr.

---

## Choose the shape first

The interface decision drives the whole layout. Pick one before writing code.

| Shape | Examples | Layout implication |
|---|---|---|
| **Single-shot filter** — reads files/stdin, prints records | `rg`, `jq`, `wc` | One `Cli` struct, no subcommands; `-` = stdin; heavy streaming |
| **Subcommand suite** — verbs with their own flags | `git`, `cargo`, `docker` | `#[command(subcommand)] enum Command`, one module per verb, shared global flags |
| **Long-running worker** — watches, serves, syncs | `watchexec`, dev servers | Ctrl+C/shutdown path, progress on stderr, logs, structured events |
| **Cargo subcommand** — `cargo-foo` | `cargo-nextest` | Binary named `cargo-foo`; clap must accept and ignore the `cargo`-injected leading `foo` arg |

If the user's request is ambiguous, ask for two or three **example invocations** before writing
code. Those invocations are the spec — they determine flags, streams, and exit codes, and they
become your integration tests almost verbatim.

---

## Default stack

Minimum viable is two crates: `clap` + `anyhow`. Add the rest only when the requirement appears.

| Need | Crate | Notes |
|---|---|---|
| Argument parsing | `clap` 4.6 with `derive` | Never hand-roll argv parsing |
| App error handling | `anyhow` 1 | Context chains; binary-only |
| Library error types | `thiserror` 2 | Errors a caller must match on |
| JSON in/out | `serde` + `serde_json` | JSONL for streams |
| Colors | `anstream` + `anstyle` 1.0 | TTY/`NO_COLOR`-aware writer; `owo-colors` for quick cases |
| Progress | `indicatif` 0.18 | Auto-hide when not a TTY |
| Logging | `log` + `env_logger` 0.11, or `tracing` | `tracing` only when async/spans matter |
| Verbosity flags | `clap-verbosity-flag` 3 | Gives `-v ... -vvvv` + `RUST_LOG` |
| Completions | `clap_complete` 4.6 | Generate in `build.rs`, ship the files |
| Man pages | `clap_mangen` 0.3 | Same |
| Integration tests | `assert_cmd` 2.2 + `predicates` 3.1 + `assert_fs` 1.1 | Golden path for CLI testing |
| Snapshot tests | `insta` 1.49, `trycmd` 1.2 | `trycmd` is CLI-native (markdown/TOML cases) |
| Ctrl+C | `ctrlc` 3.5, or `signal-hook` 0.4 for more signals | `tokio::signal` if async |
| Config paths | `etcetera` 0.11 (XDG/macOS/Windows), `confy` 2 | See `references/signals-and-config.md` |
| Panic UX | `human-panic` 2 | Turns a panic into a bug-report prompt |
| Shipping | `cargo-dist` 0.32 (binary `dist`) | Builds installers + GitHub Releases |

> Versions verified October 2026. `clap` is still on 4.x — do not invent a 5.x API. The
> `exitcode` crate (sysexits constants) has not been updated since 2017; prefer explicit
> `const`s or `std::process::ExitCode`.

---

## Build order

Work top to bottom. Each step has a "done when" check — do not skip to code before step 1.

### 1. Write the interface, not the code
One paragraph of purpose plus 3–5 example invocations, including a failure case and a piped
case. Done when you can hand the examples to someone else and they can predict the output.

### 2. Scaffold
```bash
cargo new --bin mytool && cd mytool
cargo add clap --features derive && cargo add anyhow
```
`Cargo.toml`: `edition = "2024"`, `rust-version = "1.85"` (state your real MSRV, not a guess),
and a release profile (below). Split `src/lib.rs` (logic) from `src/main.rs` (wiring) as soon as
logic exceeds ~50 lines — it is what makes unit testing possible.
Done when `cargo run -- --help` prints clap's generated help.

### 3. Parse into a typed struct
```rust
#[derive(clap::Parser)]
#[command(version, about, long_about = None)]
struct Cli { /* ... */ }

fn main() -> anyhow::Result<()> {
    let args = Cli::parse();   // only in main; library code uses Cli::try_parse()
    run(args)
}
```
Done when missing/extra arguments produce clap's errors and `--help` reads like documentation.

### 4. Put logic in the library, with injected I/O
Pure functions over `&str`/`&Path`/readers; take `impl Write` instead of calling `println!`.
That single change makes the core testable and reusable.
Done when a `#[test]` drives the core logic without touching the process.

### 5. Errors and exit codes
`anyhow::Result` through the call graph, `.with_context(|| format!("..."))` at each boundary
that knows *which* file/URL/record failed. Decide the exit-code mapping explicitly.
Done when `mytool missing.txt` prints a sentence, not a struct dump, and exits non-zero.

### 6. Output layer
Two renderers over the same data: human (aligned, colored, TTY-only) and machine (`--json`,
JSONL). Progress and logs to stderr. Buffer stdout via `BufWriter`/`lock()`.
Done when `mytool --json | jq .` and `mytool` both look intentional.

### 7. Tests
Unit tests for logic, `assert_cmd` integration tests for the contract, optional `insta`
snapshots for human output. Done when `cargo test` covers success, failure, and piped modes.

### 8. Docs and distribution
`--help` complete, man page + completions generated, README install section, CI matrix builds,
`dist` (cargo-dist) releases. Done when a stranger can install and run it without Rust.

---

## Skeleton

The smallest correct tool: typed args, context-rich errors, an injectable writer, and a
controlled exit code.

```rust
use anyhow::{Context, Result};
use clap::Parser;
use std::io::{self, Read, Write};
use std::path::PathBuf;
use std::process::ExitCode;

/// Count lines matching PATTERN in FILE (or stdin with `-`).
#[derive(Parser)]
#[command(version, about, long_about = None)]
struct Cli {
    /// Substring to search for
    pattern: String,
    /// File to read; `-` reads stdin
    #[arg(value_name = "FILE", default_value = "-")]
    file: PathBuf,
    /// Emit one JSON object per match
    #[arg(long)]
    json: bool,
}

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        // A consumer that stopped reading (head, grep -m1) is not a failure.
        Err(err) if is_broken_pipe(&err) => ExitCode::SUCCESS,
        Err(err) => {
            eprintln!("error: {err:#}"); // one line: "outer: inner"
            ExitCode::FAILURE
        }
    }
}

fn run() -> Result<()> {
    let args = Cli::parse();
    let input = read_input(&args.file)?;
    let stdout = io::stdout();
    let mut out = io::BufWriter::new(stdout.lock());
    count_matches(&args.pattern, &input, args.json, &mut out)?;
    out.flush()?;
    Ok(())
}

fn read_input(path: &std::path::Path) -> Result<String> {
    if path == std::path::Path::new("-") {
        let mut buf = String::new();
        io::stdin().read_to_string(&mut buf).context("could not read stdin")?;
        Ok(buf)
    } else {
        std::fs::read_to_string(path)
            .with_context(|| format!("could not read `{}`", path.display()))
    }
}

fn count_matches(pattern: &str, input: &str, json: bool, out: &mut impl Write) -> Result<()> {
    for (n, line) in input.lines().enumerate() {
        if line.contains(pattern) {
            if json {
                writeln!(out, "{}", serde_json::json!({
                    "type": "match", "line": n + 1, "text": line
                }))?;
            } else {
                writeln!(out, "{}:{}", n + 1, line)?;
            }
        }
    }
    Ok(())
}

fn is_broken_pipe(err: &anyhow::Error) -> bool {
    err.downcast_ref::<io::Error>()
        .is_some_and(|e| e.kind() == io::ErrorKind::BrokenPipe)
}
```

Full project — `Cargo.toml`, cli/lib split, sysexits mapping, integration tests — in
`references/skeleton.md`. Use it as the starting point rather than re-deriving structure.

---

## Gotchas

The failures below account for most real-world Rust CLI defects. Each links to the reference
file that explains the fix in depth.

| Symptom | Cause | Fix |
|---|---|---|
| `failed printing to stdout: Broken pipe` | Rust ignores `SIGPIPE`; `println!` panics on `EPIPE` | Write via `writeln!(out, ..)?` and treat `ErrorKind::BrokenPipe` as success (details: `output.md`) |
| `Error: Os { code: 2, kind: NotFound, .. }` | `main() -> Result<(), io::Error>` prints `Debug` | Use `anyhow::Result` + `.with_context()` — see `errors-and-exit-codes.md` |
| JSON output contains log lines | Logs/progress went to stdout | Send all diagnostics to stderr |
| Progress bar shreds piped output | Explicit `ProgressDrawTarget::stdout()` | Keep indicatif's default stderr target — it auto-hides when not a TTY |
| Program hangs in CI | It blocks on stdin or a prompt | Check `stdin().is_terminal()`; error out with usage instead of waiting |
| `--help` shows a secret | `#[arg(env = "API_TOKEN")]` prints the value | `hide_env_values = true` |
| `-foo` treated as a flag | Positional values starting with `-` | `allow_hyphen_values = true`, or require `--` |
| Exit code 101 in normal use | `.unwrap()`/`expect()` on user input | Return `Result`; reserve panics for bugs |
| Colors in redirected output | Unconditional ANSI escapes | `anstream` + `ColorChoice::global()` (honours `NO_COLOR`) |
| Whole file loaded to count lines | `read_to_string` on arbitrary input | `BufReader` + streaming (the book's own exercise) |
| `--version` missing | No `#[command(version)]` | Add it; it is free and expected |
| Tests assert exact `--help` layout | clap owns that text | Assert presence of flags/substrings, not layout |
| `cargo install mytool` takes 5 minutes | Users compile from source | Ship prebuilt binaries via `dist` |

Platform notes worth remembering: Windows has no signals (console handlers / `SetConsoleCtrlHandler`),
no `/dev/stdin` — use the `-` convention instead; and path handling must stay `PathBuf`/`Path`,
never string-joined.

---

## Reference map

Read only what the task needs. Each file is self-contained.

| File | Read when |
|---|---|
| `references/skeleton.md` | Starting a new tool — complete compiling project to copy |
| `references/argument-parsing.md` | Designing flags/subcommands, env fallbacks, validation, completions |
| `references/errors-and-exit-codes.md` | Choosing error strategy, mapping failures to exit codes, panic policy |
| `references/output.md` | stdout/stderr, buffering, colors, progress bars, logging, broken pipe |
| `references/machine-interface.md` | `--json`, JSONL schemas, stdin, scriptability, `--quiet` |
| `references/testing.md` | Unit vs integration tests, `assert_cmd`, `assert_fs`, snapshots, proptest |
| `references/signals-and-config.md` | Ctrl+C/shutdown, config files, precedence, platform config dirs |
| `references/packaging.md` | Man pages, completions, release profile, CI matrix, `dist`/cargo-dist, package managers |
| `references/checklist.md` | Before calling a tool done, or when reviewing someone else's CLI |

## Provenance

Structure follows *Command Line Applications in Rust* (the rust-cli book, MIT): its tutorial
builds `grrs`, a grep clone, through setup → clap → implementation → errors → output → testing →
packaging, then adds in-depth chapters on signals, config files, exit codes, human
communication, machine communication, and documentation. This skill keeps that curriculum's
order but targets production defaults (clap 4.6, anyhow, `anstream`, `assert_cmd` 2.2,
`cargo-dist`) where the book predates them, and adds the pipeline-failure material the book
does not cover.
