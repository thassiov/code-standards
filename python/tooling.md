# Python — tooling

Every Python project gets the same baseline tooling. Don't re-evaluate
per project. The list is short on purpose: one tool per concern.

Each tool below has a one-line **intent** ("what is this for, why is it
load-bearing") before the config — so when a check fails, you know what
it's defending against, not just how to silence it.

## 1. `pyproject.toml` — canonical

Single config file for the whole project. Copy this template; trim what
you don't need but keep the structure.

```toml
[project]
name = "echo-broker"          # or whatever
version = "0.1.0"
description = "Short, single-sentence purpose."
readme = "README.md"
requires-python = ">=3.12"
license = { text = "MIT" }    # or whatever applies
authors = [{ name = "thassiov" }]

dependencies = [
    "fastapi>=0.115.0",
    "httpx>=0.27.0",
    "pydantic>=2.5.0",
    "pydantic-settings>=2.1.0",
    "structlog>=24.1.0",
    "asyncpg>=0.29.0",
]

[project.optional-dependencies]
# Stuff you'd install for a specific scenario, not core deps.
# Example: ML extras, optional drivers.

[dependency-groups]
# uv understands these. NOT `[project.optional-dependencies.dev]` —
# dev deps are not "optional features", they're build tooling.
dev = [
    "ruff>=0.6.0",
    "mypy>=1.11.0",
    "pytest>=8.3.0",
    "pytest-asyncio>=0.24.0",
    "pytest-cov>=5.0.0",
    "pytest-timeout>=2.3.0",
    "httpx>=0.27.0",            # test client
    "respx>=0.21.0",            # httpx mocking
]
analysis = [
    "bandit>=1.7.0",
    "pip-audit>=2.7.0",
    "vulture>=2.13.0",
    "radon>=6.0.0",
]

[project.scripts]
echo-broker = "broker.main:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

# -------- tool config below this line --------

[tool.ruff]
line-length = 100
target-version = "py312"
extend-exclude = [".venv", "build", "dist", "coverage_html"]

[tool.ruff.lint]
# Pick everything explicitly. Don't enable "ALL" and exempt — that
# rotates between releases.
select = [
    "E", "W",       # pycodestyle
    "F",            # pyflakes
    "I",            # isort
    "B",            # bugbear (real bugs, not style)
    "C4",           # comprehensions
    "UP",           # pyupgrade (use modern syntax)
    "ASYNC",        # async-specific anti-patterns
    "S",            # bandit-light (security)
    "A",            # shadowing builtins
    "RET",          # return-statement smells
    "SIM",          # simplifications
    "TCH",          # type-checking import block
    "TID",          # tidy imports (no relative > 1)
    "PTH",          # use pathlib
    "PL",           # pylint subset (PLR for refactor, PLW for warnings)
    "RUF",          # ruff-specific
]
ignore = [
    "E501",         # line length — formatter handles it
    "PLR0913",      # too many args — Pydantic models trip this
    "S101",         # `assert` — fine in tests, kept for invariants in src
    "S104",         # binding 0.0.0.0 — false-positive in services
]

[tool.ruff.lint.per-file-ignores]
"**/tests/**" = [
    "S",            # security rules don't apply in tests
    "PLR2004",      # magic numbers in tests are fine
    "ARG001",       # unused fixture args are fine
]
"**/conftest.py" = ["F401", "F811"]  # re-exports / overrides

[tool.ruff.lint.isort]
known-first-party = ["broker", "worker", "client", "shared"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
docstring-code-format = true

[tool.mypy]
python_version = "3.12"
strict = true
warn_unreachable = true
warn_redundant_casts = true
warn_return_any = true
no_implicit_reexport = true
show_error_codes = true
pretty = true
# Plugins for libs that need them
plugins = ["pydantic.mypy"]
# Don't choke on third-party untyped modules — they're not our problem.
[[tool.mypy.overrides]]
module = ["pgqueuer.*", "respx.*"]
ignore_missing_imports = true

[tool.pytest.ini_options]
minversion = "8.0"
asyncio_mode = "auto"
addopts = [
    "-v",
    "--tb=short",
    "--strict-markers",
    "--strict-config",
    "-x",                       # stop after first failure (override locally for full runs)
    "--ignore=tests/e2e",       # e2e is opt-in via -p / explicit path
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

[tool.coverage.run]
source = ["broker", "worker", "client", "shared"]
omit = [
    "*/tests/*",
    "*/__main__.py",
    "*/log.py",          # logging plumbing — not worth covering
]
branch = true

[tool.coverage.report]
fail_under = 75
show_missing = true
skip_covered = false
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
    'if __name__ == "__main__":',
    "@abstractmethod",
]

[tool.bandit]
exclude_dirs = ["tests", ".venv"]
skips = ["B101"]  # `assert` — handled by ruff S101

[tool.vulture]
exclude = ["*/tests/*", "*/__main__.py"]
min_confidence = 80
```

## 2. The analysis stack — what each tool intends

| Tool | Intent | When it runs |
|---|---|---|
| **ruff** (lint) | Catches bugs and style drift in one fast pass: unused imports, dead branches, `bugbear`'s real-bug rules, async anti-patterns, security lints (light), pyupgrade. Replaces `flake8`, `isort`, `pyupgrade`, parts of `pylint`. | every save (editor), pre-commit, `make lint` |
| **ruff format** | Single source of truth for formatting. Black-compatible. No bikeshedding. | every save (editor), pre-commit, `make format` |
| **mypy** | Type checker. Catches contract violations across function boundaries — wrong types passed, missing `None` checks, unreachable branches, return-type drift. **Strict mode**, plus the Pydantic plugin so Pydantic models check correctly. | pre-commit, `make typecheck` |
| **pytest** | Test runner. With `pytest-asyncio` for async tests, `pytest-cov` for coverage, `pytest-timeout` so a hung test doesn't wedge CI. | `make test`, CI |
| **pytest-cov / coverage** | Branch coverage measurement, 75% floor enforced. Goal isn't 100% — it's "is the important behaviour exercised". | `make test-cov` |
| **bandit** | Security scanner that reads source for known-bad patterns: `eval`, `exec`, `pickle.loads` on network data, `subprocess` with `shell=True`, hardcoded passwords. Cheap, fast, catches real mistakes. | `make security`, CI |
| **pip-audit** | Dependency vulnerability scanner. Checks installed packages against the [pyup.io / OSV] CVE database. Equivalent to `npm audit`. | `make audit`, CI |
| **vulture** | Dead-code detector. Finds functions, methods, variables that nothing references. Lower confidence (80%) to avoid screaming about Pydantic models and entry points. | `make deadcode` (advisory, not blocking) |
| **radon** | Cyclomatic complexity + maintainability index. Doesn't gate by default but informs refactors. | `make complexity` (advisory) |

**Why so many?** Each one catches a thing the others miss. `ruff` catches
style + a band of bugs. `mypy` catches contracts. `bandit` catches a
security band ruff doesn't. `pip-audit` catches things in your
dependencies that none of the others see. `vulture` and `radon` are
advisory — they inform; they don't fail builds. Don't add anything to
this list without a real bug it caught.

## 3. Makefile

Lifted from the same shape as Go / Node Makefiles. All test runners and
analysis steps behind named targets so CI and local dev call the same
commands.

```make
.PHONY: install lint format typecheck test test-cov test-e2e security audit deadcode complexity check-all quality clean

SRC_DIRS := broker worker client shared
TEST_DIRS := broker/tests worker/tests client/tests
REPORT_DIR := .reports

install:
	uv sync --all-groups

lint:
	uv run ruff check $(SRC_DIRS) tests/

format:
	uv run ruff format $(SRC_DIRS) tests/
	uv run ruff check --fix-only $(SRC_DIRS) tests/

typecheck:
	uv run mypy $(SRC_DIRS)

test:
	uv run pytest $(TEST_DIRS)

test-cov:
	uv run pytest $(TEST_DIRS) \
		--cov=broker --cov=worker --cov=client --cov=shared \
		--cov-report=term-missing --cov-report=html

test-e2e:
	uv run pytest tests/e2e/ -v

security:
	uv run bandit -r $(SRC_DIRS) -c pyproject.toml

audit:
	uv run pip-audit

deadcode:
	uv run vulture $(SRC_DIRS)

complexity:
	uv run radon cc $(SRC_DIRS) -a -s
	uv run radon mi $(SRC_DIRS) -s

check-all: lint typecheck security test
	@echo "All checks passed."

# Full report bundle for review/PRs.
quality:
	@mkdir -p $(REPORT_DIR)
	-uv run ruff check $(SRC_DIRS) --output-format=json > $(REPORT_DIR)/ruff.json
	-uv run mypy $(SRC_DIRS) > $(REPORT_DIR)/mypy.txt
	-uv run bandit -r $(SRC_DIRS) -f json -o $(REPORT_DIR)/bandit.json
	-uv run pip-audit -f json -o $(REPORT_DIR)/audit.json
	-uv run radon cc $(SRC_DIRS) -j > $(REPORT_DIR)/radon-cc.json
	-uv run radon mi $(SRC_DIRS) -j > $(REPORT_DIR)/radon-mi.json
	-uv run vulture $(SRC_DIRS) > $(REPORT_DIR)/vulture.txt
	@echo "Reports written to $(REPORT_DIR)/"

clean:
	rm -rf .pytest_cache .mypy_cache .ruff_cache .reports
	rm -rf coverage_html .coverage
	find . -type d -name __pycache__ -exec rm -rf {} +
```

## 4. Pre-commit / pre-push (lefthook)

Local gate before the commit lands. Same tool as the Node standards
(lefthook) — single binary, no Python install needed for users hitting
this repo through Git only.

`lefthook.yml`:

```yaml
pre-commit:
  parallel: true
  commands:
    ruff-check:
      run: uv run ruff check --no-fix {staged_files}
      glob: "*.py"
    ruff-format:
      run: uv run ruff format --check {staged_files}
      glob: "*.py"

pre-push:
  parallel: true
  commands:
    typecheck:
      run: uv run mypy {{.SRC_DIRS}}
    test:
      run: uv run pytest -x
```

## 5. `.gitignore`

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
.python-version

# Virtual envs
.venv/
venv/

# Tooling caches
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
coverage_html/
.reports/

# IDE
.idea/
.vscode/

# OS
.DS_Store
```

`.python-version` IS ignored. Use `pyproject.toml`'s `requires-python`
to pin the floor, and `uv`'s `.python-version` file at the project root
to lock the active toolchain version per-developer. Other contributors
shouldn't have to match your patch version.

## 6. Per-file lint exemptions

When you absolutely must silence a rule:

```python
def something() -> None:
    # ruff: noqa: S603  - subprocess call vetted; input is from internal config
    subprocess.run([self.config.ffmpeg_path, ...])
```

Rules:
- **Always include the rule code.** Bare `# noqa` is forbidden.
- **Always include a one-line reason.** "Vetted internal source", "shadows
  builtin we don't ship", "deliberate for retry-pattern test".
- **Whole-file noqa is a smell.** If a whole file needs a rule disabled,
  it usually means the rule belongs in `[tool.ruff.lint.per-file-ignores]`
  not at the top.

`# type: ignore[<code>]` follows the same rules. Always with code. Always
with a comment.

## 7. Reading the analysis

When `make check-all` fails, work in this order:

1. **`ruff check`** failures first — they're cheap and often expose the
   real bug. Many `B` (bugbear) rules find real issues, not style.
2. **`mypy`** failures next — most are real contract violations. The
   ones that look like "false positives" usually mean a return type
   or generic parameter is mis-specified.
3. **`bandit`** findings third — review individually. If the pattern
   is genuinely safe (e.g. `subprocess` with a fully-controlled
   `args` list), add a `# nosec` with reason. Don't add the rule to
   the global skip list unless every single project hits the same
   false-positive.
4. **`pip-audit`** failures — usually fix by bumping the affected
   dependency in `pyproject.toml`. If no fix is available, document
   the exception in a comment near the dependency.

`vulture` and `radon` reports are advisory. Skim them on PRs. Big spikes
in cyclomatic complexity for a single function are a refactor signal.

## 8. Complexity gates

Soft ceilings:
- **Cyclomatic complexity (CC) per function**: 10. Past 10, refactor.
- **Maintainability index (MI) per file**: ≥ 65 (rank A or B per
  radon).
- **Function length**: 50 lines is a smell threshold; 100 is the hard
  ceiling.

These aren't enforced (advisory via radon). But CI surfaces them in the
`.reports/` bundle so reviewers can see drift.

## 9. What gets disabled and why

- `E501` (line length) — ruff format handles it.
- `PLR0913` (too many arguments) — Pydantic model constructors trip this.
- `S101` (`assert`) — duplicated by ruff in the `S` band; we handle it
  manually (no asserts on user input, asserts on invariants are fine).
- `S104` (`0.0.0.0` bind) — false positive in services that legitimately
  bind to all interfaces.
- `PLR2004` (magic numbers) **in tests** — test data is allowed to be
  literal.

Nothing else is globally disabled. Per-file overrides go in
`[tool.ruff.lint.per-file-ignores]`.
