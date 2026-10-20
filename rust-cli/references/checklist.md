# Review and release checklist

Two uses: run it against your own tool before calling it done, and run it against someone else's
CLI when asked to audit one. Everything is checkable by reading code or running a command — no
opinions required.

---

## 60-second triage

```bash
mytool --help                     # complete? ordered? examples? exit codes?
mytool --version                  # `name semver`, not a panic
mytool 2>&1 >/dev/null | head     # diagnostics on stderr only
mytool --json | jq -c .           # one parseable object per line
mytool | head -1                  # broken pipe: silent, not a panic
echo input | mytool -             # stdin mode, no hang
mytool --nope; echo $?            # usage error → 2
mytool /nonexistent; echo $?      # read failure → nonzero, readable message
time mytool --help >/dev/null     # help must be instant
```

Any of these failing is a defect, not a nitpick.

---

## Interface

- [ ] Every flag, argument, and subcommand is documented in `--help` (including hidden ones).
- [ ] Defaults are visible: `[default: 4]` next to the flag.
- [ ] `--help` shows examples and an exit-code table (`after_help`).
- [ ] `--version` prints `name semver`; it works without a config file or network.
- [ ] Flag names follow the ecosystem: `--json`, `--quiet`, `--verbose`, `--no-color`, `--dry-run`.
- [ ] Short flags exist for the most-used options and don't collide with `-h`/`-V`.
- [ ] Mutually exclusive flags use `conflicts_with` rather than a runtime error.
- [ ] `-` means stdin wherever a file is accepted.
- [ ] Positional arguments that can start with `-` are handled (`--`, or `allow_hyphen_values`).
- [ ] `arg_required_else_help = true` on tools that do nothing useful with no arguments.
- [ ] Env-var fallbacks documented, with `hide_env_values` on anything secret.

## Streams and formatting

- [ ] Data on stdout; logs, warnings, progress, prompts on stderr.
- [ ] `--json` output is unaffected by TTY detection and parses line by line.
- [ ] Progress bars and spinners are on stderr and hidden when not a TTY.
- [ ] Color is auto-detected and honours `NO_COLOR` / `CLICOLOR` / `TERM=dumb`.
- [ ] No ANSI escapes in machine output, ever.
- [ ] Output is buffered (`BufWriter` + `lock`), with an explicit `flush()?` at the end.
- [ ] Alignment/padding only when stdout is a terminal.
- [ ] Filenames with spaces, and if you emit paths line-delimited, a `--print0` option.

## Errors and exit codes

- [ ] Usage errors exit `2` (clap default) and print usage.
- [ ] Runtime failures exit nonzero with `error: <what> <which> <remedy>` on stderr.
- [ ] No `Debug` of an error reaches the user (`Os { code: 2, .. }` is a bug).
- [ ] Messages are lowercase, unpunctuated, and quote identifiers in backticks.
- [ ] Errors are printed exactly once — not by both the function and `main`.
- [ ] Panics are unreachable from user input; no `unwrap()`/`expect()` on parsed or read data.
- [ ] Exit codes are documented and stable; `130` on interrupt, not `0`.
- [ ] broken pipe is treated as success (`ErrorKind::BrokenPipe`), not a panic.

## Robustness

- [ ] `mytool | head -1` exits quietly.
- [ ] Ctrl+C mid-work cleans up (temp files, partial output) and exits `130`.
- [ ] SIGTERM handled for long-running tools (containers, systemd).
- [ ] No blocking read on an interactive stdin when no input was given.
- [ ] Large inputs are streamed, not slurped (`BufReader`, iterators over readers).
- [ ] Invalid UTF-8 in paths or input produces an error, not a panic.
- [ ] Files are written atomically when a failure would leave them corrupt (write to temp +
      rename).
- [ ] Concurrent invocations do not corrupt shared state (lock file, or document exclusion).

## Security

- [ ] Secrets never appear in `--help`, logs, error messages, or `--json`.
- [ ] Config files containing secrets are created `0600`.
- [ ] No `sh -c`/`Command::new("sh")` with interpolated user input; pass argv directly.
- [ ] Archive extraction rejects absolute paths and `..` traversal (zip-slip).
- [ ] Temp files are created with `tempfile` (predictable names enable symlink attacks).
- [ ] `unsafe` blocks have a safety comment and are confined to a small module.
- [ ] Dependencies pass `cargo deny check` (licenses, advisories, duplicate versions).
- [ ] No `env_logger`/`log` line dumps tokens; no `dbg!` left in the tree.

