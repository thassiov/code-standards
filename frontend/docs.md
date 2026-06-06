# Frontend — Docs

What documentation is expected, in what shape.

## 1. README structure

Every frontend project's `README.md` follows the same 7 sections, in this order:

```markdown
# <Project Name>

> One-sentence pitch. What it is, who it's for.

## 1. Purpose

2-4 sentences. Why this exists, what problem it solves, who consumes it.

## 2. Stack

Table form. The same headings every project uses:

| Component | Choice |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript 5.9 |
| Styling | Tailwind CSS v4 |
| UI components | shadcn/ui (Radix primitives) |
| State (server) | TanStack Query 5 |
| State (client) | React Context (or Zustand if used) |
| Forms | React Hook Form 7 + Zod 4 |
| HTTP | Axios 1.16 |
| Component tests | Vitest 3 + Testing Library |
| E2E tests | Playwright 1.60 |
| Auth | <BFF cookie via Route Handlers> (or named provider) |
| Backend | <link to backend repo + API base URL> |

## 3. Quick start

```bash
# prereqs
node --version  # >= 20.9

# install + dev
npm install
cp .env.example .env.local  # fill in values
npm run dev
# open http://localhost:3000
```

## 4. Configuration

Each env var documented with one line. Pull from `.env.example`.

| Variable | Required | Default | What |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | yes | — | Base URL of the backend REST API |
| `AUTH_COOKIE_SECRET` | yes | — | Secret used to sign auth cookies (32+ bytes) |
| `UPSTREAM_BEARER_TIMEOUT_MS` | no | `10000` | Upstream HTTP timeout |

## 5. Architecture

One ASCII diagram showing the runtime boundaries (frontend, BFF route handlers, backend, db).
Then a short "where does X live?" guide that maps the major feature areas to directories.

## 6. Development

Subsections (only what applies):

- Available scripts (one-line each, from `package.json`)
- Running tests (`npm run test`, `npm run test:e2e`)
- Code style + verification (`npm run verify`)
- Adding a shadcn component
- Debugging the auth flow

## 7. References

Links to:
- Related repos (backend, infra)
- Code-standards repo
- ADRs (`docs/decisions/`)
- Project board
```

The 7 sections are non-negotiable. Add subsections under each, don't add new top-level sections.

## 2. Code docstrings — TSDoc on exports

Every exported function, component, and type gets a TSDoc block. Internal (non-exported) symbols
don't need them.

```tsx
/**
 * Render a card preview of a listing.
 *
 * Renders the title, photo (or fallback), engagement counts, and a like
 * button. Memoised on `listing.id + listing.likeCount`; safe to use in
 * long feed lists.
 *
 * @param listing - Listing to render. The `media[0]` is used as the
 *   primary photo if present.
 * @param onLike - Called when the user clicks the like button. Receives
 *   the listing id. Caller is responsible for the optimistic update.
 * @throws Never — render failures fall through to the parent error
 *   boundary.
 */
export function ListingCard({ listing, onLike }: ListingCardProps) {
  // …
}
```

### Rules

- **Document the contract, not the mechanics.** "Renders a card" is fine; don't enumerate the DOM
  tree.
- **`@param` lines explain semantics**, not types (the type is in the signature). If a param has
  non-obvious validation or side effects, that's what goes in the doc.
- **`@throws` is required for functions that can throw.** "Never" is a valid `@throws` value and
  is preferred over silence.
- **`@example` blocks** for any non-obvious API surface. One example is worth 100 words of prose.
- **No `@deprecated` without `@see`.** Always point to the replacement.

### What NOT to document

- Inline event handlers, render-only JSX subtrees, trivial getters.
- One-liner utilities whose name is self-documenting (`cn`, `slugify`).
- Test files.
- shadcn-vendored `components/ui/*` — leave the vendored files alone; document only what you wrap.

## 3. ADRs (Architecture Decision Records)

