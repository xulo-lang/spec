# Import and Export — Delta: `use std;` Precedence

> **Delta** — replaces the `E0114` bullet in “Name collisions” and the
> `E0114` row in “Well-formedness table” in `modules/import-export.md`.

## Name collisions

The `E0114` bullet reads:

- A root-level `mod std` — file-backed or inline, private or `pub` — is
  `E0114`, and so is a `use` or `pub use` binding whose local name is `std`, in
  any module, except the bare `use std;`. `use std;` is `E0607`: it names the
  standard-library root itself, which has no members, so there is nothing to
  bind (standard-library specification §2.3). `E0114` applies when the path
  gives the name `std` to another module or member: `use math as std`,
  `use routing::std`, `use routing::{std}`, or a glob that contributes `std`.
  A `use` binding shadows `std` for the whole file that writes it; a `mod std`
  inside a submodule is `parent::std` and cannot intercept the package-root
  spelling, so the `mod` half is root-only. `std` is reserved for the standard
  library at the header level; this is a reserved name, not a collision, so no
  second binding is needed to trigger it.

## Well-formedness table

The `E0114` row reads:

| Violation | Code | Example |
|-----------|------|---------|
| A root-level `mod std`, or a `use`/`pub use` binding whose local name is `std` other than the bare `use std;` | `E0114` | `mod std;`, `use math as std`, `use routing::std` |
