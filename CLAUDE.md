# CLAUDE.md

## Project Overview

**md-cli** is a markdown render and preview tool for the terminal, written in Rust.

## Tech Stack

- **Language:** Rust
- **Package Manager / Build System:** Cargo

## Development

### Build

```sh
cargo build
```

### Run

```sh
cargo run
```

### Test

```sh
cargo test
```

### Lint & Format

```sh
cargo clippy
cargo fmt --check
```

## Project Structure

```
src/         - Source code
tests/       - Integration tests (if any)
Cargo.toml   - Package manifest and dependencies
```

## Conventions

- Follow standard Rust naming conventions (snake_case for functions/variables, CamelCase for types)
- Run `cargo clippy` and `cargo fmt` before committing
- Keep the code free of `clippy` warnings
