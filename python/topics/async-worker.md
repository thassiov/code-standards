# Async background worker

**Status:** stub — will harden as patterns are exercised across more
projects. Reference project: [echo worker](https://github.com/thassiov/echo)
(`echo/worker/`).

For long-running daemons that consume jobs from a queue and call out
to slow external services. Distinct from FastAPI services (those are
request-driven; workers are loop-driven).

## Recommended baseline

| Concern | Choice |
|---|---|
| Queue | PGQueuer (PostgreSQL `FOR UPDATE SKIP LOCKED` + `LISTEN/NOTIFY`) |
| Loop / scheduling | asyncio, single-process |
| HTTP for outbound calls | httpx async |
| Metrics | `prometheus-client` + aiohttp on a separate port (e.g. 9090) |
| Health checks | `/health` endpoint on the metrics server |
| Signal handling | SIGINT/SIGTERM → graceful drain → exit |
| Retries | At-queue level (PGQueuer retry policy), not in-process |

Why PGQueuer over Celery / RQ / Faust: one less moving part. Postgres
is already there; no Redis / RabbitMQ to operate. PGQueuer's queue
semantics are honest (no "results backend" that pretends to be a
queue).

## Patterns

### Single entrypoint, registered in `main.py`

```python
from pgqueuer import PgQueuer

async def create_worker(conn: asyncpg.Connection, db_url: str) -> PgQueuer:
    pgq = PgQueuer(AsyncpgDriver(conn))

    @pgq.entrypoint("transcribe")
    async def transcribe(job: Job) -> None:
        payload = json.loads(job.payload.decode())
        await process_job(payload, broker, speaches, temp_dir=settings.temp_dir)

    return pgq
```

One file holds the entrypoint registration. The actual work lives in a
separate module (`transcribe.py`) so it can be unit-tested without a
queue.

### Resource lifecycle

```python
async def run_worker() -> None:
    settings = get_settings()
    configure_logging(settings)

    metrics_runner = await start_metrics_server(settings.metrics_port)
    conn = await asyncpg.connect(settings.database_url)

    try:
        pgq = await create_worker(conn, settings.database_url)
        loop = asyncio.get_running_loop()
        shutdown = asyncio.Event()
        for sig in (signal.SIGINT, signal.SIGTERM):
            loop.add_signal_handler(sig, shutdown.set)

        await asyncio.gather(pgq.run(), shutdown.wait())
    finally:
        await conn.close()
        await metrics_runner.cleanup()
```

Use `asyncio.Event` for the shutdown signal — not `asyncio.all_tasks()`
cancellation. Targeted cancellation beats broadcast.

### Per-job temp dirs

Every job gets `temp_dir / job.id /`. Cleanup in `finally`, with
`ignore_errors=True`. Don't share a single temp dir across concurrent
jobs.

### Progress reporting

If the queue protocol has a progress channel (PGQueuer + your own
NOTIFY), report at stage boundaries — not every percent. Dedup
identical (stage, percent) pairs to avoid storms.

### Failure semantics

Decide explicitly for each step:

- **Hard failure** raises a domain exception → PGQueuer retries
  according to its policy → eventually `exception` status.
- **Soft failure** (like diarization being optional) logs and continues
  with a degraded result. Document this in a docstring AND in an ADR
  if it's load-bearing.

Don't catch `Exception` broadly inside the pipeline. Catch specific
upstream errors and re-raise as a domain exception so the queue layer
sees a consistent shape.

### Metrics

Counters / gauges / histograms — define ONLY what you actually increment.
Defining `audio_duration_seconds_total` without ever incrementing it is
worse than not defining it (it shows up in dashboards as zero, looks
broken). See echo's `worker/metrics.py` — and the
[health-review issue list](https://github.com/thassiov/echo) for the
5-unused-metrics finding that prompted this rule.

## Cross-references

- [`general.md §8`](../general.md#8-async-discipline) — async discipline
- [`http-client.md`](http-client.md) — talking to upstream services
- [`database.md`](database.md) — connection management for asyncpg
- [`containers.md`](containers.md) — packaging the worker

## Open questions

- **Multi-worker coordination.** PGQueuer handles claim with
  `SKIP LOCKED`; multiple workers can run in parallel. Open: how to
  shard by job type, how to size worker counts.
- **Dead-letter handling.** PGQueuer's `pgqueuer_log` is the archive
  of completed jobs (including failures). No explicit DLQ tooling
  yet.
- **Backpressure.** What happens when the queue is bigger than the
  workers can handle. Currently: it just grows. Probably fine for
  personal scale.
