# Python Conventions

## Strictness Posture

We target modern Python (3.11+) with strict static typing, unified Ruff linting/formatting, and `src/`-layout packages configured through `pyproject.toml`. Items are marked:

- *(lint)* — `ruff check` flags it.
- *(format)* — `ruff format --check` flags it.
- *(type-check)* — `mypy` (`strict = true`) rejects it.
- Unmarked — a convention or judgment call that no tool checks. These need the most care.

Run the repository's documented CI gates from the workspace root inside the project virtual environment before declaring work complete:

```sh
ruff check packages tests scripts
ruff format --check packages tests scripts
mypy packages/*/src
pytest --cov
```

Match the exact paths in `.github/workflows/*` or `pyproject.toml`. Recommended baseline in root `pyproject.toml`:

```toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]

[tool.mypy]
python_version = "3.11"
strict = true
```

## Type Safety and Modern Python (3.11+)

- **Start every module with `from __future__ import annotations`** for clean forward references and consistent annotation evaluation.
- **Annotate every function, method, and return type** *(type-check)*, including `-> None`.
- **Ship a PEP 561 `py.typed` marker** inside every typed package (`src/<pkg>/py.typed`) and include `"Typing :: Typed"` in package classifiers so downstream type checkers trust the annotations.
- **Use modern built-in generics and union syntax** *(lint — Ruff `UP`)*: write `list[str]`, `dict[str, int]`, and `str | None` rather than `typing.List`, `typing.Dict`, or `typing.Optional`.
- **Import abstract collections from `collections.abc`** (`Sequence`, `Mapping`, `Iterable`, `Callable`), not `typing`.
- **Contain `Any` and type suppressions**:
  - Reserve `Any` for genuine dynamic boundaries (untyped JSON decoding, arbitrary wire payloads) and narrow to concrete types or `Protocol`s at the edge.
  - Never write a bare `# type: ignore` or `# noqa`. Always name the exact error or rule code (`# type: ignore[no-any-return]`, `# noqa: S310`) and only on the specific line that requires it.
  - Isolate untyped third-party libraries in scoped `[[tool.mypy.overrides]]` entries in `pyproject.toml` rather than relaxing global strictness.

## Data Modeling, Interfaces, and Secrets

- **Use `@dataclass`** for structured data models, adding `frozen=True, slots=True` for immutable value objects.
- **Use `typing.Protocol`** for structural interfaces and `enum.StrEnum` for string-valued enumerations.
- **Use keyword-only optional arguments** (`*, timeout: float = 30.0, token: str = ""`) after core positional parameters so call sites remain clear and backward-compatible to extend.
- **Redact secrets from `repr()`**: mark sensitive fields on dataclasses (auth tokens, private keys, chain codes) with `field(repr=False)` so tracebacks and logs never print secret values.
- **Raise specific exceptions** (`ValueError`, `TypeError`, `RuntimeError`, or custom domain subclasses). Never write a bare `except:`; catch the narrowest exception type you can handle.

## Async and I/O

- **Keep async and sync APIs distinct and non-blocking**: never call blocking network or disk I/O inside an `async def` hot path.
- **Set explicit timeouts and manage client lifecycles**: support `async with` / `with` context managers on clients (e.g., `httpx.AsyncClient` / `httpx.Client`). Close clients that your object created, and never close a caller-injected client you do not own.
- **Read and write text files with explicit `encoding="utf-8"`** so behavior is identical on Windows, macOS, and Linux.

## Packaging, Workspaces, and Environments

- **Use `src/` layout with `hatchling`** (`packages/<pkg>/src/<import_name>/`) so tests import the installed package rather than accidentally shadowing it from the repo root.
- **Declare `__all__` explicitly** in every public `__init__.py` to define the package's supported export surface and keep re-exports intentional.
- **Keep multi-package workspaces strictly one-way (DAG)**: lower foundation libraries must never import higher client/app packages. Enforce boundaries with an `ast`-based test in root `tests/`.
- **Always work inside the repository's virtual environment** (`.venv` via `pip install -e ...`, or `uv` if the repo uses `uv.lock`). Never install packages into global/system Python, and never commit `.venv/`, `__pycache__/`, `.mypy_cache/`, `.pytest_cache/`, or `.ruff_cache/`.

## Testing

- **Use `pytest`** with `pytest-asyncio` (`asyncio_mode = "auto"`) and `pytest-cov` (`branch = true`).
- **Exclude test-helper subpackages from coverage** (`[tool.coverage.run] omit = ["*/testing/*"]`) and exclude type-only/overload blocks (`if TYPE_CHECKING:`, `@overload`) so production coverage reflects executable runtime code (see [Coverage Strategy](testing.md#coverage-strategy)).
- **Keep unit tests offline and deterministic**: use `tmp_path`, `monkeypatch`, and in-memory HTTP transports (`httpx.MockTransport` / ASGI hooks) instead of live network calls.
