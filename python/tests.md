# Python — tests

The discipline that keeps regressions out. Same standards as the rest
of the codebase: opinionated, no per-project re-evaluation.

## 1. Framework choice

**pytest.** With `pytest-asyncio` for async, `pytest-cov` for coverage,
`pytest-timeout` so a hung test doesn't wedge CI.

Not `unittest`. Not `nose`. Not bespoke runners.

Why pytest: fixture system that scales, plugin ecosystem, async support
is mature, output is human-readable, `-x` and `-k` and `--lf` mean fast
inner loops.

## 2. Test placement

### Single-component project

```
project/
├── src/project/
│   ├── module_a.py
│   └── module_b.py
└── tests/
    ├── conftest.py
    ├── test_module_a.py
    └── test_module_b.py
```

Tests are at repo root, not next to source. Mirror the package layout
in `tests/` if the package grows subdirs.

### Multi-component project (like echo)

```
project/
├── broker/
│   ├── main.py
│   └── tests/
│       ├── conftest.py
│       ├── test_main.py
│       └── test_routes_upload.py
├── worker/
│   └── tests/
└── tests/                      # cross-component only
    ├── conftest.py
    ├── integration/
    │   ├── conftest.py
    │   └── test_upload_flow.py
    └── e2e/
        ├── conftest.py
        └── test_echo_e2e.py
```

Component-level unit tests live next to the component
(`<component>/tests/`). Cross-component integration and end-to-end live
at repo root in `tests/integration/` and `tests/e2e/`.

**Don't mix.** Don't pull component tests into the cross-component
runner — fixture scopes collide and one component's mock leaks into
another's "integration" run. Keep them separated; the Makefile runs
both.

## 3. Framework config

In `pyproject.toml` (see `tooling.md §1` for the full template):

```toml
[tool.pytest.ini_options]
minversion = "8.0"
asyncio_mode = "auto"
addopts = [
    "-v",
    "--tb=short",
    "--strict-markers",
    "--strict-config",
    "-x",
    "--ignore=tests/e2e",
]
testpaths = ["broker/tests", "worker/tests", "client/tests"]
timeout = 30
timeout_method = "thread"
markers = [
    "unit: fast, no I/O",
    "integration: requires running services",
    "e2e: full stack via docker compose",
    "slow: > 1s, opt-in",
]
```

Key knobs:

- **`asyncio_mode = "auto"`** — every `async def test_*` is automatically
  marked. No `@pytest.mark.asyncio` boilerplate.
- **`--strict-markers`** — typos in `@pytest.mark.foo` fail loudly.
- **`-x`** — stop after first failure. Override locally with `-x0` or
  remove from `addopts` if you want full runs. CI runs the full set
  (override via flag).
- **`--ignore=tests/e2e`** — E2E is opt-in. Default `pytest` is unit.
  Run E2E via `make test-e2e` or `pytest tests/e2e/` explicitly.
- **`timeout = 30`** with `thread` method — async tests can hang on
  awaited Futures; signal-based timeout doesn't fire inside async.
  Thread method does.

## 4. Test structure — what good looks like

### Unit test (no I/O, no services)

```python
# broker/tests/test_models.py
import pytest

from broker.models import JobStatus, parse_job_id


class TestJobStatus:
    def test_terminal_states(self) -> None:
        assert JobStatus.SUCCESSFUL.is_terminal()
        assert JobStatus.FAILED.is_terminal()
        assert JobStatus.CANCELED.is_terminal()
        assert not JobStatus.QUEUED.is_terminal()
        assert not JobStatus.PICKED.is_terminal()


@pytest.mark.parametrize(
    ("payload", "expected"),
    [
        (b'{"job_id": 1}', 1),
        (b'{"job_id": "1"}', 1),
        (b'{"job_id": 999999}', 999999),
    ],
)
def test_parse_job_id_valid(payload: bytes, expected: int) -> None:
    assert parse_job_id(payload) == expected


@pytest.mark.parametrize("payload", [b"", b"{}", b"not json", b'{"job_id": "abc"}'])
def test_parse_job_id_invalid(payload: bytes) -> None:
    with pytest.raises(ValueError):
        parse_job_id(payload)
```

Rules visible above:
- One concept per test class (group related cases).
- Parametrize over data; don't write 10 near-identical tests.
- `pytest.raises` for expected errors; assert on the exception type, not
  the message string (messages drift).

### Async unit test

