# Macro Sandbox — Delta: Resource Reachability

> **Delta** — rewrites the opening paragraph, adds an `Output` row to the
> resource table, adds a `Reachability` section after "Allowed and forbidden",
> and updates the `E1007` example note in `builtins/sandbox.md`.

## Opening

Replace the opening paragraph with:

Compile-time execution is sandboxed: a macro can read the program's
compile-time context, construct AST, and call ordinary functions and pure
library code whose transitive effects reach no forbidden resource. The sandbox
exists so that compiling an untrusted package cannot read the user's files,
open sockets, write output, or make the build depend on the wall clock.

## Allowed and forbidden

Replace the resource table with:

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

## Reachability

Add this section after "Allowed and forbidden":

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

## Failure

In the `E1007` example, replace the note with:

   = note: compile-time macros may not write output or access the filesystem,
           network, environment, processes, concurrency, wall-clock time, or
           randomness
