# Argument parsing with clap 4

`clap` 4.6, `derive` feature. Everything here is verified against that version. clap 5 exists only
behind an `unstable-v5` feature flag and is not published — do not write code against an imagined
5.x API. clap 4.6 requires Rust 1.85.

Mental model: **arguments are a data type.** You declare a struct (or enum of subcommands), clap
fills it in, and the rest of the program receives typed, validated data. Never touch
`std::env::args()` directly except in throwaway experiments.

---

## Setup

```toml
[dependencies]
clap = { version = "4.6", features = ["derive", "env"] }
```

`env` enables `#[arg(env = "...")]`. Add `"wrap_help"` if you want long help text wrapped to the
terminal width, and `"string"` only if you still need `String`-based `arg()` construction.

---

## The three derive macros

```rust
use clap::{Parser, Subcommand, Args};

/// One-line summary shown in `--help` (from the doc comment).
#[derive(Debug, Parser)]
#[command(version, about, long_about = None)]
struct Cli {
    /// Path to read
    input: std::path::PathBuf,

    #[command(flatten)]
    common: Common,

    #[command(subcommand)]
    command: Option<Command>,
}

/// Flags shared by every subcommand; `flatten` inlines them.
#[derive(Debug, Args)]
struct Common {
    /// Increase verbosity (repeatable)
    #[arg(short, long, action = clap::ArgAction::Count)]
    verbose: u8,

    /// Suppress non-error output
    #[arg(short, long, global = true)]
    quiet: bool,
}

#[derive(Debug, Subcommand)]
enum Command {
    /// Print the resolved configuration
    Show,
    /// Remove a cached entry
    #[command(alias = "rm")]
    Remove {
        /// Entry key
        key: String,
        /// Do not prompt for confirmation
        #[arg(short = 'y', long)]
        yes: bool,
    },
}

fn main() {
    let cli = Cli::parse();
    println!("{cli:#?}");
}
```

- `Parser` = a complete command (top level).
- `Args` = a reusable group of arguments, pulled in with `#[command(flatten)]`.
- `Subcommand` = an enum whose variants become verbs.
- Doc comments become help text. `long_about = None` stops clap from reusing the first doc line
  as the long description when you never wrote one — otherwise `--help` repeats itself.

---

## The attribute cheat sheet

### On the struct / enum

| Attribute | Effect |
|---|---|
| `#[command(version)]` | Adds `-V/--version` from `Cargo.toml` |
| `#[command(about = "...")]` | Override the short description |
| `#[command(long_about = "...")]` | Paragraph for `--help`; `verbatim_doc_comment` preserves newlines |
| `#[command(name = "mytool")]` | Pin the displayed binary name (symlinks, renamed binaries) |
| `#[command(after_help = "...")]` | Text after options — put exit codes and examples here |
| `#[command(arg_required_else_help = true)]` | A bare invocation prints help and exits 2 instead of doing nothing |
| `#[command(subcommand_required = true)]` | At least one verb is mandatory |
| `#[command(infer_subcommands = true)]` | Accept unambiguous prefixes (`mycli rem` → `remove`) |
| `#[command(disable_help_subcommand = true)]` | Drop the `help` verb when it collides with yours |
| `#[command(propagate_version = true)]` | `-V` works on subcommands too |

### On a field

| Attribute | Effect |
|---|---|
| `#[arg(short, long)]` | `-i` and `--input`, auto-named from the field |
| `#[arg(short = 'o', long = "output")]` | Explicit names |
| `#[arg(value_name = "FILE")]` | Placeholder text in usage/help |
| `#[arg(default_value = "x")]` / `default_value_t = 5` | Defaults; `_t` uses `Display`, no quotes |
| `#[arg(env = "MYTOOL_CONFIG")]` | Env fallback, lowest priority above defaults |
| `#[arg(hide_env_values = true)]` | Never print the env value in help (secrets) |
| `#[arg(action = clap::ArgAction::Count)]` | `-vvv` → `3` |
| `#[arg(action = clap::ArgAction::SetTrue)]` | Explicit bool flag (implicit for `bool`) |
| `#[arg(global = true)]` | Flag accepted before and after subcommands |
| `#[arg(required = true)]` | Enforce presence |
| `#[arg(conflicts_with = "other")]` | Mutually exclusive |
| `#[arg(requires = "other")]` | Implies another argument |
| `#[arg(long, overrides_with = "other")]` | Last one wins instead of erroring |
| `#[arg(allow_hyphen_values = true)]` | Accept values that start with `-` |
| `#[arg(value_parser = ...)]` | Custom validation, runs before your code |
| `#[arg(hide = true)]` | Undocumented escape hatch |
| `#[arg(num_args = 1.., value_delimiter = ',')]` | Lists, comma splitting |

