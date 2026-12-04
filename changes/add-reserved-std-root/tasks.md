# Tasks: Add Reserved `std` Root

An acceptance must make these edits together; the change is folded in whole or
not at all.

- [ ] `modules/import-export.md` — add the reserved-path-name paragraph to
      “Package names and the manifest”, the reserved-name bullet to “Name
      collisions”, and the `E0114` row to “Well-formedness table”
      ([specs/modules/import-export.md](specs/modules/import-export.md)).
- [ ] `names.md` — add the reserved-`std` paragraph to “Reserved Names”
      ([specs/names.md](specs/names.md)).
- [ ] `type-system/errors.md` — register `E0114` in “Name and declaration
      errors” and its note ([specs/type-system/errors.md](specs/type-system/errors.md)).
- [x] Confirm `E0114` is unused elsewhere; the names family is
      `E0101`–`E0199` and the last registered code is `E0113`. Checked during
      review: `E0114` is free.
- [ ] Move this directory to `changes/archive/`, set the proposal status to
      `accepted`, and move the index row to “Archived”.
- [ ] Out-of-repository follow-ups, tracked separately: the package manager
      reports the manifest path-name error; the checker emits `E0114` for a
      root-level `mod std` and for a `use`/`pub use` binding named `std`; the
      standard-library specification drops its “a program that declares a
      package named `std` shadows the built-in root” sentence in its own
      change.
