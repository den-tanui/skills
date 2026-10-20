# Testing a Rust CLI

The contract lives at the process boundary: argv in, streams and exit status out. Test the
boundary with a real process, and test the logic underneath with fast unit tests. Everything else
(snapshots, property tests, fuzzing) is a multiplier on those two.

---

## The three layers

| Layer | What it proves | Tool | Speed |
|---|---|---|---|
| Unit | The core transformation is correct | `#[test]` + injected `Write` | ms |
| Integration | The binary honours the CLI contract | `assert_cmd` + `predicates` + `assert_fs` | ~100 ms |
| Snapshot | Human output did not change unexpectedly | `insta`, `trycmd` | ~100 ms |

Plus, for parsers and formatters: `proptest` for properties, `cargo-fuzz` for crash hunting.

---

## Unit tests: make the logic reachable

The single highest-leverage refactor in a CLI is moving output behind `impl Write` and input behind
`impl BufRead`. Then a `Vec<u8>` replaces the terminal.

```rust
use std::io::Write;

fn greet(out: &mut impl Write, name: &str) -> std::io::Result<()> {
    writeln!(out, "hello, {name}")
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn writes_greeting() {
        let mut buf = Vec::new();
        greet(&mut buf, "world").unwrap();
        assert_eq!(buf, b"hello, world\n");
    }

    #[test]
    fn propagates_write_errors() {
        struct Failing;
        impl Write for Failing {
            fn write(&mut self, _: &[u8]) -> std::io::Result<usize> {
                Err(std::io::Error::other("disk on fire"))
            }
            fn flush(&mut self) -> std::io::Result<()> {
                Ok(())
            }
        }
        let err = greet(&mut Failing, "world").unwrap_err();
        assert_eq!(err.kind(), std::io::ErrorKind::Other);
    }
}
```

`Vec<u8>` implements `Write`, so assertions are byte comparisons — no terminal capture, no
subprocess, no flakiness.

If the function reads files, take `&Path` (or a reader) rather than hard-coding a path. If it
depends on cwd, pass the base directory in; `std::env::set_current_dir` is process-global and will
make parallel tests interfere.

Test data: keep fixtures in `tests/fixtures/` and treat them as read-only. Tests that mutate
fixtures race each other under `cargo test`'s threads.

---

## Integration tests: drive the real binary

```toml
[dev-dependencies]
assert_cmd = "2.2"
assert_fs = "1.1"
predicates = "3.1"
```

`tests/cli.rs`:

```rust
use assert_cmd::cargo::cargo_bin_cmd;
use assert_fs::prelude::*;
use predicates::prelude::*;

#[test]
fn finds_matches_in_a_file() {
    let file = assert_fs::NamedTempFile::new("sample.txt").unwrap();
    file.write_str("lorem ipsum\ndolor sit amet\n").unwrap();

    cargo_bin_cmd!("mytool")
        .arg("lorem")
        .arg(file.path())
        .assert()
        .success()
        .stdout(predicate::str::contains("lorem ipsum"))
        .stderr(predicate::str::is_empty());
}

#[test]
fn reports_missing_file() {
    cargo_bin_cmd!("mytool")
        .arg("x")
        .arg("nope.txt")
        .assert()
        .failure()
        .code(66)
        .stderr(predicate::str::contains("could not read `nope.txt`"));
}

#[test]
fn reads_stdin() {
    cargo_bin_cmd!("mytool")
        .arg("lorem")
        .write_stdin("lorem ipsum\ndolor\n")
        .assert()
        .success()
        .stdout(predicate::str::contains("lorem ipsum"));
}
```

- `cargo_bin_cmd!("mytool")` resolves the test-built binary. `Command::cargo_bin("mytool")?` is
  the older form — deprecated in 2.1.0, later un-deprecated — so prefer the macro.
- `.write_stdin(...)` is how you test piped input — do not spawn a shell to do it.
- `.env("NO_COLOR", "1")` (or `--color never`) makes output deterministic; do not try to fake a
  TTY without a pty.
- `assert_fs` cleans up on drop; `NamedTempFile` gives a real path, `TempDir` gives a directory
  tree (`dir.child("a/b.txt").write_str("x")`).
- Assert the exit code whenever the failure mode matters — `.failure()` alone does not prove it
  was the *right* failure.

Useful predicate vocabulary:

```text
predicate::str::contains("x")
predicate::str::starts_with("error:")
predicate::str::is_empty()
predicate::str::diff("full expected text")   // exact, with a readable diff
predicate::str::contains("a").and(predicate::str::contains("b"))
predicate::str::contains("x").not()
```

