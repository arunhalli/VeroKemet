# VeroKeme
Veronic-Linux is an experimental Linux operating system and package-management project starting fresh in Rust. Its core package tool, **`veropkg`**, handles building `.vpkg` archives, safely extracting package files into a target root, tracking installed packages and file ownership, and removing packages cleanly.

## Repository Layout

- `crates/veropkg/` — Rust crate implementing `veropkg` (library + CLI) and tests
- `recipes/sample-pkg/` — Example package manifest (`vero.json`) and `rootfs/` layout
- `docs/` — Architecture notes and design documentation
- `.github/workflows/` — GitHub Actions CI workflows (`rust-ci.yml`)

## Quick Start

### 1. Build and Test `veropkg`

```bash
cd crates/veropkg
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
cargo build --release
