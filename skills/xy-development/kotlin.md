# Kotlin Conventions

## Strictness Posture

We write idiomatic, null-safe Kotlin on modern Gradle Kotlin DSL (`*.gradle.kts`) builds with centralized dependency catalogs. Items are marked:

- *(compile)* — `kotlinc` / Gradle compilation rejects it.
- *(lint)* — Android Lint, Detekt, or ktlint (when configured in the repository) flags it.
- Unmarked — a convention or judgment call that no tool checks. These need the most care.

Always run Gradle through the repository's wrapper (`./gradlew`, never a globally installed `gradle`):

```sh
./gradlew build
./gradlew test
```

Scope to a single module when iterating (`./gradlew :sdk:test`, `./gradlew :protocol:assemble`), then run the affected modules or full verification suite before declaring work complete.

## Build, Toolchain, and Dependency Management

- **Use Gradle Kotlin DSL (`build.gradle.kts`, `settings.gradle.kts`)** and centralize all dependency and plugin versions in `gradle/libs.versions.toml`. Do not scatter raw version strings across module build scripts.
- **Enforce `RepositoriesMode.FAIL_ON_PROJECT_REPOS`** in `settings.gradle.kts` so repository resolution is declared in one place.
- **Pin the Kotlin style and JVM target explicitly**: set `kotlin.code.style=official` in `gradle.properties`, declare `jvmTarget` (`JvmTarget.JVM_17` or the repo's target) in `kotlin { compilerOptions { ... } }`, and match the JDK version configured in CI.
- **Prefer KSP over legacy KAPT** for compile-time code generation (such as Moshi `@JsonClass(generateAdapter = true)`).
- **Separate `api` vs. `implementation` dependencies intentionally**: declare a dependency as `api` only when its types appear in your module's public signatures; default to `implementation` so internal dependencies do not leak to consumers.
- **Split optional platform or permission-bearing capabilities into separate Gradle modules** (for example, Android location, Wi-Fi/system-info, or Google Play Services integrations) so consumers of a core SDK module do not inherit unnecessary permissions or heavy transitive dependencies. Include `consumerProguardFiles` on Android libraries that rely on reflection or generated adapters.

## Null Safety, Types, and Immutability

- **Respect Kotlin's null-safety system** *(compile)*. Avoid the non-null assertion operator (`!!`) in production code; use safe calls (`?.`), Elvis (`?:`), `requireNotNull(...)`, or `checkNotNull(...)` with a descriptive message.
- **Prefer `val` and read-only collections** (`List`, `Map`, `Set`) across public APIs; keep mutable collections (`MutableList`, `MutableMap`) private to the implementation.
- **Model domain types precisely**:
  - Use `data class` for immutable data records.
  - Use `sealed interface` / `sealed class` for closed state or result hierarchies so `when` expressions are exhaustive *(compile)*.
  - Use `@JvmInline value class` for validated domain primitives (enforcing invariants in `init { require(...) }` and pairing throwing constructors with non-throwing `ofOrNull(...)` factories where helpful).
  - Use `enum class` for fixed sets of named constants.
- **Validate public inputs with `require(...)` and internal invariants with `check(...)`** so bad caller arguments throw `IllegalArgumentException` and impossible internal states throw `IllegalStateException`.
- **Keep `@Suppress(...)` narrow and justified**: scope suppressions (such as `@Suppress("UNCHECKED_CAST")`) to the smallest expression or statement with a clear reason, never file-wide.
- **Protect secrets**: never include private keys, mnemonics, or auth tokens in `toString()` (avoid exposing secret fields on `data class` without overriding `toString()`) or log statements.

## Coroutines and Concurrency

- **Use `suspend` functions for asynchronous work** and structured concurrency (`coroutineScope`, `supervisorScope`). Never use `GlobalScope` in library code.
- **Never swallow `kotlinx.coroutines.CancellationException`.** Whenever a `suspend` function catches `Exception` or `Throwable`, catch and rethrow `CancellationException` explicitly first:

  ```kotlin
  try {
      doWork()
  } catch (e: CancellationException) {
      throw e
  } catch (e: Exception) {
      handleFailure(e)
  }
  ```

- **Inject `CoroutineDispatcher`s** (defaulting to `Dispatchers.IO` or `Dispatchers.Default`) rather than hardcoding dispatchers inside classes so unit tests remain fast and deterministic.
- **Avoid `runBlocking` in library code** — reserve it for top-level entry points and test bridges.

## Code Style and Modularity

- **Follow the official Kotlin coding conventions** (`kotlin.code.style=official`): 4-space indentation, `PascalCase` for types, `camelCase` for functions/properties/locals, `SCREAMING_SNAKE_CASE` for `const val`, and trailing commas in multi-line parameter/argument lists.
- **Annotate public return types explicitly** on exported functions and properties so API changes cannot silently alter inferred return types.
- **Keep module dependencies strictly one-way (DAG)**: foundation modules must not depend on higher feature or UI modules.
- **Document public APIs with KDoc (`/** ... */`)** explaining contracts, units, and thrown exceptions.

## Testing

- **Use JUnit 5 (Jupiter)** (`@Test`, `@ParameterizedTest`, `@TestFactory`) for JVM unit tests under `src/test/`.
- **Separate fast JVM unit tests from device/emulator tests**: keep pure protocol, serialization, and client logic testable on the JVM (`./gradlew test`), and reserve `src/androidTest/` (`connectedAndroidTest`) strictly for Android framework/hardware integrations.
- **Meet coverage expectations** (see [Coverage Strategy](testing.md#coverage-strategy)), using JaCoCo or Kover where the repository enforces a coverage gate.
