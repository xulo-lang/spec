# Prelude — Delta: Remove `View`

> **Delta** — deletes the `View` row of the prelude table and renames the
> “Value and marker types” group to “Value types” in `builtins/prelude.md`;
> every other name and rule is unchanged.

## Prelude names

Delete this row:

| `View` | the marker type a component returns | [`../types/primitive-types.md`](../types/primitive-types.md) |

## Reserved names

The group row becomes:

| Value types | `List`, `Array`, `Map`, `Set`, `StringBuilder`, `Task`, `Range`, `Result`, `Error`, `Format` |
