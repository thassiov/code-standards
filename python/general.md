# Python — general

The non-negotiable baseline. Read this before anything else.

## 1. Language version

**Python 3.12+ only.** Pin in `pyproject.toml`:

```toml
[project]
requires-python = ">=3.12"
```

No 3.11 fallbacks. No `from __future__ import annotations` to backport
features. If you need a feature that arrived later than 3.12, bump the
floor.

Why 3.12: stable PEP 695 type parameter syntax, real `typing.override`,
fixed asyncio task-group semantics, mature `tomllib` in stdlib. Anything
older means weaker type checking.

## 2. Package manager

**`uv`.** Not pip, not poetry, not pipenv.

- Single binary, fast resolver, modern lockfile (`uv.lock`).
- Native support for dependency groups (`uv sync --group dev`).
- Reproducible installs in CI (`uv sync --frozen`).

Commit `uv.lock`. Never `pip-compile` or `requirements.txt` (except as a
generated export from `uv` for places that demand it, e.g. some Docker
base images — and even then, generate on build, don't hand-edit).

## 3. Repo layout

### Single-component project

```
project/
├── pyproject.toml
├── uv.lock
├── README.md
├── CLAUDE.md                  # if there are project conventions
├── .python-version            # uv reads this
├── .gitignore
├── .ruff.toml                 # optional — can live in pyproject.toml
├── Makefile                   # see tooling.md
├── src/
│   └── project/
│       ├── __init__.py
│       ├── __main__.py        # if there's a CLI entry
│       ├── main.py            # app factory / orchestration
│       ├── config.py          # pydantic-settings
│       ├── log.py             # structlog setup
│       └── ...
└── tests/
    ├── conftest.py
    └── test_*.py
```

The `src/` layout is non-negotiable for any project with tests — it
prevents tests from importing the not-yet-installed working tree by
accident.

### Multi-component project (monorepo, like echo)

```
project/
├── pyproject.toml             # single workspace pyproject
├── uv.lock
├── Makefile
├── broker/                    # component package
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   └── tests/                 # component-level tests
│       ├── conftest.py
│       └── test_*.py
├── worker/                    # component package
│   ├── __init__.py
│   ├── main.py
│   └── tests/
├── client/                    # component package
│   └── ...
├── shared/                    # shared code, used by 1+ components
│   ├── __init__.py
│   └── audio.py
├── tests/                     # cross-component / e2e tests only
│   ├── conftest.py
│   ├── integration/
│   └── e2e/
└── docs/
```

Component-level tests live next to the component. Cross-component
integration and E2E tests live at repo root. Don't mix the two — when
component tests get pulled into the integration runner, fixture scope
problems start.

### What goes where

- `main.py` — entry / orchestration. Imports config, sets up logging,
  starts the loop or app. Never has business logic.
- `config.py` — `pydantic-settings.BaseSettings` subclass only. One
  class per process.
- `log.py` — structlog configuration. One function: `configure_logging(settings)`.
- `routes/` — FastAPI routers, one file per resource. Re-export from
  `routes/__init__.py`.
- `services/` — async business-logic classes. One singleton getter per
  service (`get_X_service()`).
- `models.py` — Pydantic request/response shapes. Not SQLAlchemy. Not
  DB rows.
- Anything bigger than 500 lines wants splitting. Three is a smell
  threshold for nesting under any package.

## 4. File and identifier naming

| Thing | Convention |
|---|---|
| Modules | `snake_case.py` |
| Packages | `snake_case/` with `__init__.py` |
| Classes | `PascalCase` |
| Functions, methods | `snake_case` |
| Constants | `SCREAMING_SNAKE_CASE` |
| Private | `_prefix` |
| Type aliases | `PascalCase` (no `_t` suffix, no `T` prefix) |
| Pydantic models | `<Verb><Noun>` for requests/responses (`UploadResponse`, `JobDetail`); plain noun for domain types (`AudioInfo`, `Chunk`) |
| Enum members | `SCREAMING_SNAKE_CASE` even for `StrEnum` (the string value can be lowercase or kebab-case) |
| Test files | `test_<unit>.py` matching `<unit>.py` |
| Test classes | `Test<ClassName>` |
| Test functions | `test_<behavior_being_asserted>` |
| ENV variables | `SCREAMING_SNAKE_CASE` with project prefix (`ECHO_WORKER_DATABASE_URL`) |

Always import from the package, not the file:

```python
# bad
from broker.routes.upload import upload_router

# good
from broker.routes import upload_router       # via routes/__init__.py
```

Re-export at the package boundary. Don't reach into submodules.

## 5. Type annotations

**Annotate everything.** Public function signatures, instance attributes,
class variables. `mypy --strict` is the goal; see `tooling.md` for the
config.

Rules:
- No bare `Any`. Use `object` if you truly don't know; use a `TypeVar`
  if you need polymorphism; use `unknown`-style with a runtime check
  (`isinstance`) when bridging from untyped code.
- No `Optional` — use the union pipe: `int | None`, not `Optional[int]`.
- Use built-in generics: `list[int]`, `dict[str, T]`, `tuple[int, ...]`.
  Never `List`, `Dict`, `Tuple` from `typing`.
- `Callable[..., T]` is acceptable; prefer `Protocol` for anything that
  needs structural typing.
- Use `TYPE_CHECKING` imports for circular-dependency annotations:

  ```python
  from typing import TYPE_CHECKING

  if TYPE_CHECKING:
      from broker.services.storage import StorageService
  ```

- `# type: ignore[<code>]` is allowed when stubs are wrong. **Always
  include the error code.** Bare `# type: ignore` is forbidden.
- A `cast()` or `assert isinstance(...)` should be paired with a comment
  explaining the narrowing.

## 6. Pydantic discipline (v2 only)

Everything that comes in from outside the process gets validated by a
Pydantic model:

- HTTP request bodies, query params (via FastAPI)
- HTTP response bodies (via `response_model=`)
- Environment / config (`pydantic-settings`)
- JSON payloads from the wire (`Model.model_validate_json(...)`)
- Database rows that cross a public boundary

Inside the process, plain dataclasses or attrs are fine.

Conventions:
- One Pydantic file per package boundary (`models.py`).
- Use `model_config = ConfigDict(frozen=True, extra="forbid")` on
  request shapes — extras silently dropped is a foot-gun.
- For settings: `env_prefix="ECHO_<COMPONENT>_"`, never share prefixes
  across components.
- `StrEnum` for short, finite vocabularies that flow over the wire
  (job status, output format). Not plain `Enum` — string comparison
  breaks otherwise.
- Computed fields (`@computed_field`) for derived values. Validators
  (`@field_validator`) for shaping; no business logic.
- Discriminated unions via `Field(discriminator=...)` when the same
  endpoint accepts variant payloads.

## 7. Errors

- **Custom exception hierarchy per package.** Each package has a base
  exception:

  ```python
  class BrokerError(Exception): pass
  class FileProcessingError(BrokerError): pass
  class StorageError(BrokerError): pass
  ```

- **No bare `except`.** No bare `except Exception:` either, unless it's
  a clearly justified outermost handler — and even then, log with
  `logger.exception(...)` (which captures traceback), don't swallow.
- **Don't return `None` for failure.** Raise. The exception
  hierarchy is for legitimate errors; falsey returns are for legitimate
  emptiness (no rows match).
- **`assert` is for invariants you're sure can't fail.** It's not for
  input validation — `assert` can be stripped with `python -O`.
  Validate explicitly and raise.

## 8. Async discipline

asyncio-first for I/O. Sync allowed for pure-CPU or tiny scripts.

Rules:
- **`async def` for every function that does I/O.** No mixing
  `requests.get()` into an async path — use `httpx.AsyncClient`.
- **No `asyncio.run()` outside the entry point.** One per process, in
  `main.py` or `__main__.py`. Anywhere else creates and tears down an
  event loop and bites you in a server context.
- **Connections that hold state need `async with`.** Database pools,
  HTTP clients, subprocess wrappers. Lifespan-managed at the app /
  process level.
- **Background tasks**: always store the reference. Bare
  `asyncio.create_task(f())` lets the task be GC'd mid-execution.
  Pattern:

  ```python
  _tasks: set[asyncio.Task] = set()

  task = asyncio.create_task(do_thing())
  _tasks.add(task)
  task.add_done_callback(_tasks.discard)
  ```

- **One `asyncio.Lock` per shared resource that needs serialization.**
  asyncpg connections, anything that's documented "do not use
  concurrently."
- **Cancel scope discipline**: in a signal handler, target the
  specific tasks you want cancelled. `asyncio.all_tasks()` is too
  broad — it'll catch the metrics server and other infrastructure.

## 9. Logging

`structlog` is the only logger. Standard library `logging` is for
configuration glue, not for direct use.

- One `configure_logging(settings)` at startup. Sets the JSON / console
  formatter based on env.
- Get a logger per module: `logger = get_logger(__name__)`. Never
  `print()`.
- Log entries are key-value pairs:
  `logger.info("upload received", file_id=str(file_id), size_bytes=n)`.
  Never f-string interpolation into the message.
- Errors: `logger.exception(...)` inside an `except` block — captures
  the traceback. `logger.error(...)` without exception context is
  fine elsewhere.
- Bind request context with `contextvars` — FastAPI middleware should
  bind `request_id`, `job_id` etc. at the top of the request.

## 10. Imports

- Standard library, then third-party, then first-party. Single blank
  line between groups. `ruff` enforces this (`I` rules).
- No relative imports below the package root. `from . import ...` is
  fine inside a package; `from .. import ...` is forbidden — that's
  a layering smell.
- `__init__.py` re-exports the package's public surface. Internal
  modules stay underscore-prefixed or not re-exported.
- Avoid circular imports by deferring with `TYPE_CHECKING` (see §5).

## 11. Concurrency primitives

- `asyncio.Queue` for producer/consumer.
- `asyncio.Lock` / `asyncio.Semaphore` when needed.
- `asyncio.TaskGroup` (Python 3.11+) for "do N things, all must succeed".
- Don't use `threading` unless you have a specific reason
  (subprocess-driver pattern, library that's sync-only). If you do,
  document why at the call site.
- `multiprocessing` is a heavy hammer — usually `concurrent.futures.ProcessPoolExecutor`
  via `asyncio.run_in_executor` is what you actually want.

## 12. What goes in `pyproject.toml`

Everything that can. See `tooling.md` for the canonical template.

- `[project]` — name, version, dependencies, dev-deps
- `[project.scripts]` — entry-point binaries
- `[tool.ruff]` — lint + format config
- `[tool.mypy]` — type config
- `[tool.pytest.ini_options]` — pytest config
- `[tool.coverage.*]` — coverage config

No separate `setup.cfg`. No `mypy.ini`. No `pytest.ini`. Everything in
one file, version-controlled together with the code that produced
those choices.
