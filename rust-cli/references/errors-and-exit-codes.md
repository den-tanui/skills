# Errors and exit codes

Two audiences read your failure: the human (`stderr`) and the script (`exit status`). Getting
one right and the other wrong is the most common CLI defect that survives into production.

---

## Classify the failure first

| Kind | Example | Handling |
|---|---|---|
| **Usage error** | missing argument, bad flag, `--threads 0` | clap handles it → exit `2` |
| **Input/user error** | file missing, invalid config, HTTP 404 | `anyhow` with context → exit `1` (or a specific code) |
| **Environmental failure** | disk full, permission denied, network down | context + specific exit code, retry hint |
| **Bug** | index out of bounds, invariant violated | panic (or `unreachable!()`); exit `101`; user sees a bug-report prompt |
| **Interrupted** | Ctrl+C | exit `130`, clean up first |

Design rule: **every error the user can cause must be a `Result`, never a panic.** Panics are
for "this cannot happen"; the moment a panic depends on user input it becomes a support ticket.

---

## anyhow for binaries, thiserror for libraries

Binary crates: one error type is enough, and context matters more than matching.

```toml
[dependencies]
anyhow = "1.0"
```

Library crates (or the `lib.rs` half of your CLI): expose a typed error so callers can react.

```rust
use std::path::{Path, PathBuf};

#[derive(Debug, thiserror::Error)]
pub enum LoadError {
    #[error("config file `{path}` not found")]
    NotFound { path: PathBuf },

    #[error("could not read `{path}`")]
    Io {
        path: PathBuf,
        #[source]
        source: std::io::Error,
    },

    #[error("could not parse `{path}`: {message}")]
    Parse { path: PathBuf, message: String },
}

pub fn load(path: &Path) -> Result<serde_json::Value, LoadError> {
    if !path.exists() {
        return Err(LoadError::NotFound { path: path.to_path_buf() });
    }
    let raw = std::fs::read(path).map_err(|source| LoadError::Io {
        path: path.to_path_buf(),
        source,
    })?;
    serde_json::from_slice(&raw).map_err(|e| LoadError::Parse {
        path: path.to_path_buf(),
        message: e.to_string(),
    })
}

fn main() {
    let _ = load(Path::new("config.json"));
}
```

`#[error("...")]` builds `Display` (what the user sees); `#[source]`/`#[from]` builds the chain
(`source()`, and what `{:#}` prints for anyhow). Add `#[from]` when you want `?` to convert
automatically, but prefer explicit `.map_err()` when the conversion needs context.

Mixed projects: `thiserror` in the library, `anyhow` in `main`, and `?` bridges them because
`anyhow::Error: From<E: std::error::Error + Send + Sync + 'static>`.

---

## Context discipline

Add context **where you know something the lower layer doesn't** — which file, which record,
which URL. Not at every `?`.

```rust
use anyhow::{Context, Result};

fn load_config(path: &std::path::Path) -> Result<String> {
    std::fs::read_to_string(path)
        .with_context(|| format!("could not read config `{}`", path.display()))
}

fn run(path: &std::path::Path) -> Result<()> {
    let raw = load_config(path)?;                    // already says which file
    let _value: serde_json::Value =
        serde_json::from_str(&raw).context("config is not valid JSON")?; // adds *what* was wrong
    Ok(())
}
```

Resulting message:

```
error: config is not valid JSON: expected value at line 3 column 1
```

`.context("...")` takes a `&str`/`String`; `.with_context(|| ...)` lazily builds it — use the
closure when formatting allocates and the error path is rare.

`bail!` and `ensure!` avoid `return Err(anyhow!(...))` noise:

```rust
use anyhow::{bail, ensure, Result};

fn validate(name: &str) -> Result<()> {
    ensure!(!name.is_empty(), "name must not be empty");
    if name.contains('/') {
        bail!("name must not contain `/` (got {name:?})");
    }
    Ok(())
}
fn main() {
    let _ = validate("x");
}
```

---

## Printing the error exactly once

If `main` returns `Result`, Rust's runtime prints `Error: {err:?}` and exits `1`. For `anyhow`
that gives a multi-line chain — fine for a log, noisy for a CLI:

```
Error: could not read config `app.toml`

Caused by:
    No such file or directory (os error 2)
```

If you want one line and a controlled exit code, do the printing yourself:

```rust
use std::process::ExitCode;

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        Err(err) => {
            eprintln!("error: {err:#}"); // anyhow's alternate Display: "a: b: c"
            ExitCode::from(exit_code(&err))
        }
    }
}

fn run() -> anyhow::Result<()> {
    Ok(())
}

fn exit_code(err: &anyhow::Error) -> u8 {
    use std::io::ErrorKind;
    match err.downcast_ref::<std::io::Error>().map(std::io::Error::kind) {
        Some(ErrorKind::NotFound) => 66,        // EX_NOINPUT
        Some(ErrorKind::PermissionDenied) => 77, // EX_NOPERM
        _ => 1,
    }
}
```

`downcast_ref` walks the whole context chain, so wrapping with `.context()` does not hide the
underlying `io::Error`. This is how you keep the "which file" message *and* a precise exit code.

Never print the error and then also return it — the user sees it twice.

---

## Exit codes

Ranges that actually matter:

| Code | Meaning | Who sets it |
|---|---|---|
| `0` | success | you |
| `1` | generic runtime failure | you (the safe default) |
| `2` | usage / bad arguments | clap |
| `101` | Rust panic | unwinding runtime |
| `126` | found but not executable | shell |
| `127` | command not found | shell |
| `130` | killed by Ctrl+C (128 + SIGINT) | convention |

