# Building from Source

Released binaries (Windows/Linux/macOS, x86_64/arm64) are the easy path
once they exist for a given tag — check the
[Releases page](../releases) first. Until then, or for a platform not
covered, building from source is straightforward: it's a Rust workspace
with no exotic system dependencies beyond what's noted below.

## Requirements

- A recent stable Rust toolchain (`rustup` is the easiest way to get
  one: <https://rustup.rs>)
- On Linux: `libudev-dev` and `pkg-config` (needed by the `serialport`
  dependency for real serial-port I/O)

## Build the engine

```sh
cargo build --release --manifest-path engine/Cargo.toml
```

The binary lands at `engine/target/release/qu` (`.exe` on Windows).
`engine/Cargo.lock` is committed, so `--locked` works if you want a
byte-identical dependency set to what CI builds against:

```sh
cargo build --release --locked --manifest-path engine/Cargo.toml
```

## Run something

```sh
engine/target/release/qu run catalog/demo_hello.qu
engine/target/release/qu repl
```

## Build Qu Studio (the desktop IDE)

Requires Node.js in addition to Rust — Qu Studio is a Tauri app (Rust
backend, React/TypeScript frontend) that bundles its own copy of the
engine binary.

```sh
cd qu-studio-tauri
npm install
npm run tauri build
```

Rebuild Qu Studio after any engine change — it bundles its own `qu`
binary and won't pick up a fresh engine build automatically.

## Running the test suite

```sh
cargo test --release --manifest-path engine/Cargo.toml -p qu-interp --lib
cargo test --release --manifest-path engine/Cargo.toml -p qu-core --lib
```

This is what `.github/workflows/ci.yml` runs on every push — if it's
green there, it should be green locally under the same toolchain.
