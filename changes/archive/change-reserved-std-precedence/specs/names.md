# Names — Delta: `use std;` Precedence

> **Delta** — replaces the reserved-`std` paragraph in “Reserved Names” in
> `names.md`.

## Reserved Names

The paragraph reads:

The path name `std` is reserved at the header and in the manifest rather than
as an identifier: no manifest MAY map a dependency to the path name `std`, and
a root-level `mod std` or a `use` binding whose local name is `std` is `E0114`,
except the bare `use std;`, which is `E0607` because the root has no members
([import-export.md](modules/import-export.md)). `std` remains an ordinary
identifier inside a function body, where the ordinary shadowing rule below
applies.
