# Change Macro Expansion Cache Key

**Status:** draft · **Date:** 2026-12-04 · **Affects:**
`builtins/cache.md`, `changes/README.md`

## Summary

The macro expansion cache key currently accounts for "the bodies of functions
[the macro] calls inside the module". A macro whose implementation can call a
function in another module — most importantly a standard-library module, once
macros may use deterministic pure `std` — can therefore produce output that
depends on code the key does not cover, so a change to that code can serve a
stale entry.

This change makes the key cover every module the implementation can reach:

- the **Macro implementation** component hashes the bodies of every function
  the implementation can reach, transitively, in any module, not only the
  macro's own module; and
- a new **Standard-library implementations reached** component hashes the
  definition of every standard-library module the implementation can reach.

"Can reach" is the static call-graph relation the checking rules already use
when they check every function body the implementation can reach before the
macro runs. The key therefore does not depend on what a particular expansion
happens to call at run time, and over-approximating the set only invalidates an
entry earlier.

One construct needs an explicit boundary. An `ast::call_*` target is named by
a runtime `string`. An expansion whose reachable code contains a non-literal
`ast::call_*` name is therefore not cached: the call remains legal, but the
compiler runs the expansion without serving or storing an entry, so a name
computed at run time cannot escape the static reachable set.

The invalidation rule is reworded to match. This is a cache-correctness fix;
it does not grant macros access to any module, and the sandbox still decides
what an expansion may reach.

## Motivation

The cache is specified as transparent: a hit and a miss MUST produce the same
AST and the same diagnostics (`builtins/cache.md`, "Transparency"). That
promise holds only if the key covers everything the expansion observes.

Two rules in the current chapter leave a gap:

- **Key, Macro implementation** — hashes "the bodies of functions it calls
  **inside the module**". A function reached in another module is outside that
  phrase.
- **Invalidation** — "a change to a module the macro imports invalidates macros
  whose implementation **embeds** that module". A call to an imported
  function is not obviously an "embedding", and a standard-library module may
  not be "imported" through the source at all.

If a macro's implementation can reach `std::json` or `std::fmt` (deterministic,
hostless) and the expansion's output depends on it, an upgrade to that module
can change the output while every current key component stays the same. The
stale entry then violates transparency.

### Why this is worth fixing before macros reach `std`

The standard-library layering draft (outside this repository) proposes that
macros may use deterministic pure `std` while remaining barred from host
`std`. The cache rule such a design needs is exactly the gap above: a key that
covers reached standard-library modules. Fixing the rule now means the
layering design does not have to reopen `builtins/cache.md` later.

## Scope

In scope: the key components, the cacheability condition for `ast::call_*`,
and the invalidation rules of `builtins/cache.md`.

Out of scope:

- what a macro may reach — the sandbox (`builtins/sandbox.md`) decides that;
- how `std` is layered, versioned, or distributed;
- execution strategy, quota accounting, and the cache's storage format.

## Relationship to other work

The standard-library layering draft proposes the macro/`std` policy that makes
this rule load-bearing. This change is correct on its own — it closes a
transparency gap for any reached module, standard library or not — and does not
depend on that draft being accepted. Until macros may reach deterministic pure
`std`, the new component is vacuously empty.

## Deltas

The post-acceptance text is under [`specs/`](specs/).
