# Design: Sandbox as a Transitive Resource Boundary

## The decision

The sandbox constrains resources, not modules. A macro may call any function
whose transitive effects reach only the allowed resources. Output is a
forbidden resource. A call that reaches a forbidden resource indirectly is
`E1007`.

The change edits four passages:

1. **Opening.** Replace "and nothing else" with a sentence that names the
   resource boundary and the allowed calls.
2. **Table.** Add an `Output` row; keep every existing row.
3. **Reachability.** Add a section that defines the transitive rule and gives
   an allowed and a forbidden example.
4. **`E1007` note.** Add output to the resource list in the examples in
   `builtins/sandbox.md` and `builtins/errors.md`.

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

### Require a particular enforcement mechanism

**Cost.** Static call-graph analysis and a runtime guard both satisfy the
contract. Pinning one in the language specification would over-specify the
compiler. The change states the effect; the implementation chooses the
mechanism. Rejected.

### Treat "reaches" as a direct call only

**Cost.** A helper that calls `std::fs::read` would be allowed because the
macro's direct call site does not name the filesystem. That is exactly the
escape the sandbox exists to prevent. Rejected.

## Consequences

- `std::json`, `std::regex`, `std::fmt`, `std::path`, `std::hint`, and the
  deterministic members of `std::math` are allowed when they reach no forbidden
  resource.
- `std::fs`, `std::net`, `std::io`, `std::os`, `std::process`, `std::time`,
  and `std::http` remain forbidden where they reach a forbidden resource.
- `print` and `println` are forbidden in a macro.
- A forbidden resource reached through a helper function is still `E1007`.
- No new diagnostic code; the `E1007` note's resource list gains output.
- The change does not alter the cache key or the determinism rule.
- The change names no standard-library module as normative; it states the
  resource model and uses `std` only in non-normative examples.
