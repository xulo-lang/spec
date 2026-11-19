# Names — Delta: Remove Component Naming Rules

> **Delta** — deletes the component entity row, the component-attribute casing
> row, and the component paragraphs; removes `View` from the built-in type
> list; deletes the component-state duplicate rule; and renames the reserved
> section in `names.md`.

## Entities

Delete this row:

| Components | A `fn` whose declared return type is `View` | Named exactly like any other function |

The argument-label row becomes:

| Argument labels | A named parameter | The label before `:` is the parameter's own name (`step_size`); it is part of a signature, not a separate binding |

## Naming conventions

The type-name row becomes:

| Structs, enums, traits, type aliases | UpperCamelCase | `User`, `Theme`, `Area`, `Client` |

Delete this row:

| Parameters declared as component attributes | lowerCamelCase | `spacing`, `variant`, `onClick` |

The prose after the table becomes:

A named parameter follows the function, variable, and parameter row: a named
argument writes the parameter's own name, so `splice`'s `delete_count`
parameter is passed as `delete_count: 2`.

Traits are named for the capability they describe, without an `I` prefix:
`Area`, not `IArea`; `Clone`, not `IClone`. Names SHOULD be descriptive rather
than abbreviated, and SHOULD NOT repeat their kind in the name (`user_names`
for a list of names, not `user_names_list`).

Types keep UpperCamelCase so that an identifier beginning with a capital
letter denotes a type and an identifier beginning with a lowercase letter
denotes a value or a function.

## Reserved names

The heading becomes `## Reserved Names`, and the opening sentence becomes:

The keyword and reserved-word sets are defined in
[lexical-structure.md](lexical-structure.md). None of them may be declared,
so none of them can be shadowed: `let match = 1` and `let class = 1` are
errors.

The built-in type list becomes:

- **Built-in (non-primitive) type names** — `List`, `Array`, `Map`, `Set`,
  `StringBuilder`, `Task`, `Range`, `Result`, `Error` — and

## Shadowing

Delete the paragraph about component state declarations and their duplicate
names.
