# Names — Delta: Reserved `std`

> **Delta** — adds a paragraph on the reserved path name `std` to “Reserved
> Names” in `names.md`.

## Reserved Names

The keyword and reserved-word sets are defined in
[lexical-structure.md](lexical-structure.md). None of them may be declared,
so none of them can be shadowed: `let match = 1` and `let class = 1` are
errors.

Two groups of names are built in rather than declared:

- **Primitive type keywords** — `bool`, `string`, `number`, `int`,
  `float`, `i8`…`u64`, `f32`, `f64`, `null`, `unit`, `unknown` — are
  keywords: no declaration MAY bear their spelling, and there is nothing to
  shadow.
- **Built-in (non-primitive) type names** — `List`, `Array`, `Map`, `Set`,
  `StringBuilder`, `Task`, `Range`, `Result`, `Error` — and
  **intrinsic and namespace names** — `print`, `println`, `str`, `Math`,
  `Time`, `Task` (the namespace), and `ast` — SHOULD NOT be shadowed; this is
  a recommendation, not a restriction, and an inner binding may still shadow
  any prelude name. Intrinsics are described in the
  [builtins chapter](builtins/README.md).

The path name `std` is reserved at the header and in the manifest rather than
as an identifier: no manifest MAY map a dependency to the path name `std`, and
a root-level `mod std` or a `use` binding whose local name is `std` is `E0114`
([import-export.md](modules/import-export.md)). `std` remains an ordinary
identifier inside a function body, where the ordinary shadowing rule below
applies.

Shadowing a built-in type name means precisely this: a declaration
introduces an ordinary binding whose spelling is one of the non-primitive
built-in type names, in a scope where that type was visible, and from that
declaration to the end of the enclosing scope the name denotes only the new
binding. The built-in type is hidden: a use of the name in type position
inside that scope — an annotation, a type argument, a bound — no longer
resolves to a type and is an error (`E0101`). Likewise, shadowing an
intrinsic hides it: calls to the intrinsic inside that scope no longer
reach the intrinsic. Shadowing is what makes `let print = 0` legal and
`print("x")` afterwards an error — which is why both groups SHOULD be left
alone.
