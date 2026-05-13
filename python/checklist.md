# Python — new-project checklist

Step-by-step for going from `mkdir my-project` to a green CI build with
everything wired up. Follow literally. Cross-references in square
brackets — copy from the cited section.

Estimated time: 30-45 minutes for a fresh project.

## 1. Project skeleton

```bash
mkdir my-project && cd my-project
git init
```

```
my-project/
├── pyproject.toml           # [tooling.md §1]
├── uv.lock                  # generated, do not edit
├── .python-version          # 3.12
├── .gitignore               # [tooling.md §5]
├── README.md                # [docs.md §1]
├── Makefile                 # [tooling.md §3]
├── lefthook.yml             # [tooling.md §4]
├── src/
│   └── my_project/          # use the project's snake_case name
│       ├── __init__.py
│       ├── __main__.py
│       ├── main.py
│       ├── config.py
│       └── log.py
├── tests/
│   ├── conftest.py
│   └── test_smoke.py        # one trivial test so the pipeline runs
└── .github/
    └── workflows/
        └── ci.yml           # [ci.md §2]
```

For multi-component projects, use the layout from
[`general.md §3`](general.md#3-repo-layout) instead — components at the
root, `src/` only for single-component shape.

## 2. Files to create up front

In order:

1. **`.python-version`** — single line: `3.12`. uv reads this.
2. **`pyproject.toml`** — copy from [`tooling.md §1`](tooling.md#1-pyprojecttoml--canonical).
   Edit the `[project]` block (name, description). Trim deps you don't
   need yet.
3. **`.gitignore`** — copy from [`tooling.md §5`](tooling.md#5-gitignore).
4. **`Makefile`** — copy from [`tooling.md §3`](tooling.md#3-makefile).
5. **`lefthook.yml`** — copy from [`tooling.md §4`](tooling.md#4-pre-commit--pre-push-lefthook).
6. **`README.md`** — start from the 7-section template in
   [`docs.md §1`](docs.md#1-readme--minimum-viable). Fill in
   one-paragraph description; the rest can be placeholder text.
7. **`src/my_project/__init__.py`** — empty, plus a `__version__ = "0.0.1"` line.
8. **`src/my_project/__main__.py`**:
   ```python
   from my_project.main import main

   if __name__ == "__main__":
       main()
   ```
9. **`src/my_project/main.py`** — the entry point. Minimum:
   ```python
   from my_project.config import get_settings
   from my_project.log import configure_logging


   def main() -> None:
       settings = get_settings()
       configure_logging(settings)
       # ... your actual entry logic here
   ```
10. **`src/my_project/config.py`** — pydantic-settings stub:
    ```python
    from functools import lru_cache

    from pydantic import Field
    from pydantic_settings import BaseSettings, SettingsConfigDict


    class Settings(BaseSettings):
        model_config = SettingsConfigDict(
            env_prefix="MY_PROJECT_",
            env_file=".env",
            extra="forbid",
        )

        log_level: str = Field(default="INFO")
        log_format: str = Field(default="json")


    @lru_cache
    def get_settings() -> Settings:
        return Settings()
    ```
11. **`src/my_project/log.py`** — structlog config stub:
    ```python
    import logging

    import structlog

    from my_project.config import Settings


    def configure_logging(settings: Settings) -> None:
        timestamper = structlog.processors.TimeStamper(fmt="iso", utc=True)
        processors: list = [
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            timestamper,
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
        ]
        if settings.log_format == "json":
            processors.append(structlog.processors.JSONRenderer())
        else:
            processors.append(structlog.dev.ConsoleRenderer())

        structlog.configure(
            processors=processors,
            wrapper_class=structlog.make_filtering_bound_logger(
                getattr(logging, settings.log_level)
            ),
            cache_logger_on_first_use=True,
        )


    def get_logger(name: str) -> structlog.stdlib.BoundLogger:
        return structlog.get_logger(name)
    ```
12. **`tests/conftest.py`** — empty for now; will accumulate fixtures
    later.
13. **`tests/test_smoke.py`**:
    ```python
    def test_imports() -> None:
        import my_project  # noqa: F401
    ```
14. **`.github/workflows/ci.yml`** — copy from [`ci.md §2`](ci.md#2-githubworkflowsciyml).

## 3. Install dependencies

```bash
uv python install 3.12
uv sync --all-groups
```

This installs Python 3.12 if it isn't present, then installs project
dependencies + all dependency groups (`dev`, `analysis`). Generates
`uv.lock`.

Verify:

```bash
uv run python --version           # Python 3.12.x
uv run ruff --version
uv run mypy --version
uv run pytest --version
```

## 4. Run the local pipeline

```bash
make lint
make typecheck
make test
make security
make audit
```

All five should pass on the skeleton. If any fails, fix before moving
on — fixing later is worse.

If you want the full bundle of reports:

```bash
make quality
ls .reports/
```

## 5. Install lefthook (optional but recommended)

```bash
brew install lefthook    # or your package manager
lefthook install
```

Now `git commit` runs ruff on staged files; `git push` runs mypy + the
test suite. Use `lefthook run pre-commit` to test.

## 6. CI

```bash
git add .
git commit -m "Initial project skeleton"
git remote add origin <git-url>
git push -u origin main
```

Watch the Actions tab. The `ci.yml` template runs `install`, then
parallel `lint` / `typecheck` / `test` / `security` / `audit`. All
should pass.

If something fails: fix locally, push again. Don't push commits that
break CI.

## 7. Branch protection

In repo Settings → Branches → Branch protection rules → Add rule:

- Branch name pattern: `main`
- Require a pull request before merging: ✓
- Require approvals: 1 (skip if solo)
- Require status checks to pass before merging: ✓
  - Status checks: `lint`, `typecheck`, `test`, `security`, `audit`
- Require branches to be up to date before merging: ✓
- Require linear history: ✓
- Do not allow bypassing the above settings: ✓ (for shared projects)

## 8. First proper commit

Your first content commit should follow this checklist:

- [ ] A real feature, however small. Not a docs-only commit.
- [ ] One docstring per public function/class added.
- [ ] At least one test that asserts behaviour (not just "this imports").
- [ ] `make check-all` passes locally.
- [ ] Commit message has a single-line summary (50 chars), blank line,
      and a paragraph explaining why (not what — diff shows what).

Example commit message:

```
Add config loader for broker URL

Pulled from env via pydantic-settings rather than reading
os.environ at call sites. Keeps configuration centralised and
testable — Settings can be passed to functions explicitly,
which we'll need for the worker integration tests.
```

## 9. Project-type extras

Depending on what you're building, pull the relevant topic:

| Project type | Topic to apply |
|---|---|
| HTTP API | [topics/fastapi.md](topics/fastapi.md) |
| Async worker / background processor | [topics/async-worker.md](topics/async-worker.md) |
| Database access | [topics/database.md](topics/database.md) |
| Outbound HTTP calls | [topics/http-client.md](topics/http-client.md) |
| CLI tool | [topics/cli.md](topics/cli.md) |
| Containerised deployment | [topics/containers.md](topics/containers.md) |

Apply only what fits. Don't pull all of them defensively.

## 10. Sanity check

Five minutes after step 8:

- [ ] `make check-all` passes.
- [ ] `make quality` produces reports in `.reports/`.
- [ ] CI on the remote is green.
- [ ] `README.md` accurately describes the current state of the project.
- [ ] No `# TODO` without owner/date.
- [ ] No leftover scaffolding files (e.g. `test_smoke.py` is gone or
      has been replaced with real tests).

If all six are true, you're done with the setup. Otherwise, finish the
gaps before adding more features.
