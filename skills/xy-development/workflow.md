# Development Workflow

## Use the Repo's Native Toolchain

Before running any build, lint, test, or dev command, **discover what the repo already provides** and use that. Never run ad-hoc one-off commands when the repo has a defined way to do things.

### Discovery Checklist

Before executing commands in a repo, check these in order:

1. **Repo instructions** — read the repo's `AGENTS.md` / `CLAUDE.md` first. Where they name commands or conventions, they override this checklist.

2. **Ecosystem, package manager, and runtime** — detect the repository's ecosystem from its root manifest and lockfile, and use its pinned toolchain exclusively:

   | Ecosystem | Root manifest / lockfile | Version pin | Workspace manifest | Standard build / lint / test |
   | --- | --- | --- | --- | --- |
   | JavaScript / TypeScript | `package.json`, `pnpm-lock.yaml` / `bun.lock` / `yarn.lock` / `package-lock.json` | `packageManager`, `volta`, `.nvmrc`, `engines` | `pnpm-workspace.yaml`, `workspaces`, `nx.json` | `pnpm xy build` / `test`, or repo `scripts` |
   | Rust | `Cargo.toml`, `Cargo.lock` | `rust-version`, `rust-toolchain.toml` | `Cargo.toml` `[workspace]` | `cargo fmt`, `cargo clippy -- -D warnings`, `cargo doc`, `cargo test` |
   | Go | `go.mod`, `go.sum` | `go` directive in `go.mod` / `go.work` | `go.work` | `gofmt -l .`, `go vet`, `go test -race` |
   | C# / .NET | `*.sln`, `*.csproj`, `Directory.Build.props` | `global.json`, `<TargetFrameworks>` | `*.sln`, `Directory.Build.props` | `dotnet restore`, `dotnet build`, `dotnet test`, `dotnet pack` |
   | C / C++ | `CMakeLists.txt`, `Makefile` | `CMAKE_C_STANDARD` / `CMAKE_CXX_STANDARD` | Root `CMakeLists.txt` (`add_subdirectory`) | `cmake -B build`, `cmake --build`, `ctest` |
   | Python | `pyproject.toml`, `uv.lock` / `.venv` | `requires-python`, `.python-version` | `packages/*/pyproject.toml` | `ruff check`, `ruff format --check`, `mypy`, `pytest` |
   | Kotlin (JVM / Android) | `build.gradle.kts`, `gradle/libs.versions.toml` | `gradle-wrapper.properties`, `jvmTarget` | `settings.gradle.kts` | `./gradlew build`, `./gradlew test` |
   | Swift | `Package.swift`, `Package.resolved` | `swift-tools-version`, `platforms` | `Package.swift` multi-target | `swift build`, `swift test`, `swift-format` / `swiftlint` |

   - In JavaScript/TypeScript repositories, check the root `packageManager` field first (it pins the exact version), then the lock file (`pnpm-lock.yaml` → `pnpm`, `bun.lock`/`bun.lockb` → `bun`, `yarn.lock` → `yarn`, `package-lock.json` → `npm`). Never mix package managers, use the Node version pinned by `volta`/`.nvmrc`/`engines`, and check `<pm> <cmd> --help` before relying on flags that differ between package-manager majors (pnpm 12 rejects some pnpm 10 flags).
   - In Python repositories, always activate or invoke binaries from the repository's virtual environment (`.venv`) or locked tool runner (`uv`) rather than global system Python.
   - In Gradle repositories, always invoke `./gradlew`, never a globally installed `gradle`.

