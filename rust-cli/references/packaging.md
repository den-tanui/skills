# Packaging and distribution

Shipping is three separate problems: **documentation** (`--help`, man page, completions),
**artifacts** (binaries for every platform), and **channels** (how the user installs). Do them in
that order — a great installer of an undocumented tool helps nobody.

---

## 1. Documentation

### `--help` is the manual

Cover, in this order:

1. one-line purpose (`about`),
2. usage line (clap generates it),
3. arguments and options with their defaults,
4. examples (`after_help`),
5. exit codes (`after_help`).

Users read `--help` far more than any README. Two rules: it must be **fast** (never touch the
network or a config file to print help) and **complete** (every flag documented, including hidden
ones you rely on in tests).

`--version` must print `mytool 1.2.3` — program name, space, semver — because scripts parse it.
Add the commit only after the version, e.g. `1.2.3 (a1b2c3d 2026-04-01)`, never before it.

### Man pages

`clap_mangen` renders a roff man page from the same clap definition — no duplication, and it
cannot drift.

```toml
[build-dependencies]
clap = { version = "4.6", features = ["derive"] }
clap_mangen = "0.3"
```

```rust
// build.rs
use clap::CommandFactory;

#[path = "src/cli.rs"]
mod cli;

fn main() -> std::io::Result<()> {
    let out_dir = std::path::PathBuf::from(
        std::env::var_os("OUT_DIR").expect("OUT_DIR is always set by cargo"),
    );
    let cmd = cli::Cli::command();
    let man = clap_mangen::Man::new(cmd);
    let mut buffer: Vec<u8> = Vec::new();
    man.render(&mut buffer)?;
    std::fs::write(out_dir.join("mytool.1"), buffer)?;
    Ok(())
}
```

`#[path]` works only if `src/cli.rs` depends on nothing else in the crate — keep the clap types
self-contained, which is good design anyway. Package managers pick up the `.1` file; for manual
installs, `man ./mytool.1`.

A runtime alternative avoids `build.rs` entirely: a hidden `--man` flag that renders to stdout,
which CI pipes into the release artifact.

### Shell completions

`clap_complete` generates completions for bash, zsh, fish, PowerShell, and elvish from the same
definition.

```toml
[dependencies]
clap_complete = "4.6"
```

```rust
use clap::{CommandFactory, Parser};

/// Render completions to stdout for the *current* clap definition.
#[derive(Parser)]
#[command(name = "mytool")]
struct Cli {
    /// Print a completion script for this shell and exit
    #[arg(long, value_enum)]
    completions: Option<clap_complete::Shell>,
}

fn main() -> std::io::Result<()> {
    let cli = Cli::parse();
    if let Some(shell) = cli.completions {
        let mut cmd = Cli::command();
        clap_complete::generate(shell, &mut cmd, "mytool", &mut std::io::stdout());
    }
    Ok(())
}
```

Expose it as a documented subcommand (`mytool completions bash`) rather than only at build time —
users on Homebrew/npm installs otherwise never get the file in the right place. Print to stdout,
never to a hard-coded path, and let the user redirect:

```bash
mytool completions bash > /etc/bash_completion.d/mytool
mytool completions zsh  > ~/.zfunc/_mytool
mytool completions fish > ~/.config/fish/completions/mytool.fish
```

Include `clap_complete_nushell` if you care about nushell; `Shell` covers the rest.

---

## 2. Artifacts

### Release profile

```toml
[profile.release]
lto = true
codegen-units = 1
strip = true
opt-level = 3
panic = "abort"     # drop if using human-panic or catch_unwind
```

Expect roughly 30–50% smaller binaries than the default profile, at the cost of build time. If
startup latency matters, `opt-level = "s"` sometimes wins over `3` by improving I-cache behaviour —
measure before believing.

Add a `dist`-friendly `[profile.dist]` only if your tooling expects it; otherwise the release
profile is enough.

### Cross-platform builds

`cargo build --release` produces a binary for *your* machine only. For real distribution you need:

| Target | Why |
|---|---|
| `x86_64-unknown-linux-gnu` | mainstream Linux |
| `aarch64-unknown-linux-gnu` | ARM servers, Raspberry Pi |
| `x86_64-unknown-linux-musl` | static binary — runs on any Linux, incl. Alpine |
| `aarch64-apple-darwin` | Apple Silicon |
| `x86_64-apple-darwin` | Intel Macs (optional now) |
| `x86_64-pc-windows-msvc` | Windows |

- **musl** is the single biggest portability win for Linux: no glibc version coupling. Test that
  your dependencies are musl-compatible (most are; anything binding OpenSSL may not be).
- Build the macOS targets on macOS runners (Apple licence/cross-linking realities).
- `cross` runs `cargo` inside a container to reach foreign targets from a Linux host; useful for
  exotic targets, unnecessary if you use a GitHub Actions matrix.

### Checksums and metadata

Publish alongside the archives:

- `SHA256SUMS` (or one `.sha256` per artifact) — every installer verifies it,
- license files, README,
- man page and completions in the archive,
- optionally `cargo auditable` metadata, which embeds dependency versions in the binary so
  vulnerability scanners can read them without source.

Artefact naming: `mytool-<version>-<target>.tar.gz` (`.zip` on Windows). Consistent names let
installers, `cargo-binstall`, and Homebrew formulas find the right file mechanically.

---

## 3. Channels

Recommend all three layers, in this order, as the book does:

