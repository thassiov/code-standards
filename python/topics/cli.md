# CLI tools

**Status:** stub — will harden against a real project. No production
Python CLI in this codebase yet (most CLIs are Go: `grid`, `kb`, `pm`,
`sessions`). Echo's `client/main.py` uses argparse and is closer to a
batch daemon than a CLI.

## Recommended baseline

| Concern | Choice |
|---|---|
| Framework | `typer` (subcommand-heavy) or `click` (one-binary, mature) |
| Stdlib only | `argparse` is acceptable for ≤2 subcommands |
| Distribution | `[project.scripts]` in `pyproject.toml`, install via `uv tool install` |
| Compile to standalone | `pyinstaller` for now; revisit if `nuitka` or `pex` proves out |
| Output | Plain text by default; `--json` flag for machine-readable |
| Colors | TTY detection; respect `NO_COLOR` env var |
| Config layering | defaults → file (TOML or YAML) → env → flags |

Why typer over click: types-first interface lines up with `mypy` and
gives you a Pydantic-like feel. Why click as a fallback: typer is built
on click, so falling back doesn't lose anything.

## Patterns

### Entry point

```toml
# pyproject.toml
[project.scripts]
my-tool = "my_project.cli:main"
```

```python
# my_project/cli.py
import typer

app = typer.Typer(no_args_is_help=True, add_completion=False)

@app.command()
def hello(name: str = typer.Argument(...)) -> None:
    """Say hello."""
    typer.echo(f"hello, {name}")


def main() -> None:
    app()
```

### Config layering

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Config(BaseSettings):
    model_config = SettingsConfigDict(
        env_prefix="MY_TOOL_",
        env_file=".env",
        toml_file="~/.config/my-tool/config.toml",
    )
    broker_url: str = "http://localhost:8080"


@app.command()
def do_thing(broker_url: str | None = typer.Option(None)) -> None:
    cfg = Config()
    if broker_url:
        cfg = cfg.model_copy(update={"broker_url": broker_url})
    ...
```

Order of resolution: typer flag (if provided) > env > config file >
default. Keep this consistent across subcommands.

### JSON output for piping

```python
@app.command()
def list_jobs(json_output: bool = typer.Option(False, "--json")) -> None:
    jobs = fetch_jobs()
    if json_output:
        typer.echo(json.dumps([j.model_dump() for j in jobs]))
    else:
        for j in jobs:
            typer.echo(f"{j.id}\t{j.status}\t{j.title}")
```

Detect `not sys.stdout.isatty()` and skip colors. Use the `rich` library
only if formatted tables are core to the UX — it's a dependency cost.

### Errors

Use a domain exception and a single error handler at the entry:

```python
def main() -> None:
    try:
        app()
    except MyToolError as e:
        typer.echo(f"error: {e}", err=True)
        raise typer.Exit(code=1) from e
```

Exit code 1 for user errors, 2 for usage errors (typer handles those
automatically), 3+ for specific failure classes if needed.

## Cross-references

- [`general.md`](../general.md) — applies in full
- [`tooling.md`](../tooling.md) — same lint/test/format stack
- [`http-client.md`](http-client.md) — for CLIs that hit APIs

## Open questions

- **Compile-to-binary.** `pyinstaller` is current. `nuitka` might give
  a faster cold start (relevant for short-lived CLIs). Not yet tried
  on a real project.
- **`uv tool install` vs `pipx`.** Trending toward `uv tool` — same
  binary, faster install. Revisit when a CLI ships.
- **Interactive UIs.** `prompt_toolkit` or `textual` for full TUIs.
  Don't pick blindly — most CLIs don't need them.
