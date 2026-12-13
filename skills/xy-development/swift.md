# Swift Conventions

## Strictness Posture

We write value-oriented, memory-safe Swift packaged with Swift Package Manager (SwiftPM), respecting each repository's `.swift-format` and `.swiftlint.yml` configurations. Items are marked:

- *(compile)* — `swift build` / `swift test` rejects it.
- *(format)* — `swift-format` (`.swift-format`) flags it.
- *(lint)* — SwiftLint (`.swiftlint.yml`), when configured, flags it.
- Unmarked — a convention or judgment call that no tool checks. These need the most care.

Run the repository's documented SwiftPM gates from the package root before declaring work complete:

```sh
swift build
swift test
```

When a repository configures coverage checks, run `swift test --enable-code-coverage` and inspect the report with `llvm-cov` (see [Coverage Strategy](testing.md#coverage-strategy)). When `.swift-format` or `.swiftlint.yml` is present and the tool is installed, check formatting and lint before handing off.

## Package Configuration and Modularity

- **Pin tools version, platforms, and language modes explicitly** in `Package.swift` (`// swift-tools-version:6.0`, explicit `platforms` minimums, and `swiftLanguageModes`).
- **Keep `Package.resolved` accurate**: update dependencies through SwiftPM rather than hand-editing lock entries, and keep package version ranges clean (`.upToNextMajor` or `.upToNextMinor` for pre-1.0 packages).
- **Split privacy-sensitive or platform-specific capabilities into separate `.library` products** (for example, Core Location, Wi-Fi/network info, or camera integrations) so targets that only link the core SDK do not pull in restricted Apple frameworks or trigger unnecessary `Info.plist` usage-description requirements.
- **Keep target dependencies strictly one-way (DAG)** inside `Package.swift`, with C/low-level targets isolated cleanly beneath Swift targets.

## Value Semantics, Optionals, and Error Handling

- **Prefer `struct` and `enum` over `class`** unless reference semantics, identity, or interoperability genuinely require a class.
- **Mark classes `final` by default**; use `open` only when cross-module subclassing is an intentional part of the public contract.
- **Avoid force unwraps (`!`), force casts (`as!`), and force tries (`try!`)** in library code. Use `guard let`, `if let`, optional chaining, `throws`, or failable initializers (`init?`). Reserve `precondition(...)` strictly for documented programmer-contract invariants (and pair trapping factories with non-trapping `*OrNull` / `init?` alternatives when parsing external input).
- **Model failures with typed `Error` enums** (`enum ClientError: Error`) with descriptive cases and associated values rather than generic strings or `NSError`.
- **Keep access control minimal and explicit**: mark public APIs `public` explicitly; default file-scoped helpers to `private` (avoid broad `fileprivate` unless needed).
- **Never expose secrets in logs or `CustomStringConvertible`**: do not include private keys, seeds, or bearer tokens in `description` / `debugDescription` or error messages. Persist secrets in Keychain (behind an injectable protocol) rather than `UserDefaults` or plaintext files.

## Concurrency and Synchronization

- **Use Swift `async throws`** for asynchronous operations instead of completion handlers in new APIs.
- **Add explicit `@available(...)` annotations** when a package's minimum platform version predates an API used by a specific method.
- **Protect shared mutable state explicitly**: prefer Swift `actor`s for new stateful components, or guard mutable state with `NSLock` paired with `defer { lock.unlock() }` (never unsynchronized `static var` globals).
- **Design for Swift 6 strict concurrency**: mark immutable value types and error enums `Sendable` where appropriate and avoid capturing mutable non-`Sendable` state across task boundaries.
- **Validate network boundaries defensively**: set explicit timeouts and refuse unsafe cross-origin redirects on authenticated/signed HTTP requests.

## Formatting, Naming, and Documentation

- **Follow Swift API Design Guidelines and `.swift-format`**:
  - 4-space indentation, 100-character line limit, sorted imports, one variable declaration per line, `///` triple-slash doc comments (no block comments in code), no semicolons, no parentheses around `if`/`guard`/`while` conditions *(format)*.
  - `UpperCamelCase` for types and protocols; `lowerCamelCase` for functions, properties, variables, and enum cases; readable argument labels at call sites.
  - Omit redundant `-> Void` return types on function signatures *(format)*.
- **Document public types, protocols, methods, and thrown errors** with `///` DocC-compatible comments.

## Testing

- **Match the repository's test framework**: use `XCTest` (`XCTestCase`, `XCTAssert*`, `async throws` test methods) or Swift Testing (`import Testing`, `@Test`, `#expect`) consistently with existing tests in the repo.
- **Keep tests isolated from persistent and system state**: in `setUp()` (or test initialization), replace persistent stores (Core Data, Keychain, UserDefaults) and network clients with in-memory test doubles so tests never leak state across runs or hit external services.
- **Copy test fixtures through SwiftPM `resources: [.copy(...)]`** and load them via `Bundle.module` rather than hardcoding relative filesystem paths.
- **Maintain `XCTestManifests.swift` / `allTests`** only where a repository explicitly targets non-Darwin builds that still rely on it; otherwise rely on automatic test discovery.
