# Macro Sandbox

Compile-time execution is sandboxed: a macro can read the program's
compile-time context, construct AST, and call ordinary functions and pure
library code whose transitive effects reach no forbidden resource. The sandbox
exists so that compiling an untrusted package cannot read the user's files,
open sockets, write output, or make the build depend on the wall clock.

## Allowed and forbidden

| Resource | Compile-time access |
|----------|---------------------|
| Output (`print`, `println`, the process streams) | forbidden |
| Filesystem | forbidden |
| Network | forbidden |
| Environment variables | forbidden |
| Processes | forbidden |
| Concurrency (`spawn`, `Task`, `lock`) | forbidden |
| Wall-clock time | forbidden |
| Randomness | forbidden |
| Compile-time context (types, functions, variables, fields, spans) | allowed, read-only |
| AST construction and `ast::quote!` | allowed |
| `ast::compile_date()` | allowed |

The table is exhaustive for this version. A macro that reaches a forbidden
resource fails the expansion with `E1007`; the diagnostic names the resource
and lists the allowed set.

## Reachability

The sandbox is a resource boundary, not a module whitelist. A macro MAY call an
ordinary function or a pure library function when the call's transitive effects
reach only the allowed resources. A pure library function — one that reads no
filesystem, network, environment, process, clock, or random source, and writes
no output — is allowed. Determinism is a separate requirement: an expansion
still satisfies the determinism rule of [execution.md](execution.md). A
function that reaches a forbidden resource is `E1007`, whether the macro calls
it directly or through another function.

When the target of a call cannot be determined statically — a function value, a
closure passed to a library function, a trait method resolved at run time, or an
`ast::call_*` name computed at run time — the implementation MUST conservatively
assume that the call may reach any resource its possible targets reach. If it
cannot prove that the reachable set contains no forbidden resource, it MUST
reject the expansion with `E1007` or enforce the same contract with a runtime
guard; it MUST NOT assume the call is allowed. The cache rule for a computed
`ast::call_*` name is separate ([cache.md](cache.md)).

The examples below are illustrative; this chapter does not define any
standard-library module.

```xulo
// allowed: a pure parser
let value = Json::parse(text)

// forbidden: the call reaches the filesystem
let value = File::read(path)
```

## `ast::compile_date`

```typescript
fn ast::compile_date(): string
```

`ast::compile_date` returns the compilation date in `YYYY-MM-DD` form, in UTC,
at day granularity. It is the only time source. A macro MUST NOT use it to
make a build depend on a finer clock; there is no such clock. The expansion
cache includes the compile date in its key
([cache.md](cache.md)), so a change at midnight invalidates the affected
expansions.

## Runtime versus compile time

The sandbox applies only when the compiler executes a macro implementation
function during expansion. The same function is an ordinary function at runtime: a `#[test]` or
ordinary call runs it without the sandbox, and filesystem or clock access in
that call is ordinary program behaviour. A macro that succeeds in a runtime
test but uses the filesystem still fails as a macro with `E1007`.

This split is deliberate. It keeps the implementation function testable with
the language's own tests without weakening the compile-time boundary. The
contract a macro author can rely on is: **if the function can be expanded, it
used no forbidden resource**.

## Failure

A sandbox violation is a compile-time diagnostic:

```text
error[E1007]: macro `sql` cannot access the filesystem
  --> macros/sql.xulo:12:3
   |
12 |   let text = File::read(path)
   |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: compile-time macros may not write output or access the filesystem,
           network, environment, processes, concurrency, wall-clock time, or
           randomness
   = note: the invocation is at main.xulo:8:13
```

The primary span is the source operation in the macro definition that attempted
the access; the span chain reaches the invocation
([errors.md](errors.md)).
