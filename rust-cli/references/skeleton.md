# Skeleton: a complete, compiling CLI project

Copy this when starting a new tool. It is the smallest layout that is still correct: typed
arguments, `anyhow` context, an injectable writer, explicit exit codes, and integration tests
against the actual binary.

Layout:

```
mytool/
├── Cargo.toml
├── src/
│   ├── main.rs      # wiring only: parse, call, report
│   ├── cli.rs       # clap types (also reusable by build.rs for docs)
│   └── lib.rs       # logic, pure and testable
└── tests/
    └── cli.rs       # black-box tests of the binary contract
```

---

## Cargo.toml

```toml
[package]
name = "mytool"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
description = "Count lines matching a pattern"
license = "MIT OR Apache-2.0"
repository = "https://github.com/you/mytool"
readme = "README.md"
keywords = ["cli", "search"]
categories = ["command-line-utilities"]

[dependencies]
anyhow = "1.0"
clap = { version = "4.6", features = ["derive", "env"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"

[dev-dependencies]
assert_cmd = "2.2"
assert_fs = "1.1"
predicates = "3.1"

[profile.release]
lto = true
codegen-units = 1
strip = true
panic = "abort"   # omit if you use human-panic or catch_unwind
```

Why these bits matter:

- `edition = "2024"` — current edition; `rust-version` is a promise, so set it to something you
  actually test against (CI matrix job). Tools read it and refuse to install on older compilers.
- `features = ["derive", "env"]` — `env` is needed for `#[arg(env = "...")]`.
- `panic = "abort"` shrinks the binary and makes panics loud and immediate. Drop it if you want
  `human-panic` output or any `catch_unwind`.
- `strip`/`lto` — typical CLI release settings; costs build time, saves ~30–50% size.

---

## src/cli.rs

```rust
use clap::{Parser, Subcommand};
use std::path::PathBuf;

/// Count lines matching a pattern in a file or on stdin.
#[derive(Debug, Parser)]
#[command(
    name = "mytool",
    version,
    about,
    long_about = None,
    after_help = "EXIT CODES:\n  0  success\n  1  runtime failure\n  2  usage error\n  66 no such input"
)]
pub struct Cli {
    /// Pattern to search for (literal substring)
    pub pattern: String,

    /// Files to read; `-` reads stdin
    #[arg(value_name = "FILE", default_value = "-")]
    pub files: Vec<PathBuf>,

    /// Emit one JSON object per match
    #[arg(long)]
    pub json: bool,

    /// Suppress all non-essential output
    #[arg(short, long, conflicts_with = "json")]
    pub quiet: bool,

    #[command(subcommand)]
    pub command: Option<Command>,
}

#[derive(Debug, Subcommand)]
pub enum Command {
    /// Explain how a pattern is interpreted
    Explain {
        /// Pattern to explain
        pattern: String,
    },
}
```

Notes:

- `name = "mytool"` pins the name in help/usage/version even if the binary is renamed or
  invoked through a symlink.
- `after_help` is where the exit-code table lives — users look for it there.
- Every field has a doc comment; clap turns those into `--help` text. Do not also hand-write
  help strings.
- `conflicts_with` is cheaper than manual validation later.

---

## src/main.rs

```rust
mod cli;

use anyhow::{Context, Result};
use clap::Parser;
use cli::{Cli, Command};
use std::io::{self, IsTerminal, Read, Write};
use std::process::ExitCode;

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        // `{:#}` renders the anyhow chain on one line: "outer: inner: root"
        Err(err) => {
            eprintln!("error: {err:#}");
            ExitCode::from(exit_code(&err))
        }
    }
}

fn run() -> Result<()> {
    let args = Cli::parse();

    if let Some(Command::Explain { pattern }) = args.command {
        println!("pattern is matched as a literal substring: {pattern:?}");
        return Ok(());
    }

    let stdout = io::stdout();
    let mut out = io::BufWriter::new(stdout.lock());
    let mut total = 0usize;

    for path in &args.files {
        let input = read_input(path)?;
        total += mytool::count_matches(
            &args.pattern,
            &input,
            args.json,
            args.quiet,
            &mut out,
        )?;
    }

    out.flush().context("could not flush stdout")?;

    if !args.quiet && !args.json && io::stderr().is_terminal() {
        eprintln!("{total} matching line(s)");
    }
    Ok(())
}

fn read_input(path: &std::path::Path) -> Result<String> {
    let mut buf = String::new();
    if path == std::path::Path::new("-") {
        if io::stdin().is_terminal() {
            anyhow::bail!("no input: pass a file or pipe data into stdin");
        }
        io::stdin()
            .read_to_string(&mut buf)
            .context("could not read stdin")?;
    } else {
        buf = std::fs::read_to_string(path)
            .with_context(|| format!("could not read `{}`", path.display()))?;
    }
    Ok(buf)
}

