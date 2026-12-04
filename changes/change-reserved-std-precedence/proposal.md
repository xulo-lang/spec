# Change Reserved `std` Binding Precedence

**Status:** proposed · **Date:** 2026-12-04 · **Affects:**
`modules/import-export.md`, `names.md`, `type-system/errors.md`,
`changes/README.md`

## Summary

The accepted `add-reserved-std-root` change makes every `use` or `pub use`
binding whose local name is `std` `E0114`. That covers `use std;` as written,
but `use std;` is also the bare import of the standard-library root, which the
standard-library specification rejects with `E0607` because the root has no
members. Two rules therefore claim the same spelling.

This change gives the bare import its own code:

- `use std;` — the path is the standard-library root itself — stays `E0607`.
- `E0114` applies when a `use` gives the local name `std` to another module or
  member: `use std::math as std`, `use dep::std`, `use dep::{std}`, or a glob
  that contributes `std`.

No other spelling changes. The manifest path-name rule, the root-level
`mod std` rule, and the treatment of `math`/`json`/`net` are unchanged.

## Motivation

Two rules meet at `use std;`:

- `modules/import-export.md` says a `use` binding whose local name is `std` is
  `E0114`; `use std;` binds the last segment `std`.
- The standard-library specification (§2.3) says `use std;` is `E0607`: the
  root has no members of its own, so there is nothing to bind.

Leaving both in place makes the chapter ambiguous about which code a conforming
checker reports. The two failures are also different in kind: `use std;` names
the root and has no second module to redirect to, while `E0114` exists to stop
a *different* module or member from taking the name `std`. The bare import is
better served by `E0607`, whose message points at binding a module or member.

## Scope

In scope:

- the `E0114` trigger in `modules/import-export.md`, its well-formedness row,
  and the corresponding paragraph in `names.md`;
- the `E0114` row and note in `type-system/errors.md`.

Out of scope:

- the standard-library specification's `use std;` row — it already says
  `E0607` and is not changed here;
- the manifest path-name rule, the root-level `mod std` rule, `E0114`'s message
  and note, and every other `use` spelling;
- the checker and package-manager implementation, which follow these rules.

## Deltas

The post-acceptance text is under [`specs/`](specs/).
