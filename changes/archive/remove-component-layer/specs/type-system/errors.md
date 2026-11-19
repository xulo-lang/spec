# Type Errors and Diagnostics — Delta: Retire the Component Codes

> **Delta** — deletes the `E0701`–`E0799` range row, adds the retirement
> note, updates `E0204`, `E0501`, `E0609`, and the `E0606` example, and
> deletes the entire `### Component errors` table in
> `type-system/errors.md`.

## Error code ranges

Delete this row:

| `E0701`–`E0799` | components | [`../components/README.md`](../components/README.md) |

Add this paragraph after the range table:

The table above is a coarse map of the families; a family's codes may be
spread across several chapters. The `Specified in` column of the tables below
gives the precise chapter for each individual code. `E0701`–`E0799` are
**retired and reserved**: they diagnosed the component layer, which is no
longer part of the language, and the numbers are never reused.

## Expression and call errors

`E0204` becomes:

| `E0204` | a callee has no function type | `let n = 1` then `n()` |

## Async errors

`E0501` becomes:

| `E0501` | `await` is written outside an `async` context: in a non-`async` function or closure body, at module top level, or in a `#[test]` function that is not marked `async` |

## Module errors

`E0609` becomes:

| `E0609` | `main` has parameters or any return type but `unit` | `fn main(argc: int)` |

`E0606`’s example becomes:

| `E0606` | a type-only binding — declared by `use type`, or propagated through a `pub use` chain — is used where a value is required | `let u = User` after `use type net::User` |

## Component errors

Delete the entire `### Component errors` section, including its table and the
paragraph about argument failures inside a component invocation.
