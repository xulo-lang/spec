# Macro Execution — Delta: Output in the Sandbox Resource List

> **Delta** — adds output to the forbidden-resource list in the "Execution"
> section of `builtins/execution.md`; no other passage changes.

## Execution

Replace:

The sandbox rules ([sandbox.md](sandbox.md)) forbid filesystem,
network, environment, process, concurrency, wall-clock, and random access; the
only date source is `ast::compile_date()`.

with:

The sandbox rules ([sandbox.md](sandbox.md)) forbid output, filesystem,
network, environment, process, concurrency, wall-clock, and random access; the
only date source is `ast::compile_date()`.
