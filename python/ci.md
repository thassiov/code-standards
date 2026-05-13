# Python — CI

GitHub Actions templates. Same shape as Go and Node — the Makefile is
the source of truth; CI calls the same `make` targets.

## 1. Pipeline DAG

```
                          ┌──────────────┐
                          │   install    │   (uv sync, deps cache)
                          └──────┬───────┘
                                 │
              ┌──────────┬───────┼────────┬──────────┐
              ▼          ▼       ▼        ▼          ▼
          ┌──────┐  ┌────────┐ ┌────┐  ┌──────┐  ┌───────┐
          │ lint │  │ type-  │ │test│  │secu- │  │ audit │
          │      │  │ check  │ │    │  │ rity │  │       │
          └──────┘  └────────┘ └────┘  └──────┘  └───────┘
              │          │       │        │          │
              └──────────┴───────┼────────┴──────────┘
                                 │ (all green)
                                 ▼
                          ┌──────────────┐
                          │  test-cov    │  artefact upload (PR only)
                          └──────────────┘
```

Install is single-threaded (caches matter); everything else runs in
parallel. Coverage runs only after the parallel block goes green —
slows the inner loop down on a broken test, but coverage reporting on
red builds isn't useful.

## 2. `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  PYTHON_VERSION: "3.12"
  UV_VERSION: "0.4.18"

jobs:
  install:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install uv
        uses: astral-sh/setup-uv@v3
        with:
          version: ${{ env.UV_VERSION }}
          enable-cache: true
          cache-dependency-glob: "uv.lock"
      - name: Set up Python
        run: uv python install ${{ env.PYTHON_VERSION }}
      - name: Sync dependencies
        run: uv sync --all-groups --frozen
      - name: Cache uv environment
        uses: actions/cache/save@v4
        with:
          path: .venv
          key: venv-${{ hashFiles('uv.lock') }}

  lint:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          version: ${{ env.UV_VERSION }}
          enable-cache: true
          cache-dependency-glob: "uv.lock"
      - run: uv python install ${{ env.PYTHON_VERSION }}
      - run: uv sync --all-groups --frozen
      - name: Ruff check
        run: make lint
      - name: Ruff format check
        run: uv run ruff format --check .

  typecheck:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          version: ${{ env.UV_VERSION }}
          enable-cache: true
          cache-dependency-glob: "uv.lock"
      - run: uv python install ${{ env.PYTHON_VERSION }}
      - run: uv sync --all-groups --frozen
      - run: make typecheck

  test:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          version: ${{ env.UV_VERSION }}
          enable-cache: true
          cache-dependency-glob: "uv.lock"
      - run: uv python install ${{ env.PYTHON_VERSION }}
      - run: uv sync --all-groups --frozen
      - name: Tests
        run: make test

  security:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          version: ${{ env.UV_VERSION }}
          enable-cache: true
          cache-dependency-glob: "uv.lock"
      - run: uv python install ${{ env.PYTHON_VERSION }}
      - run: uv sync --all-groups --frozen
      - name: Bandit
        run: make security

  audit:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          version: ${{ env.UV_VERSION }}
          enable-cache: true
          cache-dependency-glob: "uv.lock"
      - run: uv python install ${{ env.PYTHON_VERSION }}
      - run: uv sync --all-groups --frozen
      - name: pip-audit
        run: make audit

  coverage:
    needs: [lint, typecheck, test, security, audit]
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
        with:
          version: ${{ env.UV_VERSION }}
          enable-cache: true
          cache-dependency-glob: "uv.lock"
      - run: uv python install ${{ env.PYTHON_VERSION }}
      - run: uv sync --all-groups --frozen
      - name: Coverage
        run: make test-cov
      - name: Upload coverage artefact
        uses: actions/upload-artifact@v4
        with:
          name: coverage-html
          path: coverage_html/
          retention-days: 14
