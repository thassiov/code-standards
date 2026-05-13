# Language Standards — Document Specification

The shape every language standards doc in this repo takes. New language
docs adapt this spec to their ecosystem; they don't reinvent it. This
file is the answer to "what does a standards doc look like, before I
worry about Python or Rust or whatever specifics."

Companion to [`testing-standards.md`](testing-standards.md), which
describes how a finished doc is **verified**. This one describes how
the doc is **structured**.

## Why this exists

Without a shared spec, each new language doc gets re-invented from
scratch — different section names, different depth, different style.
That makes them hard to read across, hard to keep aligned, and hard to
write (because every author has to redesign the wheel).

With this spec, writing a new language doc becomes:

1. Pick a format (§1).
2. Walk the structure (§2-§4).
3. Adapt each required section to your ecosystem (§5).
4. Apply the style rules (§6).
5. Run [`testing-standards.md`](testing-standards.md) before promoting.

## 1. Format: single file vs directory

| Use a single file (`<lang>.md`) when… | Use a directory (`<lang>/…`) when… |
|---|---|
| The ecosystem is small and stable (Go) | The ecosystem has 4+ viable choices per concern (Node, Python) |
| Tool stack is uniform across projects | Multiple frameworks coexist (FastAPI vs Flask, Express vs Fastify) |
| Total length stays under ~1500 lines | Length would exceed ~1500 lines, or topics are clearly separable |
| Topics don't recur (one HTTP framework, one test runner) | Topics recur enough to deserve their own files |

A single-file doc can grow into a directory later — go.md may eventually
split. The reverse (directory → single file) is rare and usually a sign
the standards weren't load-bearing in the first place.

If unsure: start with single file. Promote to directory when the doc
crosses 1500 lines or when you find yourself writing
"§4: For projects using X, do …; for projects using Y, do …" — that's
the trigger.

## 2. Mandatory structure

Every language doc — regardless of format — must cover the seven
foundation concerns below. In a single-file doc they're top-level
sections; in a directory each maps to one foundation file.

| Concern | Single-file section | Directory file |
|---|---|---|
| Language version + repo layout | §General | `general.md` |
| Tool config + analysis stack | §Tooling | `tooling.md` |
| Test discipline | §Tests | `tests.md` |
| Docs and ADRs | §Docs | `docs.md` |
| CI templates | §CI | `ci.md` |
| Step-by-step new-project process | §Checklist | `checklist.md` |
| Burned-by list | §Gotchas | `gotchas.md` |

A foundation file should be **opinionated and ready**. It can grow, but
it doesn't ship in "stub" state. If you can't make a decision in a
foundation area, leave it out of scope and document the gap in the
"what's intentionally NOT here" section of the README.

## 3. Topics (optional, deferred until proven)

When the ecosystem has multiple legitimate patterns for the same job
(HTTP framework, CLI framework, DB layer), a topic file captures that
choice **once a real project has burned it in**. Until then, the topic
goes in the README's "intentionally NOT here" list.

Topic file lifecycle:

```
intentionally-not-here   →   stub   →   hardened
```

- **Stub** (~30-60 lines): baseline choice table, headline patterns,
  open questions, cross-reference to the reference project. Marked
  `**Status:** stub — will harden against a real project.`
- **Hardened**: examples, copy-paste templates, gotchas specific to
  this topic. Treat as production-grade.

Don't write speculative topics. A topic exists only when there's a
project to point at. Common topic candidates per ecosystem:

- HTTP service (web framework + validation + middleware)
- Async / background worker
- CLI tool
- Database / ORM
- HTTP client patterns
- Containerization
- Cloud-provider integration

Pick the ones the user actually builds. Skip the rest.

## 4. README per directory

For directory-format docs only. The README is an index + status page,
not content. Required sections:

1. **One-line purpose** and scope (which language/runtime versions).
2. **How to use this dir** (3-4 bullets: read foundation, do checklist,
   pick topics, read gotchas).
3. **Files table** — foundation files with one-line "covers" each.
4. **Topics table** — topics with one-line "when to use" each.
5. **Status** — explicitly state which files are ready vs scaffolding.
   Includes the date the directory was created.
6. **What's intentionally NOT here** — gaps left out on purpose. This
   is the most important section after files. It prevents readers from
   mistaking a gap for an oversight.

See [`node/README.md`](node/README.md) for the canonical pattern.

## 5. Per-section expectations

This is the spec each foundation file or section must satisfy. Adapt
content to the language; don't drop concerns.

### 5.1 General

The mental model. Everything else assumes the reader has internalised
this.

Required subsections:

- **Language version** — pinned floor, why that floor.
- **Package manager** — single canonical choice. Why. What's forbidden.
- **Repo layout** — directory tree for single-component AND
  multi-component (monorepo) projects. What goes where; nesting depth
  threshold.
