# Change Macro Expansion Cache Key

**Status:** accepted · **Date:** 2026-12-04 · **Affects:**
`builtins/cache.md`, `changes/README.md`

## Summary

The macro expansion cache key currently accounts for "the bodies of functions
[the macro] calls inside the module". A macro whose implementation can call a
function in another module can therefore produce output that depends on code
the key does not cover, so a change to that code can serve a stale entry.

This change makes the key cover the function bodies and macro definitions the
implementation can reach:

- the **Macro implementation** component hashes the bodies of every function
  the implementation can reach, transitively, in the macro's own module and in
  any other module it can reach.

The key tuple keeps its existing shape. No separate module-version component
is added: hashing the reached function bodies already covers a change to a
reached function's behaviour.

"Can reach" is the transitive static call graph of the checked implementation,
computed before the macro runs. Over-approximating the set only invalidates an
entry earlier; it never serves a stale one.

One construct needs an explicit boundary. An `ast::call_*` target is named by
a runtime `string`. An expansion whose reachable code contains a non-literal
`ast::call_*` name is therefore not cached: the call remains legal, but the
compiler runs the expansion without serving or storing an entry, so a name
computed at run time cannot escape the static reachable set.

The invalidation rule is reworded to match. This is a cache-correctness fix;
it does not grant macros access to any module, and the sandbox still decides
what an expansion may reach.

The standard library is outside this specification ([README §1.1](../../README.md)).
This change therefore states the rule over modules generally and introduces no
standard-library-specific component or term.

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
  function is not obviously an "embedding".

If a macro's implementation can reach a function in another module and the
expansion's output depends on it, a change to that function can change the
output while every current key component stays the same. The stale entry then
violates transparency.

### Why this is worth fixing now

The gap is independent of any particular library layout: it exists whenever a
macro reaches across a module boundary. Fixing it once, generically, means a
later library or package design does not have to reopen `builtins/cache.md`.

## Scope

In scope: the key components, the cacheability condition for `ast::call_*`,
and the invalidation rules of `builtins/cache.md`.

Out of scope:

- what a macro may reach — the sandbox (`builtins/sandbox.md`) decides that;
- the definitions of types and consts that reachable code references — this
  change extends the existing function-body hash across modules and does not
  redefine what a checked definition includes; hashing those definitions too
  would be a separate change;
- the standard library and its versioning — outside this specification
  ([README §1.1](../../README.md));
- execution strategy, quota accounting, and the cache's storage format.

## Relationship to other work

A standard-library layering draft (outside this repository) motivates the
macro policy that makes cross-module reachability load-bearing. This change is
generic over modules and does not depend on that draft being accepted: it
closes a transparency gap for any reached module. Standard-library versioning
is out of scope here; if it is ever specified, hashing the reached definitions
is the language-level mechanism that keeps the cache sound.

## Deltas

The post-acceptance text is under [`specs/`](specs/).
