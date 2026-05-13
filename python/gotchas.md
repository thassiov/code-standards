# Python — gotchas

Things real projects have been burned by. Every entry is concrete. No
theoretical "watch out for memory leaks" — only patterns that have
actually bitten us.

Organised by subsystem.

## Python language

- **Mutable default arguments retain state across calls.** `def f(x: list = [])`
  shares the same list across every call. Use `None` and check:
  `def f(x: list | None = None): x = [] if x is None else x`.
- **`@functools.lru_cache` on instance methods caches `self`.** The
  cache is per-class, but `self` is part of the key, so each instance
  caches separately AND prevents the instance from being garbage
  collected. Use `cached_property` for "compute once per instance" —
  never `lru_cache` on a method.
- **`dataclass` with mutable default**: `attribute: list = []` is a
  *class-level* default and shared across all instances. Use
  `field(default_factory=list)` instead.
- **`from __future__ import annotations`** changes annotations to
  strings — Pydantic v2 doesn't always introspect them correctly.
  Drop it on Python 3.12+ unless you have a specific reason; let
  annotations be real types.

## Type checking

- **`mypy --strict` complains about `kwargs` and dynamic class
  creation.** Real complaint — usually means a `TypedDict` or
  `Protocol` is the right answer.
- **`mypy` and Pydantic v2 both run the Pydantic mypy plugin.** Forgetting
  to add `pydantic.mypy` to `[[tool.mypy.plugins]]` makes valid Pydantic
  models look like they have wrong types. Symptom: "missing positional
  argument" on `Model(field=value)`.
- **`# type: ignore` without a code silences ALL errors.** Always
  `# type: ignore[arg-type]` with the specific error code. Bare
  ignores hide future regressions.
- **`Optional[T]` and `T | None` are equivalent but mixing them in
  one codebase breaks readers.** Pick `T | None`. Don't mix.

## asyncio

- **`asyncio.create_task(coro)` without saving the reference loses the
  task.** GC may eat it mid-execution. Always store: `_tasks.add(task);
  task.add_done_callback(_tasks.discard)`.
- **`asyncio.all_tasks()` includes the task that called it.** In a
  shutdown handler, cancelling all tasks cancels yourself. Filter:
  `for t in asyncio.all_tasks(): if t is not asyncio.current_task(): t.cancel()`.
- **`asyncio.run()` creates a new loop each call.** Don't call it from
  inside an already-running event loop — `RuntimeError`. Use
  `asyncio.get_event_loop()` or just `await`.
- **Mixing sync `requests.get()` into an async path blocks the entire
  loop.** Symptom: handlers stop responding for the duration of the
  call. Always `httpx.AsyncClient`.
- **`asyncpg.Connection` is not concurrency-safe.** Two coroutines
  awaiting on the same connection corrupt the protocol. Pool or
  serialise via `asyncio.Lock`.
- **`async for` over an SSE stream that never sends `done` hangs forever.**
  Always set a timeout on the connection (`httpx.AsyncClient(timeout=...)`)
  AND on the loop body. Two safety nets.
- **`asyncio.gather(...)` with `return_exceptions=False` cancels siblings on
  first failure.** That's usually what you want, but be aware — if
  you're processing a batch and want partial success, pass
  `return_exceptions=True` and handle results explicitly.

## Pydantic v2

- **`@field_validator` is a classmethod by convention; `@model_validator`
  is too.** Forgetting `@classmethod` works in v2 but generates a
  warning. Always add it.
- **`extra="ignore"` is the default.** Unknown fields silently drop.
  Use `extra="forbid"` on request shapes — surprise fields are bugs.
- **`Field(default_factory=lambda: ...)`** — the lambda doesn't take
  parameters. If you need `self` (you don't; it's pre-init), use
  `model_validator(mode='before')`.
- **`StrEnum` members render as their value in JSON.** That's good. But
  Pydantic compares as `JobStatus.PICKED == "picked"`, which works.
  Plain `Enum` does NOT compare to strings, which leads to silent
  bugs. Always `StrEnum` for finite vocabularies on the wire.
- **`model_dump()` vs `model_dump_json()`.** The first returns a dict;
  the second returns a JSON string. Easy to mix them up when chaining.
- **Discriminated unions need `discriminator=` on the Field**, not just
  a `Union`. Without it, Pydantic tries each variant in order and
  picks the first that validates — usually wrong.

## FastAPI

- **`Depends(get_X)` calls `get_X` once per request.** Caching is on
  you. If `get_X` is expensive, wrap it in `@lru_cache` or use a
  lifespan-scoped singleton.
- **Dependency overrides for tests**: `app.dependency_overrides[get_X] = lambda: mock_x`.
  Easy to forget the cleanup at end of test — leaks into other tests.
  Use a fixture with try/finally.
- **`TestClient(app)` does NOT run the lifespan context manager** by
  default. Use `with TestClient(app) as client:` — the `with` runs
  startup/shutdown. Subtle.
- **`response_model=` validates the response, which can hide bugs.**
  If your endpoint returns extra fields, they're silently dropped. Use
  `response_model_exclude_unset=True` only when you mean it.
- **CORS middleware order matters.** Add it before any other middleware
  that might short-circuit (auth, rate limiting). Otherwise OPTIONS
  preflights fail with a 401.

## uv

