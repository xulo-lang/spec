# Macro Cache — Delta: Reached Modules in the Key

> **Delta** — replaces the "Macro implementation" key component, adds a
> cacheability rule for non-literal `ast::call_*` names, and replaces the
> imported-module bullet of "Invalidation" in `builtins/cache.md`.

## Key

Replace the **Macro implementation** bullet with:

- **Macro implementation** — a hash of the macro's checked definition,
  including the bodies of every function the implementation can reach,
  transitively, in the macro's own module and in any other module, and the
  definition of every macro it can reach through `ast::call_*`. Reachability
  is the transitive static call graph of the checked implementation — the same
  relation `type-system/checking-rules.md` uses when it checks every function
  body the implementation can reach before the macro runs — computed before
  the macro runs; over-approximating it only invalidates an entry earlier. A
  change to the macro's code, to any function it can reach, or to a macro it
  can reach invalidates the entry even when the input is unchanged. The
  execution strategy is not part of the key.

The key tuple is unchanged.

## Cacheability

Add this section after "Key":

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
  module, a reachable dependency module, or any other reachable module —
  invalidates the entry, whether the reached definition is embedded or called
  through a function;