3. **Repo scripts, build entry points, and CI** — read the repository's build scripts and `.github/workflows/*` before running anything:
   - In a JavaScript/TypeScript repository that uses `@ariestools/toolchain`, task completion is the [Definition of Done](#definition-of-done): `pnpm xy build <package>` and `pnpm xy test <package-or-path>` from the root. `xy` hands off to a same-named root script unless `--no-defer` is passed. When that script is a different pipeline, run the command the repository's `AGENTS.md` names.
   - In other JS/TS repos, if `"build"`, `"lint"`, `"test"`, or `"dev"` scripts exist in `package.json`, run them through the package manager (`pnpm build`, `pnpm lint`, `pnpm test`, `pnpm dev`) — not raw `tsc`, `esbuild`, `eslint .`, `jest`, `vitest`, or `tsx`. If the script you need is absent, look for a repo CLI among the root `devDependencies` (XY repos: `pnpm xy <command>` from the root; see [xy-toolchain](../xy-toolchain/toolchain.md#start-from-repository-truth)).
   - In non-JS repos, check `.github/workflows/*`, root `Makefile` / `CMakeLists.txt` / `scripts/`, and the matching language guide ([Rust](rust.md), [Go](go.md), [C#/.NET](dotnet.md), [C/C++](c-cpp.md), [Python](python.md), [Kotlin](kotlin.md), [Swift](swift.md)) so you match CI flags (such as `-D warnings`, `-race`, `--configuration Release`, `GOWORK=off`, or `mypy --strict`).
   - Check `.github/workflows/*` for the commands CI treats as the gate. The local completion gate can be narrower than CI. Match CI when handing off a change CI will reject.

4. **Monorepo and workspace awareness** — check if the repo contains multiple packages, crates, modules, or targets:
   - Look for `pnpm-workspace.yaml` / `workspaces` / `nx.json` / `lerna.json`, `Cargo.toml` `[workspace]`, `go.work`, `*.sln`, root `CMakeLists.txt` with `add_subdirectory(...)`, Python `packages/*`, Gradle `settings.gradle.kts`, or SwiftPM multi-target `Package.swift`.
   - Run commands at the correct scope (root vs. package) using the ecosystem's workspace-aware entry point from the root: `pnpm xy build <package>` or `pnpm --filter <package> run <script>` (never `cd` into a JS package to build it), `cargo test -p <crate>`, `dotnet test <TestProject.csproj>`, `./gradlew :<module>:test`, or standalone verification where CI checks extractability (such as `GOWORK=off` in Go or `cmake -S packages/<pkg>` in C/C++).

5. **Config files** — check for existing configuration before assuming defaults:
   - JS/TS: `tsconfig.json` / `tsconfig.*.json`, `eslint.config.*` (`.eslintrc.*` is legacy; ESLint 10 no longer reads it), `vitest.config.*` / `jest.config.*`, `pnpm-workspace.yaml`, `xy.config.ts`
   - Rust / Go / .NET / C-C++ / Python / Kotlin / Swift: `Cargo.toml` / `rustfmt.toml` / `clippy.toml`, `go.work` / `go.mod`, `Directory.Build.props` / `*.csproj` / `coverage.runsettings` / `.editorconfig`, `CMakeLists.txt` / `Makefile`, `pyproject.toml`, `gradle/libs.versions.toml` / `gradle.properties` / `build.gradle.kts`, `Package.swift` / `.swift-format` / `.swiftlint.yml`
   - These files are authoritative. Don't override them with CLI flags unless intentionally fixing something.

6. **Dependency versions** — add new dependencies with the ecosystem's package manager or version catalog (`pnpm add`, `cargo add`, `go get`, `dotnet add package`, `gradle/libs.versions.toml`, `pyproject.toml`, `Package.swift`) rather than writing versions from memory — memorized versions are often outdated.
   - Respect the repository's dependency organization: runtime vs. dev/test sections (`dependencies` vs. `devDependencies`, `[dependencies]` vs. `[dev-dependencies]`, `api` vs. `implementation`, workspace-centralized `[workspace.dependencies]` or `libs.versions.toml`), and never violate the repository's one-way workspace DAG.
   - In JavaScript/TypeScript repositories:
     - In a workspace, add to the package that owns the dependency (`pnpm --filter <package> add <dep>`, `-D` for dev); use `-w` only for root tooling.
     - Respect the repo's package-manager policy (pnpm `minimumReleaseAge`, and the build allowlist `allowBuilds`, or `onlyBuiltDependencies` on older pnpm 10). The resolved version may trail npm `latest` by design — do not override it. A dependency that needs install scripts needs an entry in that allowlist.
     - "Latest" can fall outside a tool's peer range (e.g. TypeScript 7 vs `@ariestools/toolchain`, which needs 5.9 or 6). Check the peers of the tools that consume a package before adding or bumping it. In XY repos, upgrade with `pnpm xy updo`, which keeps TypeScript below 7.
     - If a peer needs a specific version, pin to the range the dependency's `peerDependencies` declare (`pnpm view <dep> peerDependencies`, then `pnpm add <peer>@<range>`).
     - After adding, match the repo's range form; `pnpm add` saves `^` by default (XY repos check the form with `pnpm xy deplint`).

### Repo Conventions

Beyond scripts and config files, observe how the existing codebase does things:
- How are modules structured? Follow the same patterns for new code.
- How are exports organized? Match the style.
- How are dependencies declared? If the repo uses `dependencies` vs `devDependencies` with intent, respect that.
- If there are existing examples of what you're building (a similar component, endpoint, or utility), use them as a template rather than inventing a new pattern.

When in doubt, read existing code first and follow its lead.

The same applies to documents. If the repo has an `AGENTS.md`, a `docs/` tree, or a `papers/` directory, follow their existing conventions for naming, front matter, and where a new document belongs. The [xy-agent skill](../xy-agent/SKILL.md) describes the house pattern for these and is recommended where a repo has adopted it. If `../xy-agent/` is missing, install it with `npx skills add ariestools/ariestools-skills --skill xy-agent`.

### Architecture decisions

When a change introduces distributed work, a controller or exclusive claim, or new recovery and effect semantics, consult the [ariestools-architecture skill](../ariestools-architecture/SKILL.md) if available. Identify how eligible workers discover obligations, how their outcomes are accepted, how concurrent attempts remain safe at the effect boundary, and how a replacement recovers. Name the invariant or resource bound behind any required coordination and keep its authority scoped to that requirement.

This is a decision review, not a new universal completion gate or permission request. Keep ordinary changes within the repository's accepted design. If the skill is not installed, apply the concise default above and the repository's existing contracts; read an accessible canonical source when more detail is needed. Do not invent toolchain catalog support or block unrelated implementation on installing a companion skill.

### Credential Safety

Never commit secrets or authentication tokens to the repository:
- Keep registry and signing credentials outside the repository: user-level config (`~/.npmrc`, `~/.cargo/credentials.toml`, `~/.pypirc`, `~/.netrc`, `~/.gradle/gradle.properties`, user `NuGet.config`, OS keychains), CI OIDC federation, or a tracked config file that references an environment variable without storing the secret. A tracked project `.npmrc`, `NuGet.config`, or `gradle.properties` may hold only non-secret settings — do not delete or untrack it, and never write a token into it.
- `.env`, `.env.*` — may contain API keys and secrets. Gitignore them, keeping the `!.env.example` exception for a committed template.
- Never log, echo, or display auth tokens or private keys in command output, debug strings, or exception messages.
- When setting up a new project, verify `.gitignore` covers `.env` / `.env.*` and local tool caches/environments (`.venv/`, `target/`, `build/`, `bin/`, `obj/`, `.cache/`) and that no tracked file holds a token before the first commit.

### The Rule

If the repo has a way to do it, use the repo's way. Ad-hoc commands are for exploration only — never for producing a deliverable.

**This applies even when you just created the scripts yourself.** After scaffolding a new project, use the scripts you defined — don't bypass them with raw commands like `npx tsc -b` or `npx eslint .` for "quick checks". The scripts exist to run the correct pipeline; partial raw invocations can miss flags, configs, or pipeline steps and give misleading results.

### Repository maintenance suggestions

At natural stopping points, consider the occasional evidence-based audit suggestion in [Repository hygiene](repository-hygiene.md#when-to-suggest-it). Use existing orientation evidence or a known audit receipt; do not interrupt active work, scan every repository on every turn, or make cleanup a completion requirement. A suggestion or read-only audit does not authorize deletion.

## Definition of Done

These criteria verify implementation work. A routine deployment of already verified application source uses [Deployment conventions](deployment.md): verify the changed route and its result, and keep application and protocol invariants without adding release gates.

This section is the agent completion gate. Command lists elsewhere say what a command includes, what CI runs, and what to run after a toolchain configuration change. Finish the task with the commands here.

A feature is not complete until **all of the following are true**. The gates are tool-neutral. Where the repository's `AGENTS.md` names the completion command, or names an exception (a root script that `xy build` defers to, a lint run that is not a gate, a required package scope), follow that.

In a repository that uses `@ariestools/toolchain`, finish a code change from the repository root with:

```sh
pnpm xy build <package>
pnpm xy test <package-or-path>
```

`xy build` runs compile, publint, deplint, and ESLint, and runs no tests. Scope `<package>` to each workspace package the change affects. Pass a spec path to `xy test` when the change is narrower than the package, and run the package's tests or the whole suite when the change touches shared code or that narrow run leaves a regression in doubt. `--strict` belongs to CI.

A root `build` or `test` script receives `xy build` or `xy test` when one exists. A script that calls `xy build` or `xy test` is this gate. When the script is a different pipeline, run the command the repository's `AGENTS.md` names; `--no-defer` runs the built-in.

Also run `pnpm xy check` when the change touches repository policy, `AGENTS.md`, `docs/`, skills, or package-manager configuration. [Lifecycle gates](../xy-toolchain/commands.md#lifecycle-gates) lists what each command includes and excludes. After a toolchain configuration change, run [Verify the selected profile](../xy-toolchain/project-profiles.md#verify-the-selected-profile). That checklist is the configuration check. A source change uses the two commands above.

`xy verify` (stable since 11.0.2; experimental `xyex verify` from 10.3.0 through 11.0.1) runs compile, then test, then check for the whole repository and stops at the first failure. It is not this gate: it skips the ESLint, deplint, and publint work inside `xy build`, and it always runs `xy check`. See [Lifecycle gates](../xy-toolchain/commands.md#lifecycle-gates).

### 1. Builds Cleanly
- The completion build succeeds with zero errors
- No new compiler or type-checker errors introduced (and zero warnings where the repository treats warnings as errors, such as `clippy -D warnings`, `TreatWarningsAsErrors`, `mypy --strict`, or `-Wall -Wextra -Wpedantic`)
- In a toolchain repository the command is `pnpm xy build <package>` for each package the change affects

### 2. Linter Passes
- Lint, formatter, and static-analysis errors are zero (`xy build` in a toolchain repository; `cargo fmt`/`clippy`/`cargo doc`, `gofmt`/`go vet`, `ruff`, `swift-format`/`swiftlint`, etc. in their respective ecosystems)
- A zero exit code proves zero warnings only in strict / max-warnings-0 / warnings-as-errors mode. When CI lints strictly, warnings fail the hand-off; otherwise read the warning count and continue
- Don't suppress lint rules to make it pass — fix the underlying issue
- If a lint rule must be disabled, use the narrowest inline suppression with a justification

### 3. Tests Pass
- Existing tests that cover the change pass — no regressions (including `-race` in Go and standalone per-package verification where CI runs it)
- New behavior has corresponding tests
- Tests follow the principles and coverage guidance in [testing.md](testing.md); if CI enforces a coverage gate, the run meets it
- In a toolchain repository the command is `pnpm xy test <package-or-path>`. Widen it when the change is shared or a narrow run leaves a regression in doubt

### 4. Dependencies Are Correct
- New packages are added to the right scope: runtime vs. dev/test-only (`dependencies` vs. `devDependencies`, `[dependencies]` vs. `[dev-dependencies]`, `api` vs. `implementation`, test projects marked non-packable)
- Dependencies are resolved and lockfiles updated via the repo's package manager (`pnpm install`, `cargo`, `go mod tidy`, `dotnet restore`, `pip`/`uv`, `./gradlew`, `swift package resolve`)
- No phantom or undeclared dependencies — if your code imports it, the owning package manifest must declare it (don't rely on transitive installs), and workspace dependencies must preserve the repo's one-way DAG
- Version ranges and catalog pins follow the repo's existing conventions
- **In JavaScript/TypeScript repos:** all peer dependency issues are resolved — install the required peers at the versions the package expects, not just the latest. Install output is not a reliable peer report: a no-op install (lockfile already up to date) prints no peer warnings. After adding or changing dependencies, run an explicit check for the pinned pnpm major (`packageManager`): on pnpm 11+, `pnpm peers check` (non-zero exit on issues; `--json` for automation, `--lockfile-only` to skip reading `node_modules`); pnpm 10 has no `peers` command, so run `pnpm install --resolution-only` and read its output, because by default it reports peer issues as warnings and still exits 0.
- **Transitive peer dependencies (JS/TS bundlers)** can cause runtime failures that the compiler and linter miss. pnpm's strict isolation means peer deps of your dependencies are not automatically available to Vite's bundler. If a dependency uses MUI, emotion, or another framework internally, your app must install those peer deps explicitly. When adding a new dependency, check its `peerDependencies` (and those of its direct dependencies) for packages your app doesn't already provide. A clean compile or type-check does not guarantee the app will run — missing peer deps surface as `Could not resolve "..."` errors at runtime.

### 5. Dev Server Starts and App Loads Cleanly (apps only)
- If the project is an application with a dev server (`pnpm dev` or equivalent), start it and confirm it launches without errors
- The production build and dev server often use different tools (e.g., Vite serves unbundled ESM in `dev` but produces a Rolldown bundle in `build`) — passing one does not guarantee the other
- **A dev server that starts is not the same as an app that runs.** Compilation success does not catch runtime errors, missing peer deps surfaced by the browser bundler, import resolution failures, or errors thrown during component mount. You must actually load the page.
- Use whatever browser automation the session provides to verify the running app:
  - Open the dev server URL, then read the console messages (errors/warnings) and network requests (failed 4xx/5xx, unresolved modules).
  - Tool names vary by host and change between releases. In Claude Code, for example, the Claude in Chrome tools (`mcp__claude-in-chrome__*`) and the desktop app's built-in browser pane (`mcp__Claude_Browser__*`) both offer `navigate`, `read_console_messages`, and `read_network_requests`.
  - Exercise the feature you just built — click the button, submit the form, navigate the route — and re-check the console. Mount-time errors often only appear after interaction.
- An app is only "done" when it loads with a clean console and no failed network requests on the golden path.
- If no browser automation is available in this session, **say so explicitly** — do not claim the app works based solely on a successful compile. State: "dev server starts, but I could not verify runtime behavior in a browser."

### 6. No Placeholders or Mocks in Delivered Code
- Every user-visible action must do what it claims. If the UI says "Saved", the code must actually persist it — not call `console.log` with a TODO comment.
- Do not stub integrations with placeholder implementations (e.g., a throwaway random key instead of a real wallet or auth connection, a no-op function behind a "Submit" button). If the real integration isn't wired up yet, the UI should not present it as functional.
- If something genuinely cannot be implemented yet (missing API, blocked dependency), disable the UI element or show an explicit "not yet available" state — never fake success.

### 7. No Regressions
- Existing functionality still works, not just the new code
- If the change touches shared utilities or interfaces, verify downstream consumers
- If unsure whether something regressed, run the full test suite — don't assume

### Applying the Definition of Done

The completion gate is **layered**. Before declaring any task complete, walk every layer that applies. (These are completion-gate layers, not the xy-development → xy-toolchain → ariestools-sdk skill stack.)

1. **Layer 1 — Generic DoD** (this file): builds, lints, tests, dependencies, dev server, no placeholders, no regressions. Applies to every project. In `@ariestools/toolchain` repos, the commands are the two above, plus `pnpm xy check` for the policy and document edits named there. [Profile verification](../xy-toolchain/project-profiles.md#verify-the-selected-profile) applies after a toolchain configuration change.
2. **Layer 2 — Domain DoD** (when a domain skill pack is installed — e.g. dApp checklists in product-specific skill repos): extends Layer 1 with domain-specific gates. Applies only when the project is in that domain.
3. **Layer 3 — Project-specific acceptance criteria**: the `## Acceptance criteria` section of the project's active PRD is also gating. The active PRD is a `PRD.md` at the working directory, or, in a product planned as a series of versions, the versioned PRD that the roadmap and `AGENTS.md` name as active (`docs/plans/MVP_PRD.md`, then `V2_PRD.md`, …). Generated at planning time per the next section.

**The rule:** if an item in an applicable layer fails, the work is not done. Fix it and re-run the gate that reported it. A source change re-runs `xy build` and `xy test` for the packages it affects. A policy or document change also re-runs `xy check`. A UI change re-checks the browser. Re-run a layer the change cannot fail only when a shared surface makes the result uncertain. Do not report complete with known-failing items rationalized as "out of scope" unless the criterion was explicitly marked optional or skipped with a reason in the layer's own conventions (e.g. dApp DoD sections tagged "if applicable").

This rule applies equally to new features, bug fixes, and refactors. It is the only definition of "done" that matters for agent-facing work.

## Writing Project-Specific Acceptance Criteria

When a project has a PRD (a `PRD.md` written at planning time by a domain planning/scaffold skill or by the project author, or a versioned PRD such as `docs/plans/MVP_PRD.md`), its `## Acceptance criteria` section is **generated** — not pulled from a fixed catalog. This is because the space of buildable projects is open-ended, and a project's success shape is best derived from its spec and the relevant domain skills loaded at planning time.

When generating Layer 3 criteria for a PRD, follow this shape:

### What goes in
- **One criterion per user-facing requirement.** If the spec says "two players can play simultaneously," that's a criterion. If the spec says "anyone can browse past games without a wallet," that's a separate criterion.
- **Both positive and negative assertions.** Positives describe what works ("the reveal phase records the outcome on-chain"). Negatives describe what is prevented ("no player can see the opponent's plaintext before both commit"). Negative criteria are often the most load-bearing — they capture the requirements the user implied but didn't articulate.
- **Domain anti-patterns translated into project assertions.** A domain pack's DoD checklist enumerates generic anti-patterns. Convert the ones that apply to this project into PRD-style criteria so the loop has a project-local form to check. Example: dApp DoD says "no hand-rolled JSON-RPC envelopes"; PRD criterion becomes "`grep -rE '\"jsonrpc\"\\s*:' src/` returns nothing."
- **Verification methodology.** When the project includes headless verification, name the script's pass condition explicitly: "`pnpm verify` exits 0 after running a full round end-to-end."

### What stays out
- **Restated DoDs.** Layer 1 and Layer 2 are already in scope by reference. Do not copy their bullets into Layer 3.
- **Per-line / per-function tests.** Those belong in test files, not the PRD. Layer 3 criteria are observable from outside the implementation — UI flow, command output, file inspection, grep.
- **Speculative requirements.** Only what the spec says or what the relevant patterns require. Do not add "while we're here" criteria.

### Sizing
- **5–10 items is the sweet spot.** Fewer suggests important user-facing behaviors are missing. More suggests the criteria are too granular.
- **Group as `Positive:` and `Negative:` subheadings** so the agent can scan them and the user can sanity-check coverage in both directions.

### Observability
Each criterion must be observable without reading the implementation:
- **UI-observable** — visible to a user in a browser session
- **Command-observable** — exit code or stdout from a script (`pnpm verify`, `pnpm test`, `pnpm lint`)
- **File-observable** — grep, file presence/absence, contents match a pattern
- **Network-observable** — HTTP response from an endpoint matches an expectation

If a criterion can't be checked without an agent re-reading the source, rewrite it until it can.
