# Primitive Types — Delta: Remove `View`

> **Delta** — rewrites the opening classification, deletes the `## View`
> section, removes `View` from the reserved-name list, and drops the `View`
> cross-reference in `types/primitive-types.md`; every other primitive is
> unchanged.

## Opening classification

Primitive types are the built-in, non-composite types of Xulo. The
**primitive value types** — the base types `bool` and `string`, the numeric
family `number`, `int`, `float`, and the fixed-bit types `i8`…`u64`, `f32`,
`f64`, and the singletons `null`, `unit`, `unknown` — are reserved keywords:
a program may use them in type position and nowhere else, and no declaration
may bear their spelling ([`../lexical-structure.md`](../lexical-structure.md)).
The one **generic primitive**, `Range<T>`, keeps UpperCamelCase because it is
generic and is a name a reader meets beside user types. No program can declare
a new primitive type.

## View

Delete the entire `## View` section.

## Reserved names

The built-in type list becomes:

`List`, `Array`, `Map`, `Set`, `StringBuilder`, `Task`, `Range`, `Result`,
`Error`, `Ptr`

## See also

The closing cross-reference becomes:

`Result` and `Error` in [`../error-handling.md`](../error-handling.md);
`Range<T>` is specified above in this file.
