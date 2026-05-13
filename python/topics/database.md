# Database access

**Status:** stub — will harden as patterns are exercised across more
projects. Reference project: [echo broker](https://github.com/thassiov/echo)
(`echo/broker/database.py`).

PostgreSQL only. SQLite is acceptable for local state on a client
(`echo/client/registry.py` uses one); not for service-side data.

## Recommended baseline

| Concern | Choice |
|---|---|
| Driver | `asyncpg` (raw) |
| ORM | None for new code. SQLAlchemy 2.0 async if ORM features outweigh the cost |
| Migrations | Hand-written SQL files in `migrations/`, applied via `psql` or a tiny runner |
| Pool | `asyncpg.create_pool` at lifespan startup; one pool per process |
| Connection per LISTEN | Separate dedicated connection — LISTEN can't share a pool |
| Read-modify-write | `FOR UPDATE` inside a transaction |
| Multi-row claim | `FOR UPDATE SKIP LOCKED` (PGQueuer's pattern) |

Why raw asyncpg over SQLAlchemy: simpler mental model, smaller
import-time cost, direct access to PG-specific features (NOTIFY, JSONB
ops, `SKIP LOCKED`). ORM is justified when you have ≥10 entities with
non-trivial relationships and a CRUD-heavy admin UI — not for
services that do narrow, targeted queries.

## Patterns

### Pool lifecycle

```python
_pool: asyncpg.Pool | None = None

async def init_pool(settings: Settings) -> None:
    global _pool
    _pool = await asyncpg.create_pool(
        dsn=settings.database_url,
        min_size=2,
        max_size=10,
        command_timeout=30,
    )

async def close_pool() -> None:
    if _pool is not None:
        await _pool.close()

@asynccontextmanager
async def get_connection() -> AsyncIterator[asyncpg.Connection]:
    assert _pool is not None, "pool not initialised"
    async with _pool.acquire() as conn:
        yield conn
```

One pool per process. `init_pool` in lifespan startup, `close_pool` in
shutdown.

### Transactions

```python
async with get_connection() as conn:
    async with conn.transaction():
        await conn.execute("UPDATE jobs SET status=$1 WHERE id=$2", "picked", job_id)
        await conn.execute("INSERT INTO job_history (...) VALUES (...)")
```

Don't reach for transactions you don't need; most queries are single-
statement. But: any multi-statement update needs one.

### Dedicated LISTEN connection

```python
async def progress_listener() -> None:
    conn = await asyncpg.connect(settings.database_url)
    await conn.add_listener("job_progress", _handle_notification)
    try:
        while not shutdown.is_set():
            await asyncio.sleep(1)
    finally:
        await conn.close()
```

Not from the pool. LISTEN blocks the connection; pooled connections
get rotated.

### Query layout

Inline SQL is fine; don't extract every query into a constants file.
Long queries get raw-string literals with comments:

```python
JOB_DETAIL_QUERY = """
    SELECT pq.id, pq.status, pq.created, jm.original_name, jm.duration
    FROM pgqueuer pq
    LEFT JOIN job_metadata jm USING (file_id)
    WHERE pq.id = $1

    UNION ALL

    -- Completed jobs live in the archive table
    SELECT pl.id, pl.status, pl.created, jm.original_name, jm.duration
    FROM pgqueuer_log pl
    LEFT JOIN job_metadata jm USING (file_id)
    WHERE pl.id = $1
"""
```

When SQL gets longer than ~30 lines, consider a view or a stored
procedure. Don't paste hundreds of lines of SQL into Python files.

### Schema migrations

Hand-written SQL, sequentially numbered:

```
migrations/
├── 001-initial.sql
├── 002-add-file-checksum.sql
├── 003-job-progress-table.sql
└── runner.py             # simple applier
```

`runner.py` is ~50 lines: connect to the DB, check the `schema_versions`
table, apply any unapplied numbered files in order, record the version.

Alembic is overkill for personal projects. If you reach for it, that's
a sign the data model has outgrown raw SQL — consider whether
SQLAlchemy is the right next step.

### `# type: ignore[arg-type]` for asyncpg/pgqueuer driver

asyncpg stubs don't model `PoolConnectionProxy` as compatible with
`Connection` in all contexts. When you pass a pooled connection to a
function expecting `Connection`, you'll need:

```python
driver = AsyncpgDriver(conn)  # type: ignore[arg-type]  # pgqueuer stubs are incomplete
```

Always with the rule code and the reason.

## Cross-references

- [`general.md §8`](../general.md#8-async-discipline) — async discipline
- [`async-worker.md`](async-worker.md) — PGQueuer integration
- [`tests.md §10`](../tests.md#10-test-database--external-services) — DB in tests

## Open questions

- **Connection pooler at the network level (PgBouncer).** Not needed for
  personal scale. May become relevant if multiple processes hit one DB.
- **Read replicas.** Same — not needed yet.
- **Sharding.** Not needed.
- **Schema versioning in the source repo.** Echo doesn't have a
  canonical schema file; it lives in the test init SQL. Open: should
  there be a `schema.sql` (authoritative) plus generated migrations?
