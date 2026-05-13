# Python — docs

What documentation is expected, in what shape. The bar is: a reader who
has never seen the project should be able to install it, run the tests,
make a small change, and ship it — using only docs in the repo. Nothing
else.

## 1. README — minimum viable

Every project README has the same 7 sections, in this order:

```markdown
# project-name

One-paragraph description. What it does, who uses it, what's notable
about it. Three sentences max.

## Install

The exact commands to go from a fresh checkout to a working dev
environment. Including Python version pinning if it's not in
`.python-version`.

## Quick start

The smallest useful thing the project can do, end-to-end. A real
command with a real output. If the project is a service, show how to
start it and hit one endpoint. If it's a CLI, show one subcommand.

## Configuration

Every env var the project reads, with default and one-line meaning.
Table form. Cross-reference the config file (`config.py` or wherever
`BaseSettings` lives).

## Architecture

A diagram if the project has more than one component. Even an ASCII
block diagram is fine. Plus a one-paragraph summary per major
component.

## Development

How to run tests, lint, type-check. The Makefile targets. Where the
docs/ADRs are. How to add a new feature (cross-reference the
checklist if there is one).

## References

Internal links: docs/ADRs, related projects, external specs the
project depends on (e.g. "PGQueuer protocol").
```

This is non-negotiable. Don't reorder. Don't drop sections. If a
section doesn't apply ("no configuration"), put "Configuration: none"
with one sentence explaining why.

## 2. Docstrings

Style: **Google-style** docstrings.

Not NumPy style. Not Sphinx (`:param:`). Google's `Args:` / `Returns:`
/ `Raises:` is readable in plain text, plays well with `mkdocs-material`
and `pdoc` if you ever generate docs, and matches what most Python type
checkers introspect.

One docstring per **public** export. Private (`_prefixed`) functions
don't require docstrings unless they're non-obvious.

```python
async def process_job(
    job: Job,
    broker: BrokerClient,
    speaches: SpeachesClient,
    *,
    temp_dir: Path,
) -> ProcessedResult:
    """Run the full extraction pipeline for a single PGQueuer job.

    Downloads the source audio from the broker, transcribes it through
    Speaches (streaming progress to the database), optionally diarizes,
    formats outputs, and uploads results back to the broker.

    Diarization failure is non-fatal — the job completes with empty
    speaker labels rather than failing.

    Args:
        job: The PGQueuer job. `job.payload` must be a JSON-encoded
            `{file_id, language?, diarize?, output_formats?}`.
        broker: Async client for the broker API.
        speaches: Async client for the Speaches inference service.
        temp_dir: Directory for intermediate audio files. The function
            creates `temp_dir / job.id /` and cleans it up on exit
            (including on failure).

    Returns:
        ProcessedResult with stats (processing time, word count,
        realtime factor) and the file ID that was uploaded.

    Raises:
        TranscriptionError: Any of (a) download fails, (b) transcription
            fails, (c) upload fails. Diarization failures do not raise.
    """
```

Rules:

- **First line is one sentence.** A complete sentence ending in a
  period. This is what shows up in tooling like `help()`.
- **Document the contract, not the mechanics.** "Downloads, transcribes,
  uploads" is mechanics — and it's also visible from the code.
  "Diarization failure is non-fatal" is contract — and it's not visible.
- **`Args:` is required when the function has arguments.** Skip only if
  every argument is type-annotated and obvious from the name (rare).
- **`Returns:` is required when the function returns something
  non-obvious.** "Returns: True on success" for a method whose name is
  `is_valid` is redundant.
- **`Raises:` is required when the function raises domain exceptions.**
  Stdlib exceptions (`ValueError` on bad input) are noted if they're
  raised intentionally; if they propagate from a callee, link to the
  callee.
- **Don't restate the type.** The annotation says `Path`. Don't say
  "the path (a `pathlib.Path` object)" in the docstring.
- **Examples (`Example:` section) are encouraged for non-trivial functions.**
  Especially anything where the argument order or shape isn't obvious.

Class docstrings:

```python
class ProgressReporter:
    """Reports per-stage transcription progress via PostgreSQL NOTIFY.

    Sends JSON-encoded progress events on the `job_progress` channel.
    The broker's progress listener subscribes to this channel and
    fans events out to SSE clients.

    Deduplicates by (stage, percent) — the same progress value for the
    same stage is sent at most once. The `complete` stage is always
    sent regardless.

    Attributes:
        job_id: The UUID of the job being reported on.
        conn: The asyncpg connection used for NOTIFY. Must not be used
            concurrently — internal lock serialises writes.
    """
```

Module docstrings:

```python
"""PGQueuer worker entry point.

Registers the `transcribe` entrypoint, manages the asyncio event loop,
serves Prometheus metrics on the configured port, and handles SIGINT
/ SIGTERM shutdown.
"""
```

One short paragraph at the top of every module. Skip for `__init__.py`
files that only do re-exports.

## 3. ADRs (Architecture Decision Records)

When to write one: any decision that's expensive to reverse, affects
multiple components, or that future-you (or a coworker) would otherwise
ask "why on earth did we…?". Examples worth ADRs:

- Picking PGQueuer over Celery / RQ
- Using asyncpg directly vs SQLAlchemy
- Storing files on disk vs S3
- The choice to make diarization non-fatal in the pipeline

What NOT to write ADRs for: routine refactors, naming changes,
bug fixes, library upgrades within a major version.

ADRs live in `docs/adr/`, one file per decision, append-only:

```
docs/adr/
├── 0001-use-pgqueuer.md
├── 0002-asyncpg-not-sqlalchemy.md
├── 0003-diarization-non-fatal.md
└── README.md          # index
```

Filename format: `NNNN-kebab-case-title.md`. Number is monotonic; gaps
are fine (a deleted/superseded ADR keeps its number).

Template:

```markdown
# ADR-NNNN: Title (verb-led, e.g. "Use PGQueuer for job queueing")

## Status

[Proposed | Accepted | Deprecated | Superseded by ADR-XXXX]

Date: YYYY-MM-DD

## Context

The problem that triggered this decision. The forces in play
(constraints, requirements, options considered). Two or three
paragraphs. The kind of thing that future-you would say "right, I
forgot we had to do X."

## Decision

The choice made, in one or two sentences. Active voice: "We use
PGQueuer." Not "It was decided that PGQueuer would be used."

## Rationale

Why this option won. Compare against alternatives explicitly — name
them. "We considered Celery; rejected because of operator complexity
(broker + result backend + worker)." A reader should understand WHY
this option, not just WHAT.

## Consequences

What this decision commits us to. Both positive ("worker startup is
single-binary") and negative ("we're tied to PG; can't move queue to
Redis without a rewrite"). Honesty here is more valuable than
optimism.
```

ADRs are **append-only**. You don't edit an old ADR to change its
decision; you write a new ADR that supersedes it, and update the old
one's Status to `Superseded by ADR-NNNN`.

The `docs/adr/README.md` is just an index:

```markdown
# Architecture Decision Records

| # | Status | Title |
|---|---|---|
| [0001](0001-use-pgqueuer.md) | Accepted | Use PGQueuer for job queueing |
| [0002](0002-asyncpg-not-sqlalchemy.md) | Accepted | Use asyncpg directly, not SQLAlchemy |
| [0003](0003-diarization-non-fatal.md) | Accepted | Diarization failure is non-fatal |
```

## 4. Inline comments

Two rules:

1. **Why, not what.** The code says what; the comment explains why.
   `# Skip if already in target format — avoids re-encode cost` is good.
   `# Increment counter` is noise (the line below it says `counter += 1`).
2. **TODOs have a name and a date.** `# TODO(thassiov, 2026-05-13): handle the malformed-payload case.`
   No nameless TODOs. No "fix later" without a date. Drift detection
   is the whole point.

What NOT to write as comments:

- **Commented-out code.** If it's not running, it's not in the file.
  Use git history if you need the old version.
- **Section banners.** `# === Helpers ===` is what classes are for.
- **Per-line docstrings.** Functions get docstrings; statements
  don't.
- **Restating the code in English.** `# Open the file, read it, close it`
  on top of `with open(p) as f: content = f.read()` is noise.

When a comment is needed for a non-obvious *invariant* (something that
must hold but isn't obvious from the code), put it on its own line above
the relevant code, not at end-of-line:

```python
# All DB writes go through _write_lock — asyncpg connections
# don't support concurrent operations.
async with self._write_lock:
    await self.conn.execute(...)
```

## 5. Generated docs

For internal services and apps: **skip**. README + docstrings + ADRs
are enough. Generating an HTML site nobody reads is busywork.

For libraries (anything you publish or that gets imported across
multiple projects): **mkdocs-material with `mkdocstrings[python]`**.
Generates from docstrings; no separate doc-string-system to maintain.
Build into `site/`; serve from CI artifacts.

If you do generate docs, the build is in the Makefile (`make docs`,
`make docs-serve`) and runs in CI on tags / releases only.

## 6. Cross-references

- **Use relative paths.** `[tooling.md §2](../tooling.md#2-the-analysis-stack--what-each-tool-intends)`,
  not absolute URLs. Repo lives in multiple places (local, GitHub).
- **Link to other docs from the README.** Don't make the reader
  hunt.
- **Link from code to ADRs when an ADR explains a non-obvious choice.**

  ```python
  # See docs/adr/0003-diarization-non-fatal.md for why we don't raise here.
  logger.warning("diarization failed; continuing with empty speakers", error=str(e))
  ```

- **Link from CLAUDE.md (if present) to the docs that matter.** New
  contributors / future-you start there.

## 7. What's intentionally NOT here

- **Sphinx setups.** Sphinx is heavy and the reST it consumes is uglier
  than Google-style. mkdocs-material covers the rare "we need a doc
  site" case.
- **autodoc magic.** Generated docs from introspected types are
  uniformly worse than handwritten docstrings; we don't do that.
- **Tutorials inside the repo.** A tutorial is a separate artefact with
  its own maintenance cost; if it's needed, put it in a separate
  `tutorial/` repo or a blog post.
- **API specs in proprietary formats.** OpenAPI in `docs/openapi-broker.json`
  is fine if FastAPI exports it. Postman collections are not.