---

## What to test

For each tool, cover these classes — they are where the bugs live:

1. **Happy path** — input produces expected stdout and exit `0`.
2. **Each documented failure** — missing file, invalid arg, unreadable config: exit code + the
   actionable part of the message.
3. **`--help` and `--version`** — exit `0`, and the flags you promise are present. Assert
   substrings, never layout.
4. **Piped input** — stdin mode works and does not hang.
5. **Machine output** — `--json` lines each parse as JSON; unknown fields are additive.
6. **Idempotence** — running twice changes nothing the second time (for mutating tools).
7. **Ordering/limits** — `--limit`, `--sort` behave as documented.

Do not test clap's help formatting, exact column widths, or the wording of clap's own error
messages. Those are not your code and they change between patch releases.

---

## Snapshots for human output

When output is long, hand-writing expectations is waste. `insta` (1.49) snapshots it:

```toml
[dev-dependencies]
insta = "1.49"
```

```rust
fn render_report(items: usize) -> String {
    format!("{items} items processed\n")
}

#[test]
fn report_layout() {
    insta::assert_snapshot!(render_report(3));
}
```

First run writes `snapshots/*.snap.new`; `cargo insta accept` (or interactive `cargo insta
review`) promotes it. In CI, `INSTA_UPDATE=no` makes a mismatch fail the build.

Normalize anything non-deterministic before snapshotting — timings, temp paths, PIDs, hostnames:

```rust
#[test]
fn durations_are_normalized() {
    let rendered = format!("finished in {}ms", 42);
    insta::with_settings!({ filters => vec![(r"\d+ms".to_string(), "[TIME]".to_string())] }, {
        insta::assert_snapshot!(rendered);
    });
}
```

`trycmd` (1.2) is the CLI-native alternative: it runs commands described in `.md` or `.toml`
files and diffs stdout/stderr/exit status. It doubles as executable documentation.

```toml
# tests/cmd/help.toml
bin.name = "mytool"
args = ["--help"]
status.code = 0
stdout = """
Count lines matching a pattern
...
"""
```

`...` on its own line elides everything from there to the end; `[..]` matches within a line. That
keeps the case useful without pinning clap's exact formatting. `TRYCMD=overwrite cargo test`
regenerates expectations. Prefer `trycmd` when the output *is* the documentation; prefer `insta`
when you are asserting on a function's return value.

---

## Property tests and fuzzing

Once the core logic is pure, properties are cheap:

```toml
[dev-dependencies]
proptest = "1"
```

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn never_panics_on_arbitrary_input(s in "\\PC*") {
        let mut out = Vec::new();
        let _ = mytool::count_matches("a", &s, false, false, &mut out);
    }

    #[test]
    fn json_output_is_always_one_object_per_line(s in "[a-z\n]{0,200}") {
        let mut out = Vec::new();
        mytool::count_matches("a", &s, true, false, &mut out).unwrap();
        for line in String::from_utf8(out).unwrap().lines() {
            serde_json::from_str::<serde_json::Value>(line).unwrap();
        }
    }
}
```

The "never panics on arbitrary bytes/lines" property catches the class of bug fuzzing finds, in
milliseconds. For anything that parses a file format, add `cargo fuzz` once the property tests
stop finding new failures.

---

## Running the suite

```bash
cargo test --all-targets          # unit + integration + benches compile
cargo test --doc                  # examples in doc comments
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

CI additions worth the five lines:

- Run the suite on Linux **and** macOS **and** Windows — path handling and signals differ, and
  that is exactly what breaks.
- Run one job with the MSRV from `rust-version` so the promise is real.
- Run the tests with `NO_COLOR=1` and with `TERM=dumb` at least once.
- Keep `#[ignore]` for network/slow tests and run them in a separate job.

---

## Gotchas

- **Tests that depend on cwd** break parallel execution. Pass paths in.
- **`Cli::parse()` in tests exits the process** — use `try_parse_from`, or drive the binary.
- **Fake TTYs** are a rabbit hole; expose `--color never` / honour `NO_COLOR` and test that
  path instead.
- **Snapshot churn**: unrelated wording changes fail many tests. Snapshot deliberate surfaces
  (help text, report layout), not everything.
- **`assert_fs` paths are absolute** — do not assert on them literally in expected output.
- **`insta` writes `.snap.new` files on failure**; commit `.snap`, ignore `.snap.new`.
- **Testing only `--json`** misses the human path that most users actually see.
