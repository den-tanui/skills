# Output: streams, buffering, color, progress, logging

Everything here is about *where* bytes go and *whether* they are appropriate for the destination.
Get the streams right and most "my CLI breaks pipelines" reports disappear.

---

## The two streams

| Stream | Contents | Buffering | Goes to a pipe? |
|---|---|---|---|
| `stdout` | the data the user asked for | line-buffered (`LineWriter`) | yes — must be clean |
| `stderr` | diagnostics, logs, warnings, progress, prompts | unbuffered | yes, separately |

```rust
fn main() {
    println!("this is data");
    eprintln!("this is a diagnostic");
}
```

Consequences people miss:

- `mycli > results.txt` must produce a file that contains **only** results. Any status message
  on stdout corrupts it.
- `mycli --json 2>/dev/null | jq` must work. If warnings go to stdout, it does not.
- Progress bars and spinners **always** go to stderr. `indicatif`'s default draw target already
  is stderr; never override it to stdout.

For a `--quiet` flag, suppress diagnostics, not data. For `--json`, suppress *human* formatting
but keep the JSON on stdout.

---

## Fast, correct writing

`println!` takes a lock on stdout and goes through `LineWriter`, so each line is a syscall. In a
loop over 100k lines that is the bottleneck.

```rust
use std::io::{self, Write};

fn dump(rows: &[String]) -> io::Result<()> {
    let stdout = io::stdout();
    let mut out = io::BufWriter::new(stdout.lock()); // one lock, 8 KiB buffer
    for row in rows {
        writeln!(out, "{row}")?;
    }
    out.flush()?; // do not rely on Drop: it ignores write errors
    Ok(())
}
```

- `lock()` once — otherwise every `writeln!` re-locks the global handle.
- `BufWriter` batches syscalls; call `flush()` at the end (and before any long computation where
  the user should see progress).
- `writeln!` returns `io::Result`. Use `?`. `println!` panics instead — that is exactly the
  broken-pipe failure below.
- If you need interactive prompts, flush explicitly after each prompt, since stdout is buffered.

A writer parameter (`impl Write`) instead of a hard-coded stream is what makes output testable:

```rust
fn greet(out: &mut impl std::io::Write, name: &str) -> std::io::Result<()> {
    writeln!(out, "hello, {name}")
}

#[test]
fn greeting_is_testable() {
    let mut buf = Vec::new();
    greet(&mut buf, "world").unwrap();
    assert_eq!(buf, b"hello, world\n");
}
```

See `references/testing.md` for the full pattern.

---

## Broken pipe: the crash everyone ships once

On Unix, Rust's runtime sets `SIGPIPE` to ignore. A write to a closed pipe therefore returns
`ErrorKind::BrokenPipe` instead of killing the process. `println!`/`writeln!`-into-`println!`
paths treat that as a fatal error:

```
$ mycli huge.log | head -1
thread 'main' panicked at library/std/src/io/stdio.rs:1030:9:
failed printing to stdout: Broken pipe (os error 32)
```

`head`, `grep -m1`, `less` (quit early), and `jq -e` all close the pipe mid-stream. The fix is to
treat a broken pipe as *success* — the consumer simply stopped listening:

```rust
use std::io::{self, Write};
use std::process::ExitCode;

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        Err(err) if is_broken_pipe(&err) => ExitCode::SUCCESS,
        Err(err) => {
            eprintln!("error: {err:#}");
            ExitCode::FAILURE
        }
    }
}

fn run() -> anyhow::Result<()> {
    let stdout = io::stdout();
    let mut out = io::BufWriter::new(stdout.lock());
    for i in 0..100_000 {
        writeln!(out, "line {i}")?;
    }
    out.flush()?;
    Ok(())
}

fn is_broken_pipe(err: &anyhow::Error) -> bool {
    err.downcast_ref::<io::Error>()
        .is_some_and(|e| e.kind() == io::ErrorKind::BrokenPipe)
}
```

Also check it at the `flush()` site: the final flush is where a closed pipe often surfaces,
because `BufWriter` held the bytes until then.

Alternative: restore the default signal disposition at startup, so the OS kills the process
(shell reports `141`), which is what `grep` and `cat` do:

```rust
#[cfg(unix)]
fn restore_sigpipe() {
    // SAFETY: called once at startup, before threads exist.
    unsafe { libc::signal(libc::SIGPIPE, libc::SIG_DFL); }
}
```