| Channel | Who it serves | Cost |
|---|---|---|
| `cargo install mytool` | Rust users | near zero — just `cargo publish` |
| Prebuilt binaries (GitHub Releases) | everyone else | one CI workflow |
| System package managers (brew, AUR, deb, scoop) | people who never install tarballs | ongoing maintenance |

### crates.io

```toml
[package]
name = "mytool"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
description = "One line, no trailing period"
license = "MIT OR Apache-2.0"
repository = "https://github.com/you/mytool"
homepage = "https://github.com/you/mytool"
readme = "README.md"
keywords = ["cli", "search"]        # max 5
categories = ["command-line-utilities"]
```

```bash
cargo login                      # once per machine
cargo publish --dry-run          # reveals missing metadata/README/license
cargo package --list             # what actually goes into the crate
cargo publish
```

`cargo install mytool` then compiles from source on the user's machine: fine for Rust developers,
bad for everyone else (needs a toolchain, takes minutes). Always pair it with binaries.

### GitHub Releases without hand-rolling CI

`cargo-dist` (crate name; 0.32) installs a binary called **`dist`** — `cargo dist` still works as
an alias. It generates the whole release pipeline: matrix build, archives, checksums, GitHub
Release, and installers.

```bash
cargo install cargo-dist --locked   # Arch: pacman -S cargo-dist
dist init                           # interactive: choose targets + installers
git add . && git commit -m "chore: set up dist"
git tag v0.1.0 && git push --tags
```

What it gives you:

- `.github/workflows/release.yml` — plan → build → host → publish → announce on tag push,
- archives named per target, with `SHA256SUMS` and build attestations,
- installers: shell (`curl … | sh`), PowerShell, npm, Homebrew formula, Windows MSI,
- `cargo-binstall` metadata so `cargo binstall mytool` downloads instead of compiling,
- `dist plan` / `dist build` to preview artifacts locally before tagging.

It writes its configuration into the Cargo manifest or a `dist-workspace.toml` depending on the
version — read what `init` created rather than hand-editing from memory, and commit the generated
workflow.

If you prefer hand-written CI, the minimum is: a matrix job per target, `cargo build --release
--locked`, archive with the target triple in the name, upload artifacts, then a job that creates
the release and attaches checksums. Keep `--locked` everywhere so CI builds the dependency set you
tested.

### System package managers

- **Homebrew**: a tap repo with a formula, or the formula `dist` generates. Point it at the
  release tarball and checksum.
- **Arch (AUR)**: `cargo-aur` generates a `PKGBUILD`; users `yay -S mytool-bin`.
- **Debian/Ubuntu**: `cargo-deb` builds a `.deb` (`cargo deb`), including man page and
  completions.
- **Windows**: `scoop`/`winget` manifests; `dist` can emit an MSI.
- **macOS notarization**: unsigned binaries trigger Gatekeeper warnings. If you distribute a
  `.app` or a signed binary, budget for codesigning and notarization; a plain CLI tarball is
  usually acceptable with a README note.

Do not try to support every channel on day one. `cargo install` + release binaries covers 90% of
users; add brew when someone asks; add distro packages when your users are on those distros.

### README: the install section

Order it by audience, exactly like ripgrep:

1. **Prebuilt binary** — one copy-pasteable command (`curl ... | sh`, `brew install ...`).
2. **Package managers** — brew, AUR, scoop, `cargo binstall`.
3. **From source** — `cargo install mytool` (note that Rust is required).
4. **Completions** — the three redirect commands above.

Then usage examples with real output, then the exit-code table. A reader should be able to go
from zero to a working command without reading your source.

---

## Versioning and compatibility

- **Semver**, and mean it: CLI flags, output fields, and exit codes are the public API.
- Breaking a flag: add the new one, keep the old as a hidden alias for one minor version, warn on
  stderr. Then remove it in a major.
- **MSRV**: `rust-version` in `Cargo.toml`, a CI job that builds with it, and a policy line in the
  README ("MSRV 1.85; bumped in minor releases only"). Without the CI job the number rots.
- `CHANGELOG.md` grouped by Keep-a-Changelog sections; link the release notes from the tag.

---

## Pre-release checklist

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo build --release --locked
cargo publish --dry-run
dist plan                  # if using dist/cargo-dist
./target/release/mytool --help | head -40
./target/release/mytool --version
./target/release/mytool < /dev/null        # must not hang
./target/release/mytool --json | jq -c .   # one object per line
./target/release/mytool | head -1          # no broken-pipe panic
MANPATH=target/release/man man mytool      # if shipping a man page
```

Then: tag, push, watch CI, verify the release artifacts exist for every promised target, and
install from the *published* channel once (not from your local build) before announcing.

---

## Gotchas

- **`cargo install` is not a distribution strategy** for non-Rust users; it compiles from source.
- **glibc coupling**: a binary built on Ubuntu 24.04 may refuse to start on older systems. Use
  musl or an old base image.
- **Forgetting `--locked`** in CI means a dependency released overnight can break a release build.
- **macOS binaries built on Linux** do not work; use macOS runners.
- **`strip = true` in dev** makes backtraces useless — it belongs in the release profile only.
- **Man pages and completions drift** when hand-written; always generate them from clap.
- **Version in `--version` and in the tag** diverging is a classic release-day bug — tag from the
  manifest version, and let CI assert they match.
- **No `SHA256SUMS`** means no installer can verify what it downloaded.