---

## Values, validation, and types

Parsing should fail **before** your logic runs, with a message that shows the expected form.

```rust
use clap::{Parser, ValueEnum};
use std::path::PathBuf;

#[derive(Debug, Clone, Copy, ValueEnum)]
enum Format { Text, Json, Csv }

/// Convert a file.
#[derive(Debug, Parser)]
struct Cli {
    /// Input file (must exist and be readable)
    #[arg(value_parser = existing_file)]
    input: PathBuf,

    /// Output format
    #[arg(long, value_enum, default_value_t = Format::Text)]
    format: Format,

    /// Worker threads; 1-64
    #[arg(long, default_value_t = 4, value_parser = clap::value_parser!(u16).range(1..=64))]
    threads: u16,

    /// Retry budget, e.g. `30s`, `5m`
    #[arg(long, value_parser = parse_duration, default_value = "10s")]
    timeout: std::time::Duration,
}

fn existing_file(raw: &str) -> Result<PathBuf, String> {
    let path = PathBuf::from(raw);
    if path.is_file() {
        Ok(path)
    } else {
        Err(format!("no such file: {raw}"))
    }
}

fn parse_duration(raw: &str) -> Result<std::time::Duration, String> {
    let (num, unit) = raw.split_at(raw.find(|c: char| c.is_alphabetic()).unwrap_or(raw.len()));
    let n: u64 = num.parse().map_err(|_| format!("not a number: {num:?}"))?;
    let secs = match unit.trim() {
        "" | "s" => n,
        "ms" => return Ok(std::time::Duration::from_millis(n)),
        "m" => n * 60,
        "h" => n * 3600,
        other => return Err(format!("unknown unit {other:?}; use ms, s, m, h")),
    };
    Ok(std::time::Duration::from_secs(secs))
}

fn main() {
    let cli = Cli::parse();
    println!("{cli:?}");
}
```

Rules that save debugging time:

- Use `PathBuf`/`Path` for paths and `OsString` for anything that may not be UTF-8. `String`
  silently rejects non-UTF-8 arguments (common on Windows and in odd filenames).
- Prefer `value_parser` over validating after `parse()`. clap will print the error, the usage
  line, and exit `2` — you get consistency for free.
- A custom parser's error type must implement `Display`. Returning `Err(e.to_string())` is fine;
  clap shows it after `invalid value 'x' for '--threads <THREADS>':`.
- Front-load *all* argument-shaped validation (ranges, enums, formats). Only check
  world-state that clap cannot know (server reachable, lock held) after parsing.

---

## Subcommands done right

```rust
use clap::{Parser, Subcommand};

#[derive(Debug, Parser)]
#[command(version, about)]
struct Cli {
    #[command(subcommand)]
    command: Command,
}

#[derive(Debug, Subcommand)]
enum Command {
    /// Initialise a directory
    Init {
        #[arg(default_value = ".")]
        dir: std::path::PathBuf,
    },
    /// Add a dependency
    Add {
        /// Crate name, e.g. `serde`
        name: String,
        /// Version requirement
        #[arg(long, default_value = "*")]
        version: String,
    },
    /// Run a plugin installed on PATH as `mycli-<name>`
    #[command(external_subcommand)]
    External(Vec<String>),
}

fn main() -> anyhow::Result<()> {
    match Cli::parse().command {
        Command::Init { dir } => println!("init {dir:?}"),
        Command::Add { name, version } => println!("add {name}@{version}"),
        Command::External(argv) => {
            // argv[0] is the unknown verb, the rest are its arguments
            let bin = format!("mycli-{}", argv[0]);
            let status = std::process::Command::new(&bin).args(&argv[1..]).status()?;
            std::process::exit(status.code().unwrap_or(1));
        }
    }
    Ok(())
}
```

- One module per subcommand keeps `main.rs` readable (`src/cmd/add.rs`, etc.).
- `external_subcommand` is the plugin pattern (git, cargo, kubectl all do this). Forward the
  exit code; do not swallow it.
- For an optional subcommand with a default behaviour, use `Option<Command>` and handle `None`
  explicitly — that is clearer than `default_subcommand`, which doesn't exist in clap 4.

---

## Env vars, config precedence

clap only handles two layers: command line and environment. Config files are your job
(`references/signals-and-config.md`).

