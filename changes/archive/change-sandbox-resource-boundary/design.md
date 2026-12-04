# Design: Sandbox as a Transitive Resource Boundary

## The decision

The sandbox constrains resources, not modules. A macro may call any function
whose transitive effects reach only the allowed resources. Output is a
forbidden resource. A call that reaches a forbidden resource indirectly is
`E1007`. A call whose target is not statically known is treated conservatively:
the implementation may reject it with `E1007` or enforce the same contract with
a runtime guard; it may not assume the call is allowed.

Determinism is a separate requirement. The sandbox says which resources an
expansion may reach; `builtins/execution.md` says that a fixed implementation,
input, context, quota, and compile date produce the same output. A pure
function that reads no forbidden resource is allowed even if it is not the
source of determinism; the expansion as a whole must still satisfy that rule.

The change edits these passages:

1. **Opening.** Replace "and nothing else" with a sentence that names the
   resource boundary and the allowed calls.
2. **Table.** Add an `Output` row; keep every existing row.
3. **Reachability.** Add a section that defines the transitive rule, the
   conservative treatment of unknown targets, and illustrative examples.
4. **`E1007` note.** Add output to the resource list in the examples in
   `builtins/sandbox.md` and `builtins/errors.md`.
5. **`execution.md`.** Add output to the forbidden-resource list.
6. **`type-system/errors.md`.** Add writing output to the `E1007` row's
   examples.

## Alternatives considered

### Module whitelist

**Cost.** It would forbid a pure helper in another user module and require a
maintained list of standard-library modules. It also conflicts with "a macro is
an ordinary function" and with the static call graph `checking-rules.md`
already uses. Rejected.

### Forbid every library call

**Cost.** It reads "nothing else" literally, but it makes macros unable to call
even their own module's helpers, which the rest of the chapter assumes. It also
makes the accepted cache-key change vacuous: the cache key already hashes the
functions an implementation can reach. Rejected.

### Allow output

**Cost.** Compile-time output is a build side effect: it pollutes build logs,
depends on when a macro runs, and is not part of the expansion result. The
sandbox exists to keep compilation free of such side effects. Rejected.

### Treat unknown call targets as allowed

**Cost.** A function value, a closure passed to a library function, or a trait
method resolved at run time could reach the filesystem without the macro's
direct call site naming it. That is the escape the sandbox exists to prevent.
Rejected; unknown targets are conservative.

### Require every call target to be statically known

**Cost.** It would forbid closures, function values, and trait dispatch in
macro code, which the language otherwise allows. The conservative rule keeps
the sandbox sound without restricting the language. Rejected.

### Require a particular enforcement mechanism

**Cost.** Static call-graph analysis and a runtime guard both satisfy the
contract. Pinning one in the language specification would over-specify the
compiler. The change states the effect; the implementation chooses the
mechanism. Rejected.

### Treat "reaches" as a direct call only

**Cost.** A helper that calls `File::read` would be allowed because the
macro's direct call site does not name the filesystem. That is exactly the
escape the sandbox exists to prevent. Rejected.

## Consequences

- `std::json`, `std::regex`, `std::fmt`, `std::path`, `std::hint`, and the
  deterministic members of `std::math` are allowed when they reach no forbidden
  resource. These module names are illustrative; the chapter names no module
  as normative.
- `std::fs`, `std::net`, `std::io`, `std::os`, `std::process`, `std::time`,
  and `std::http` remain forbidden where they reach a forbidden resource. These
  names are illustrative too.
- `print` and `println` are forbidden in a macro.
- A forbidden resource reached through a helper function is still `E1007`.
- A call whose target is not statically known is treated conservatively; the
  implementation may reject it or guard it at run time.
- No new diagnostic code; the `E1007` note's resource list gains output, and
  the adjacent lists in `execution.md` and `type-system/errors.md` gain it too.
- The change does not alter the cache key or the determinism rule.
- The change names no standard-library module as normative; it states the
  resource model and uses module names only in illustrative examples.
