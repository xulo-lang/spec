# Add Macro Cache Persistence

**Status:** rejected · **Date:** 2026-12-06 · **Affects:**
`builtins/cache.md`, `changes/README.md`

> **Rejected 2026-12-06.** The C0 hit-surface spike found only 37 successful macro
> expansions in the existing workspace test corpus; the corpus is not
> representative of real use, which triggers the pre-agreed termination
> condition. The disk-layer project is terminated; the in-process cache remains.
> This directory is kept as a record and can be re-proposed with a larger corpus
> under a new change ID.

## Summary

`builtins/cache.md` currently scopes the macro expansion cache to one
compilation of a package tree. Implementations may want to keep successful
entries on disk so repeated compilations of the same package tree (an editor
session, a CI job, a rebuild that does not change the compiler) do not re-run
the same expansions.

This change makes persistence **optional but explicitly permitted**, under the
existing key and transparency rules. It does not add a key component, change
cacheability, or change any diagnostic. It adds three requirements:

- a persisted entry is **untrusted data**: the compiler MUST validate the
  complete key, the compiler identity, the compile date, and every observation
  answer before serving it, and MUST NOT execute cached content;
- the **compiler version** component of a persisted entry MUST identify the
  compiler build, not only a release number;
- a store that cannot be read or validated is treated as empty; an entry that
  does not match runs as on a miss.

An implementation that keeps the cache in memory only remains conforming. The
cache is still optional and may be disabled without changing the language.

## Motivation

The cache promises that a hit and a miss produce the same AST, spans, and
diagnostics. That promise is what makes persistence possible at all: if the key
covers the structured input, the context answers, the reachable implementation,
the compiler build, and the compile date, a persisted entry is just another
candidate for the same key.

Without a normative sentence, two readers can reasonably disagree:

- "scoped to one compilation" can be read as a prohibition on any persisted
  store;
- or as the **validity** scope — an entry is only valid for the package tree
  and key it was created for — which does not by itself forbid keeping a copy.

The second reading is more useful and is compatible with the existing key. This
change records the second reading and adds the safety rules that persistence
needs. It also makes the trust boundary explicit: a file in a cache directory
is not compiler output that may be trusted; it is input that must be checked.
Validation is not authentication: a store writable by other users must not be
used, and a checksum detects corruption, not forgery.

Persistence is especially valuable for macro-heavy packages, where a cold
expansion pass can dominate a no-op rebuild. The change is deliberately
implementation-neutral: it does not name a directory, a file format, a hash
function, or a concurrency protocol.

## Scope

In scope:

- whether a compiler MAY persist entries across compilations;
- the validation a persisted entry needs before it is served;
- the meaning of the **compiler version** component for persisted entries;
- the behaviour when a store is missing, malformed, or mismatched.

Out of scope:

- the storage format, directory location, eviction policy, and concurrency
  protocol — implementation choices;
- sharing a store between users or machines;
- performance requirements or defaults (persistence remains optional and
  disabled by default is a valid implementation choice);
- quota accounting, key composition, cacheability, and the observation
  protocol — unchanged by this change;
- the standard library's own versioning (outside this specification,
  [README §1.1](../../README.md)).

## Relationship to other work

The implementation repository has a non-normative design draft for a disk
layer. That draft does not create language requirements; this change is the
normative permission and safety boundary it depends on. If this change is
rejected, the current chapter remains normative and a persistent store is not
specified (an implementation may still keep the cache in memory).

The accepted `change-macro-cache-key` proposal already makes the implementation
hash cover reachable modules and forbids caching expansions with non-literal
`ast::call_*` names. This change relies on those rules rather than changing
them.

## Deltas

The post-acceptance text is under [`specs/`](specs/).