- **`uv add` without specifying a group adds to main deps.** Adding a
  test-only dep needs `--group dev`. Easy mistake: `uv add pytest` puts
  pytest into runtime deps.
- **`uv sync` removes packages not in the lockfile.** Manually
  `pip install`ing something in a uv environment is futile; next
  sync wipes it.
- **`uv.lock` merge conflicts are nasty.** Don't manually resolve. Run
  `uv lock` after merging the `pyproject.toml` changes.
- **`uv` defaults to the most recent compatible version range,** not
  the version when `pyproject.toml` was last edited. Lockfile is the
  reproducibility anchor — always commit it.

## pytest

- **Async fixtures need `@pytest_asyncio.fixture`, not `@pytest.fixture`.**
  Plain `@pytest.fixture` on an `async def` returns a coroutine, not
  the resource. Symptom: `AttributeError` deep in a test that expected
  the resource.
- **`pytest-asyncio`'s "auto" mode requires `asyncio_mode = "auto"`
  in `pyproject.toml`.** Without it, every async test needs
  `@pytest.mark.asyncio`. Symptom: `TypeError: cannot await coroutine`.
- **Module-level fixtures and `function` scope mismatches** silently
  pull fixtures into module scope. If a test seems to share state
  unexpectedly, check scopes.
- **`autouse=True` fixtures apply to every test in the conftest's
  scope.** Powerful, but a footgun if forgotten. Reserve for true
  global lifecycle (logging setup, etc.).
- **`MagicMock` returns a `MagicMock` from `await`.** Use `AsyncMock`
  for any coroutine you're mocking. Symptom: a method that returns
  `<MagicMock id=...>` instead of the value you set on `.return_value`.
- **`monkeypatch.setattr("module.attr", value)`** patches in the
  current process's namespace. If the code imports `attr` by name
  before the patch, the patch misses. Patch the import site.

## Coverage

- **Branch coverage is what matters.** A line-coverage report saying
  "100%" with an `if x:` block where only the `True` branch ever ran
  is lying to you. `branch = true` in `[tool.coverage.run]`.
- **Coverage of `if __name__ == "__main__"` blocks is impossible.**
  Add them to `exclude_lines`. Same for `if TYPE_CHECKING:`.
- **Tests testing tests** look at first like coverage. Strip `tests/`
  from `[tool.coverage.run].source`.

## Docker / containerisation

- **`python:3.12-slim` doesn't include build tools.** Wheels for pure-
  Python packages work; anything that compiles (e.g. `psycopg2`) needs
  `python:3.12` (full) or a multi-stage build.
- **Don't `COPY . .` in the Dockerfile.** Use `.dockerignore` aggressively;
  copying tests, docs, `.git/` etc. into the image is dead weight and
  may leak secrets.
- **Run as a non-root user.** `USER nobody` or a created user. Most
  base images run as root by default.
- **`HEALTHCHECK` interval matters.** Too aggressive (5s) hammers the
  container; too lazy (60s) delays failover. 15-30s for typical
  services.
- **`uv` in Docker: `--frozen` to fail if the lockfile is stale.**
  Otherwise CI silently installs different versions.

## Logging

- **`structlog.get_logger(__name__)` once per module, at module level.**
  Don't create loggers per-call.
- **Don't f-string into the log message.** `logger.info("upload {file_id}")`
  is wrong; `logger.info("upload received", file_id=file_id)` is right.
  Structured logs are key-value, not formatted strings.
- **`logger.exception(...)` inside `except:` captures the traceback.**
  Use it. `logger.error("oh no", error=str(e))` loses the stack.
- **`contextvars` are async-safe but per-task.** When you spawn a task
  with `create_task`, it inherits the *current* contextvars at task-
  creation time — subsequent `bind_contextvars` in the parent don't
  reach the child. Bind early.

## NOTIFY / LISTEN (Postgres)

- **`NOTIFY` doesn't support parameterised payloads.** You're stuck with
  string concatenation. Quote-double to escape, accept that the
  payload schema is fragile, and validate on receipt.
- **`LISTEN` connections can't be in the pool.** They block on
  notifications. Use a dedicated `asyncpg.Connection` for each
  channel.
- **Payload size limit is 8 KB.** Don't send full job state; send the
  ID and have the listener fetch.
- **The listener doesn't know about prior notifications** if it wasn't
  connected when they fired. NOTIFY is fire-and-forget. Use a
  polling backup if missed events are unacceptable.

## CI

- **`actions/cache` keys on `uv.lock` only work if the lockfile is
  committed.** Always commit `uv.lock`. Always.
- **`if: github.event_name == 'pull_request'`** runs the job only on
  PRs. Good for coverage; bad for fail-on-merge guards. Match the
  intent.
- **GitHub Actions secrets are environment-scoped.** A secret in
  Repository → Actions doesn't auto-flow to Environments (production,
  staging). Replicate per-environment as needed.
- **`workflow_dispatch` triggers don't fire on push.** If a workflow
  is meant to be manually runnable, both `workflow_dispatch:` AND
  `push:` need to be declared.

## What's intentionally NOT here

Gotchas about:

- **Django** — not used here.
- **Celery** — not used here.
- **SQLAlchemy** — used selectively; will get added to the relevant
  topic doc if it grows.
- **GIL contention** — we don't write CPU-bound multi-threaded Python.
  Not applicable to async I/O work.
- **Packaging for PyPI** — we don't publish. Internal use only.