```

Notes:
- **Each job re-installs uv + syncs.** Install caches across jobs via
  `enable-cache: true` and the `uv.lock` glob — the actual download is
  near-instant after the first run. Cleaner than passing a venv tarball
  between jobs.
- **`--frozen`** in `uv sync` ensures CI runs the exact lockfile, fails
  fast if it's stale.
- **Coverage only on PRs** — saves CI minutes and the report is the
  thing reviewers actually want.
- **`make` targets everywhere.** Local and CI run the same commands; no
  drift.

## 3. Release workflow (when applicable)

For projects that publish to a private registry, internal artifact store,
or build Docker images on tags. Skip this file for services that are
deployed via Ansible / Terraform.

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags: ["v*"]

permissions:
  contents: write
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
      - run: uv python install 3.12
      - run: uv sync --frozen
      - name: Build wheel
        run: uv build
      - name: Upload artefacts
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  docker:
    runs-on: ubuntu-latest
    if: ${{ vars.PUBLISH_DOCKER == 'true' }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ${{ vars.DOCKER_REGISTRY }}
          username: ${{ secrets.DOCKER_USER }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ vars.DOCKER_REGISTRY }}/${{ github.event.repository.name }}:${{ github.ref_name }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

The Docker job is gated on a repository variable (`PUBLISH_DOCKER`) so
projects without an image can keep this template and not have it run.

## 4. Caching

What's cached:
- **`uv` package cache** — handled by `astral-sh/setup-uv` with
  `enable-cache: true`. Keyed on `uv.lock`. Single cache shared across
  jobs.
- **`.mypy_cache/`** — *optional*, helps mypy speed on big repos. Save
  per branch with cache-key on `pyproject.toml`. Skip if mypy runs are
  already fast.

What's NOT cached:
- **`.ruff_cache/`** — ruff is faster than a cache lookup.
- **`.pytest_cache/`** — flaky to share; skip.
- **`__pycache__/`** — never cache compiled bytecode across runs.
- **`coverage_html/`** — output, not input. Uploaded as an artefact.

## 5. Branch protection

On the `main` branch:

- **Required status checks**: `lint`, `typecheck`, `test`, `security`,
  `audit`. (Not `coverage` — it runs only on PRs and uploads an
  artefact; failing it shouldn't block merge.)
- **Require branches to be up to date before merging**: yes.
- **Require linear history**: yes (squash or rebase, not merge
  commits).
- **Require signed commits**: optional, depends on project.
- **Restrict who can push**: yes — only via PR.

Match this to the project's risk profile. A hobby tool can run with
fewer gates; a production service tightens them.

## 6. Secrets

Conventions:

- **Never reference a secret in a workflow file unless it's needed
  for the build.** Most CI runs don't need to log into anything.
- **Secrets live in repo Settings → Secrets and variables → Actions.**
  Never in `.env` files committed anywhere, never in encrypted YAML
  shipped to the repo.
- **Token scopes are minimal.** A `GITHUB_TOKEN` for releases needs
  `contents: write`, nothing else.
- **Local dev secrets are separate from CI secrets.** Local: `.env`
  (gitignored) loaded by `pydantic-settings`. CI: Actions secrets,
  surfaced as env vars only in the steps that need them.

## 7. What's intentionally NOT in CI

- **E2E tests against external services.** They need docker compose,
  longer timeouts, sometimes a GPU (speaches with whisper). Run them
  manually before tagging a release. Re-evaluate when CI runners have
  the resources.
- **Cross-Python-version matrix.** We pin 3.12. A matrix is wasted
  minutes on a project that only runs against one version. Add a
  matrix the day before the floor changes.
- **Cross-OS matrix.** Linux only. Production runs on Linux; macOS /
  Windows are dev-time concerns and surface their own issues fast
  enough.
- **Auto-merge.** Every PR gets a human review before merge — a value
  judgment, not a tooling one.
- **`make complexity` and `make deadcode` as required checks.** They're
  advisory by design. Run them in `make quality` for inspection; don't
  fail builds on them.
- **`make test-e2e` in the default CI pipeline.** Opt-in. Separate
  workflow or manual `workflow_dispatch`.
