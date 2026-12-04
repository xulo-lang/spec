# Change Sandbox Resource Boundary

**Status:** accepted · **Date:** 2026-12-04 · **Affects:**
`builtins/sandbox.md`, `builtins/execution.md`, `builtins/errors.md`,
`type-system/errors.md`, `changes/README.md`

## Summary

The macro sandbox is a resource boundary, but its opening sentence reads as a
closed list: "a macro can read the program's compile-time context and construct
AST, and nothing else." A macro is an ordinary function; it must be able to
call functions in its own module and pure library code, provided the call
reaches no forbidden resource. The same chapter's table, however, is written as
a list of resources, and its `E1007` note does not mention output.

This change states the model the table already implies:

- the sandbox constrains the **transitive effects** of a call, not the module
  that defines the callee;
- a pure library function that reaches no forbidden resource is allowed;
  determinism is a separate requirement of `builtins/execution.md`;
- output (`print`, `println`, the process streams) is named as a forbidden
  resource;
- a call that reaches a forbidden resource indirectly is still `E1007`;
- a call whose target is not statically known is treated conservatively: the
  implementation may reject it with `E1007` or enforce the same contract with a
  runtime guard, but it must not assume the call is allowed.

No new syntax or diagnostic code is introduced; output is named explicitly,
but it was already outside the allowed set. The change does not grant access
to any resource; it makes the existing resource rules apply to the whole call
graph.

The change also aligns the forbidden-resource lists in
`builtins/execution.md` and the `E1007` row in `type-system/errors.md` with the
table.

## Motivation

The chapter contains four readings that do not agree:

- **Opening.** "and nothing else" suggests that a macro may not call any
  function beyond the context and AST helpers. But a macro is an ordinary
  Xulo function, and `type-system/checking-rules.md` checks every ordinary
  function body the implementation can reach before the macro runs. Calling a
  helper in the same module is normal, not a sandbox escape.
- **Table.** The table lists resources, not modules. A reader who follows the
  table could allow a host library call as long as the call site does not
  visibly touch a forbidden resource, even though the call reaches one
  indirectly.
- **Output.** `print` and `println` are prelude functions that write to the
  process streams. The table has no output row, and the `E1007` note does not
  name output. Compile-time output is therefore unclassified.
- **Adjacent lists.** `builtins/execution.md` and `type-system/errors.md`
  enumerate the same resources but omit output, so the chapters would disagree
  after the table gains an output row.

The standard-library layering decision (outside this repository) proposes that
macros may use pure `std`. That policy needs the sandbox to say plainly that
the boundary is the transitive resource effect, so a pure JSON parser is
allowed and a filesystem call behind a helper is not.

## Scope

In scope:

- the opening paragraph, the resource table, and a new `Reachability` section
  in `builtins/sandbox.md`;
- the `E1007` example note in `builtins/sandbox.md` and `builtins/errors.md`;
- the forbidden-resource list in `builtins/execution.md`;
- the `E1007` row's examples in `type-system/errors.md`.

Out of scope:

- which standard-library modules exist, and how the standard library is
  layered or versioned — outside this specification ([README §1.1](../../README.md));
- the macro expansion cache key — `change-macro-cache-key` is a separate,
  accepted change;
- the mechanism that enforces the rule: static call-graph analysis and a
  runtime guard both satisfy the contract; the specification states the
  contract, not the mechanism;
- diagnostic codes: `E1007` stays, and no code is added.

## Relationship to other work

The standard-library layering decision proposes the macro policy that makes this
clarification load-bearing. This change is correct on its own: the chapter
already intends a resource boundary, but says it ambiguously. It does not
depend on that decision being accepted, and it does not alter the determinism
rule or the cache key.

## Deltas

The post-acceptance text is under [`specs/`](specs/).
