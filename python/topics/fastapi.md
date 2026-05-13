# FastAPI HTTP services

**Status:** stub — will harden as patterns are exercised across more
projects. Reference project: [echo broker](https://github.com/thassiov/echo)
(`echo/broker/`).

For broker-style services: file uploads, async job orchestration, SSE
streaming, multipart handling. If you're writing a CRUD-only REST API,
most of this still applies; the SSE / streaming bits won't.

## Recommended baseline

| Concern | Choice |
|---|---|
| Web framework | FastAPI |
| Validation | Pydantic v2 (FastAPI does this for you) |
| ASGI server | uvicorn (single worker) or `uvicorn --workers N` for prod |
| DB driver | asyncpg (raw) for new code; SQLAlchemy 2.0 async only if ORM features are needed |
| HTTP client (outbound) | httpx async |
| Logging | structlog with `contextvars` middleware |
| OpenAPI | use what FastAPI generates; don't hand-write |
| SSE | `sse-starlette` (`EventSourceResponse`) |
| Multipart | FastAPI's built-in `UploadFile`; for large files set `max_request_size` |

## Patterns

### App factory + lifespan

One factory in `main.py`. Use `lifespan` context manager for startup
and shutdown — not `@app.on_event` (deprecated):

```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    settings = get_settings()
    configure_logging(settings)
    await init_pool(settings)
    listener = await start_progress_listener()
    try:
        yield
    finally:
        await stop_progress_listener(listener)
        await close_pool()


app = FastAPI(lifespan=lifespan, ...)
```

### Routers, one per resource

`broker/routes/upload.py`, `broker/routes/jobs.py`, etc. Each file
exposes a `router = APIRouter(prefix="/jobs", tags=["jobs"])`. The
package `__init__.py` re-exports them. `main.py` does
`app.include_router(jobs_router)`.

### Dependency injection

For shared service instances, use a `Depends(get_service)` singleton:

```python
@router.post("/upload")
async def upload_endpoint(
    file: UploadFile = File(...),
    options: str = Form(...),
    file_processor: FileProcessor = Depends(get_file_processor),
    job_service: JobService = Depends(get_job_service),
) -> UploadResponse: ...
```

The `get_X` functions return singletons; FastAPI caches the result
per-request, but the underlying instance is shared across requests.

### Error handling

Domain exceptions raise; a global exception handler converts them:

```python
@app.exception_handler(BrokerError)
async def broker_error_handler(request: Request, exc: BrokerError) -> JSONResponse:
    logger.warning("broker error", error=str(exc), path=request.url.path)
    return JSONResponse(status_code=400, content={"error": str(exc)})
```

Don't let domain exceptions become 500s by accident — every custom
exception type should have a handler or inherit from one that does.

### Request-scoped context

Bind `request_id`, `path`, etc. into structlog contextvars at the start
of every request:

```python
@app.middleware("http")
async def request_context(request: Request, call_next):
    request_id = str(uuid.uuid4())
    with structlog.contextvars.bound_contextvars(
        request_id=request_id, path=request.url.path
    ):
        return await call_next(request)
```

### Streaming responses

For SSE, use `EventSourceResponse` from `sse-starlette`:

```python
@router.get("/jobs/{job_id}/progress/stream")
async def stream_progress(job_id: int) -> EventSourceResponse:
    async def event_generator():
        while True:
            progress = await get_progress(job_id)
            yield {"event": "progress", "data": progress.model_dump_json()}
            if progress.is_terminal():
                break
            await asyncio.sleep(0.5)

    return EventSourceResponse(event_generator())
```

Keep keepalive intervals configurable; don't hardcode them in the
handler.

### TestClient with lifespan

```python
def test_upload() -> None:
    with TestClient(app) as client:        # `with` runs the lifespan
        response = client.post("/upload", files={"file": ("a.wav", b"...")})
        assert response.status_code == 202
```

Without the `with`, lifespan startup doesn't run and the DB pool isn't
initialised. Easy to miss.

## Cross-references

- [`general.md §6`](../general.md#6-pydantic-discipline-v2-only) — Pydantic discipline
- [`general.md §8`](../general.md#8-async-discipline) — async discipline
- [`general.md §9`](../general.md#9-logging) — logging
- [`http-client.md`](http-client.md) — outbound httpx patterns
- [`database.md`](database.md) — asyncpg patterns

## Open questions

- **Versioning strategy.** Path prefix (`/v1/...`)? Header? Not settled.
- **Auth.** Personal projects don't have any yet. When they do, pattern
  unclear (JWT via dependency, mTLS at the gateway, ...).
- **Rate limiting.** Same — no real need yet.
- **Background tasks via FastAPI `BackgroundTasks`.** Avoid them in
  favour of a real queue (PGQueuer). FastAPI's `BackgroundTasks` runs
  in the same process; one crashed task can take down the whole worker.
