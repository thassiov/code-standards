# Python Project Standards

Self-contained standards for personal Python projects: HTTP services, async
workers, CLIs, and the small-to-medium daemons that connect them. The
scope companion to [`go.md`](../go.md) and [`node/`](../node/).

**Scope:** Python 3.12+ projects. Type annotations everywhere. asyncio-first
for I/O-bound work. No vendored Python 2 baggage, no `setup.py`, no
`setup.cfg`. Single source of truth is `pyproject.toml`.

**How to use this dir:**
1. Read `general.md` and `tooling.md` for the mental model.
2. For a new project, work through the checklist in `checklist.md`,
   copying templates from the relevant section files.
3. Topical files (`topics/*.md`) layer on top of the foundation when the
   project type calls for them — pick only what applies.
4. `gotchas.md` is the pre-flight checklist for things we've been burned
   by.

## Files

### Foundation (always relevant)

| File | Covers |
|---|---|
| [general.md](general.md) | Python version, package manager, repo layout, naming, type annotations, async discipline, Pydantic discipline |
| [tooling.md](tooling.md) | pyproject.toml, uv, ruff, mypy, pytest config, security stack (pip-audit + bandit), complexity gates, Makefile |
| [tests.md](tests.md) | pytest layout, async tests, conftest scope, fixtures vs factories, mock boundaries, integration with test databases |
| [docs.md](docs.md) | README structure, docstring style, ADRs, inline comments |
| [ci.md](ci.md) | GitHub Actions templates (matrix, coverage upload, security scans) |
| [checklist.md](checklist.md) | Step-by-step new-project checklist |
| [gotchas.md](gotchas.md) | Stuff we've been burned by |

### Topics (use only what applies)

| File | When to use |
|---|---|
| [topics/fastapi.md](topics/fastapi.md) | FastAPI HTTP services (broker-style) |
| [topics/async-worker.md](topics/async-worker.md) | PGQueuer-style async background workers |
| [topics/database.md](topics/database.md) | asyncpg, SQLAlchemy, migrations |
| [topics/http-client.md](topics/http-client.md) | httpx async client patterns |
| [topics/cli.md](topics/cli.md) | Single-binary CLI tools (Click / Typer) |
| [topics/containers.md](topics/containers.md) | Dockerfiles for Python services |

## Status

This directory is **scaffolding** as of 2026-05-13. Foundation files are
opinionated and ready; topical files start as stubs and harden as
projects exercise them. Do not treat any file as complete until it's
been [tested](../testing-standards.md) against a scaffolded project.

The standards are informed primarily by the **echo** transcription
system (FastAPI broker + asyncio worker + Docker CLI client) at
`/storage/dev/personal/projects/echo-workspace/echo`.

## What's intentionally NOT here (yet)

- Data science / ML training workflows — different cadence, different
  tooling (Jupyter, conda). Standards live in those project repos for
  now.
- Async frameworks other than asyncio (Trio, AnyIO) — pick per-project,
  document in repo.
- Django / Flask — not used in personal projects. FastAPI is the
  canonical HTTP framework here.
- Distribution to PyPI — none of the personal projects publish there;
  internal use only.
- Web frontends served from Python (Django templates, Jinja-as-spa) —
  out of scope. Static frontend or separate Node app.
- Observability aggregation (metrics/logs/traces dashboards) — same
  status as `go.md` and `node/`. Prometheus exposition is in scope;
  collector pipelines are not.