```python
# worker/tests/test_speaches_client.py
import pytest
import respx
from httpx import Response

from worker.speaches_client import SpeachesClient


@pytest.fixture
def client() -> SpeachesClient:
    return SpeachesClient(base_url="http://speaches.test", whisper_model="test/model")


@respx.mock
async def test_check_health_ok(client: SpeachesClient) -> None:
    respx.get("http://speaches.test/health").mock(return_value=Response(200))
    assert await client.check_health() is True


@respx.mock
async def test_check_health_503(client: SpeachesClient) -> None:
    respx.get("http://speaches.test/health").mock(return_value=Response(503))
    assert await client.check_health() is False
```

- `respx` is the canonical httpx mock — same library used for production
  client code.
- Async tests are plain `async def`; `asyncio_mode = "auto"` handles
  the rest.
- Mock at the HTTP boundary, not by patching `SpeachesClient.check_health`
  itself. Patching the system under test defeats the test.

### Integration test (real DB, real broker)

```python
# tests/integration/test_upload_flow.py
import pytest


@pytest.mark.integration
async def test_upload_creates_pending_job(
    http_client, broker_url, sample_audio, clean_db
) -> None:
    response = await http_client.post(
        f"{broker_url}/upload",
        files={"file": ("sample.wav", sample_audio, "audio/wav")},
        data={"options": '{"language": "en"}'},
    )

    response.raise_for_status()
    body = response.json()

    assert "job_id" in body
    assert isinstance(body["job_id"], int)
    assert body["status"] == "queued"
```

- `@pytest.mark.integration` marker. Skipped by default unless the
  `services_available` fixture (session-scoped) confirms broker + PG
  are up.
- `clean_db` is a function-scoped fixture that wipes state before each
  test (see `tests/integration/conftest.py` template below).
- Use the real HTTP path. Don't mock the broker in integration tests —
  that's what unit tests are for.

## 5. Rules

- **One assertion concept per test.** Multiple `assert` statements on
  the same logical thing are fine (`assert x.status == "ok"; assert
  x.payload == [...]`). Multiple `assert` statements on different
  concepts means you should split the test.
- **No shared mutable state between tests.** Fixtures with scope=`function`
  unless there's a measurable performance reason to widen.
- **Test names describe the assertion, not the input.** `test_parse_job_id_invalid`
  beats `test_empty_bytes`. The parametrize id covers the input.
- **No `if` statements in test bodies** for production-conditional logic.
  If different cases need different assertions, parametrize or split.
- **No `try/except` in test bodies** unless asserting on the exception.
  `pytest.raises` is how you assert errors.
- **Mock at the boundary the system under test crosses.** For `BrokerClient`,
  mock `httpx`. For an endpoint, use `TestClient`. Don't mock internals.
- **Don't mock what you don't own.** If the stdlib `pathlib` or Pydantic
  is involved, exercise it. Mocking it is fragile and tests the mock,
  not the code.

## 6. Async-test specifics

- `asyncio_mode = "auto"` removes the need for `@pytest.mark.asyncio`.
- Fixtures that yield async resources: use `pytest_asyncio.fixture`
  (not plain `pytest.fixture`):

  ```python
  import pytest_asyncio

  @pytest_asyncio.fixture
  async def broker_pool() -> AsyncGenerator[asyncpg.Pool, None]:
      pool = await asyncpg.create_pool(...)
      yield pool
      await pool.close()
  ```

- **Don't write your own event loop.** No `asyncio.new_event_loop()` in
  tests. pytest-asyncio manages it.
- **`AsyncMock` for async functions** (not `MagicMock`). A `MagicMock`
  returns a Mock from an `await`, which usually breaks downstream
  asserts in confusing ways.

  ```python
  from unittest.mock import AsyncMock

  job_service = AsyncMock(spec=JobService)
  job_service.create_job.return_value = 42
  ```

- **Mock async iterators**: `__aiter__` and `__anext__` are tricky.
  Easier:

  ```python
  async def fake_stream():
      yield {"event": "transcript.segment", "data": "..."}
      yield {"event": "transcript.done", "data": "..."}

  client.transcribe_streaming = fake_stream
  ```

## 7. Fixtures vs factories

**Fixtures** when the same setup is shared across many tests and tears
down predictably.

**Factories** when the setup is shaped per test. Express the factory as
a fixture that returns a callable:

```python
@pytest.fixture
def make_audio_info() -> Callable[..., AudioInfo]:
    def _make(
        duration: float = 60.0,
        sample_rate: int = 16000,
        channels: int = 1,
        **overrides,
    ) -> AudioInfo:
        return AudioInfo(
            duration=duration,
            sample_rate=sample_rate,
            channels=channels,
            **overrides,
        )

    return _make


def test_thing(make_audio_info: Callable[..., AudioInfo]) -> None:
    info = make_audio_info(duration=120.0)
    ...
```

This beats `@pytest.fixture` per shape. One factory, many shapes,
explicit overrides per test.

