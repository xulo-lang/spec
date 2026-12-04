# Type Errors and Diagnostics — Delta: `E0114` Excludes `use std;`

> **Delta** — replaces the `E0114` row and note in “Name and declaration
> errors” in `type-system/errors.md`.

## Name and declaration errors

The row reads:

| `E0114` | a root-level `mod` named `std`, or a `use`/`pub use` binding whose local name is `std` other than the bare `use std;`, in any module | `mod std;`, `use math as std`, `use routing::std` | ``the name `std` is reserved for the standard library`` | [import-export.md](../modules/import-export.md) |

The note reads:

`E0114` carries the note `` = note: name the module or binding something else ``.
The bare `use std;` is `E0607`; it names the root itself, which has no members.
