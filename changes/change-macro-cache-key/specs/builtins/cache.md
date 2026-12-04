# Macro Cache — Delta: Reached Modules in the Key

> **Delta** — replaces the "Macro implementation" key component, adds a key
> component, adds a cacheability rule for non-literal `ast::call_*` names, and
> replaces the imported-module bullet of "Invalidation" in `builtins/cache.md`.

## Key

Add one component to the key tuple, immediately after "hash of macro
implementation":

```text
 hash of standard-library implementations reached,
```

Replace the **Macro implementation** bullet with:

- **Macro implementation** — a hash of the macro's checked definition,
  including the bodies of every function the implementation can reach,
  transitively, in the macro's own module and in any other module (including
  standard-library modules), and the definition of every macro it can reach
  through `ast::call_*`. Reachability is static: it is the call graph of the
  checked implementation, so the set is computed before the macro runs, and
  over-approximating it only invalidates an entry earlier. A change to the
  macro's code, to any function it can reach, or to a macro it can reach
  invalidates the entry even when the input is unchanged. The execution
  strategy is not part of the key.

Add a bullet after it:

- **Standard-library implementations reached** — a hash of the definition of
  every standard-library module the implementation can reach, so that a
  standard-library upgrade that leaves the expansion's input unchanged still
  invalidates the entry. A macro whose implementation can reach no
  standard-library module has an empty component.

## Cacheability

Add a section after "Key":

An expansion is cached only when every `ast::call_*` call in the
implementation's reachable code — including code reached through another
macro — names its target with a string literal. A literal name is statically
known and its target is included in the reachable sets above; a non-literal
name can select a macro the static set cannot see, so the compiler runs the
expansion without serving or storing an entry. A computed name remains legal;
it only forfeits reuse.

## Invalidation

Replace the "a change to a module the macro imports …" bullet with:

- a change to any module the implementation can reach — the macro's own
  module, a reachable user module, or a reachable standard-library module —
  invalidates the entry, whether the reached definition is embedded or called
  through a function;
