---
name: xy-development
description: "Core development standards for TypeScript, Rust, Go, C#/.NET, C/C++, Python, Kotlin, and Swift, plus Git workflow, safe branch/worktree/stash hygiene, deployment conventions, testing principles, behavior-preserving refactors, repository workflow, and the Definition of Done. Use when writing, reviewing, or refactoring code in any of those languages; writing tests; auditing or reorganizing a workspace's package graph; running build, lint, test, or dev commands; adding or upgrading dependencies; committing, branching, merging, releasing, or deploying; writing PRD acceptance criteria; or before declaring any task complete."
metadata:
  # x-release-please-start-version
  version: "0.1.17"
  # x-release-please-end
---

# Development Standards

**Authority.** This skill is maintained only in [`ariestools/ariestools-skills`](https://github.com/ariestools/ariestools-skills). Copies under `XYOracleNetwork/xyo-skills` are redirect stubs — edit here, never there.

**Skill identity.** When you present a plan, an acknowledgement, or a completion summary, state which skills informed it as `xy-development v<version>`, and list each other active skill from this pack the same way. Read the version from this file's `metadata.version`, never from an example.

This skill defines foundational development practices. Where a repository's own `AGENTS.md` or `CLAUDE.md` says otherwise, the repository wins. Load the sub-topic that matches your current task:

**Architecture decisions.** Before a change introduces distributed worker responsibilities, recovery rules, or new coordination authority, consult [ariestools-architecture](../ariestools-architecture/SKILL.md) when available. Prefer protocol-defined autonomous, replaceable workers with durable evidence and safe concurrent effects; justify coordination by its invariant or resource constraint. Preserve the accepted architecture during routine maintenance. The [workflow](workflow.md#architecture-decisions) describes this scoped review, including when the architecture skill is absent.

## Table of Contents

### Language Conventions

Load only the language file(s) that match the repository you are working in.

#### [TypeScript Conventions](typescript.md)
Read when writing, reviewing, or refactoring TypeScript code, or organizing imports. Covers strictness markers and code-shape limits; the `any` policy; return types; interface vs type; readonly usage; erasable-syntax rules (no enums, parameter properties, or namespaces); ESM-only modules with explicit import extensions; root-barrel imports and import style; conditions, nullish values, and promises; and naming, export, and file conventions.

#### [Rust Conventions](rust.md)
Read when writing, reviewing, or refactoring Rust code. Covers Edition 2024 and MSRV pinning; `rustfmt`, `clippy -D warnings`, `rustdoc -D warnings`, and `cargo-llvm-cov` gates; pure-Rust portability and `unsafe` restraint; `thiserror` error enums and no `.unwrap()` in libraries; `Debug` secret redaction; minimal Tokio features and lock safety across `.await`; Cargo workspaces (`resolver = "3"`) and one-way crate DAGs.

#### [Go Conventions](go.md)
Read when writing, reviewing, or refactoring Go code. Covers pure-Go (zero-CGO) portability; `gofmt`, `go vet`, `-race`, and standalone `GOWORK=off` gates; `%w` error wrapping with `errors.Is`/`errors.As`; small interfaces, functional options, `context.Context` first arguments, defensive slice copies, and `<redacted>` `String()` formatting; multi-module `go.work` DAGs; and `*_test.go` / `t.Helper()` conventions.

#### [C# and .NET Conventions](dotnet.md)
Read when writing, reviewing, or refactoring C#/.NET code. Covers centralized `Directory.Build.props` strictness (`Nullable`, `TreatWarningsAsErrors`, `Deterministic`, `GenerateDocumentationFile`); pure managed multi-targeted libraries; `sealed` classes, file-scoped namespaces, defensive copies, and `System.Text.Json`; `Async` + `CancellationToken` + `ConfigureAwait(false)` and `HttpClient` reuse; xUnit testing; and NuGet packaging.

#### [C and C++ Conventions](c-cpp.md)
Read when writing, reviewing, or refactoring C or C++ code. Covers C11 and C++20 standards, `-Wall -Wextra -Wpedantic` / `/W4 /utf-8`, and CMake/CTest/install/coverage gates; C11 ABI hygiene (`#ifndef`, `extern "C"`, fixed-width types, status enums, pointer/length checks, explicit ownership, isolated platform shims); C++20 RAII, `enum class`, `noexcept`, and exception boundaries; and target-based modern CMake with one-way include DAGs.

#### [Python Conventions](python.md)
Read when writing, reviewing, or refactoring Python code. Covers Python 3.11+ with `pyproject.toml`, Ruff lint/format, `mypy --strict`, `pytest`/`pytest-asyncio`/`pytest-cov`, and `hatchling` `src/` layout; `from __future__ import annotations`, `py.typed`, modern union/collection syntax, and scoped `# type: ignore[code]` rules; `@dataclass`, `Protocol`, `StrEnum`, `field(repr=False)` secret redaction; virtual environments; and async/sync HTTP lifecycles.

#### [Kotlin Conventions](kotlin.md)
Read when writing, reviewing, or refactoring Kotlin (JVM or Android) code. Covers Gradle Kotlin DSL with `./gradlew` and `gradle/libs.versions.toml`; KSP over KAPT; `api` vs `implementation` and splitting optional permission-bearing modules; null safety (avoiding `!!`), `val`/immutable collections, `data`/`sealed`/`@JvmInline value` classes; coroutines (never swallowing `CancellationException`); and JUnit 5 JVM vs instrumentation test separation.

#### [Swift Conventions](swift.md)
Read when writing, reviewing, or refactoring Swift code. Covers SwiftPM (`Package.swift`), `swift build`/`swift test`, `.swift-format`, and `.swiftlint.yml`; splitting privacy-sensitive products; `struct`/`enum` value semantics, `final` classes, avoiding `!`/`as!`/`try!`, and typed `Error` enums; `async throws`, `@available`, `actor`/`NSLock`, and Swift 6 concurrency readiness; Keychain/secret safety; and XCTest / Swift Testing isolation.

### Core Practices and Workflow

#### [Git Workflow](git.md)
Read when committing, branching, pushing, merging or opening PRs, undoing a change, resolving a rejected push, or cutting a release. Covers conventional commits and PR titles, atomic commits, commit identity and repository hygiene (including `.gitattributes` LF rules), the history-rewrite policy (shared branches stay append-only; an unpushed topic branch changes only when the user asks), working in the checkout you were given, branching-model detection from `AGENTS.md` or `origin/develop`, merge methods, and releases.

#### [Repository Hygiene](repository-hygiene.md)
Read when auditing or cleaning up branches, worktrees or stashes. Covers live merge/PR/deployment evidence, useful-work preservation, independently verified recovery bundles, guarded removal and recovery. At natural task boundaries, consider an occasional evidence-based audit suggestion; this never grants deletion authority. The optional helper has read-only audit and verified-backup modes only.

#### [Deployment Conventions](deployment.md)
Read when creating, changing, simplifying, or migrating deployment workflows or provider branch mappings. Covers `<environment>[-<component>]-<target>[-<build-mode>]` names, native Vercel versus CI prebuilt/image delivery, one automatic build/deploy path, explicit approval for naming exceptions, other routes' scope, and compatibility across independently deployed components.

#### [Testing Principles](testing.md)
Read when writing tests, discussing test strategy, or evaluating coverage. Covers framework-agnostic principles: behavior-focused names, arrange/act/assert, one concept per test, testing the public interface, independent and deterministic tests, minimal mocking that still leaves the real wiring tested, and coverage strategy (recommended 95% line target with 100% as an anti-goal, plus binding repository CI gates). Language-specific runners and layouts live in each language file above and in [xy-toolchain testing](../xy-toolchain/testing.md) for JS/TS.

#### [Development Workflow](workflow.md)
Read before running any build, lint, test, or dev command; before adding or upgrading dependencies; when writing a PRD.md's acceptance criteria; and before declaring any task complete. Covers multi-ecosystem toolchain discovery (repo instructions, manifests, scripts, and CI before ad-hoc one-offs), dependency rules, credential safety, the layered Definition of Done (including scoped `xy build` and `xy test` in `@ariestools/toolchain` repos, plus browser verification for apps), and writing project-specific acceptance criteria.

#### [Behavior-Preserving Refactors](refactoring.md)
Read when moving code between files or packages, splitting or merging packages, breaking dependency cycles, or auditing a workspace's package graph for cohesion and coupling. Covers the no-behavior-change invariant; a baseline run before the first change; cohesion and coupling findings, their default severities, and the owner-approval step; the steps of a cross-package move across supported ecosystems; breaking changes for published packages; and the per-move verification rule.

## Related skills

These are navigation links, not dependencies of this skill; each installs separately.

- **[ariestools-architecture](../ariestools-architecture/SKILL.md)** — the shared design preference and review criteria for autonomy, authority, concurrency, and recovery. Consult at architectural decisions; ordinary implementation within an accepted design does not reopen it.
- **[xy-toolchain](../xy-toolchain/SKILL.md)** — the `xy` CLI, build/lint/test commands, and the tooling these principles run on in `@ariestools/toolchain` TypeScript/JavaScript repositories. Install: `npx skills add ariestools/ariestools-skills --skill xy-toolchain`.
- **[ariestools-sdk](../ariestools-sdk/SKILL.md)** — which `@ariestools/*` utilities to use and how to import them. Read it when the repo depends on sdk-js packages; `xy skills lint` requires it only there, so it is often absent elsewhere. Install: `npx skills add ariestools/ariestools-skills --skill ariestools-sdk`.
- **[ariestools-sdk-react](../ariestools-sdk-react/SKILL.md)** — which `@ariestools/sdk-react*` package owns a component or hook, its peers, and the import rule that keeps one copy of each React context. Read it when the repo depends on sdk-react packages; since toolchain 10.1.4, `xy skills lint` requires it only there. Install: `npx skills add ariestools/ariestools-skills --skill ariestools-sdk-react`.
- **[ariestools-actor](../ariestools-actor/SKILL.md)** — actor-kit actors, providers and the actor engine, hosted by cli-kit or browser-kit. Read it when the repo depends on actor-kit, cli-kit or browser-kit packages; since toolchain 10.1.4, `xy skills lint` requires it only there. Install: `npx skills add ariestools/ariestools-skills --skill ariestools-actor`.
- **[xy-agent](../xy-agent/SKILL.md)** — *recommended, not required.* Repository documentation conventions: the `AGENTS.md` entry point, per-tool adapters, and the `docs/` and `papers/` lifecycle. Read it when writing or reorganizing a repository's agent-facing documents, or when a repository already follows the pattern; otherwise follow the convention the repository already has. In `@ariestools/toolchain` repos, `xy agent lint` (since toolchain 10.1.1) enforces it. Since 10.1.2, `pnpm xy check` runs it only where the repository has a root `AGENTS.md` or declares `commands.agentLint` (even only to set rule levels), and by default only a missing root `AGENTS.md` or a relative Markdown link in it whose target does not exist is an error. Other departures, such as a `CLAUDE.md` that does not start with an `@AGENTS.md` import or a missing required `AGENTS.md` section, warn, and fail only under `--strict` or `XY_STRICT=1`. Toolchain 10.1.1 runs it in every repository with more error-level rules ([version notes](../xy-toolchain/toolchain.md#version-notes)). See [xy-toolchain › `xy agent`](../xy-toolchain/commands.md#xy-agent) for the rules and `commands.agentLint.rules`. `pnpm xy agent init` scaffolds the convention without overwriting existing files. Install: `npx skills add ariestools/ariestools-skills --skill xy-agent`, or, since toolchain 10.1.2, `pnpm xy skills pick --skill xy-agent`, which also records it as required so `pnpm xy skills lint` version-checks it and `--fix` installs or updates it. Since 10.1.2, `xy repo init --skills-optional` also installs it in a new repository on any skills tier except `none`, although that flag's help still describes only XL1 skills. See [xy-toolchain › `xy skills`](../xy-toolchain/commands.md#xy-skills) for the other routes and their caveats.
