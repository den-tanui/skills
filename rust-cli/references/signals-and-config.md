# Signals and configuration

Two topics that decide whether a tool feels native: how it dies, and where it reads settings.

---

# Signals

## When to bother

If the tool is stateless and short-lived, do nothing. The default disposition — die immediately —
is correct, and the OS reclaims file handles. Handle signals only when you must:

- flush or fsync a partially written output,
- remove temp files or lock files,
- say goodbye to a peer (network protocol, database transaction),
- restore terminal state (raw mode, cursor, alternate screen).

## The minimum: Ctrl+C

```toml
[dependencies]
ctrlc = "3.5"
```

```rust
use std::sync::{
    Arc,
    atomic::{AtomicBool, Ordering},
};

fn main() {
    let stop = Arc::new(AtomicBool::new(false));
    {
        let stop = Arc::clone(&stop);
        ctrlc::set_handler(move || {
            // Keep this trivial: set a flag, do not do the cleanup here.
            stop.store(true, Ordering::SeqCst);
        })
        .expect("could not install Ctrl+C handler");
    }

    let mut i = 0u64;
    while !stop.load(Ordering::SeqCst) {
        // ...one unit of work...
        i += 1;
        if i > 1_000_000 {
            break;
        }
    }

    if stop.load(Ordering::SeqCst) {
        eprintln!("interrupted; partial results kept");
        std::process::exit(130); // 128 + SIGINT
    }
    println!("done after {i} units");
}
```

Why the flag and not direct cleanup: the handler runs on its own thread while your code may hold
locks or be mid-write. Setting a flag makes the *worker* do the cleanup at a safe point.

Check the flag at natural boundaries: top of a loop, between records, between files. A tool that
only checks every 10 minutes appears to ignore Ctrl+C.

## More than Ctrl+C

Containers and service managers send **SIGTERM**, not SIGINT: `docker stop`, `systemctl stop`,
Kubernetes eviction. A tool that only handles Ctrl+C gets killed hard in production.

```toml
[dependencies]
signal-hook = "0.4"
```

```rust
#[cfg(unix)]
fn install_term_handler(stop: std::sync::Arc<std::sync::atomic::AtomicBool>) -> std::io::Result<()> {
    use signal_hook::consts::{SIGINT, SIGTERM};
    for sig in [SIGINT, SIGTERM] {
        let stop = std::sync::Arc::clone(&stop);
        signal_hook::flag::register(sig, stop)?;
    }
    Ok(())
}
```

`signal_hook::flag::register` sets an `AtomicBool` when the signal arrives — the same check-every-
loop pattern, with no handler body to get wrong.

On Windows there are no signals; `ctrlc` and `signal-hook` paper over this for Ctrl+C/Ctrl+Break,
but SIGTERM-style shutdown does not exist. Use `#[cfg(unix)]` for anything beyond Ctrl+C.

## Channels instead of flags

When several things must wake up (timers, I/O, signals), select on a channel:

```toml
[dependencies]
crossbeam-channel = "0.5"
```

```rust
use crossbeam_channel::{Receiver, bounded, select, tick};
use std::time::Duration;

fn ctrl_channel() -> Result<Receiver<()>, ctrlc::Error> {
    let (sender, receiver) = bounded(100);
    ctrlc::set_handler(move || {
        let _ = sender.send(());
    })?;
    Ok(receiver)
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let ctrl_c = ctrl_channel()?;
    let ticks = tick(Duration::from_secs(1));
    loop {
        select! {
            recv(ticks) -> _ => println!("working"),
            recv(ctrl_c) -> _ => { eprintln!("goodbye"); break; }
        }
    }
    Ok(())
}
```

## Async runtimes

With tokio, do not install a blocking handler — await the signal:

```rust
async fn run_until_cancelled() {
    tokio::select! {
        _ = tokio::signal::ctrl_c() => {
            eprintln!("interrupted");
        }
        result = do_work() => {
            if let Err(e) = result {
                eprintln!("error: {e}");
            }
        }
    }
}

async fn do_work() -> anyhow::Result<()> {
    Ok(())
}
fn main() {}
```

For library code that must be cancellable, prefer `tokio_util::sync::CancellationToken` (or the
`cancellation` of your runtime) over a bare bool — it wakes `select!` waiters instead of relying
on polling.

If you prefer `signal-hook`'s API over `tokio::signal`, note that async support left the main
crate at 0.2: use `signal-hook-tokio` 0.4 (or `signal-hook-async-std`), not the `into_async()`
method from 0.1-era examples.

## Double Ctrl+C

Users press Ctrl+C, wait a second or two, then press it again. Convention: the second press exits
immediately, no cleanup.

```rust
use std::sync::atomic::{AtomicU8, Ordering};
static PRESSES: AtomicU8 = AtomicU8::new(0);

fn on_sigint() {
    if PRESSES.fetch_add(1, Ordering::SeqCst) >= 1 {
        eprintln!("\nforced exit");
        std::process::exit(130);
    }
    eprintln!("\nfinishing up, press Ctrl+C again to force quit");
}
fn main() { on_sigint(); }
```

## Cleanup that actually runs

`std::process::exit` skips destructors. If cleanup matters, run it explicitly, or return an
`ExitCode` from `main` and let guards drop. A `Drop` guard is the reliable tool:

