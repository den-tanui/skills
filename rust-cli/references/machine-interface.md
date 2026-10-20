# Communicating with machines

> Expect the output of every program to become the input to another, as yet unknown, program.

A CLI that only serves a human is half a tool. The machine half is: a stable data format, a way to
consume streamed input, and no surprises on stdout.

---

## Decide who is reading

```rust
use std::io::IsTerminal;

fn human_is_reading() -> bool {
    std::io::stdout().is_terminal()
}

fn main() {
    println!("human reader: {}", human_is_reading());
}
```

Two designs work:

1. **TTY-adaptive** (like `ls`): same command, decorate for humans, plain when piped.
   Good for tabular output. Bad for data that scripts must parse structurally.
2. **Explicit flag** (like `rg --json`, `docker --format`): human output by default, a documented
   machine format behind a flag. Preferred when the data is rich or likely to evolve.

Do both where it matters: plain (uncoloured, unaligned) when piped, `--json` when the consumer
needs structure. Never make `--json` depend on TTY detection — a script may run inside a
terminal-less environment and still expect JSON *because it asked*.

---

## Line-delimited JSON

One JSON object per line (JSONL / NDJSON) is the right default for streaming CLIs:

- a consumer can process each record as it arrives, no buffering the whole result;
- it is trivially `println!`-able and `jq -c`-able;
- appending new record types does not break old consumers;
- errors can be reported per-record instead of killing the stream.

Precedent: `rg --json` emits `begin`, `match`, `end`, `summary` records; VS Code's search is
built on it.

### Typed events beat `json!`

`serde_json::json!` is fine for a five-line script. For a shipped CLI, define the schema as types
so it is reviewable, testable, and impossible to typo:

```rust
use serde::Serialize;
use std::io::Write;

#[derive(Debug, Serialize)]
#[serde(tag = "type", rename_all = "snake_case")]
enum Event<'a> {
    Begin { path: &'a str },
    Match { path: &'a str, line: usize, text: &'a str },
    Summary { matches: usize, files: usize },
}

fn emit(out: &mut impl Write, event: &Event<'_>) -> std::io::Result<()> {
    serde_json::to_writer(&mut *out, event)?; // no trailing newline
    writeln!(out)                              // exactly one
}

fn main() -> std::io::Result<()> {
    let stdout = std::io::stdout();
    let mut out = std::io::BufWriter::new(stdout.lock());
    emit(&mut out, &Event::Begin { path: "src/main.rs" })?;
    emit(&mut out, &Event::Match { path: "src/main.rs", line: 3, text: "fn main() {}" })?;
    emit(&mut out, &Event::Summary { matches: 1, files: 1 })?;
    out.flush()
}
```

Output:

```json
{"type":"begin","path":"src/main.rs"}
{"type":"match","path":"src/main.rs","line":3,"text":"fn main() {}"}
{"type":"summary","matches":1,"files":1}
```

Why this shape:

- **`type` discriminator first** — consumers dispatch on it before deserializing the payload.
- **`rename_all = "snake_case"`** — JSON on the wire uses one naming convention, regardless of
  Rust style.
- **Borrowed `&str` fields** — no allocation per record; you are streaming.
- **A terminal `summary` record** — gives consumers totals without a second pass.
- **`to_writer` + `writeln!`** — exactly one object per line, no pretty-printing. `to_writer_pretty`
  breaks JSONL parsers; if you want pretty output, gate it behind `--json=pretty` and document
  that it is not line-delimited.

### Schema rules

Treat the JSON schema as a public API:

| Change | Compatibility |
|---|---|
| Add a field | compatible — consumers ignore unknown fields |
| Add a new `type` value | compatible if consumers must tolerate unknown types |
| Rename a field | breaking — add the new field, deprecate the old, remove in a major version |
| Change a type (`"3"` → `3`) | breaking |
| Change ordering guarantees | breaking — document ordering or don't promise it |

Also decide and document:

- **Units**: bytes as integers, durations in milliseconds (or an ISO-8601 string), timestamps
  RFC 3339 with timezone.
- **Paths**: as the user gave them, or absolute? Pick one; document it. Never silently normalize.
- **Encoding**: UTF-8, always. Invalid UTF-8 in filenames must be handled — either lossy with a
  separate raw field, or refuse with a clear error.
- **Determinism**: sort or preserve input order consistently; a consumer diffing two runs will
  notice.

---

## Streaming input

Support three input sources uniformly: a file argument, multiple files, and stdin.

```rust
use std::io::{self, BufRead, BufReader};

fn process<R: BufRead>(reader: R) -> io::Result<usize> {
    let mut n = 0;
    for line in reader.lines() {
        let line = line?;
        if !line.trim().is_empty() {
            n += 1;
        }
    }
    Ok(n)
}

fn main() -> io::Result<()> {
    // Real tools branch on `-` vs a path; this shows the stdin side.
    let count = process(BufReader::new(io::stdin().lock()))?;
    eprintln!("{count} non-empty lines");
    Ok(())
}
```