This is a one-liner and matches Unix convention, but it requires a `libc` dependency and a
`#[cfg(unix)]` guard, and the process dies without cleanup. Prefer the `is_broken_pipe` approach
unless you must mimic `grep` exactly. Do **not** ignore `BrokenPipe` at arbitrary call sites —
that hides genuine I/O failures on real files.

---

## TTY detection

```rust
use std::io::IsTerminal;

fn main() {
    let interactive_stdout = std::io::stdout().is_terminal();
    let piped_stdin = !std::io::stdin().is_terminal();
    let interactive_stderr = std::io::stderr().is_terminal();
    println!("{interactive_stdout} {piped_stdin} {interactive_stderr}");
}
```

Rules of thumb:

- Color, columns, Unicode box drawing, emoji, alignment → gate on `stdout().is_terminal()`.
- Progress bars, spinners, prompts, warnings → gate on `stderr().is_terminal()`.
- Reading stdin → if `stdin().is_terminal()` and no file was given, print usage and exit `2`
  instead of blocking forever:

```rust
use std::io::{self, IsTerminal};

fn read_stdin() -> anyhow::Result<String> {
    anyhow::ensure!(
        !io::stdin().is_terminal(),
        "no input: pass a file, or pipe data into stdin"
    );
    let mut buf = String::new();
    std::io::Read::read_to_string(&mut io::stdin(), &mut buf)?;
    Ok(buf)
}
```

- `CI=true`, `TERM=dumb`, `NO_COLOR`, `CLICOLOR=0` also mean "don't decorate". Respect them; a
  terminal is not the only signal.

---

## Color

Do not hand-write escape sequences: getting the reset wrong leaves the user's terminal coloured
forever. Use a crate.

```toml
[dependencies]
anstream = "1.0"
anstyle = "1.0"
```

`anstream` provides a writer that decides, per stream, whether ANSI codes are appropriate — it
handles `NO_COLOR`, `CLICOLOR`, `CLICOLOR_FORCE`, `TERM=dumb`, and non-TTY targets.

```rust
use anstream::{AutoStream, ColorChoice};
use anstyle::{AnsiColor, Style};
use std::io::Write;

fn main() -> std::io::Result<()> {
    // global() reads NO_COLOR, CLICOLOR, CLICOLOR_FORCE and TERM=dumb.
    // A --color flag maps to Always/Never instead.
    let mut out = AutoStream::new(std::io::stdout(), ColorChoice::global());

    let error = Style::new().fg_color(Some(AnsiColor::Red.into())).bold();
    writeln!(out, "{error}error{error:#}: something went wrong")?;
    writeln!(out, "plain line")?;
    Ok(())
}
```

`{style}` emits the start sequence, `{style:#}` the reset. `ColorChoice::global()` is the default
you want; expose `--color auto|always|never` (clap has `ColorChoice` for its own help output) and
pass it through:

```rust
#[derive(Clone, Copy, clap::ValueEnum)]
enum ColorWhen { Auto, Always, Never }

impl From<ColorWhen> for anstream::ColorChoice {
    fn from(v: ColorWhen) -> Self {
        match v {
            ColorWhen::Auto => anstream::ColorChoice::Auto,
            ColorWhen::Always => anstream::ColorChoice::Always,
            ColorWhen::Never => anstream::ColorChoice::Never,
        }
    }
}
```

Minimal alternative: `owo-colors` (4.x) with `if_wants_color`-style guards, or `nu-ansi-term`
if you need Windows console support. `ansi_term` is unmaintained — do not add it to new projects.

Semantics that outlive taste:

- Color must never be the *only* carrier of meaning (`+`/`-`, `ok`/`fail`, symbols). Colour-blind
  users and `NO_COLOR` users need the same information.
- Never colour machine output. JSON has no styling.
- Reset every style you set, including on early returns — a guard or `anstream` handles this.

---

## Progress and spinners

For anything longer than a couple of seconds, show progress on **stderr**.

```toml
[dependencies]
indicatif = "0.18"
```

