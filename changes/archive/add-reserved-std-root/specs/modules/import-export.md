# Import and Export — Delta: Reserved `std` Path Name and Header Names

> **Delta** — adds the reserved-path-name paragraph to “Package names and the
> manifest”, adds a reserved-name bullet to “Name collisions”, and adds one row
> to “Well-formedness table” in `modules/import-export.md`.

### Package names and the manifest

A package head resolves through a mapping the environment supplies — the
project's dependency list, as the ecosystem already writes it:

```toml
[dependencies]
lsp-server = "0.8"
clap       = { version = "4.6.6", alias = "clap_lib" }
"@acme/http" = { version = "1.2",  alias = "http" }
```

What this specification requires is only the shape of the rule, as it was
for string specifiers: a package head MUST resolve to exactly one package,
resolution MUST NOT depend on which file asks, and the mapping MUST be
given to the compiler outside the source text ([README §1.1](../README.md)).
Additionally, a conforming manifest maps every dependency to exactly one
**path name**:

| Manifest key | Path name | `alias` |
|--------------|-----------|---------|
| identifier (`clap`) | the key, unless `alias` renames it | optional |
| kebab-case (`lsp-server`) | the key, unless `alias` renames it | optional |
| anything else (`"@acme/http"`) | the `alias` | **required** |

When `alias` is present it **replaces** the key as the dependency's only
name in source: the key remains the manifest's identity for tooling, and a
path that spells a replaced key — `clap::args()` under `alias =
"clap_lib"` — is `E0607`. Two dependencies that derive the same path name
are a manifest error, not two ways to reach one package. Every dependency
MUST have a path-writable name — including one never named in source: the
environment initializes it regardless, and its path name is what any file
that later reaches it writes. The manifest format itself —
TOML shape, versions, sources — is tooling ([README §1.1](../README.md));
the compiler consumes the mapping.

The path name `std` is reserved for the standard library and MUST NOT be
given to a dependency. A manifest that maps a dependency to the path name
`std` is a manifest error; renaming the dependency with `alias` gives it a
different path name and resolves the error. The standard library's contents
are outside this specification ([README §1.1](../README.md)); reserving the
name states only which spellings a manifest cannot use.

## Name collisions

Every collision is decided where the names meet in the header:

- Two `use` bindings of one local name are `E0104`, whether they come from
  one statement or two:

  ```xulo
  use math::add;
  use util::add as add;    // error: `add` is bound twice
  ```

- A `use` binding and a file-scope declaration of the same name are two
  declarations in one scope — `E0104`, same as two declarations of any
  kind.
- A `mod` name is a binding like any other: two `mod` declarations of one
  name, a `mod` against a `use`, all `E0104`.
- A glob overlaps a binding, a `mod` name, or a file-scope declaration —
  `E0104`, reported at the glob.
- A root-level `mod` name or `use … as` alias that equals a manifest path
  name is `E0104`; the hint offers both repairs: rename the local `mod`, or
  give the dependency an `alias` in the manifest. There is no precedence
  rule between "package" and "local": the declaration-site error removes the
  ambiguity from the language rather than resolving it at each use.
- A root-level `mod std` — file-backed or inline, private or `pub` — is
  `E0114`, and so is a `use` or `pub use` binding whose local name is `std`, in
  any module: `use math as std`, `use routing::std`, `use routing::{std}`, or a
  glob that contributes `std`. A `use` binding shadows `std` for the whole file
  that writes it; a `mod std` inside a submodule is `parent::std` and cannot
  intercept the package-root spelling, so the `mod` half is root-only. `std` is
  reserved for the standard library at the header level; this is a reserved
  name, not a collision, so no second binding is needed to trigger it.
- A `use` MAY be shadowed by a declaration in an **inner** scope — a
  function body may declare `let form = …` and hide the binding for the rest
  of that block. Shadowing requires a nested scope exactly as in
  [`../names.md`](../names.md); at file scope it is a duplicate.
- `_` MAY NOT be used as a use entry or an alias: it is not an identifier
  ([`../names.md`](../names.md)).

Macro names form a separate namespace:

- Two `use` bindings of one macro name are `E0104`, even if one also imports a
  value or type of that spelling.
- A `use` binding and a module-level macro definition with one macro name are
  `E0104`.
- A glob that contributes a macro name overlapping an existing macro binding
  is `E0104`.
- A macro name MAY equal a value or type name in the same module; the two
  namespaces do not collide.
- Two macro definitions with one macro name in one module are `E1010`, not
  shadowing. For `#[macro]` and `#[macro_attr]`, a duplicate function
  identifier is the ordinary duplicate-declaration error; for
  `#[macro_derive]`, two functions with different identifiers may target the
  same name, which is `E1010`.

## Well-formedness table

| Violation | Code | Example |
|-----------|------|---------|
| Path names a member the target does not have | `E0601` | `use math::nope` |
| Path names a member that is not `pub` | `E0602` | `use math::helper` with `fn helper` unmarked |
| `pub use { x }` where `x` is a private local declaration | `E0602` | `struct S { … }` then `pub use { S }` |
| `pub use path::x` where the path's source keeps `x` private | `E0602` | `pub use math::helper` |
| Type-only binding used in a value position | `E0606` | `let u = User` after `use type net::User` |
| Path head unresolvable — unknown package, missing `mod` file, `super` above the root | `E0607` | `mod shapes;` with no `shapes.xulo` |
| Header form written in the body | `E0605` | a `use` after a top-level `fn` |
| A `mod` file claimed twice, or by the file that declares it | `E0610` | root `form.xulo` declaring `mod form;` |
| A root-level `mod std`, or a `use`/`pub use` binding whose local name is `std` | `E0114` | `mod std;`, `use math as std`, `use routing::std` |
| Two bindings for one local name — `use` × `use`, `use` × declaration, `mod` × `mod`, glob overlap, manifest head × local name | `E0104` | `use math::add;` then `use util::add` |
| `pub use { x }` where `x` is not bound in this module | `E0101` | `pub use { x }` with no declaration or use of `x` |
| A path that spells a manifest key an `alias` replaced | `E0607` | `clap::args()` with `alias = "clap_lib"` |
| A `use` entry never used in this module | `W0102` | `use math::add` with `add` never referenced |
| Two bindings for one macro name — `use` × `use`, `use` × macro definition, glob overlap | `E0104` | `use m1::w;` then `use m2::w` |
| Two macro definitions with one macro name in one module | `E1010` | two `#[macro_derive(Serialize)]` functions |

Codes are stable identifiers; the full scheme is in
[`../type-system/errors.md`](../type-system/errors.md).