- **`-` means stdin.** It is the convention every Unix tool follows; use
  `PathBuf::from("-")` as the sentinel, not `"/dev/stdin"` (which does not exist on Windows).
- **Stream, don't slurp.** `read_to_string` on stdin defeats streaming and can exhaust memory on
  a large pipe. `BufReader::lines()` (or `serde_json::Deserializer::from_reader(...).into_iter()`)
  keeps memory flat.
- **Guard against an interactive stdin.** If `stdin().is_terminal()`, the user forgot the
  argument; print help and exit `2` instead of waiting forever.
- **Handle invalid UTF-8 deliberately**: `lines()` errors on it. For byte-oriented tools use
  `read_until(b'\n', &mut buf)` and lossy-convert only for display.

Reading JSONL from stdin, tolerantly:

```rust
fn read_events<R: std::io::BufRead>(reader: R) -> anyhow::Result<Vec<serde_json::Value>> {
    let mut out = Vec::new();
    for (i, line) in reader.lines().enumerate() {
        let line = line?;
        if line.trim().is_empty() {
            continue;
        }
        let value: serde_json::Value = serde_json::from_str(&line)
            .map_err(|e| anyhow::anyhow!("invalid JSON on line {}: {e}", i + 1))?;
        out.push(value);
    }
    Ok(out)
}

fn main() -> anyhow::Result<()> {
    let _ = read_events(std::io::stdin().lock())?;
    Ok(())
}
```

The line number in the error is the difference between a usable tool and a guessing game.

---

## Tabular and plain output

For simple, fixed-shape data, TSV is legitimate — one record per line, tab-separated, no header
noise when piped:

```
src/main.rs	37	default
src/lib.rs	6	default
```

Rules:

- Tabs, never spaces (spaces break on values containing spaces; tabs mostly don't).
- Escape or refuse tabs/newlines inside values — silently corrupting a field is worse than
  failing.
- Offer `-0`/`--print0` with NUL separators when the fields can contain newlines (filenames!).
  `find -print0`/`xargs -0` are the interoperable pair.
- Columns aligned with padding are a *human* affordance: skip padding when stdout is not a TTY.

For filenames specifically, if you emit one path per line, you have a bug for any path containing
`\n`. Document it and provide `--print0`, exactly as `rg`, `find`, and `git ls-files` do.

---

## Exit codes for machine consumers

Machine consumers read the exit status as much as the output.

- `0` — success, data on stdout (possibly empty).
- `1` — the operation failed.
- `2` — you called it wrong (clap's default).
- **"No matches" is not an error** in most designs. `grep` exits `1` for it because its contract
  predates everything; if you copy that behaviour, document it loudly, because `set -e` scripts
  will abort. A `summary` record with `"matches": 0` is friendlier.
- Partial success must be visible: either a non-zero exit code, an error record per failed item,
  or both. Do not print `done` after skipping half the input.

`--json` consumers still need human errors on stderr, and preferably a structured error record:

```
{"type":"error","code":"ENOINPUT","message":"could not read `conf/app.toml`","path":"conf/app.toml"}
```

Document that stdout remains parseable even when the run fails — no half-written object.

---

## Flags that complete the picture

| Flag | Purpose |
|---|---|
| `--json` | machine-readable records on stdout |
| `--quiet` / `-q` | suppress diagnostics (conflicts with `--json`, usually) |
| `--no-color` | explicit opt-out (plus `NO_COLOR` support) |
| `--plain` | no alignment, no unicode, no headers — stable for scripts |
| `--print0` | NUL-delimited records |
| `--dry-run` | report intended actions in the same format |
| `--` (separator) | everything after is a value, not a flag |

`#[arg(long, conflicts_with = "json")] quiet: bool` prevents the contradictory combination
instead of making it silently ambiguous.

---

## Gotchas

- **Pretty-printed JSON breaks JSONL.** One object per line, always.
- **Log lines on stdout** make the stream unparseable — route all diagnostics to stderr, including
  warnings emitted from libraries (configure the logger, not just your own `println!`).
- **Buffering hides progress**: a consumer piping JSONL expects incremental output. `BufWriter`
  batches; flush per record if the stream is meant to be live.
- **Non-UTF-8 filenames** panic `lines()`-based readers; use byte-oriented reads for file paths.
- **Line numbers are 1-based** in output (0-based internally). State it; pick one and never mix.
- **Shell-quoting is the consumer's job** — don't pre-quote paths in machine output.
- **`--json` plus `--quiet`** should be an error, not a precedence puzzle.