/// Map the failure to a sysexits-compatible code (see references/errors-and-exit-codes.md).
fn exit_code(err: &anyhow::Error) -> u8 {
    use std::io::ErrorKind;
    match err.downcast_ref::<io::Error>().map(io::Error::kind) {
        Some(ErrorKind::NotFound) => 66,       // EX_NOINPUT
        Some(ErrorKind::PermissionDenied) => 77, // EX_NOPERM
        _ => 1,
    }
}
```

Why this shape:

- `main` does **nothing** but turn `Result` into an exit code. Anything testable lives in
  `run()` or `lib.rs`.
- `{err:#}` gives `error: could not read `conf.toml`: No such file or directory` — one line,
  greppable — instead of anyhow's default multi-line `Debug` chain from a `Result`-returning
  `main`.
- `out.flush()` is not optional: `BufWriter` swallows errors on drop, so a full disk would be
  reported as success.
- The summary line is stderr-only and TTY-only; it must never appear in `--json` or piped runs.

---

## src/lib.rs

```rust
use std::io::Write;

/// Print every line containing `pattern`.
///
/// Returns the number of matching lines. Takes `impl Write` so tests can capture output.
pub fn count_matches(
    pattern: &str,
    input: &str,
    json: bool,
    quiet: bool,
    out: &mut impl Write,
) -> std::io::Result<usize> {
    let mut hits = 0;
    for (idx, line) in input.lines().enumerate() {
        if !line.contains(pattern) {
            continue;
        }
        hits += 1;
        if quiet {
            continue;
        }
        if json {
            writeln!(
                out,
                "{}",
                serde_json::json!({
                    "type": "match",
                    "line": idx + 1,
                    "text": line,
                })
            )?;
        } else {
            writeln!(out, "{}:{}", idx + 1, line)?;
        }
    }
    Ok(hits)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn finds_matching_lines() {
        let mut out = Vec::new();
        let hits = count_matches("lorem", "lorem ipsum\ndolor sit amet", false, false, &mut out)
            .unwrap();
        assert_eq!(hits, 1);
        assert_eq!(out, b"1:lorem ipsum\n");
    }

    #[test]
    fn json_output_is_one_object_per_line() {
        let mut out = Vec::new();
        count_matches("a", "a\nba\n", true, false, &mut out).unwrap();
        let text = String::from_utf8(out).unwrap();
        assert_eq!(text.lines().count(), 2);
        let v: serde_json::Value = serde_json::from_str(text.lines().next().unwrap()).unwrap();
        assert_eq!(v["type"], "match");
        assert_eq!(v["line"], 1);
    }

    #[test]
    fn quiet_suppresses_output_but_counts() {
        let mut out = Vec::new();
        let hits = count_matches("a", "a\nba\n", false, true, &mut out).unwrap();
        assert_eq!(hits, 2);
        assert!(out.is_empty());
    }
}
```

Returning `io::Result` (not `anyhow::Result`) from a library function keeps the library usable
by callers that do their own error handling; `?` in `main` converts it into `anyhow::Error`.

---

## tests/cli.rs

```rust
use assert_cmd::cargo::cargo_bin_cmd;
use assert_fs::prelude::*;
use predicates::prelude::*;

#[test]
fn prints_matching_lines() {
    let file = assert_fs::NamedTempFile::new("sample.txt").unwrap();
    file.write_str("lorem ipsum\ndolor sit amet\n").unwrap();

    cargo_bin_cmd!("mytool")
        .arg("lorem")
        .arg(file.path())
        .assert()
        .success()
        .stdout(predicate::str::contains("1:lorem ipsum"))
        .stderr(predicate::str::is_empty());
}

#[test]
fn missing_file_is_actionable_and_uses_ex_noinput() {
    cargo_bin_cmd!("mytool")
        .arg("x")
        .arg("does/not/exist")
        .assert()
        .code(66)
        .stderr(
            predicate::str::contains("could not read `does/not/exist`")
                .and(predicate::str::contains("No such file")),
        );
}

#[test]
fn usage_error_exits_2() {
    cargo_bin_cmd!("mytool").assert().code(2).stderr(
        predicate::str::contains("required arguments").or(predicate::str::contains("Usage")),
    );
}

#[test]
fn json_output_is_parseable_per_line() {
    let file = assert_fs::NamedTempFile::new("sample.txt").unwrap();
    file.write_str("lorem ipsum\n").unwrap();

    let out = cargo_bin_cmd!("mytool")
        .arg("lorem")
        .arg(file.path())
        .arg("--json")
        .assert()
        .success()
        .get_output()
        .stdout
        .clone();

    let text = String::from_utf8(out).unwrap();
    let value: serde_json::Value = serde_json::from_str(text.trim()).unwrap();
    assert_eq!(value["type"], "match");
}
```

`cargo_bin_cmd!` locates (and builds) the binary from `CARGO_BIN_EXE_*`. The older
`Command::cargo_bin("mytool")?` form was deprecated in `assert_cmd` 2.1.0 and later un-deprecated,
so it still compiles — but the macro is the forward-looking form.
`assert_fs` deletes its temp files when the guard drops.

---

## Verify the skeleton

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo run -- --help
cargo run -- foo /etc/hostname | head -1      # piped: no summary line, no panic
```

If `head -1` prints `failed printing to stdout: Broken pipe`, the writer path skipped
`references/output.md`'s guidance.
