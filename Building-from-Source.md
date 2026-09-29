# Building from Source

Released binaries are the easy path: check the
[Releases page](../releases) first (Windows x86_64/arm64, Linux
x86_64/arm64 plus a static build, macOS arm64). For a platform not
covered, or to build a checkout, building from source is straightforward:
it's a Rust workspace with no exotic system dependencies beyond what's
noted below.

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
engine/target/release/qu repl catalog/demo_hello.qu   # run the file, then keep its variables at the prompt
```

See [Running Qu](Running-Qu) for what each of these does.

## Optional external tools

The default build needs none of these; a feature that wants one says so
in its error message rather than failing silently.

- **LibreOffice** (`soffice`): `docx.to_pdf`, `pptx.to_pdf` and
  `xlsx.to_pdf` hand page layout to it. It is found on `PATH`, in its
  standard install location, or via the `QU_SOFFICE` variable.
- **PDFium**: `pdf.render` loads it at run time (no native build step).
  Point `QU_PDFIUM` at the library, or put it beside the `qu` executable.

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
green there, it should be green locally under the same toolchain. To run
every crate's tests (a few thousand cases), use
`cargo test --release --workspace --no-fail-fast --manifest-path engine/Cargo.toml`;
`--no-fail-fast` keeps one failing test binary from hiding the rest.