- **Naming** — file, identifier, type, constant, env var. Table form.
- **Type discipline** (if the language has one) — annotation expectations,
  strictness level, escape-hatch policy.
- **Error handling** — exception hierarchy, what to raise vs return,
  what NOT to catch.
- **Async / concurrency discipline** (if applicable) — primitives,
  resource lifecycle, cancellation rules.
- **Logging** — single canonical library, structured-key-value
  expectations, no f-string-into-message rule.
- **Imports / module boundaries** — ordering, relative imports policy,
  re-export pattern.
- **Configuration** — single file (`pyproject.toml`, `package.json`),
  no scattering across `.cfg` / `.ini`.

### 5.2 Tooling

The lock-in. This is where opinions become concrete.

Required subsections:

- **Configuration file** — full template, copy-paste-ready, with
  comments justifying each non-obvious rule.
- **Analysis stack** — a table listing every tool, its intent (one
  sentence), and when it runs. Cover at minimum:
  - Linter
  - Formatter (separate or unified with linter)
  - Type checker (if applicable)
  - Test runner
  - Coverage measurement
  - Security scanner (source-level)
  - Dependency vulnerability scanner
  - Dead-code detector
  - Complexity measurement
- **Makefile** — every check behind a named target. CI and local dev
  call the same commands. Required targets: `install`, `lint`, `format`,
  `typecheck` (if applicable), `test`, `test-cov`, `security`, `audit`,
  `check-all`, `quality`, `clean`.
- **Pre-commit / pre-push** — single tool choice (lefthook is the
  default for cross-language consistency). What runs at each hook.
- **`.gitignore`** — language- and tooling-specific entries.
- **Per-file exemptions** — when and how to silence a rule, the
  comment-with-reason requirement, the no-bare-`# noqa` / no-bare-
  `# type: ignore` rule.
- **Reading the analysis** — when `check-all` fails, what order to
  triage in. Which findings are usually real, which are usually
  false positives.
- **Complexity gates** — soft ceilings (CC per function, MI per file,
  function length). Whether they're enforced or advisory.
- **What's globally disabled and why** — every linter rule that's off
  for the whole project gets one line of justification.

### 5.3 Tests

The discipline that keeps regressions out.

Required subsections:

- **Framework choice** — one canonical test runner. Why.
- **Test placement** — co-located vs centralised. Per-component vs
  cross-component. Where unit tests live, where integration lives,
  where E2E lives.
- **Framework config** — full snippet (`pytest.ini_options`,
  `vitest.config.ts`, etc.).
- **Test structure** — naming, file-per-unit, table-driven vs
  per-case, one-assertion-per-test rule (or counter-rule with
  rationale).
- **Async-test handling** — if the language has async, how to test
  it. Event-loop scope, async fixtures, mocking async functions.
- **Fixtures vs factories** — when to use which.
- **Mocking discipline** — at what boundary to mock; what to never
  mock (the system under test).
- **Test database / external services** — pattern for tests that
  need real PG / queues / HTTP. Containerised? Mocked? Skip-marker
  policy.
- **Coverage philosophy** — floor (numeric), but framed as
  "branches that matter" not "lines for the sake of lines".
- **End-to-end tests** — separate runner, opt-in, what they cover
  vs what unit/integration cover.

### 5.4 Docs

What documentation is expected, in what shape.

Required subsections:

- **README structure** — a 7-section template (purpose, install,
  quick start, configuration, architecture, development,
  references).
- **Code docstrings** — style (Sphinx, NumPy, JSDoc, godoc-style),
  one-per-export rule, document-contract-not-mechanics rule,
  `@throws` / `Raises:` requirement.
- **ADRs (Architecture Decision Records)** — when to write, the
  template (Status, Context, Decision, Rationale, Consequences),
  append-only rule.
- **Inline comments** — why-not-what rule, TODO format with owner
  + date, no commented-out code rule.
- **Generated docs strategy** — when to bother (library, public
  API) vs when to skip (internal apps).
- **Cross-references** — internal links only, relative paths, no
  dead links.

### 5.5 CI

Continuous integration templates that map to the Makefile targets.

Required subsections:

- **Pipeline DAG** — what runs in parallel vs in sequence.
- **Workflow template** — full YAML for `ci.yml`. Reused across
  language docs where possible (caching strategy, matrix shape,
  setup actions).
- **Release workflow** (if applicable) — publishing template.
- **Caching strategy** — what to cache (package manager cache,
  build artifacts), what NOT to cache.
- **Branch protection** — required checks, required reviewers,
  squash policy.
- **Secrets handling** — where secrets come from, what NEVER goes
  in workflow files.
- **What's intentionally NOT in CI** — e.g. E2E that needs GPU,
  external service connectivity. Justify each omission.