```rust
use indicatif::{ProgressBar, ProgressStyle};

fn progress(total: u64, quiet: bool) -> ProgressBar {
    if quiet {
        return ProgressBar::hidden(); // --quiet: no drawing, same code path
    }
    // The default draw target is stderr, and it hides itself when stderr is not
    // a terminal or TERM is dumb/unset — no manual is_terminal() check needed.
    let pb = ProgressBar::new(total);
    pb.set_style(
        ProgressStyle::with_template("{bar:40} {pos}/{len} {msg}")
            .unwrap()
            .progress_chars("=> "),
    );
    pb
}

fn work() {
    let pb = progress(100, false);
    for i in 0..100 {
        pb.set_message(format!("item {i}"));
        pb.inc(1);
    }
    pb.finish_and_clear(); // or finish_with_message("done")
}
```

- `indicatif`'s default target already draws to stderr and auto-hides for non-terminals and
  `TERM=dumb`. The manual check exists only to honour `--quiet`.
- If you need to know, `ProgressDrawTarget::is_hidden()` reports the decision.
- Use `pb.println(...)` instead of `println!` so log lines do not collide with the bar.
- Always `finish_and_clear()` (or `finish_with_message`) — an unfinished bar leaves the shell
  prompt mid-line.
- Never call `ProgressDrawTarget::stdout()`: `mycli > out` would capture control codes.

---

## Logging

`log` + `env_logger` is still the default for CLIs; `tracing` pays off when you are async and
want spans.

```toml
[dependencies]
log = "0.4"
env_logger = "0.11"
clap = { version = "4.6", features = ["derive"] }
```

```rust
use log::{debug, info, warn};

fn main() {
    env_logger::Builder::from_env(env_logger::Env::default().default_filter_or("warn")).init();

    info!("starting up");
    debug!("config loaded");
    warn!("`--legacy` is deprecated");
}
```

- `RUST_LOG=info mycli` (or `mycli -v`) controls the level. Default to `warn` so normal runs are
  quiet.
- `env_logger` writes to stderr by default — correct for a CLI.
- Log messages are for operators: include the identifiers (`loaded 42 records from x.json`), skip
  the fluff. Consistent prefixes make `grep` work.
- Levels: `error` = user action needed, `warn` = degraded but working, `info` = progress worth
  seeing by default in verbose mode, `debug` = developer detail, `trace` = firehose.

Wiring `-v` flags without boilerplate:

```toml
clap-verbosity-flag = "3.0"
```

```rust
use clap::Parser;

/// Verbose tool.
#[derive(clap::Parser)]
struct Cli {
    #[command(flatten)]
    verbose: clap_verbosity_flag::Verbosity,
}

fn main() {
    let cli = Cli::parse();
    env_logger::Builder::new()
        .filter_level(cli.verbose.log_level_filter())
        .init();
}
```

Note `clap-verbosity-flag` uses `-v` for `error`, increasing through `warn`, `info`, `debug` to
`trace` — check its docs for the exact base level you want (`Verbosity<InfoLevel>` shifts the
ladder). Do not invent your own two-level scheme when a crate already matches user expectations.

---

## Human-facing message design

The book's rule is the right one: output should tell a story.

```
=> Downloading repository index
=> Downloading packages...
 [1/7] Adding WASM target...
 [2/7] Compiling to WASM...
 > [WARN]: Field `description` is missing from Cargo.toml
 [7/7] Running WASM-bindgen...
 Done in 1 second
```

- Report what is happening, in the user's vocabulary, not yours (`compiling` not
  `invoking rustc driver`).
- Keep sentence shape stable so output is skimmable and greppable.
- Number multi-step work (`[3/7]`) — it answers "how much longer".
- Say nothing when there is nothing to say. A successful `cp` prints nothing; a successful
  `mycli format` that changed nothing should either be silent or say `0 files changed`.

---

## Gotchas

- **`println!` panics on `EPIPE`** — use `writeln!` + `?` and treat `BrokenPipe` as success.
- **`BufWriter` ignores errors on drop** — always `flush()?`.
- **Progress bar on stdout** corrupts redirected output.
- **`ProgressDrawTarget::stdout()` is the footgun** — the default (stderr) auto-hides when the
  target is not an attended terminal, but an explicit stdout target writes control codes into
  redirected output.
- **`eprintln!` is unbuffered**, so a tight loop of warnings is slow; wrap `stderr().lock()` in a
  `BufWriter` if you emit thousands of lines.
- **Colors decided once at startup** do not react to `NO_COLOR` set later in the process (rare,
  but tests do this).
- **Mixing `log` and `println!`** interleaves stderr and stdout unpredictably when both go to a
  terminal; keep data on stdout and everything else through `log`.
