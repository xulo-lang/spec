# Design: Macro Cache Key Covers Reached Modules

## The decision

The macro expansion cache key covers every module the implementation can reach,
and the invalidation rule says so in the same words.

Reachability is the static call graph of the checked implementation — the same
relation `type-system/checking-rules.md` uses when it checks every function body
the implementation can reach before the macro runs. The key is therefore
computable before execution; over-approximating the set only invalidates an
entry earlier, never serves a stale one.

Three edits to `builtins/cache.md`:

1. **Key.** The **Macro implementation** component is reworded to hash "the
   bodies of every function the implementation can reach, transitively, in the
   macro's own module and in any other module it can reach (including
   standard-library modules)". A new component, **Standard-library
   implementations reached**, hashes the definition of every standard-library
   module the implementation can reach, so a pure-library upgrade invalidates
   the entry even when the reached function body happens to be unchanged.
2. **Cacheability.** An `ast::call_*` name is a runtime `string`. An expansion
   is cached only when every `ast::call_*` call in the implementation's
   reachable code, including code reached through another macro, names its
   target with a string literal. A non-literal name can select a macro the
   static set cannot see, so the compiler runs the expansion without serving
   or storing an entry. The call remains legal; it only forfeits reuse.
3. **Invalidation.** The "a change to a module the macro imports … embeds"
   bullet becomes "a change to any module the implementation can reach …
   invalidates the entry", whether the reached definition is embedded or called
   through a function.

The key tuple gains one component, immediately after "hash of macro
implementation":

```text
(qualified macro name,
 hash of structured input,
 hash of context observations,
 hash of macro implementation,
 hash of standard-library implementations reached,
 compiler version,
 compile date)
```

## Alternatives considered

### Leave the key as-is and forbid macros from reaching `std`

**Cost.** This is the status quo, and it keeps the cache sound only by
forbidding the very design the layering draft wants. It also leaves the
"imported module" gap open for non-`std` modules: a macro that calls a
function in another user module is in the same position. Rejected as a
solution to the cache problem, though it remains a valid sandbox policy.

### Hash only the reachable function bodies, with no std-version component

**Cost.** A pure-library upgrade that changes a module's version but not the
reached function's checked body would not invalidate the entry. If the
module's behaviour can change without its checked body changing (an
implementation detail behind the same signature), the key would miss it.
Hashing the module definition as well closes this without depending on what a
body hash happens to see. Rejected as too weak.

### Add a single global "standard-library version" to the key

**Cost.** It invalidates every macro whenever any standard-library module
changes, even modules the implementation cannot reach. That over-invalidates
and defeats reuse across unrelated library edits. The chosen design records
only the modules the implementation can reach. Rejected.

### Treat "reached" as "imported" and rely on the existing invalidation bullet

**Cost.** "Imports" is a source-level relation; the implementation can reach a
function through a path without an import a reader would recognize, and a
standard library may be reached without any source import at all. The rule
would be ambiguous exactly where correctness matters. Rejected.

### Require `ast::call_*` names to be string literals

**Cost.** It would make every call target statically visible, but it restricts
the language and existing macro code for a cache-only concern. The cache can
decline to store an expansion instead; a computed name remains legal and only
loses reuse. Rejected as more invasive than the cacheability rule.

## Consequences

- A cache entry now depends on the full set of definitions the implementation
  can reach, so a change to a reachable user module invalidates it too. That is
  the transparency guarantee, applied consistently.
- The new component is empty for a macro whose implementation can reach no
  standard-library module, so existing macros are unaffected.
- The rule does not change the sandbox. What an expansion may reach is still
  `builtins/sandbox.md`'s decision, and a forbidden reach is still `E1007`.
- If the standard-library layering draft defines a version model for `std`,
  the "standard-library implementations reached" component is the point where
  that model plugs in; this draft does not pin the model.
- **Why two components.** The macro-implementation component hashes the checked
  bodies of the functions the implementation can reach. The standard-library
  component hashes each reachable standard-library module's definition as a
  whole. It therefore adds exactly one class the body hash does not cover: a
  change to a reachable standard-library module that leaves the reached
  function's checked body unchanged — a change elsewhere in the module, or an
  implementation detail behind an unchanged signature. The components are not
  redundant.
- **Module granularity is deliberate.** A change anywhere in a reachable
  standard-library module invalidates the entry, even when it is unrelated to
  the reached function. That is coarser than hashing only the reached
  functions, but finer than a single global standard-library version, and it
  keeps the key independent of what a body hash happens to capture. The set is
  still bounded by the modules the implementation can reach, so unrelated
  modules do not invalidate the entry.
- **Computed call names lose reuse.** An expansion that reaches an
  `ast::call_*` call with a non-literal name is never cached, so it runs on
  every compilation. That is the cost of keeping the reachable set static
  without forbidding the call.