Decisions about tools, libraries, integration boundaries, or significant patterns get an ADR.
Decisions about CSS class names do not.

Filename: `docs/decisions/<NNNN>-<slug>.md`, numbered in commit order, zero-padded to 4 digits.

Template (the same template as the backend / go standards — share the muscle memory):

```markdown
# ADR <NNNN>: <Title>

**Status:** proposed | accepted | superseded by ADR <N> | deprecated
**Date:** <YYYY-MM-DD>

## Context

What's the situation that forces a decision? What constraints apply (technical, deadline,
existing-code, team)? 1-3 paragraphs.

## Decision

The decision itself, in 1-2 sentences. State it as a directive: "We will use X."

## Rationale

Why this option over the alternatives considered. Enumerate the alternatives if there were any.
If the decision was forced by a constraint, name the constraint.

## Consequences

What changes downstream? What new constraints does this create? What's now harder? What's now
easier? Be honest about the downsides — an ADR with no downsides is a marketing brochure.

## References

External links, related ADRs, PR or issue numbers.
```

### When to write an ADR

Required:

- Adding or removing a top-level dependency (Tailwind v4 → vanilla CSS, axios → fetch).
- Changing the auth model (cookie → token in localStorage, or vice versa).
- Picking an i18n library, a forms library, a state-management library.
- Renaming a core domain concept that affects file/folder structure.
- Disabling a code-standards rule across the project.

Not required:

- Adding a component, page, or feature.
- Refactoring within a file.
- Bumping a patch version of a dep.

### ADR lifecycle

ADRs are **append-only**. To change a decision, write a new ADR (`0007-…`) and set the old one's
status to `superseded by ADR 0007`. Never edit historical ADRs' content — that erases the
reasoning trail.

## 4. Inline comments

The rules from the backend standard apply unchanged. The headlines:

- **Why-not-what.** The code says what; the comment says why. "Sort descending because the
  product team wants newest-first by default" — the `.sort((a,b) => b.t - a.t)` shows the what.
- **No commented-out code.** Delete it. `git log` is the archive.
- **TODOs include owner and date.** `// TODO(thassio, 2026-06-01): handle pagination cursor`. A
  TODO without an owner is a tombstone.
- **No JSDoc on internal helpers.** TSDoc is for exports.

## 5. Generated docs

| Project type | Generate API docs? |
|---|---|
| App (consumed by humans) | Yes — when the output feeds a shared docs site or developer-reference surface |
| Library (consumed by other projects) | Yes — TypeDoc, published to `docs/` |
| Component library (shared) | Yes — Storybook stories double as docs |

TypeDoc against an app is worth running when TSDoc coverage (per §2) is high enough that the output reads as reference material. If the app's exports are
sparsely documented, fix the documentation first — don't excuse it by skipping the generator. Generated output is gitignored; the source of truth is the
TSDoc in code.

## 6. Cross-references

- **Internal links use relative paths.** `[tooling.md §1](tooling.md#1-tsconfigjson)`.
- **External links use absolute URLs.** No bare hostnames; always include `https://`.
- **No dead links.** A README link that 404s is a worse signal than no link at all. Periodically
  run `lychee` or similar.

## 7. CHANGELOG (when applicable)

For libraries and component packages, maintain `CHANGELOG.md` per [Keep a Changelog](https://keepachangelog.com/).

For apps, the CHANGELOG is `git log` + your project board. Don't manually maintain a CHANGELOG for
an app unless you publish release notes externally.

## 8. What's intentionally NOT here

- **Wiki pages, Notion docs, Confluence pages.** Project docs live next to code. If the team uses
  a wiki, link to it from the README — don't duplicate content.
- **In-repo design system docs.** Use shadcn's docs (or upstream Radix). Document only the
  project's wrappers if they diverge.
- **In-source-code "history" comments** (`// 2026-01-15: fixed bug`). That's what `git log` and
  PR descriptions are for.