Beyond that, the BSD [`sysexits.h`](https://man.openbsd.org/sysexits) set is the only widely
recognised convention. Use it when scripts plausibly branch on the reason; otherwise `1` is
honest and sufficient. The `exitcode` crate provides these constants but has been frozen since
2017 — define the numbers you need (or use the maintained `sysexits` crate):

```rust
pub const EX_OK: u8 = 0;
pub const EX_USAGE: u8 = 64;
pub const EX_DATAERR: u8 = 65;
pub const EX_NOINPUT: u8 = 66;
pub const EX_UNAVAILABLE: u8 = 69;
pub const EX_SOFTWARE: u8 = 70;
pub const EX_OSFILE: u8 = 72;
pub const EX_CANTCREAT: u8 = 73;
pub const EX_IOERR: u8 = 74;
pub const EX_TEMPFAIL: u8 = 75;
pub const EX_NOPERM: u8 = 77;
pub const EX_CONFIG: u8 = 78;
```

Whatever you choose, **document it in `after_help`** (see `argument-parsing.md`) and keep it
stable across releases — exit codes are a public API.

`std::process::ExitCode` is the clean way out of `main`:

```rust
use std::process::ExitCode;

fn main() -> ExitCode {
    if std::path::Path::new("ok").exists() {
        ExitCode::SUCCESS
    } else {
        ExitCode::from(66) // or ExitCode::FAILURE (1)
    }
}
```

`std::process::exit(code)` also works but **skips destructors** — buffered stdout is not
flushed, temp files are not deleted, lock files stay behind. Prefer returning `ExitCode`; use
`process::exit` only after explicitly flushing and cleaning up (for example when forwarding a
child process's status).

SIGINT handling belongs in `references/signals-and-config.md`, but the contract is: catch it,
clean up, emit `130`.

---

## Panics

Default panic output is developer-facing:

```
thread 'main' panicked at src/main.rs:2:5:
Hello, world!
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

For a shipped CLI that is user-hostile. Options, in order of preference:

1. **Don't panic on reachable paths.** Replace `unwrap`/`expect` with `?` plus context. This is
   the actual fix; the rest is damage control.
2. `human-panic` 2.0 — prints "this is embarrassing", writes a report file, tells the user where
   to send it:

```rust
fn main() {
    human_panic::setup_panic!();
    // ...
}
```

   Requires the `authors`/`homepage` metadata in `Cargo.toml`; complements
   `panic = "abort"` poorly (abort skips the hook), so pick one.
3. `RUST_BACKTRACE=1` documented in the README for bug reports.

`panic = "abort"` in the release profile produces smaller binaries and faster failure, but the
process dies without unwinding — no cleanup, no panic hook. Only use it for stateless tools.

Panics in threads do not fail `main` by default: a worker that panics silently yields a
half-done job. Join handles and propagate, or use `catch_unwind` at the task boundary.

---

## Message style

Good CLI errors share a shape:

```
error: could not read `conf/app.toml`: No such file or directory (os error 2)
error: `--threads` must be between 1 and 64 (got 0)
error: no input: pass a file or pipe data into stdin
```

Rules:

- Prefix with `error:` (and `warning:` for non-fatal). Machine-greppable, conventional.
- Lowercase start, no trailing period — matches the rest of the Unix tool ecosystem.
- Name the **thing**: path in backticks, argument in backticks, value with `(got X)`.
- State the **remedy** when it isn't obvious. `pass a file or pipe data into stdin` beats
  `stdin is not a terminal`.
- Avoid `failed to` chains (`failed to failed to read file`). One verb per message.
- Never leak `Os { code: 2, kind: NotFound, message: "No such file or directory" }` — that is
  `Debug`, not English.

For `--json` consumers, still write human errors to stderr, but consider also emitting a
structured error record so the caller does not have to parse prose:

```json
{"type":"error","code":"ENOINPUT","message":"could not read `conf/app.toml`"}
```

Document that errors are *always* stderr; stdout stays valid JSON or empty.

---

## Testing failures

Error messages are part of the interface — assert on them.

```rust
use assert_cmd::cargo::cargo_bin_cmd;
use predicates::prelude::*;

#[test]
fn reports_missing_input_with_context() {
    cargo_bin_cmd!("mytool")
        .arg("pattern")
        .arg("nope.txt")
        .assert()
        .failure()
        .code(66)
        .stderr(
            predicate::str::contains("could not read `nope.txt`")
                .and(predicate::str::contains("No such file")),
        );
}
```

Assert the **substring that carries meaning**, not the whole sentence — wording will be
polished later, and clap-owned text changes between versions.

---

## Gotchas

- **`main() -> Result<(), io::Error>`** prints `Debug`, so users see `Error: Os { code: 2, .. }`.
  Use `anyhow`, or implement your own printing as above.
- **`.unwrap()` on a `Result` that depends on input** turns a one-line error into a panic and
  exit `101`.
- **`process::exit` before `flush`** loses buffered stdout and can produce truncated output in
  pipelines — `BufWriter` flushes on drop, `process::exit` skips drop.
- **Double reporting**: `eprintln!` in the function *and* `main` returning `Err` prints twice.
- **Exit code `0` after a caught error** is the classic scripting bug — check every early return.
- **Context that merely restates** (`context("error")`) adds noise. Context must add *which* and
  *what*, and ideally *why*.
- **`thiserror` in the binary's `main` path** means callers must match variants to print
  messages; `anyhow` is less code unless something branches.
