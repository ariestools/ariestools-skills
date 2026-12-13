# Rust Conventions

## Strictness Posture

We are strict, idiomatic, and warning-free. In Rust repositories, `rustc`, `rustfmt`, `clippy`, and `rustdoc` enforce much of what follows. Items are marked:

- *(compile)* — `rustc` rejects it.
- *(format)* — `cargo fmt --all -- --check` rejects it.
- *(lint)* — `cargo clippy --workspace --all-targets -- -D warnings` rejects it.
- *(doc)* — `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps` rejects it.
- Unmarked — a convention or judgment call that no tool checks. These need the most care.

Run the repository's documented CI gates from the workspace root before declaring work complete:

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps
cargo test --workspace
```

In multi-crate workspaces, also verify each publishable crate builds and tests standalone (`cargo test -p <crate>`). When the repository enforces a coverage gate, run `cargo llvm-cov` (excluding test-helper crates from production coverage totals; see [Coverage Strategy](testing.md#coverage-strategy)).

## Edition, MSRV, and Portability

- **Pin `edition` and `rust-version` (MSRV)** in `[workspace.package]` (for example `edition = "2024"`, `rust-version = "1.85"`) and inherit them in member crates via `edition.workspace = true` and `rust-version.workspace = true`.
- **Prefer pure-Rust dependencies** so crates build cleanly across Linux, macOS, and Windows without system C toolchains or OpenSSL headers (for example, `reqwest` with `default-features = false, features = ["rustls-tls", ...]`).
- **Keep crates `unsafe`-free by default.** Only introduce `unsafe` when FFI or a measured performance requirement truly demands it, isolate it in a small private helper, and document every invariant with a `// SAFETY:` comment.

## Error Handling and Panics

- **Return `Result<T, E>` from every fallible public API.** Do not collapse domain errors into `String` or `Box<dyn Error>` in library crates.
- **Define structured error enums with `thiserror::Error`** per crate or subsystem, using `#[from]` for lower-layer error conversions so `?` propagates errors cleanly without losing context.
- **Never call `.unwrap()` in library code.** Use `?` to propagate failures. Use `.expect("brief invariant")` only when the invariant has just been established locally and failure indicates a bug in the crate itself.
- **Never suppress lints globally.** Avoid crate-wide `#![allow(...)]` for Clippy warnings; when an exception is genuinely required, scope `#[allow(clippy::…)]` to the smallest item with a short comment explaining why.

## Types, Ownership, and API Design

- **Accept borrowed or generic inputs at public boundaries** (`&str`, `&[u8]`, `impl Into<String>`, `impl AsRef<[u8]>`) so callers avoid unnecessary allocations; return owned values or clear references tied to `&self`.
- **Use fluent builders or `with_*` methods** for structs with optional configuration rather than long positional parameter lists.
- **Keep types small, cohesive, and strongly typed.** Use newtypes or enums for domain invariants instead of raw primitives or boolean flags.
- **Redact secrets in `Debug` output.** Never `#[derive(Debug)]` on a struct that holds private keys, signing material, or auth tokens. Write a manual `impl std::fmt::Debug` that emits only safe metadata (such as an identifier or address) and ends with `.finish_non_exhaustive()`.
- **Document every public crate, module, type, and function** with `//!` and `///` doc comments and intra-doc links (`` [`TypeName`] ``). Broken intra-doc links and invalid rustdoc fail *(doc)* under `RUSTDOCFLAGS="-D warnings"`.

## Async and Concurrency

- **Enable only the Tokio features a crate needs** (`rt`, `net`, `sync`, `time`, `macros`) — avoid `features = ["full"]` in library crates so downstream binaries stay lean.
- **Never hold a `std::sync::Mutex` or `RwLock` guard across an `.await` point.** Extract the value or drop the guard before awaiting, or use an async-aware primitive when contention crosses await points.
- **Test async code with `#[tokio::test]`** (or the repo's configured async test attribute) against in-memory/loopback servers rather than live external endpoints.

## Workspaces, Modules, and Dependencies

- **Use Cargo workspaces (`resolver = "3"`)** for multi-crate repos. Centralize shared crate metadata in `[workspace.package]` and shared dependency versions in `[workspace.dependencies]`, inheriting them in member manifests with `.workspace = true`.
- **Enforce a strictly one-way workspace dependency DAG.** Lower foundation crates must never depend on higher client/app crates — not even in `[dev-dependencies]`. Keep cross-crate integration and architecture-boundary tests (inspecting `cargo metadata` and source references) in a dedicated non-published test crate.
- **Re-export the public surface cleanly from `src/lib.rs`** so consumers import from predictable module paths without reaching into private submodules.
- **Separate runtime and test dependencies** (`[dependencies]` vs `[dev-dependencies]`). Commit `Cargo.lock` for binaries and workspaces where CI pins reproducible builds; never add unused crates.

## Testing and Naming

- **Unit vs. integration tests**: keep narrow internal tests in `#[cfg(test)] mod tests` only when needed; prefer `tests/*.rs` integration tests to exercise the public API ([Test the Public Interface](testing.md#test-the-public-interface)).
- **Share test helpers cleanly**: place reusable test fixtures or factories in a dedicated test-support crate (referenced under `[dev-dependencies]`) rather than shipping test code in runtime crates.
- **Naming** *(lint)*: `snake_case` for crates (hyphens in `Cargo.toml`, underscores in Rust), modules, functions, methods, and variables; `UpperCamelCase` for structs, enums, traits, and type aliases; `SCREAMING_SNAKE_CASE` for `const` and `static`.
- **Formatting** *(format)*: let `cargo fmt` own layout completely; do not hand-format against rustfmt defaults.
