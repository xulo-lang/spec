# Macro Sandbox — Delta: Resource Reachability

> **Delta** — rewrites the opening paragraph, adds an `Output` row to the
> resource table, adds a `Reachability` section after "Allowed and forbidden",
> and updates the `E1007` example note in `builtins/sandbox.md`.

## Opening

Replace the opening paragraph with:

Compile-time execution is sandboxed: a macro can read the program's
compile-time context, construct AST, and call ordinary functions and
deterministic pure library code whose transitive effects reach no forbidden
resource. The sandbox exists so that compiling an untrusted package cannot
read the user's files, open sockets, write output, or make the build depend on
the wall clock.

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
ordinary function or a library function when the call's transitive effects
reach only the allowed resources. A deterministic pure library function — one
that reads no filesystem, network, environment, process, clock, or random
source, and writes no output — is allowed. A function that reaches a forbidden
resource is `E1007`, whether the macro calls it directly or through another
function.

```xulo
// allowed: a pure parser
let value = std::json::parse(text)

// forbidden: the call reaches the filesystem
let value = std::fs::read(path)
```

## Failure

In the `E1007` example, replace the note with:

   = note: compile-time macros may not write output or access the filesystem,
           network, environment, processes, concurrency, wall-clock time, or
           randomness
