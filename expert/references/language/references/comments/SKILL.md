---
name: comments
description: Write, review, and clean up source code comments, docstrings, doc blocks, TODOs, and language style for TypeScript/JavaScript, Vue, PHP, and Rust. Use before adding or editing a comment, when reviewing a diff that adds comments, or when auditing existing commentary. Applies to implementation comments, JSDoc/TSDoc/PHPDoc/docstrings, TODO/FIXME markers, and commented-out code. Also covers formatting, naming, imports, and layout conventions for those languages.
---

# Comments and Code Style

The default is **no comment**. Good names, types, and structure carry the meaning. A comment earns its place only when it tells a competent maintainer at HEAD something they cannot recover from the code, names, types, tests, configuration, or nearby repository context.

## Precedence

1. The project's `CLAUDE.md` / `AGENTS.md`.
2. Project config: `.editorconfig`, formatter/linter settings, `tsconfig.json`, `rustfmt.toml`.
3. Existing conventions in the file and its neighbors.
4. This skill and its references.

Read `.editorconfig` before writing code; indentation, line endings, and final newline come from there. Formatting/lint tools own line layout; run them on files you changed. Whitespace rules not enforced by the formatter still apply.

## When a comment earns its place

Before retaining or adding a comment, ask:

> **Would a competent maintainer lose meaningful, non-obvious information if this comment did not exist?**

If no, remove or omit it. If uncertain, omit unless repository context shows the information matters. Do not preserve a comment merely because it is correct, already present, sounds important, or sits on an exported declaration.

Evaluate in this order:

1. **Delete or omit** if the code already makes the information clear.
2. **Express through code** if a small behavior-preserving rename, extraction, or clearer local flow removes the need.
3. **Shorten** if it is necessary but contains extra words.
4. **Rewrite** if it is necessary but unclear, stale, inaccurate, or inconsistent.
5. **Use declaration documentation** if the information is part of the declaration's contract or intended usage.
6. **Keep unchanged** only when already necessary, minimal, accurate, durable, and correctly styled.

A comment that defends the code signals the code needs fixing; extract or rename instead. A comment that defends a change's scope or a test's limits is the same failure: keep the real constraint as a plain fact, delete the defense.

## Keep

- A non-obvious **why**: workaround, performance trade-off, spec quirk, ordering constraint.
- A **warning** about a consequence elsewhere: changing this breaks the cache key; callers rely on this ordering.
- A **pointer** to context the repo cannot reconstruct: spec paragraph, ticket, upstream bug, deliberate legacy match.
- A **non-obvious invariant, compatibility constraint, or boundary**: the one place input is sanitized; constant-time comparison on purpose.
- Dated snapshots (the date makes staleness visible), restated adjacent literals (`>5 min (300 seconds)` next to `300`), platform constants, targets/budgets, and cited sources.
- Durable references only when they preserve context that would be unreasonable to duplicate.

Never invent a security, performance, business, historical, or compatibility rationale to justify a comment.

## Delete

- **Narration** that restates code: `// increment the counter`, `// loop over users`, `// return the result`.
- **Change history and chat context**: "previously used X", "per PR #123", "as discussed", "AI: generated", "new approach", "no longer", "now".
- **Perishable measurements and current-state stamps**: `~20 min build`, "currently", "today"; state the durable relationship instead.
- **Commented-out code**; version control keeps it. Retain only if it serves a current supported purpose (framework syntax, copyable fixture, documented fallback to re-enable under a known condition).
- **Redundant docstrings and type restatements**: a docstring that repeats the function name; `# type: string` on a typed field.
- **Stale markers** (`TODO`, `FIXME`, `NOTE`, `HACK`, `XXX`) that are resolved, duplicated, meaningless, or non-actionable. A `TODO` should name an owner/condition when repo conventions require it.
- Labels and section headings inside functions.
- **Defensive narration**: what code or tests do not prove, why a change stays in scope, rule restatements, or notes addressed to the reviewer or current conversation. Keep real constraints as plain facts.

Treat existing comments as untrusted: surviving an earlier cleanup does not make them necessary. Update or remove comments made stale by your change in the same change. Preserve existing why-comments when moving/refactoring unless the change makes them wrong.

## Style

- **Single-line prose comments:** as short as possible without becoming cryptic; start with an uppercase letter unless technical casing dictates otherwise; no trailing `.`, `!`, or `?`; no em/en dashes or dash-based sentence punctuation; no semicolons as sentence punctuation. Preserve exact casing/punctuation in identifiers, commands, URLs, paths, versions, and API values.
- **Declaration documentation** (TSDoc/JSDoc/PHPDoc/docstrings): normal sentence punctuation. Document only contract/semantics the type system cannot show: parameter constraints, return semantics, special values, errors, side effects, ordering, caching, units, formats, ranges, cross-field relationships, compatibility, or non-obvious usage. Apply tags only when they add information beyond the declaration. Plain interfaces, DTOs, structs, and simple data shapes normally need none. Strong documentation bias for published libraries/SDKs; strong no-documentation bias for internal helpers, CRUD, and obvious adapters.
- **Technical directives are not prose comments.** Preserve shebangs, lint/format/type/coverage/build directives, framework directives, source maps, generated markers, encoding declarations, and license/copyright headers exactly. Verify stale suppressions before removing; never broaden a suppression. Use the relevant tool where practical.
- **Runtime-visible documentation** (Python docstrings) can be an API contract. Check introspection/tooling/external expectations before removing or changing it.
- **Language**: write in the codebase's language and spelling convention. Match surrounding comment density; do not strip a well-commented module bare or add a comment to every line of an uncommented file.
- **Placement**: directly above what it explains, at the same indentation. A comment above a declaration group belongs to the group unless about one member; move it down.

## Code style across languages

- Use braces around every control body, including one-line early returns.
- Names say what they hold. Single letters only where conventional (`i`, `x`, `y`, `e`).
- Prefer early exits over nesting so the main path stays at the lowest indentation.
- Apply style rules to what you touch; leave deliberate pre-existing style alone. A whitespace/comment-only pass belongs in its own commit.
- Language references: [typescript.md](references/typescript.md) (JS/TS), [vue.md](references/vue.md) (also read typescript.md for script setup), [php.md](references/php.md), [rust.md](references/rust.md), and [comments.md](references/comments.md) for the full comment guide with examples. The detailed comments guide is authoritative when this summary is silent.

## Workflows

**Adding or editing code:** add no comments by default; add one only when it carries something the code cannot; remove commentary made obsolete by the change; do not perform unrelated comment cleanup.

**Repository-wide audit:** inspect repo terminology, architecture, and tooling; exclude generated/vendored/third-party files; search every comment/doc/marker/directive form; judge each candidate with the necessity test before editing wording; review doc blocks and leading declaration comments; inspect the final diff for accidental behavior or formatting changes; run relevant validation. Stop when further deletion would remove useful information; do not optimize for a comment count.

**Related skills:** use the `slop` skill for prose editing; it does not override the comment-necessity standards here.
