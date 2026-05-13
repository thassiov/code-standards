# HTTP client patterns

**Status:** stub — will harden as patterns are exercised across more
projects. Reference project: [echo](https://github.com/thassiov/echo)
(`echo/worker/broker_client.py`, `echo/worker/speaches_client.py`,
`echo/client/broker_client.py`).

For outbound HTTP from a Python service: talking to other services,
APIs, streaming endpoints.

## Recommended baseline

| Concern | Choice |
|---|---|
| Library | `httpx` |
| Sync vs async | Async (`httpx.AsyncClient`) — always |
| Timeouts | Always set — never default |
| Retries | Library-level (e.g. `httpx-retries`) for transient errors; queue-level for whole-job retries |
| Mocking in tests | `respx` |
| Streaming | `httpx.AsyncClient.stream(...)` or SSE via `httpx-sse` |

Why httpx over `requests` or `aiohttp`: httpx is async-first, has a
sync client for scripts, and the request/response API matches
`requests` closely. `aiohttp` is fine but less Pythonic in places.

## Patterns

### Client as async context manager

```python
class BrokerClient:
    def __init__(self, base_url: str, timeout: float = 300.0) -> None:
        self._base_url = base_url
        self._client = httpx.AsyncClient(
            base_url=base_url,
            timeout=httpx.Timeout(connect=10.0, read=timeout, write=timeout, pool=5.0),
        )

    async def __aenter__(self) -> BrokerClient:
        return self

    async def __aexit__(self, *exc) -> None:
        await self._client.aclose()
```

Always close. Always set granular timeouts (connect / read / write /
pool acquisition). The "request timeout" most people set is just `read`,
which doesn't help if connect hangs.

### Multipart uploads

```python
async def upload(self, audio_path: Path, options: dict) -> UploadResponse:
    with audio_path.open("rb") as f:
        response = await self._client.post(
            "/upload",
            files={"file": (audio_path.name, f, "audio/wav")},
            data={"options": json.dumps(options)},
        )
    response.raise_for_status()
    return UploadResponse.model_validate(response.json())
```

`files=` for files, `data=` for form fields. JSON-serialised options
go in `data`, not `json=`, because the endpoint is multipart.

### Streaming downloads

```python
async def download(self, file_id: str, dest: Path) -> None:
    async with self._client.stream("GET", f"/files/{file_id}/source") as response:
        response.raise_for_status()
        with dest.open("wb") as f:
            async for chunk in response.aiter_bytes(chunk_size=65536):
                f.write(chunk)
```

Don't load large responses into memory. `aiter_bytes` with a 64 KB
chunk is the sane default.

### SSE consumption

```python
import httpx_sse

async def transcribe_streaming(self, audio: bytes, on_progress: Callable) -> dict:
    async with httpx_sse.aconnect_sse(
        self._client,
        "POST",
        "/v1/audio/transcriptions",
        files={"file": ("audio.wav", audio)},
        data={"stream": "true", "response_format": "verbose_json"},
    ) as event_source:
        result = {}
        async for event in event_source.aiter_sse():
            if event.event == "transcript.segment":
                await on_progress(json.loads(event.data))
            elif event.event == "transcript.done":
                result = json.loads(event.data)
                break
        return result
```

Always exit the loop on `*.done`. Always handle "stream ended without
done" — usually means the server crashed mid-stream; raise.

### Error handling

```python
try:
    response = await self._client.get(url)
    response.raise_for_status()
except httpx.HTTPStatusError as e:
    raise BrokerError(f"broker returned {e.response.status_code}", e.response.status_code) from e
except httpx.RequestError as e:
    raise BrokerError(f"broker unreachable: {e}") from e
```

Wrap both `HTTPStatusError` (4xx/5xx) and `RequestError` (network
issues) as the domain exception. Preserve `from e` so the original
traceback survives.

### Retries

`httpx-retries` (`httpx.AsyncHTTPTransport` with a retry transport)
handles transient network errors and 5xx with exponential backoff:

```python
transport = httpx.AsyncHTTPTransport(retries=3)
client = httpx.AsyncClient(transport=transport, ...)
```

Don't write your own retry loops; the library is correct about jitter
and Retry-After headers.

What NOT to retry:
- 4xx errors (client bug, retrying won't help)
- Idempotent failures inside the retry window (e.g. POST that already
  succeeded but the response was lost — retrying creates a duplicate)
  Use idempotency keys at the application level for those.

### Mocking in tests

```python
import respx
from httpx import Response

@respx.mock
async def test_upload_success(client: BrokerClient) -> None:
    respx.post("http://broker.test/upload").mock(
        return_value=Response(202, json={"job_id": 42, "file_id": "abc"}),
    )
    result = await client.upload(Path("test.wav"), options={})
    assert result.job_id == 42
```

Mock at the URL. Don't `monkeypatch` the client's internals — that
tests the test, not the code.

## Cross-references

- [`general.md §8`](../general.md#8-async-discipline) — async discipline
- [`tests.md §6`](../tests.md#6-async-test-specifics) — async tests
- [`fastapi.md`](fastapi.md) — server-side complement

## Open questions

- **Connection pooling tuning.** `httpx`'s defaults are reasonable
  but production scale might need adjustment. No real numbers yet.
- **Circuit breakers.** None of the personal projects need one; if a
  call to a flaky service starts to dominate, revisit.
- **OpenTelemetry tracing.** Not wired up. If/when the homelab gets a
  tracing stack, instrument with `opentelemetry-instrumentation-httpx`.
