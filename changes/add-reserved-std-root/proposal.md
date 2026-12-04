# Add Reserved `std` Root

**Status:** proposed · **Date:** 2026-12-04 · **Affects:**
`modules/import-export.md`, `names.md`, `type-system/errors.md`,
`changes/README.md`

## Summary

`std` should name the standard library in every program, so it must not name
anything else. This change reserves the spelling at the two places a program
can introduce it:

- **Manifest path name.** A conforming manifest MUST NOT map any dependency to
  the path name `std`. That is a manifest error, reported by the environment
  before any module is checked; renaming the dependency with `alias` gives it
  a different path name.
- **Header names.** A root-level `mod std` — file-backed or inline, private or
  `pub` — is `E0114`, and so is any `use` or `pub use` binding whose local name
  is `std`, in any module. The new code `E0114` covers a reserved name at the
  header level. A `mod std` inside a submodule is not banned: bare paths are
  package-root-absolute, so `parent::std` cannot intercept `std::`. A `use`
  binding is different — it binds the plain name `std` in the file that writes
  it — so the ban covers every module.

No other spelling changes. `std` remains an ordinary identifier inside a
function body, and it is not added to the keyword or reserved-word sets. The
new diagnostic carries the message ``the name `std` is reserved for the
standard library`` and a note asking the author to choose another name.

The standard library itself is outside this specification
([README §1.1](../../README.md)). This change does not define its contents or
versioning; it only states which source spellings cannot be used for a
dependency or a local module when `std` has to keep its meaning.

## Motivation

Today `std` is not special in the language. It reaches the checker as an
ordinary path head, and the standard-library specification
(`xulo-lang/std-spec`, `modules/README.md` §2.4; outside this repository)
currently says that a program declaring a package or root module named `std`
shadows the built-in root entirely. That makes the meaning of `std::…` depend
on the dependency set:

```toml
[dependencies]
std = "0.3"          # a package, unrelated to the standard library
```

```xulo
use std::io;         // which `std`? the dependency, not the standard library
```

The same happens without a manifest, through a root module or a `use` binding:

```xulo
mod std;             // a local module now answers `std::`
use routing as std;  // an alias now answers `std::`
```

In both cases a reader cannot tell what `std::` means without inspecting the
manifest and every header in the package, and moving code between packages can
change the meaning silently. The standard library is the one tree every
program can reach; letting a program replace it makes the qualified spelling
non-portable exactly where portability matters most.

Rejecting the spelling at the header and at the manifest is narrower than
making `std` a keyword: it leaves `let std = 1` and `fn std()` working, and it
does not change the identifier grammar.

## Scope

In scope:

- the manifest rule for the path name `std`;
- a root-level `mod std` and every `use`/`pub use` binding whose local name is
  `std`, including `use … as std`, `use path::std`, `use path::{std}`, and a
  glob that contributes `std`;
- the new diagnostic `E0114` and its entries in the names chapter and the
  error tables.

Out of scope:

- the contents, module list, versioning, or availability of the standard
  library — outside this specification ([README §1.1](../../README.md));
- the manifest format itself (TOML shape, versions, sources) — tooling
  ([README §1.1](../../README.md)); this change states only the reserved path
  name;
- a package's own `[package].name`, which is manifest identity rather than a
  path name; other packages reach it under the path name they choose, which
  this change already covers;
- any other name (`math`, `json`, `net`, …) keeps the shadowing rule it has
  today; only `std` is reserved;
- a `mod std` declared inside a submodule, which names `parent::std` rather
  than a root module and cannot intercept the package-root spelling;
- the behaviour of `std::` when the standard library is absent — that is the
  standard-library specification's subject.

## Relationship to other work

A standard-library layering decision (outside this repository) requires `std`
to be a reserved package root so a program cannot shadow the built-in tree, and
asks that the package manager report the manifest error first. This change is
the language half: it fixes the header names and the diagnostic, and leaves the
manifest check to the environment. The standard-library specification states
its own version of the rule in a separate change.

## Deltas

The post-acceptance text is under [`specs/`](specs/).