### 5.6 Checklist

The "first day of a new project" walkthrough. Reader follows it
literally. If a step references a template, that template lives in
one of the foundation files; the checklist cross-references.

Required subsections:

- **Project skeleton** — `mkdir` / `tree` of the directories to create.
- **Files to create up front** — list of files with cross-references
  to the section that holds each template.
- **Install dependencies** — exact command(s).
- **Scripts / Makefile** — copy command, verify.
- **CI** — copy workflows, push, verify they run.
- **First commit** — message format, what to include.
- **Branch protection** — exact steps in the Git hosting UI.
- **Project-type extras** — pointer to the relevant topic file(s).
- **First proper feature** — when you start writing code that does
  something for the project, follow this sanity checklist.

### 5.7 Gotchas

The burned-by list. Every entry is a concrete bug or surprise that
real projects hit. Organised by subsystem (language, linter,
runtime, package manager, etc.).

Format per entry:
- One-sentence what-happened
- One-sentence why
- One-sentence how-to-avoid

No theoretical gotchas. If you haven't hit it, don't list it.

## 6. Style rules across all docs

These apply universally. Don't violate them per-language.

- **Imperative tone.** "Do X." "Never Y." Not "you might want to" or
  "consider".
- **Rationale inline, not segregated.** When you state a rule, put the
  "because" in the same paragraph or as a one-line comment in the code
  block. Never a separate "rationale" section.
- **Code over prose when both convey the same thing.** Embedded
  templates win over English descriptions.
- **Working templates, not snippets.** When a config goes in a foundation
  file, it's the full, copy-paste-ready file. Not a fragment with
  "...".
- **Comments inside templates explain intent.** Inline `# Strictness —
  non-negotiable` is better than a separate paragraph below.
- **Tables for decision points and comparisons.** Don't bullet-list a
  comparison; tabulate it.
- **Numbered subsections** in foundation files (so you can cross-reference
  `tooling.md §2`). Topic files can be flat (less hierarchy needed at
  topic scope).
- **No emoji**, no special unicode in body text. Unicode-box-drawing in
  diagrams is fine. ✓ / ✗ in tables is fine.
- **"What's intentionally NOT here"** section at the end of every README
  and at the end of `gotchas.md`. Explicitness > ambiguity.
- **Cross-references with relative paths.** `[tooling.md §3](tooling.md#3-makefile)`
  not absolute URLs.
- **One sentence per line in prose** is preferred for diff-ability, but
  not required. Don't reflow a paragraph just for this.

## 7. Status lifecycle of a doc

A language doc moves through three states:

1. **Draft** — the doc exists, foundation files written, topics may be
   stubs. README labels it "scaffolding". Not yet tested against a real
   project.
2. **Tested** — passed both halves of [`testing-standards.md`](testing-standards.md):
   the scaffold test produced a working project, the adversarial review
   found no Tier-1/Tier-2 defects.
3. **The standard** — README drops the "scaffolding" label. Doc is
   referenced from other docs and new projects.

A doc can also enter **revision** — when a new major framework version
lands (FastAPI 1.0, Python 4, etc.) or a tool is replaced (uv displacing
pip). Big-template changes re-trigger `testing-standards.md`.

## 8. Consistency across languages

Same shape, different content. Some details ARE shared:

- **lefthook** is the pre-commit hook driver across all languages.
- **GitHub Actions** is the CI runner.
- **Makefile** target names are common: `install`, `lint`, `format`,
  `test`, `test-cov`, `check-all`, `quality`, `clean`. Adding a target
  is fine; renaming a shared one is not.
- **The 7-section README template** (Purpose, Install, Quick start,
  Configuration, Architecture, Development, References) is the same
  across languages.
- **ADR template** is the same: Status / Context / Decision / Rationale
  / Consequences.

When in doubt about cross-language consistency, look at `go.md` and
[`node/`](node/) for precedent. Diverge only when the ecosystem genuinely
requires it (e.g. Python `pyproject.toml` vs Node `package.json` — they
ARE different files and can't be reconciled; that's fine).

## 9. What this doc is NOT

- Not a substitute for the language doc itself. This is the spec; each
  language doc is the instance.
- Not a place for ecosystem-specific opinions. Those go in the
  language doc.
- Not a place to debate principles. Principles live in the
  [root README](README.md). This doc operationalises them.

## 10. When to revise this spec

Revise this doc when:

- A foundation concern needs to be added or split (e.g. "security" graduates
  from a subsection of `tooling.md` to its own file).
- A new style rule emerges from real friction across multiple language
  docs.
- A topic pattern recurs across languages and deserves a canonical
  shape (e.g. all HTTP-service topic files should cover the same
  subsections).

Don't revise this spec for one-off language quirks. Document the quirk
inside the language doc.
