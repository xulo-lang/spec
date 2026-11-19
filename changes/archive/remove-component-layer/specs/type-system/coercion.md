# Coercion and Implicit Conversion — Delta: Remove `View?` Narrowing

> **Delta** — deletes the `View?` → `View` row from the coercion table in
> `type-system/coercion.md`; every other coercion is unchanged.

## Coercion table

Delete this row:

| `View?` | `View` | `E0201`; `E0702` in a component block | narrow first: `v ?? fallback` |
