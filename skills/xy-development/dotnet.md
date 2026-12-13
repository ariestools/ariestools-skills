# C# and .NET Conventions

## Strictness Posture

We use modern, nullable-safe, warning-free C# on current .NET SDKs. Centralize strict compiler settings in a root `Directory.Build.props` so every project in the solution inherits the same bar. Items are marked:

- *(compile)* — `dotnet build` rejects it (with `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`).
- *(doc)* — `<GenerateDocumentationFile>true</GenerateDocumentationFile>` paired with `TreatWarningsAsErrors` fails the build on missing or broken XML docs on public APIs.
- *(format)* — `dotnet format --verify-no-changes` (when configured via `.editorconfig`) flags it.
- Unmarked — a convention or judgment call that no tool checks. These need the most care.

Recommended baseline in root `Directory.Build.props`:

```xml
<Project>
  <PropertyGroup>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <Deterministic>true</Deterministic>
  </PropertyGroup>
</Project>
```

Run the repository's documented CI gates from the solution root before declaring work complete:

```sh
dotnet restore <Solution>.sln
dotnet build <Solution>.sln --no-restore --configuration Release
dotnet test <Solution>.sln --no-build --configuration Release
```

In multi-package solutions, also verify each test project individually and run a `dotnet pack --no-build --configuration Release` smoke check on publishable NuGet libraries. When a coverage gate is configured, collect Cobertura coverage with `--settings coverage.runsettings --collect:"Code Coverage;Format=cobertura"` (excluding test and `*.Testing` assemblies; see [Coverage Strategy](testing.md#coverage-strategy)).

## Targets and Portability

- **Prefer pure managed C#** (zero native P/Invoke dependencies) unless native interop is an explicit requirement, so packages run cleanly across Linux, macOS, and Windows.
- **Multi-target supported LTS/STS frameworks** on reusable libraries (for example `<TargetFrameworks>net8.0;net9.0</TargetFrameworks>`) and test against the repo's CI SDK matrix.
- **Mark test projects non-packable**: `<IsPackable>false</IsPackable>` and `<IsTestProject>true</IsTestProject>`.

## Nullability, Types, and Immutability

- **Treat nullable reference types (`T` vs `T?`) as a contract** *(compile)*. Do not silence nullability warnings with the null-forgiving operator (`!`) unless an invariant guarantees non-nullness and is obvious or commented.
- **Validate public inputs eagerly** using `ArgumentNullException.ThrowIfNull(...)` (or explicit `ArgumentNullException` / `ArgumentException` / `ArgumentOutOfRangeException` with `nameof(param)`).
- **Mark classes `sealed` by default** unless a class is explicitly designed as a base class for inheritance.
- **Use modern C# syntax**: file-scoped namespaces (`namespace Org.Feature;`), collection expressions (`[]`), `readonly` fields, and `record` / `readonly struct` for immutable value types.
- **Defensively copy mutable buffers** (`byte[]`) on construction and return, and accept `ReadOnlySpan<byte>` / `ReadOnlyMemory<byte>` where zero-allocation slicing helps.
- **Protect secrets**: never include private keys, tokens, or credentials in `ToString()` output or exception messages, and never expose internal mutable key arrays directly.
- **Prefer `System.Text.Json`** over legacy serializers, with explicit `[JsonPropertyName]`, `[JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]`, and `[JsonExtensionData]` when wire schemas require lossless round-tripping of unknown fields.

## Async, HTTP, and Resource Management

- **Suffix async methods with `Async`** and accept a trailing `CancellationToken cancellationToken = default`, forwarding it to every underlying async call.
- **Use `.ConfigureAwait(false)` on every `await` in library code** to prevent deadlocks when consumed from UI or legacy synchronization contexts.
- **Never block on async code** (no `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()` in async paths).
- **Reuse `HttpClient`** (accept an optional caller-injected `HttpClient`, falling back to a shared static instance with an explicit timeout — never `new HttpClient()` per request).
- **Dispose resources deterministically** with `using` declarations (`using var request = ...`, `using var response = ...`, streams, semaphores) and implement `IDisposable` / `IAsyncDisposable` on types that own disposable resources.

## Solution Layout, Naming, and Packaging

- **Standard layout**: `src/<PackageName>/` for libraries, `tests/<PackageName>.Tests/` for per-package tests, and an optional `tests/<Solution>.Workspace.Tests/` for end-to-end and architecture-boundary checks (verifying `<ProjectReference>`, compiled assembly references, and `using` directives obey a strict one-way DAG).
- **Naming**: `PascalCase` for namespaces, types, methods, properties, events, and constants; `IPascalCase` for interfaces; `_camelCase` for `private` instance fields; `camelCase` for parameters and locals.
- **XML documentation** *(doc)*: enable `<GenerateDocumentationFile>true</GenerateDocumentationFile>` on every publishable library and document all public types and members with `/// <summary>` (using `<see cref="..." />` and `<paramref name="..." />`).
- **NuGet packaging**: set `PackageId`, `Description`, `PackageLicenseExpression`, `PackageReadmeFile`, `PublishRepositoryUrl`, `EmbedUntrackedSources`, `IncludeSymbols`, and `<SymbolPackageFormat>snupkg</SymbolPackageFormat>` cleanly. Publish multi-package releases in dependency order via CI (prefer NuGet OIDC over long-lived API keys; never commit secrets to `NuGet.config`).

## Testing

- **Use xUnit** (`[Fact]` for single cases, `[Theory]` with `[InlineData]` / `[MemberData]` for parameterized cases) and `Assert.*`.
- **Isolate reusable test helpers** into a dedicated `*.Testing` project excluded from production coverage metrics (`coverage.runsettings`).
- **Keep tests deterministic and offline**: inject custom `HttpMessageHandler` / loopback transports rather than calling live remote services.
