# Lexical Structure — Delta: Remove Component Vocabulary

> **Delta** — deletes the `## Contextual Keywords` section, replaces the
> `@`/`$` row of the symbol table, and changes the `::` path example in
> `lexical-structure.md`; everything else is unchanged.

## Contextual keywords

Delete the entire `## Contextual Keywords` section. Its two remaining facts
move into the surrounding prose as follows:

`print` and `println` are intrinsics, not keywords: they are ordinary names in
the prelude and may be shadowed like any other prelude name.

`State`, `Store`, `Effect`, and `Environment` are ordinary identifiers again:
they have no contextual meaning, because the `@`-declaration family they
introduced is removed.

## Operators and delimiters

Replace the row that names UI and state with:

| Interpolation | `$` | Begins `${…}` in a template literal or an `ast::quote!` hole |

`@` leaves the token table entirely; it is no longer a `SymbolOperator`.

## Paths

The `::` example becomes:

`::` names every qualified name — a path (`net::http::Client`), a variant
(`Level::High`), an associated function (`math::max`), or a trait method
(`Area::area`). `.` never separates path segments.
