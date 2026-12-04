# Design: Reserve `std` at the Manifest and the Header

## The decision

`std` is reserved in the two places that can give it a meaning other than the
standard library:

1. **A dependency's path name.** The manifest maps every dependency to exactly
   one path name (`modules/import-export.md`, “Package names and the
   manifest”). The path name `std` is forbidden; a manifest that produces it is
   a manifest error. `alias` remains the repair: a dependency keyed `std` may
   still be used under a different path name.
2. **A header binding.** At package-root scope, `mod std` (file-backed or
   inline) is `E0114`. Any `use` or `pub use` binding whose local name is
   `std`, in any module, is `E0114` as well. A `use` binding shadows `std` for
   the whole file that writes it, whether the name comes from `as`, from the
   last path segment, from a group, or from a glob; the check is therefore on
   the binding's local name, not on the alias syntax alone. `use std::math as
   std` and `use routing::std` are rejected the same way as
   `use routing as std`.

   A `mod std` declared inside a submodule is **not** banned. Bare paths are
   package-root-absolute (`modules/import-export.md`, “Paths”), so
   `parent::std` names a child of `parent` and cannot intercept a root-level
   `std::`. Only a `mod std` in the package's root module creates a root module
   named `std`. Banning submodule declarations would reject a spelling that
   cannot redirect `std::`, so the `mod` half stays root-only while the `use`
   half applies to every module.

A `std` identifier inside a function body is untouched. It is neither a
keyword nor a reserved word, and the existing shadowing rule for locals still
applies: `let std = 1` is legal, and it hides nothing outside its scope.

The chosen code is `E0114`, the next free number in the names family
(`E0101`–`E0199`). The trigger is a reserved name, not a collision: no other
binding has to exist for the error, and `E0104` would wrongly suggest renaming
one of two colliding names. The message is:

```text
error[E0114] semantic: the name `std` is reserved for the standard library
  = note: name the module or binding something else
```

The manifest side has no language code. It is reported by the package manager
before compilation, as the existing manifest errors are, and names the
dependency and the reserved path name.

## Where the rule lives

| Rule | Chapter |
|------|---------|
| A dependency MUST NOT take the path name `std` | `modules/import-export.md`, “Package names and the manifest” |
| `mod std` and a `std` `use` binding are `E0114` | `modules/import-export.md`, “Name collisions” and the well-formedness table |
| `std` is reserved at the header, not as an identifier | `names.md`, “Reserved Names” |
| `E0114` is registered | `type-system/errors.md`, “Name and declaration errors” |

The well-formedness table gains one row so the diagnostic is listed with the
other header errors, and `names.md` points at the module chapter rather than
repeating the manifest rule.

## Alternatives considered

### Keep shadowing: a package or root module named `std` replaces the built-in root

**Cost.** This is the status quo, and it makes `std::` depend on the dependency
set. A package that adds a dependency called `std` silently changes every
qualified path in its tree; a package moved between projects can change meaning
without any source edit. The standard library stops being the one tree every
program can name. Rejected.

### Make `std` a keyword or a reserved word

**Cost.** It would also forbid `let std = 1`, `fn std()` and every other
ordinary identifier use, which is a source-breaking change far beyond the
problem. The collision only exists at the header and in the manifest; a
keyword is the wrong tool. Rejected.

### Reuse `E0104` (collision)

**Cost.** `E0104` describes two bindings meeting in one scope, and its hint
offers a choice between them. Here there is no second binding to rename: the
name is reserved on its own, and the only repair is to choose another name.
Reusing `E0104` would misdescribe the failure. Rejected.

### Reserve only the manifest path name

**Cost.** A package with no manifest (a single-file program, a test harness)
could still write `mod std;` or `use routing as std;` and shadow the root. The
two entry points must agree or the reservation is only half enforced.
Rejected.

### Reserve only the source names

**Cost.** A dependency path name is resolved before any source name is seen
(`modules/import-export.md`, “A path head is a package name when the manifest
says so”). A manifest entry named `std` would shadow the built-in root without
any header spelling to reject. Rejected.

### Exempt globs: report only explicit `std` bindings

**Cost.** `use dep::*` binds plain names, including `std`, and bindings in scope
take precedence over the built-in tree. Exempting globs would leave the
indirect route by which a name reaches a file without being spelled, so a
dependency could shadow `std` for every file that globs it without a single
explicit `std` spelling to reject. Globs already
fail `E0104` when they contribute a name the file also declares, so making them
answer for a reserved name is the same treatment. Rejected.

### Reject `std` as a package's own `[package].name`

**Cost.** A package's own name is manifest identity, not a path name: other
packages reach it under the path name their manifest gives it, which this
change already constrains. Rejecting the identity too would forbid a package
from being *called* `std` while still allowing it to be *used* under another
name, and would broaden the change into manifest format policy. Out of scope.

## Consequences

- `std::` always denotes the standard library when the standard library is
  available; no dependency path name, root-level `mod std`, or `use` binding
  named `std` can intercept it. A `fn std()` or `let std` still shadows the
  head inside its scope and makes `std::` an error, but it cannot redirect the
  path to another module.
- A program that currently declares a root-level `mod std` or binds `std` with
  `use` gets `E0114` with a direct repair. A program whose manifest names a
  dependency `std` gets the manifest error and can add `alias`.
- No grammar changes, no keyword changes, and no change to local shadowing.
- **A glob is checked against the module it names.** `use dep::*` is `E0114`
  when `dep` exports a name `std`, so adding that export to a dependency can
  make a downstream glob fail without any edit to the downstream file. That is
  the sensitivity globs already have to `E0104` when they contribute a name the
  file also declares; it is not new to this change. Exempting globs would leave
  the one indirect route by which `std` could still be shadowed, so the check
  stays. A file that does not want the exposure names the members it uses
  instead of globbing.
- The package manager and the checker implement the two halves independently:
  the manifest error is raised while reading the manifest, `E0114` while
  resolving a header. A conforming toolchain reports the manifest error first,
  before any module is analyzed.
- The standard-library specification must drop its “a program that declares a
  package named `std` shadows the built-in root” sentence; that is its own
  change, not this one.
