# Containers (Docker)

**Status:** stub — will harden as containerisation patterns settle.
Reference projects: [echo](https://github.com/thassiov/echo)
(`echo/worker/Dockerfile`, `echo/client/Dockerfile`).

For shipping a Python service as a Docker image — service, worker, or
CLI.

## Recommended baseline

| Concern | Choice |
|---|---|
| Base image | `python:3.12-slim` |
| Build tool | `uv` inside the image (single dep tool everywhere) |
| Multi-stage? | Yes when wheels need building; no for pure-Python deps |
| Non-root user | Always; never run as root |
| Entry | `CMD ["python", "-m", "my_project"]` (use `-m`, not bare scripts) |
| `.dockerignore` | Aggressive; tests, docs, `.git/`, `.venv/`, caches |
| Healthcheck | Required for long-running services |
| Image scanning | `pip-audit` runs in CI on `pyproject.toml`; container scanning is separate |

## Patterns

### Single-stage (pure-Python deps only)

```dockerfile
FROM python:3.12-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    ffmpeg \
 && rm -rf /var/lib/apt/lists/*

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app
COPY --from=ghcr.io/astral-sh/uv:0.4.18 /uv /usr/local/bin/uv

COPY pyproject.toml uv.lock /app/
RUN uv sync --frozen --no-dev

COPY src/ /app/src/

RUN useradd -m -u 1000 app
USER app

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD curl -fsS http://localhost:8080/health || exit 1

EXPOSE 8080
CMD ["uv", "run", "python", "-m", "my_project"]
```

### Multi-stage (compiled dependencies)

```dockerfile
FROM python:3.12 AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /build
COPY --from=ghcr.io/astral-sh/uv:0.4.18 /uv /usr/local/bin/uv
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

# ---

FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
 && rm -rf /var/lib/apt/lists/*

COPY --from=builder /build/.venv /app/.venv
ENV PATH="/app/.venv/bin:${PATH}"

WORKDIR /app
COPY src/ ./src/

RUN useradd -m -u 1000 app
USER app

CMD ["python", "-m", "my_project"]
```

The builder stage has the full `python:3.12` (~150 MB more) with gcc /
build tools. Final image gets just the venv and the runtime libs.

### `.dockerignore`

```
# Tests aren't shipped
tests/
*/tests/
test-data/

# Caches
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
coverage_html/
.reports/

# VCS
.git/
.gitignore

# Editor / OS
.idea/
.vscode/
.DS_Store

# Docs are not in the image
docs/
*.md
!README.md

# Build artefacts
dist/
build/
*.egg-info/
```

Aim small. Every file you copy is a layer-cache invalidation surface.

### Image versioning

Tag both `latest` (for the current release) and `git-<sha>` (for
reproducibility). Don't rely on `:latest` in production manifests.

```
docker-registry.grid.local:5000/echo/worker:0.5.0
docker-registry.grid.local:5000/echo/worker:git-130b84e
docker-registry.grid.local:5000/echo/worker:latest
```

### Healthcheck

For long-running services, always set one. For workers that don't
expose HTTP, use a small probe:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD python -c "import sys; sys.exit(0 if has_recent_heartbeat() else 1)"
```

Define `has_recent_heartbeat()` to read a file or query a metric the
worker writes during its loop.

### Don't bake secrets

Never `ENV DATABASE_PASSWORD=...` or similar. Secrets enter the
container at runtime via env vars set by the orchestrator (compose
`.env`, k8s secrets, etc.).

### Build caching in CI

```yaml
- uses: docker/build-push-action@v6
  with:
    context: .
    push: true
    tags: ...
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

GitHub Actions cache (`type=gha`) is free per-repo. Faster than
re-pulling layers from a registry every time.

## Cross-references

- [`tooling.md`](../tooling.md) — same uv / lockfile / dep groups
- [`ci.md §3`](../ci.md#3-release-workflow-when-applicable) — release
  workflow with Docker
- [`async-worker.md`](async-worker.md) — packaging the worker
- [`fastapi.md`](fastapi.md) — packaging the broker

## Open questions

- **Distroless / chiselled images.** Could shave more. Not adopted
  yet — the slim image is small enough for personal scale.
- **Container registry scanning.** Trivy / grype could run on built
  images. Not wired into CI yet.
- **Init system.** Most Python apps don't need one. If they spawn
  subprocesses (ffmpeg!), they probably do — `tini` as PID 1 reaps
  zombies. Echo's worker would benefit; not yet implemented.
- **Compose vs Kubernetes.** Personal projects are all compose today.
  No need to over-design.
