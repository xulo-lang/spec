# Design: removing the component layer

## The decision

The language keeps no UI construct. Concretely:

- **No `View`.** `View` leaves the primitive types, the prelude, the
  reserved-name list, and the ABI-safe list. It becomes a free UpperCamelCase
  identifier a program may declare.
- **No component declarations.** `@State`, `@Store`, `@Effect`, and
  `@Environment` are removed, and with them the `ComponentDecl` production,
  the `State`/`Store`/`Effect`/`Environment` contextual keywords, and the `@`
  token itself.
- **No component calls or children.** `ComponentCall`, `ComponentBlock`,
  `ChildItem`, `ComponentExpr`, `ComponentBlockNode`, `ChildItemNode`, and
  `BindingExprNode` are removed. An identifier followed by arguments is a call;
  a block is always a block of statements.
- **No `$` binding arguments.** The two-way binding form is removed from
  `Argument`; `$` survives only inside `${…}` interpolation in template
  literals and `ast::quote!` holes.
- **No component entry point.** `main` returns `unit`; `fn main(): View` is
  gone.
- **No component diagnostics.** `E0701`–`E0799` are retired and reserved, and
  the component error table is deleted.

`components/` is deleted in full. The document map, terminology table,
reading order, and every cross-reference are updated in the same change.

## Alternatives considered

### Keep the component layer and document `std/ui` around it

**Cost.** The layer is the larger half of the language's reading surface, and
it is the half least connected to the systems features. Keeping it preserves
the UI-first framing the change is meant to remove and leaves `View` and `@`
reserved forever. Rejected.

### Move the component layer into the standard library without changing the language

A library cannot introduce a return type that changes a function's meaning, a
children block, four `@` declarations, or a checker-recognized binding
argument. Those need grammar and checker support, which is exactly what makes
them language constructs. Building a UI with ordinary functions and data is
possible today; the special syntax is not needed. Rejected.

### Keep the syntax behind a deprecation warning

**Cost.** A deprecation window keeps every removed production, node, and
diagnostic alive in the specification, and the specification has no
"deprecated" status for constructs. Pre-1.0, a clean removal is cheaper than a
dual surface, and no conforming program exists to migrate. Rejected.

### Keep `@` and `View` reserved for future use

**Cost.** `View` as a reserved word taxes every program that wants the name;
`@` as an unused token taxes every lexer and parser. Reserving names "just in
case" is a promise the specification does not need to make. Both are released.
`$` is *not* released because interpolation genuinely uses it.

### Chosen: remove the layer and reframe the language

**Why.** It reduces reading, removes a whole diagnostic family, releases a
token, and aligns the document with the systems-language chapters that already
dominate it. The parity gate admits removals that keep guarantees — here the
removed guarantees belong to a subsystem that no longer exists, and a library
can rebuild the useful parts with ordinary types.

## Deletion convention for `specs/components/README.md`

`components/` has no post-acceptance text because it no longer exists. Its
delta file therefore follows a deletion form rather than a replacement form:

> The delta's blockquote names `components/README.md` and states that the file
> and its six siblings are deleted. The body is the list of deleted files and
> the cross-reference sweep, not replacement prose.

This is the convention this change introduces for whole-chapter deletion; a
future removal delta MUST use the same form.

## Consequences

### Grammar

- `Statement` loses the `ComponentDecl` alternative; `Expression` loses
  `ComponentCall`; `Argument` becomes `[ Identifier ":" ] Expression`.
- `ComponentDecl`, `StateDecl`, `StoreDecl`, `EffectDecl`, `EnvironmentDecl`,
  `ComponentCall`, `ComponentBlock`, and `ChildItem` are removed, and their
  rows leave the production index.
- `SymbolOperator` loses `"@"`.
- `PostfixOperand` still parses `Name(args)` and `Name<T>(args)` as calls; the
  children-block form has no production.

### AST

- `ComponentDeclaration` and its four interfaces are removed from
  `DeclarationNode`.
- `ComponentExpr` leaves `ExpressionNode`.
- `ComponentBlockNode`, `ChildItemNode`, and `BindingExprNode` are removed;
  `ArgNode.value` is `ExpressionNode`.
- `PlaceNode` is an assignment target only.

### Types

- `View` leaves `primitive-types.md`; `Range<T>` is the only generic
  primitive.
- `types/README.md` drops its View row and topic mention.
- Function-type and call examples no longer mention `View`.

### Builtins and boundaries

- `prelude.md` drops the `View` row and names its group "Value types".
- `intrinsic-functions.md` drops the `<view>` display row.
- `ffi.md` drops `View` from the non-ABI-safe enumeration.
- `memory-and-runtime.md` and `error-handling.md` drop the unprovided
  environment-key failure row; identity lists name only function values,
  `Task<T>`, and `Error`.

### Checking and diagnostics

- The component invocation section, component state scope, context flag, and
  generated-node clauses are removed from `checking-rules.md`.
- `E0204` says "function type", `E0501` names only ordinary non-`async`
  contexts, and `E0609` allows only `unit`.
- The `E0701`–`E0799` range row and the whole component error table are
  deleted, and a retirement note replaces them.

### Modules and names

- `main` has three signatures, all returning `unit`.
- A "component body" placement rule disappears from `source-files.md`.
- Component naming rows, the component-attribute casing rule, and the
  component-state duplicate rule disappear from `names.md`.
- UI-themed import examples become networking examples.

### README and introduction

- Version becomes `0.2.0`; the opening names a systems language; the purpose
  list drops "component".
- §1.1 gains a UI row naming `std/ui`, and "rendering back ends" leaves the
  implementation row.
- The document map and terminology table lose `components/`, `View`,
  `component`, and "view function".
- §2 states the pre-1.0 removal rule.
- `introduction.md` reframes the goals, adds a "No UI framework in the
  language" non-goal, replaces the `Counter` tour with a data example, and
  changes the comparison row from "Components" to "UI".

### Parity

The change removes syntax and keeps every guarantee that survives the
subsystem. Under the gate's removal clause this is admissible; because the
removal reworks the surface before `1.0`, it is a minor version.
