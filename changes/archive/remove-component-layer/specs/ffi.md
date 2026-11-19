# Foreign Function Interface — Delta: Remove `View` from Non-ABI-Safe Types

> **Delta** — removes `View` from the enumeration of non-ABI-safe types in
> `ffi.md`; the ABI-safe whitelist itself is unchanged.

## Non-ABI-safe types

The enumeration becomes:

`List`/`Map`/`Set`, `struct`, `enum`, tuples, `Task`, `Result`,
`Error`, function values, and every generic instantiation other than an
ABI-safe one.
