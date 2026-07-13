# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Steel is an embeddable, extensible Scheme dialect implemented in Rust as a bytecode virtual machine. It is mostly R5RS-compliant (missing `let-syntax`) with R7RS support underway, and adds Racket-style modules (`require`/`provide`), `syntax-rules`/`syntax-case` macros, contracts, and immutable data structures. The repo builds a standalone REPL/CLI (`steel`) plus a set of embeddable library crates.

## Build, test, run

This is a Cargo workspace (`members = [".", "crates/*", "libs/*"]`). The root package is `steel-interpreter`, producing the `steel` binary.

- Build: `cargo build`
- Run the REPL: `cargo run`
- Run a script: `cargo run -- path/to/file.scm`
- Full workspace tests: `cargo test --all`
- Single test: `cargo test --all <test_name>` (e.g. `cargo test -p steel-core <name>`)
- Install everything (interpreter, `forge` package manager, `cargo-steel-lib`, language server, and the `cogs` standard library): `cargo xtask install`
- Regenerate docs in `docs/` from source: `cargo xtask docgen`
- Other xtask subcommands: `cargo xtask cogs` (install just the standard library), `cargo xtask test`, `cargo xtask pgo`.

### STEEL_HOME is required for module resolution

Module `require` resolution and the standard library (`cogs/`) depend on the `STEEL_HOME` environment variable. Steel follows XDG if present, otherwise defaults to `$HOME/.steel`. Many tests and any code using `require` of standard-library modules will fail if `cogs` have not been installed into `STEEL_HOME`. To set up a local tree the way CI does:

```bash
export STEEL_HOME=${PWD}/.steel
cargo install --path crates/cargo-steel-lib --force   # dylib installer, needed by install.scm
cd cogs && cargo run -- install.scm                   # installs the standard library into STEEL_HOME
```

`STEEL_JIT=false` disables the JIT (CI runs the suite both ways).

## The `sync` feature — read before touching core types

`steel-core` compiles in one of two modes controlled by the `sync` cargo feature, and there are ~180 `#[cfg(feature = "sync")]` branches across the codebase:

- **Without `sync`** (single-threaded): reference-counted values use `Rc`/`RefCell` and immutable collections come from `imbl`.
- **With `sync`** (thread-safe): values use `Arc` and collections come from `im`.

`crates/steel-core/src/gc.rs` defines the `Gc<T>`, `Shared<T>`, `SharedMut<T>` abstractions that switch on this feature — always use those aliases rather than `Rc`/`Arc` directly so code compiles in both modes. The root `Cargo.toml` workspace dependency enables `sync` by default; CI additionally runs a non-sync job that strips it (`sed -i 's/"stacker", "sync"/"stacker"/'`). When adding core code, make sure it builds under **both** feature configurations.

## Architecture

The pipeline lives in `crates/steel-core/src`. Source text flows: **parse → expand/compile to bytecode → execute on the VM**.

- `parser/` (and the standalone `crates/steel-parser`) — reader/lexer producing the AST (`ExprKind`).
- `compiler/` — the compilation pipeline: `modules.rs` (module/`require` resolution, uses `STEEL_HOME`), `passes/` (AST transformation passes, macro expansion, constant folding), `code_gen.rs` and `program.rs` (bytecode emission). Macros (`syntax-rules`/`syntax-case`) are expanded here.
- `steel_vm/` — the runtime. `engine.rs` is the primary embedding entry point (`Engine`), `vm.rs`/`vm/` is the bytecode interpreter loop, `register_fn.rs` binds native Rust functions into the VM, `builtin.rs` assembles builtin modules, `ffi.rs`/`dylib.rs` handle dynamic-library extensions, `contract_checker.rs` implements higher-order contracts.
- `primitives/` — native builtin functions grouped by domain (`lists.rs`, `strings.rs`, `numbers.rs`, `hashmaps.rs`, `fs.rs`, `http.rs`, `tcp.rs`, `process.rs`, etc.).
- `rvals.rs`/`rvals/` and `values/` — `SteelVal`, the core runtime value type, and its supporting value representations.
- `scheme/` — **the standard library that is embedded into the binary at compile time** via `include_str!`. `.scm`/`.rkt` files here (`stdlib.scm`, `kernel.scm`, `print.scm`, and `scheme/modules/*.scm`) are bootstrap Scheme code loaded when an `Engine` starts. Editing language behavior often means editing Scheme here, not Rust.
- `jit2/` — experimental Cranelift-based JIT (feature-gated `jit2`/`jit`).

### Standard library: two locations

Do not confuse the two bodies of Scheme:

1. `crates/steel-core/src/scheme/**` — compiled *into* the interpreter binary (bootstrap/kernel + core modules).
2. `cogs/` — the installable standard library, copied into `STEEL_HOME` by `install.scm`. This is where most user-facing library modules live (`lists/`, `collections/`, `fs/`, `threads/`, `srfi/`, etc.), plus the test suites (`r5rs.scm`, `r7rs.scm`, `tests/`, `test-runner.scm`).

### Testing model

- Rust unit/integration tests run under `cargo test --all`. Scheme-level success/failure snapshots live in `crates/steel-core/src/tests/{success,failure}/` and are pulled in with `include_str!`.
- Language conformance and library behavior are also tested by Scheme scripts in `cogs/` (e.g. `cogs/r5rs.scm`, `cogs/r7rs.scm`, `cogs/tests/`), run via the `cogs/test-runner.scm` harness after installation.
- `steel test <path>` (CLI subcommand) runs the tests for a Steel module.

## Workspace crates

- `steel-core` — the compiler + VM (everything above).
- `steel-parser` — standalone parser.
- `steel-derive` — proc-macro helpers for registering Rust functions/structs into Steel.
- `steel-repl` — REPL frontend used by the `steel` binary.
- `steel-doc` — documentation generation (drives `cargo xtask docgen`).
- `steel-language-server` — LSP implementation (`tower-lsp` + `tokio`) providing diagnostics, contract checking, and configuration for editors; entry in `main.rs`, logic in `backend.rs`/`diagnostics.rs`. Installed by `cargo xtask install`. Built against `steel-core` with the `sync` feature.
- `steel-gen` — code generation used within the build.
- `steel-rc` — biased reference counting implementation (the `biased` feature).
- `quickscope` — vendored fork used for scope resolution.
- `forge` — the Steel package manager (`cargo install --path crates/forge`).
- `cargo-steel-lib` — Cargo plugin that builds a Steel-compatible dylib from a Rust crate (needed for FFI/native modules and by `install.scm`).
- `xtask` — task runner (`cargo xtask <cmd>`).

## CLI subcommands

`steel` (root binary) dispatches via clap: no subcommand launches the REPL or runs a passed file; `bytecode`/`b`, `ast`/`a` (debug output), `interactive`/`r`, `test`/`t`, `doc`/`d`, `compile`/`c`, `dylib`/`dl`, `completions`.

## Conventions

- Work in a feature branch, not `master`. Keep patches focused and include tests. For large changes, open an issue first (see `CONTRIBUTING.md`).
- No strict commit-message convention; keep the first line concise and descriptive.
- Formatting is governed by `rustfmt.toml`.