For Pydantic models, **don't shadow validation in factories**. The
factory uses the real constructor. If the model gains a new required
field, every callsite that doesn't pass it fails — which is what you
want.

## 8. Conftest scope and layout

One conftest per directory, scoped to that directory.

| Conftest | What it holds |
|---|---|
| `tests/conftest.py` (or `<component>/tests/conftest.py`) | Fixtures used by every test under that tree |
| `tests/integration/conftest.py` | Service-availability checks, DB connection, `clean_db`, helper functions like `wait_for_job_completion` |
| `tests/e2e/conftest.py` | Marker registration, E2E-specific lifecycle. **Don't inherit integration fixtures wholesale** — that couples the two. Restate fixtures explicitly. |

**Conftest doesn't grow indefinitely.** If a conftest exceeds ~300
lines, split it: one module per fixture group, imported from
`conftest.py`.

**Don't import test modules from conftest.** Conftest is the dependency
root; reversing the arrow breaks pytest's discovery.

## 9. Mocking discipline

- **`unittest.mock.AsyncMock` / `MagicMock`** for in-process objects.
  Always pass `spec=` so attribute typos are caught:

  ```python
  mock_storage = MagicMock(spec=StorageService)
  ```

- **`respx`** for `httpx` clients. Same library is used by production
  code's tests for SpeachesClient and BrokerClient.
- **`pytest_httpserver`** when you need a real HTTP server (rare; use
  `respx` first).
- **Don't `monkeypatch` modules that are part of your own code.** If
  you find yourself doing `monkeypatch.setattr("broker.services.thing")`,
  you're testing implementation, not behaviour. Pass dependencies in.

## 10. Test database / external services

Three layers, pick one per test class:

| Layer | When | How |
|---|---|---|
| In-process fake | Unit tests | `AsyncMock(spec=...)`, in-memory dicts, frozen-time helpers |
| Containerised dependency | Integration tests | `docker compose` brings up PG / queue / mock-speaches; tests connect to localhost:NNNN |
| Full stack | E2E tests | Same compose plus broker + worker as services |

For integration tests:

- **`services_available` (session scope)** — wait-for-healthy at the
  start of the session. If a service isn't up, fail loudly, don't
  silently skip. Skipping turns a missing service into a green build.
- **`clean_db` (function scope)** — wipe state before each test, inside
  a transaction with rollback on error so cleanup failures don't
  silently corrupt subsequent tests:

  ```python
  @pytest.fixture
  async def clean_db(db_connection: asyncpg.Connection) -> AsyncGenerator[None, None]:
      async with db_connection.transaction():
          # Drop in FK-safe order — children first.
          for table in TEST_TABLES_REVERSE_FK_ORDER:
              await db_connection.execute(f"DELETE FROM {table}")
      yield
      async with db_connection.transaction():
          for table in TEST_TABLES_REVERSE_FK_ORDER:
              await db_connection.execute(f"DELETE FROM {table}")
  ```

- **Helper functions, not fixtures, for polling.** `wait_for_job_completion(job_id, timeout=30)`
  is called explicitly from tests. Lets each test pick its own
  timeout.

## 11. Coverage philosophy

`pytest-cov` with `branch=true`, **75% floor**.

Goal isn't 100%. Goal is: every meaningful branch of every public
function is exercised, and every error path returns a controlled error.
A function with one logical branch and one assertion that hits its
return path is well-tested at 100%; a function with 12 branches at
80% coverage is poorly tested.

Read the coverage report for **branches missed**, not lines missed.
Lines tell you "we executed this code"; branches tell you "we exercised
the decisions in this code".

Excluded from coverage (in `tooling.md §1`):
- `tests/` — testing tests is overkill
- `__main__.py` — entry-point boilerplate
- `log.py` — logging plumbing, hard to test, low value

## 12. End-to-end tests

Separate runner, opt-in (`make test-e2e`). What they cover:

- The full pipeline from client → broker → DB → worker → speaches mock
  → results download.
- Happy path AND one failure mode per stage.
- Not exhaustive — that's what unit and integration are for. E2E
  catches the *seams* between components.

What they DON'T cover:
- Specific Pydantic field validation (unit)
- Database constraint behaviour (unit / integration)
- HTTP error code edge cases (unit)
- Performance / load (separate concern, separate suite)

E2E tests have their own conftest with their own service-lifecycle
fixtures. They do NOT import from `tests/integration/conftest.py` —
the boundary keeps the two suites independent.

## 13. Cross-reference

[`testing-standards.md`](../testing-standards.md) describes how this
standards doc itself gets tested before promotion. That's separate
from the testing rules you apply to your own code — but worth a read
if you ever revise this file.