```rust
struct TempArtifact(std::path::PathBuf);

impl Drop for TempArtifact {
    fn drop(&mut self) {
        let _ = std::fs::remove_file(&self.0);
    }
}
fn main() { let _a = TempArtifact("/tmp/x".into()); }
```

That covers normal returns and panics (with unwinding), and needs no signal handling at all.

## Gotchas

- **Only Ctrl+C handled** → `docker stop` kills you with SIGTERM and the work is lost.
- **Doing I/O inside a signal handler** can deadlock on a lock the interrupted thread holds.
- **Exit code `0` after Ctrl+C** lies to scripts; use `130`.
- **`panic = "abort"`** prevents `Drop` cleanup on panic — relevant for temp files.
- **Unfinished progress bars** leave the line dirty; clear them on the way out.

---

# Configuration

## Precedence, highest to lowest

```
command-line flag  →  environment variable  →  project config  →  user config  →  defaults
```

Pick this order (it is what every tool users already know does), implement it in one place, and
document it in `--help`. Mixed orders are a permanent support burden.

## Where the file lives

Use a crate that knows the platform conventions:

```toml
[dependencies]
etcetera = "0.11"
```

```rust
use etcetera::BaseStrategy;

fn config_path() -> anyhow::Result<std::path::PathBuf> {
    let strategy = etcetera::choose_base_strategy()?; // XDG on Linux, ~/Library/... on macOS,
                                                     // %APPDATA% on Windows
    Ok(strategy.config_dir().join("mytool").join("config.toml"))
}
```

- `etcetera` follows XDG on Unix and the native conventions elsewhere. `directories` 6 does
  something similar with different naming (`ProjectDirs` vs `BaseDirs`). Watch the MSRV:
  `etcetera` 0.11 needs Rust 1.87, which silently raises your `rust-version` floor.
- Do **not** hard-code `~/.mytool`. XDG users will file bugs, and `HOME` is not always set.
- Support a `--config <path>` override, and honour `MYTOOL_CONFIG` for the same. This is what
  tests and CI use.

## Shape: typed, partial, validated

```toml
[dependencies]
serde = { version = "1", features = ["derive"] }
toml = "0.9"
```

```rust
use serde::Deserialize;
use std::path::Path;

#[derive(Debug, Deserialize, Default)]
#[serde(deny_unknown_fields, default)]
struct Config {
    threads: Option<u16>,
    output: Option<String>,
    color: Option<String>,
}

fn load(path: &Path) -> anyhow::Result<Config> {
    let raw = std::fs::read_to_string(path)
        .map_err(|e| anyhow::anyhow!("could not read config `{}`: {e}", path.display()))?;
    toml::from_str(&raw)
        .map_err(|e| anyhow::anyhow!("could not parse config `{}`: {e}", path.display()))
}
fn main() { let _ = load(Path::new("x")); }
```

Design choices that matter:

- **`Option<T>` for everything optional**, with `#[serde(default)]` so missing keys are not
  errors. Absence means "fall through to the next layer".
- **`deny_unknown_fields`** turns `thread = 4` (typo) into an error instead of a silent no-op.
  Worth it for tools users hand-edit.
- **Validate after merge, not after parse**: a value is only invalid in context (port range,
  output format that needs JSON, etc.). Report the *file* and the *key* in the error.
- **Never store secrets** in the config file; read them from env or the OS keyring. If you must
  write one, `chmod 600` and say so.

## Zero-config apps: confy

For tiny tools that only need "remember my settings", `confy` 2.0 handles path, format, and
(default) TOML:

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Default, Serialize, Deserialize)]
struct Preferences {
    name: String,
    comfy: bool,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let cfg: Preferences = confy::load("mytool", None)?;
    println!("{cfg:#?}");
    Ok(())
}
```

You trade control (no custom paths, no layered sources) for a few lines. Fine for utilities;
not for anything with project-level config.

## Layered config: figment / config

When you truly need CLI > env > file > defaults merged automatically, `figment` 0.10 or `config`
0.15 can do it. They are worth it only if you have several layers *and* several file formats;
otherwise the 30-line manual merge above is easier to debug and produces better error messages.

Manual merge, for reference:

```rust
#[derive(Debug, Default)]
struct Settings { threads: u16, output: String }

fn merge(cli: Option<u16>, env: Option<u16>, file: Option<u16>) -> u16 {
    cli.or(env).or(file).unwrap_or(4)
}
fn main() { let _ = merge(None, None, None); }
```

`Option::or` in precedence order is the entire algorithm. Keep it visible.

## Gotchas

- **Wrong directory conventions** — always go through a crate; Linux wants `~/.config`, not
  `~/.mytool`.
- **Silent unknown keys** hide typos; opt into `deny_unknown_fields` for hand-edited files.
- **Validating too early** — numbers that are fine alone (0 threads) are invalid in context;
  validate after merge so the message can cite the file.
- **Mutable global config in tests** — a test that writes the real config dir breaks every other
  test; always allow `--config`/`MYTOOL_CONFIG` overrides.
- **Config reload** — do not promise it unless you implement it; users will expect live reload if
  you mention it.
- **Windows newlines / BOM** — `toml` and `serde_json` tolerate them, but hand-rolled parsers do
  not.
