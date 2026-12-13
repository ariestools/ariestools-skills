# C and C++ Conventions

## Strictness Posture

We pin explicit ISO standards (**C11** for C cores and C ABIs; **C++20** for C++ libraries), build with high compiler warning levels across GCC, Clang, and MSVC, and keep zero-dependency cores portable across Linux, macOS, and Windows. Items are marked:

- *(compile)* — compiler flags (`-std=c11`, `-std=c++20`, `-Wall -Wextra -Wpedantic`, `/W4 /utf-8`) reject or flag it.
- *(cmake)* — modern CMake target/install verification catches it.
- Unmarked — a convention or judgment call that no tool checks. These need the most care.

Run the repository's documented CMake and CTest gates before declaring work complete:

```sh
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
ctest --test-dir build -C Release --output-on-failure
```

Where a repository also ships installable CMake packages, verify `cmake --install` with a downstream `find_package(... CONFIG REQUIRED)` consumer test. Where a foundation package is designed for standalone extraction, verify configuring and testing that package directly (`cmake -S packages/<pkg> -B build-pkg`). If a `Makefile` fallback exists alongside CMake, keep its source lists, flags, and test targets synchronized with `CMakeLists.txt`. When a coverage gate is configured, use Clang/LLVM source-based coverage (`-fprofile-instr-generate -fcoverage-mapping`; see [Coverage Strategy](testing.md#coverage-strategy)).

## Standards, Warnings, and Portability

- **Pin language standards explicitly** *(compile)*: `CMAKE_C_STANDARD 11` (`CMAKE_C_STANDARD_REQUIRED ON`) for C and `CMAKE_CXX_STANDARD 20` (`CMAKE_CXX_STANDARD_REQUIRED ON`) for C++.
- **Enable high warnings on every target** *(compile)*: `-Wall -Wextra -Wpedantic` on GCC/Clang and `/W4 /utf-8` on MSVC (plus `-Werror` / `/WX` where CI enforces it). Export `compile_commands.json` (`CMAKE_EXPORT_COMPILE_COMMANDS ON`) for static analyzers.
- **Minimize external dependencies** in foundation/protocol libraries so consumers can embed them via `FetchContent`, `find_package`, or `pkg-config` without heavy dependency trees.
- **Isolate platform differences** (`#if defined(_WIN32)` with `#define WIN32_LEAN_AND_MEAN`, `#elif defined(__APPLE__)`, POSIX `#else`) inside small internal `.c`/`.cpp` translation units — never scatter platform `#ifdef`s through core logic or public headers.

## C11 Core and ABI Conventions

Apply these rules to pure C libraries and any `extern "C"` boundary exposed to C or FFI callers:

- **Header guards and C++ compatibility**: use traditional `#ifndef PKG_HEADER_H` / `#define PKG_HEADER_H` / `#endif` include guards and wrap declarations in `#ifdef __cplusplus extern "C" { #endif`.
- **Prefix every public symbol, type, and macro** (`pkg_foo`, `pkg_status_t`, `PKG_MAX_LEN`) because C shares a single global namespace.
- **Use fixed-width integer types** (`<stdint.h>`: `uint8_t`, `uint32_t`, `uint64_t`, `size_t`) and `<stdbool.h>` (`bool`). Avoid platform-dependent `long` or bare `int` widths in ABI signatures.
- **Return explicit status enums** (`typedef enum { PKG_OK = 0, PKG_ERR_INVALID_ARG = -1, ... } pkg_status_t;`) rather than ad-hoc magic numbers.
- **Validate pointers and lengths at every public entry point**: reject `NULL` pointers and undersized buffers cleanly; qualify read-only input pointers with `const`.
- **Make memory ownership explicit**: prefer caller-provided fixed buffers or `out`/`out_len` pairs across ABI boundaries. Whenever an API allocates heap memory, provide a matching destroy/free function in the same library and document ownership in the header.
- **Zero sensitive stack/heap buffers** holding private keys or secrets before freeing when handling cryptographic material.

## C++20 Library Conventions

Apply these rules to C++ layers built above a C core or standalone C++20 libraries:

- **Headers and namespaces**: use `#pragma once` in C++ headers, nested namespaces (`namespace org::pkg {`), and anonymous namespaces (`namespace { ... }`) in `.cpp` files for internal linkage instead of `static` free functions.
- **Strict RAII and value semantics**: avoid raw owning `new` and `delete`. Use stack values, `std::unique_ptr`, `std::shared_ptr`, `std::vector`, `std::string`, `std::optional`, `std::string_view`, and `std::span`.
- **Type safety**: use `enum class` (never unscoped enums), `inline constexpr` constants (never `#define` macros for typed values), `explicit` on single-argument constructors, `override` on overriding virtual methods, `virtual ~Base() = default;` on polymorphic bases, and `noexcept` on operations that cannot throw.
- **C++ casts only**: use `static_cast` / `reinterpret_cast` (rare, documented) — never C-style `(T)x` casts in C++ source.
- **Error boundaries**: use standard exception types (`std::invalid_argument`, `std::runtime_error`, or domain subclasses) or explicit status/result types consistently per layer. **Never allow a C++ exception to unwind across an `extern "C"` boundary** — catch and translate to a status code at the boundary.
- **Keep `const`-correctness thorough**: mark non-mutating methods `const` and pass non-trivial read-only objects by `const T &` or `std::string_view`.

## Modern CMake and Packaging

- **Target-based CMake only** *(cmake)*: configure every setting with `target_include_directories`, `target_link_libraries`, `target_compile_options`, and `target_compile_definitions` using `PRIVATE`, `PUBLIC`, or `INTERFACE`. Never use global `include_directories()` or `add_compile_options()`.
- **Export namespaced targets and `pkg-config` metadata**: define `ALIAS` targets (`org::lib`), use `$<BUILD_INTERFACE:...>` / `$<INSTALL_INTERFACE:...>` for include paths, and install `*Config.cmake`, `*ConfigVersion.cmake`, and `.pc` files via `GNUInstallDirs` and `CMakePackageConfigHelpers`.
- **Enforce a strictly one-way package include DAG**: lower packages (e.g. a socket-free protocol core) must never `#include` headers or link targets from higher packages. Verify with automated include/CMake boundary tests and standalone sub-package builds.
- **Keep build artifacts out of Git**: always build out-of-source (`cmake -B build`) and gitignore `build/` directories.

## Testing

- **Register every test executable with CTest** (`enable_testing()`, `add_test(...)`, fixtures where needed) and test both the C ABI from a genuine `.c` translation unit and C++ APIs from `.cpp` tests.
- **Exclude test-helper static libraries from coverage instrumentation** so production coverage reflects library code only.
- **Use sanitizers when investigating memory or concurrency bugs**: run with AddressSanitizer and UndefinedBehaviorSanitizer (`-fsanitize=address,undefined`) on debug builds whenever touching pointer arithmetic, parsing, or low-level buffers.
