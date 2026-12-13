# Go Conventions

## Strictness Posture

We write idiomatic, pure Go that passes formatting, static analysis, and the race detector cleanly. Items are marked:

- *(compile)* — `go build` / `go test` rejects it.
- *(format)* — `gofmt -l .` flags it (output must be empty).
- *(lint)* — `go vet ./...` (or the repo's configured linter such as `golangci-lint`) flags it.
- *(race)* — `go test -race ./...` catches data races at runtime.
- Unmarked — a convention or judgment call that no tool checks. These need the most care.

Run the repository's documented CI gates from the workspace root before declaring work complete:

```sh
gofmt -l .
go vet ./...
go test -race ./...
```

In multi-module `go.work` repositories, vet every module explicitly and also verify standalone module builds without the workspace file (`(cd <module> && GOWORK=off go test -race ./...)`) so each module's own `go.mod` remains valid for external consumers. When the repository enforces a coverage gate, use `-covermode=atomic`, `-coverpkg`, and `go tool covdata` (see [Coverage Strategy](testing.md#coverage-strategy)).

## Toolchain and Portability

- **Prefer pure Go (zero-CGO)** unless native C bindings are an explicit requirement. Pure Go builds identically across Linux, macOS, and Windows and keeps cross-compilation simple.
- **Pin the Go version** in `go.mod` (and `go.work` in multi-module repos) so local runs match CI.
- **Keep `.gitattributes` enforcing LF line endings** (`* text=auto eol=lf`) on repositories tested on Windows so `gofmt` and test fixtures stay consistent across platforms.

## Error Handling

- **Return `error` as the final return value** and handle every returned error. Do not discard errors silently (`_ = fn()` is acceptable only when the error is demonstrably irrelevant, such as closing a read-only response body after draining).
- **Wrap errors with context using `%w`**: `fmt.Errorf("load config %s: %w", path, err)` so callers can inspect the underlying cause with `errors.Is` and `errors.As`.
- **Export sentinel errors or typed error structs** (`var ErrNotFound = errors.New(...)`, `type RPCError struct { ... }`) whenever callers need to branch on specific failure conditions.
- **Never `panic` in library code** for bad input, network failures, or runtime conditions. Reserve `panic` strictly for unreachable programmer invariants or explicitly named `Must*` helpers.

## Interfaces, Options, and Defensive APIs

- **Keep interfaces small and focused.** Accept interfaces at consumer boundaries and return concrete structs (or a documented interface when polymorphism is the primary contract).
- **Use functional options** (`type ClientOption func(*Client)` with `WithHTTPClient(...)`, `WithToken(...)`) for constructors that have optional configuration and sensible defaults.
- **Pass `context.Context` as the first parameter** (`ctx context.Context, ...`) of every I/O, network, or cancellable operation. Never store a `context.Context` inside a struct.
- **Defensively copy mutable slices** (`[]byte`) crossing API boundaries — both on input when storing state and on output when returning internal buffers — so callers cannot corrupt internal invariants.
- **Redact secrets in string representations.** Any struct holding bearer tokens, private keys, or credentials must implement `String() string` (and avoid leaking secrets in error strings) so formatted logs print `<redacted>` instead of secret values.
- **Set explicit timeouts on HTTP clients** (never rely on `http.DefaultClient` with no timeout) and always close `resp.Body` after reading.

## Concurrency

- **Protect shared mutable state explicitly** with `sync.Mutex` / `sync.RWMutex` or channels, and always verify concurrent code with `go test -race ./...` *(race)*.
- **Respect context cancellation** in polling loops, timers, and retry paths (`select { case <-ctx.Done(): return ctx.Err() ... }`).
- **Avoid global mutable state** in libraries; inject stores, clocks, and `http.Client` instances so callers and tests stay isolated.

## Packages, Multi-Module Workspaces, and Imports

- **Name packages short, lowercase, and singular** (`account`, `payload`, `boundwitness`). Avoid grab-bag `util`, `helpers`, or `common` packages.
- **Document every package and exported symbol.** Place package-level docs in `doc.go` (or the primary file) and start every exported comment with the symbol's exact name (`// NodeClient sends ...`).
- **Keep imports grouped canonically** *(format)*: standard library, blank line, third-party and workspace modules. Avoid dot imports (`import . "pkg"`).
- **Multi-module repositories (`go.work`)**: keep inter-module dependencies strictly one-way (DAG). Maintain `replace` directives in `go.mod` only for local multi-module development as required by the repo, and verify boundaries with `go/parser` AST tests plus `GOWORK=off` test runs.
- **Keep `go.mod` and `go.sum` tidy** (`go mod tidy`) after adding or removing dependencies; do not leave stale or unused requirements.

## Testing

- **Co-locate tests in `*_test.go` files.** Prefer external test packages (`package foo_test`) so tests verify the exported API ([Test the Public Interface](testing.md#test-the-public-interface)).
- **Call `t.Helper()` in every test helper** so assertion failures point to the calling test line rather than inside the helper.
- **Use table-driven subtests (`t.Run`)** for input matrices and edge-case tables.
- **Keep unit tests offline and isolated**: use `t.TempDir()`, `httptest.NewServer`, or an in-memory `http.RoundTripper` rather than hitting live network endpoints or fixed filesystem paths.
