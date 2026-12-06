# Design: Optional Macro Cache Persistence

## The decision

A compiler MAY persist successful macro-expansion entries across compilations.
Persistence is optional, does not change the key, and does not change the
transparency, cacheability, or invalidation rules. The only new requirements
are about **trust** and **build identity**:

1. A persisted entry is untrusted data. Before serving it, the compiler MUST
   validate the complete key, the compiler identity, the compile date, and
   every recorded observation answer. It MUST NOT execute cached content.
2. The **compiler version** component MUST identify the compiler build for a
   persisted entry, not only a release number.
3. A store that cannot be read or validated is treated as empty. An entry that
   does not match the current package tree or key runs as on a miss.

The chapter's closing paragraph in "Invalidation" is replaced so that
"scoped to one compilation" describes validity, not a prohibition. A new
"Persistence" section states the trust boundary.

No key component is added. A persistent store is a cache of the same entries;
the key tuple remains:

```text
(qualified macro name,
 hash of structured input,
 hash of context observations,
 hash of macro implementation,
 compiler version,
 compile date)
```

## Why build identity is part of "compiler version"

A release number such as `0.1.0` can name many builds: different commits,
different Rust toolchains, different targets, or uncommitted local changes. A
persisted entry created by one build can therefore be served by another build
whose expansion semantics differ, even though the release number matches. The
existing chapter already says a compiler version change invalidates the cache;
for persistence, "version" must mean the build, not the marketing number.

The specification deliberately does not say **how** to identify the build. An
implementation can hash the executable, use a release build ID, or combine
several signals. The requirement is only that two different builds cannot pass
the same check.

## Why untrusted data must be called out

An in-memory cache is created by the running compiler. A persisted store is
not: it may be stale, truncated, written by an older format, corrupted by a
crash, or placed by another process. The compiler must treat it as input, not
as trusted compiler output:

- validate before use;
- decode as data only;
- never execute, evaluate, or import cached content;
- a malformed, stale, or truncated entry is a miss;
- validation does not authenticate a well-formed entry written by someone who
  can modify the store; the store must be protected by the user account's file
  permissions, and a store writable by other users must not be used. A checksum
  is a corruption check, not a signature.

This mirrors the existing principle that the cache is not a semantic boundary.
Persistence does not make it one.

## Alternatives considered

### Keep the chapter as-is and forbid persistence

**Cost.** It removes a legitimate optimization and leaves the ambiguity: a
reader can still interpret "scoped" as validity rather than prohibition. If
the intent really is a prohibition, this change should be rejected explicitly,
and the implementation must not persist entries. Rejected as the default
reading because the key already has every component persistence needs.

### Permit persistence with no additional requirements

**Cost.** A stale or corrupted file could be served or could be treated as
trusted compiler output. That violates transparency and creates an avoidable
trust boundary. Rejected.

### Specify the storage format, directory, and concurrency protocol

**Cost.** These are implementation choices that vary by platform and by
compiler distribution. Specifying them would over-constrain implementations and
would put security mechanisms in a language chapter where they cannot be
tested portably. Rejected; the normative requirements are validation and
no-execution, not a file format.

### Add a separate "build identity" key component

**Cost.** The key tuple already has "compiler version". Adding a component
would either duplicate that field or create a second, subtly different notion
of compiler identity. The cleaner change is to say what "compiler version"
means for persisted entries. Rejected as unnecessary.

### Require persistence to be enabled by default

**Cost.** Persistence changes the compiler's I/O and trust surface. A compiler
that keeps the cache in memory is fully conforming and may be preferable in
restricted environments. Rejected; persistence stays optional.

## Consequences

- **No language change.** Programs, diagnostics, and the key are unchanged.
  A compiler may ignore the permission and keep an in-memory cache.
- **Daily invalidation remains.** The compile date is still part of the key, so
  an entry from another day is not served. A future change could make the date
  conditional on observing `ast::compile_date`, but that is a separate
  proposal.
- **Failure is a miss.** A missing, unreadable, malformed, or mismatched store
  is equivalent to an empty cache; the expansion runs and may be stored again.
- **Failed expansions are still not cached.** The existing rule is unchanged.
- **Observations are still replayed.** A persisted entry carries the answers it
  depended on; serving it requires the same answers from the current context.
- **No new diagnostics.** Validation failures are not user-facing errors; they
  are cache misses.

## Compatibility and rollout

An implementation may ship persistence disabled and enable it after its own
security and performance review. The specification permits but does not
require it. This keeps the change small and lets implementations validate the
trust boundary without making it part of the language contract.

## Open questions for review

- Does "compiler version" need an explicit sentence that a build identifier is
  acceptable, or is "identify the compiler build" enough?
- Should the chapter say explicitly that a persistent store is per user and
  need not be shared between users? (This design leaves sharing out of scope.)
- Should the compile date later become conditional on observing
  `ast::compile_date`? That is a separate change and is not part of this one.
