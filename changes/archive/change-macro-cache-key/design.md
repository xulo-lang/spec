# Design: Macro Cache Key Covers Reached Modules

## The decision

The macro expansion cache key covers the function bodies and macro definitions
the implementation can reach, and the invalidation rule says so in the same
words.

Reachability is the transitive static call graph of the checked implementation —
the relation `type-system/checking-rules.md` uses when it checks every function
body the implementation can reach before the macro runs. The key is therefore
computable before execution; over-approximating the set only invalidates an
entry earlier, never serves a stale one.

The two chapters agree as written: `checking-rules.md`'s "can reach" is the
transitive relation, so this change does not modify that chapter. If an
explicit "transitively" is wanted there later, it is a separate change.

Three edits to `builtins/cache.md`:

1. **Key.** The **Macro implementation** component is reworded to hash "the
   bodies of every function the implementation can reach, transitively, in the
   macro's own module and in any other module it can reach". The key tuple
   keeps its existing shape: no separate module-version component is added,
   because hashing the reached function bodies already covers a change to a
   reached function's behaviour.
2. **Cacheability.** An `ast::call_*` name is a runtime `string`. An expansion
   is cached only when every `ast::call_*` call in the implementation's
   reachable code, including code reached through another macro, names its
   target with a string literal. A non-literal name can select a macro the
   static set cannot see, so the compiler runs the expansion without serving or
   storing an entry. The call remains legal; it only forfeits reuse.
3. **Invalidation.** The "a change to a module the macro imports … embeds"
   bullet becomes "a change to any module the implementation can reach …
   invalidates the entry", whether the reached definition is embedded or called
   through a function.

The key tuple is unchanged; only the meaning of "hash of macro implementation"
grows:

```text
(qualified macro name,
 hash of structured input,
 hash of context observations,
 hash of macro implementation,
 compiler version,
 compile date)
```

## Alternatives considered

### Leave the key as-is and forbid cross-module calls

**Cost.** This keeps the cache sound only by forbidding the design that needs
cross-module calls. It also leaves the "imported module" gap open for any
module a macro reaches. Rejected as a solution to the cache problem, though it
remains a valid sandbox policy.

### Hash only direct calls, not the transitive closure

**Cost.** A function reached through another function would be outside the key,
so a change to it could serve a stale entry. Reachability must be transitive or
the key does not cover what the implementation can execute. Rejected.

### Add a separate module-version component

**Cost.** Hashing the reached function bodies already changes the key when a
reached definition changes. A version component would be redundant; a version
bump with no behaviour change over-invalidates, and a behaviour change with no
version bump is still covered only by the body hash. Rejected as unnecessary.

### Treat "reached" as "imported" and rely on the existing invalidation bullet

**Cost.** "Imports" is a source-level relation; the implementation can reach a
function through a path without an import a reader would recognize. The rule
would be ambiguous exactly where correctness matters. Rejected.

### Require `ast::call_*` names to be string literals

**Cost.** It would make every call target statically visible, but it restricts
the language and existing macro code for a cache-only concern. The cache can
decline to store an expansion instead; a computed name remains legal and only
loses reuse. Rejected as more invasive than the cacheability rule.

### Include every registered macro in the key

**Cost.** It would let an expansion with a non-literal `ast::call_*` stay
cached, but any macro definition change would invalidate the entry, and the
key would still not be tied to the macro actually selected. Skipping the cache
for that expansion is narrower and does not restrict the language. Rejected.

## Consequences

- A cache entry now depends on the function bodies and macro definitions the
  implementation can reach, so a change to a reachable function or macro
  invalidates it too. That is the transparency guarantee, applied
  consistently.
- A macro that reaches no other module is unaffected in substance: the set of
  hashed bodies is the same as before.
- The rule does not change the sandbox. What an expansion may reach is still
  `builtins/sandbox.md`'s decision, and a forbidden reach is still `E1007`.
- The standard library is outside this specification ([README §1.1](../../README.md)).
  Because the rule is phrased over modules generally, it covers functions and
  macros in any module the implementation reaches without naming the standard
  library or pinning its version model.
- **Type and const definitions are not newly hashed.** The change extends the
  existing function-body hash across modules; it does not add the definitions
  of types or consts that reachable code references. Hashing those too is a
  separate change.
- **Computed call names lose reuse.** An expansion that reaches an
  `ast::call_*` call with a non-literal name is never cached, so it runs on
  every compilation. That is the cost of keeping the reachable set static
  without forbidding the call.