```rust
/// Load a config file.
#[derive(Debug, clap::Parser)]
struct Cli {
    /// Config file to load
    #[arg(long, env = "MYTOOL_CONFIG", value_name = "PATH")]
    config: Option<std::path::PathBuf>,

    /// API token (never echoed in help)
    #[arg(long, env = "MYTOOL_TOKEN", hide_env_values = true)]
    token: Option<String>,
}
```

Precedence clap gives you: explicit flag > env var > `default_value`. Everything else must be
merged by hand, in the order documented in your `--help`.

If an env var exists but is malformed, clap reports it as an error against that argument — good.
Do not read `std::env::var` for options that already have `#[arg(env)]`; you will get two
sources of truth that disagree.

---

## Help text that actually helps

```rust
/// Sync remote resources into the local cache.
///
/// Runs incrementally: unchanged objects are skipped. Safe to interrupt;
/// the next run resumes where the last one stopped.
#[derive(Debug, clap::Parser)]
#[command(
    version,
    verbatim_doc_comment,
    after_help = "EXAMPLES:\n  mytool sync --only docs\n  mytool sync --dry-run\n\nEXIT CODES:\n  0 ok   1 failure   2 usage   66 bad input"
)]
struct Cli {
    /// Restrict to these path prefixes (comma separated)
    #[arg(long, value_delimiter = ',', value_name = "PREFIX")]
    only: Vec<String>,

    /// Show what would change without writing
    #[arg(long)]
    dry_run: bool,
}
```

- The first doc line is the `about`; the full comment is `long_about` with
  `verbatim_doc_comment` (which preserves your line breaks).
- Put **examples** and an **exit-code table** in `after_help`. These are the two things users
  grep for.
- Order options by importance, not alphabetically: `#[arg(display_order = 1)]`.
- Don't test exact help layout in tests — assert the presence of flags and phrases. clap owns
  the formatting and changes it between patch releases.

---

## Catch configuration bugs early

```rust
#[test]
fn cli_is_well_formed() {
    use clap::CommandFactory;
    Cli::command().debug_assert();
}
```

`debug_assert()` panics on duplicate argument ids, conflicting settings, missing value names,
and similar mistakes that otherwise surface as confusing runtime behaviour. Put this test in
every project.

```rust
#[test]
fn parses_expected_invocation() {
    use clap::Parser;
    let cli = Cli::try_parse_from(["mytool", "sync", "--only", "docs,api"]).unwrap();
    assert_eq!(cli.only, vec!["docs", "api"]);
}
```

Use `try_parse_from` in tests and library code. `Cli::parse()` calls `exit(2)` on bad input —
correct in `main`, fatal inside a test or a server loop.

---

## Cargo subcommands

A binary named `cargo-foo` is invoked as `cargo foo ...`, and cargo passes the subcommand name
as the first argument:

```
argv = ["cargo-foo", "foo", "--verbose"]
```

Handle it, or your parser sees an unexpected positional:

```rust
/// A cargo subcommand.
#[derive(Debug, clap::Parser)]
#[command(name = "cargo-foo", bin_name = "cargo foo")]
struct Cli {
    /// Ignored: cargo injects the subcommand name
    #[arg(hide = true, value_parser = clap::builder::PossibleValuesParser::new(["foo"]))]
    _cargo_subcommand: Option<String>,
    // ...real arguments...
}
```

Also: install location matters. `cargo-foo` must be on `PATH`; `cargo install` puts it in
`~/.cargo/bin`.

---

## Gotchas

- **`parse()` in a library or test kills the process.** Use `try_parse()` / `try_parse_from()`.
- **Positional starting with `-`** is treated as a flag. Either `allow_hyphen_values = true` on
  that argument, or document `--` as the separator.
- **`Vec<T>` with `num_args(1..)` vs repeated flags**: `Vec<T>` with default settings already
  accepts repetition (`--only a --only b`); `value_delimiter` adds comma splitting. Pick one
  and document it — mixing both confuses users.
- **Bool flags default to `SetTrue`.** Writing `#[arg(long, action = ArgAction::Set)]` on a bool
  makes it require a value (`--flag true`), which is almost never what you want.
- **`env` on a secret** prints the value in `--help` unless `hide_env_values = true`.
- **Global flags must be declared on the top-level struct** and marked `global = true` to be
  accepted after a subcommand.
- **Renaming the binary** leaves usage text stale unless you set `#[command(name = ...)]`.
- **`version` does not appear on subcommands** unless `propagate_version = true` or each
  subcommand is its own `Parser` with `version`.
- **Unknown subcommand exit code** is `2`; plugins that forward it should preserve that.
