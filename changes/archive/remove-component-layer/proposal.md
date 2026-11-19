# Remove the Component Layer

**Status:** accepted · **Date:** 2026-11-19 · **Affects:**
`README.md`, `introduction.md`, `lexical-structure.md`, `grammar.md`,
`ast.md`, `types/`, `builtins/`, `ffi.md`, `memory-and-runtime.md`,
`error-handling.md`, `type-system/`, `expressions/`, `statements/`,
`modules/`, `functions.md`, `names.md`, and the deleted `components/`
chapter.

## Summary

Xulo's specification currently layers a complete UI subsystem on top of an
otherwise ordinary statically typed language: a function whose declared return
type is `View` is a *component*, and `@State`, `@Store`, `@Effect`,
`@Environment`, `$` binding arguments, component blocks, and a seven-chapter
`components/` directory describe how such a program renders. This change
**removes that layer from the language entirely**. Xulo becomes a systems
language: `main` returns `unit`, functions return ordinary values, and no
construct in the grammar, AST, checker, or runtime knows what a view is.

UI construction does not disappear from the ecosystem; it moves to where every
other library concern already lives. A future standard-library `std/ui` module
— outside this specification — may define its own tree types and rendering
conventions with `struct`, `enum`, and `fn`. The language assigns those types
no special meaning, so a program that builds a UI is an ordinary program that
builds values.

Because this removes syntax rather than adding it, the parity gate is
satisfied trivially: every guarantee the component layer provided is either
unnecessary once the layer is gone or remains available to a library. The
retired diagnostic range `E0701`–`E0799` is reserved and never reused.

## Motivation

### The language and the framework were fused

Everything the component layer needs already exists without it. Blocks, `if`,
`for`, functions, closures, `struct`, `enum`, and `List<T>` are sufficient to
build a UI tree as ordinary data. The component layer added a second meaning
for `fn` (return type `View`), a second meaning for `{ … }` (children instead
of statements), four declaration forms spelled with `@`, a non-expression
argument form (`$name`), and a reserved marker type. Each of those is reading
cost paid by every Xulo program, including the programs that never draw
anything.

### A systems language should not reserve a UI vocabulary

The specification describes memory ownership, borrowing, FFI, tasks,
cancellation, and exhaustive matching — the vocabulary of a systems language.
It also reserves `View` and `@`-prefixed declarations, retires a hundred error
codes to components, and frames the whole document as "UI-first". That framing
makes the language harder to adopt for the work its other chapters describe.

### The standard library is the right home

The specification already excludes `std/*` and library APIs
([README §1.1](../../../README.md)). UI types, layout, reactive state, and
rendering targets are library design problems. Keeping them out of the
language lets both evolve independently: a `std/ui` module can change its
component vocabulary without a language version, and the language can change
its type system without re-specifying layout.

### The removal is internally consistent before 1.0

The specification is a draft at `0.1.0`. The status rules previously said only
major versions remove constructs. This change declares `0.2.0`, states the
pre-1.0 rule explicitly — before `1.0` a minor version MAY remove or rework
constructs — and then performs the removal. After `1.0` the old rule returns
unchanged.

## Scope

**In scope.**

- Delete `components/` — `README.md`, `view-syntax.md`, `state.md`,
  `effect.md`, `environment.md`, `binding.md`, and `layout.md`.
- Remove `View` from the primitive types, the prelude, the reserved names, the
  ABI-safe list, the identity lists, and every example.
- Remove `@State`, `@Store`, `@Effect`, `@Environment`, the four
  `ComponentDecl` productions, the contextual keywords, and the `@` token.
- Remove component blocks, child items, `ComponentExpr`,
  `ComponentBlockNode`, `ChildItemNode`, and `BindingExprNode` from the AST.
- Remove `$` binding arguments; `$` remains only as the interpolation marker
  of `${…}` in template literals and `ast::quote!` holes.
- Restrict `main` to `fn main()`, `fn main(): unit`, and `async fn main()`.
- Retire `E0701`–`E0799` as reserved, never-reused codes, and delete the
  component error table.
- Reframe `README.md` and `introduction.md` as a systems-language
  specification, add a UI non-goal naming `std/ui`, and replace UI-flavored
  examples with data-processing examples.
- Record the pre-1.0 version rule in README §2.

**Out of scope.**

- Any `std/ui` API design, layout model, rendering target, or reactive-state
  library. Those are library documentation, not language specification.
- The implementation repository's grammar files (`xulo.ebnf`, `xulo.pest`,
  the tree-sitter grammar), parser, AST types, LSP, and tests. They must be
  updated in step, but they are not in this repository.
- Rewriting archived changes under `changes/archive/`. Their historical
  component references are intentional and remain.
- Reusing the retired `E07xx` numbers for any future diagnostic.

## Compatibility

This is a **breaking** change: a program that declares a component, uses
`@State`, or writes `$name` no longer parses or checks. No compatibility
shim is provided. The change is admissible because the specification is
pre-1.0 and README §2 now says so explicitly. `View` stops being reserved and
becomes an ordinary user type name; `@` stops being a token; the keyword count
is unchanged at 61 because the four component words were contextual, not
keywords.

## Non-goals

- No replacement component model in the language.
- No deprecation window or migration attribute for component syntax.
- No claim that Xulo programs cannot build user interfaces — only that the
  language does not define one.

## Readiness

- [x] Depends on nothing unaccepted; every delta is written against the
      chapters as they will read after this change.
- [x] All affected chapters have a delta under [`specs/`](specs/), including
      the deletion of `components/`.
- [x] The retired code range, the `@` token, the `$` marker, and the `View`
      name each have exactly one disposition.
- [x] The document map, terminology table, and reading order are updated in
      step with the deleted chapter.