## Performance

- [ ] Startup does no network, no config scan, no allocation of large buffers.
- [ ] `--help` and `--version` are sub-100 ms (clap alone is ~1 ms).
- [ ] Output in a loop goes through one buffered writer.
- [ ] Parsing large files streams rather than building a `Vec<String>` of everything.
- [ ] Release profile set (`lto`, `codegen-units = 1`, `strip`) and measured.

## Portability

- [ ] Paths are `PathBuf`/`Path`, never string-concatenated with `/`.
- [ ] `OsStr`/`OsString` used where non-UTF-8 input is possible.
- [ ] Unix-only APIs behind `#[cfg(unix)]`, with a Windows path or a documented limitation.
- [ ] No hard-coded `/tmp`, `$HOME`, or `/dev/stdin`.
- [ ] Line endings handled (read as text, don't assume `\n` in binary-ish formats).
- [ ] CI runs at least Linux + macOS + Windows, and the MSRV from `rust-version`.

## Tests

- [ ] Unit tests for the core transformation, using `impl Write` capture.
- [ ] Integration tests assert exit code **and** stdout/stderr for each failure mode.
- [ ] Piped-stdin mode has a test (`write_stdin`).
- [ ] `--json` output is validated by parsing every emitted line.
- [ ] `Cli::command().debug_assert()` runs in a test.
- [ ] No tests depend on cwd or the real user config directory.
- [ ] Snapshots normalize timings, temp paths, and PIDs.

## Release readiness

- [ ] `description`, `license`, `repository`, `readme`, `keywords`, `categories` in `Cargo.toml`.
- [ ] README documents: what it does, install (binary → package manager → cargo), three usage
      examples, exit codes.
- [ ] Man page and completions generated from clap and shipped in the artifacts.
- [ ] Release artifacts named `name-version-target`, with `SHA256SUMS`.
- [ ] musl build for Linux portability.
- [ ] Version in the tag matches `Cargo.toml`.
- [ ] One install from the *published* channel verified before announcing.

---

## Anti-patterns and what to do instead

| Anti-pattern | Why it hurts | Fix |
|---|---|---|
| Hand-rolled argv parsing | no `--help`, no `--`, no error messages | `clap` derive |
| `println!` in library code | untestable, uncapturable | `impl Write` parameter |
| `unwrap()` on file reads | panic + exit 101 for a normal error | `?` + `context` |
| `Result<(), Box<dyn Error>>` in `main` | prints `Debug`, exit code always 1 | `anyhow::Result` or explicit `ExitCode` |
| Everything into `main.rs` | nothing can be unit tested | `lib.rs` + thin `main` |
| Slurping stdin with `read_to_string` | memory blowup, no streaming | `BufReader` + iterators |
| Progress bar on stdout | corrupts redirects and pipes | default stderr target (auto-hides); never `ProgressDrawTarget::stdout()` |
| Colors unconditionally | garbage in logs and pipes | `anstream` auto |
| Wrapping everything in a shell script | quoting bugs, injection | call the binary directly / `Command` |
| "No matches" exiting `1` | breaks `set -e` scripts | document it, or exit `0` with a summary record |
| Silent success on partial failure | data loss without a signal | per-item error records + nonzero exit |
| Testing only `--help` layout | brittle, proves nothing | assert flags present; test behaviour |
| `RUST_BACKTRACE` as the only diagnostic | users cannot act on it | contextual errors; `human-panic` for real bugs |

---

## Writing the verdict

When auditing, structure the findings so they can be acted on:

```
VERIFIED / PARTIAL / BLOCKED

Blocking (correctness or data safety)
1. Broken pipe panics — src/main.rs:88 uses println! in the output loop.
   Fix: writeln!(buf_writer, ..)? and map ErrorKind::BrokenPipe to success.

Should fix (contract violations)
2. Logs on stdout — warn!() writes to stdout because the logger is configured with
   Target::Stdout. Redirect to stderr; `--json` consumers are currently broken.

Nice to have
3. No --print0; filenames with newlines are ambiguous.
```

Each finding: what, where (file:line), why it matters, and the concrete fix. Skip style opinions
that no user will ever observe.
