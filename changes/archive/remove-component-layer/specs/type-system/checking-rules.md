# Checking Rules — Delta: Remove Component Checking

> **Delta** — removes component state declarations from the scope list, the
> component context flag, the component alternative from call checking,
> the entire `### Component invocation and children` section, the component
> entry in the explicit-type-argument list, and the component clause from the
> generated-code rule in `type-system/checking-rules.md`.

## Scopes

The binding-kind list becomes:

… `const`s, generic const parameters, parameters, loop variables, pattern
bindings, and `self`.

## Context flags

The paragraph becomes:

- **Context flags** — whether the body is `async`, the enclosing function's
  declared return type (`return`), and whether the body is inside a loop
  (`break`).

## Calls

The callee rule becomes:

- The callee must have a function type; anything else is `E0204`.

Delete the entire `### Component invocation and children` section.

## Explicit type arguments

The list of permitted receivers becomes:

… a method (`r.first<int>(xs)`), a trait static (`Trait.method<int>(x)`), or a
namespace member (`Task.all<int>(…)`).

## Generated code

The rule becomes:

- Type checking, borrow checking, mutability, and exhaustiveness rules apply
  to generated nodes.
