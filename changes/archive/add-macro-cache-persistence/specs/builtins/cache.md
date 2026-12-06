# Macro Cache — Delta: Optional Persistence

> **Delta** — replaces the closing paragraph of "Invalidation" in
> `builtins/cache.md` and adds a "Persistence" section after it.

## Invalidation

Replace the closing paragraph ("The cache is scoped to one compilation of a
package tree. Within that compilation, an entry may be reused across package
boundaries …") with:

A compiler MAY scope the cache to one compilation of a package tree, or
persist entries across compilations. An entry may be reused across package
boundaries — a macro defined in a dependency and invoked in the current
package — only when the full key matches; a stale entry is never served.

## Persistence

Add this section after "Invalidation":

A compiler MAY persist successful entries across compilations. Persistence is
optional and MUST NOT change the key, the cacheability rules, or the
transparency requirements above.

A persisted entry is untrusted data. Before serving it, the compiler MUST:

- validate the complete key, including the qualified macro name, structured
  input, compiler identity, and compile date;
- replay every context observation and require equal answers;
- discard the entry when any component is missing, malformed, truncated, or
  fails validation.

The **compiler version** component of a persisted entry MUST identify the
compiler build, not only a release number, so that a different build cannot
serve the entry. The **compile date** remains part of the key; an entry from
another day is not served.

The compiler MUST NOT execute cached content. Cached data is decoded as data
only. A malformed, stale, or mismatched entry is treated as a miss.

Validation does not authenticate a well-formed entry written by someone who
can modify the store. The cache directory is part of the compiler's trust
boundary: it MUST be protected by the user account's file permissions, and a
store writable by other users MUST NOT be used. The write permission on the
cache directory is equivalent to control over the compiler's inputs. A
checksum or content digest is a corruption check, not a signature.

A failed expansion is not persisted. A store that cannot be read or validated
is treated as empty; an entry that does not match the current package tree or
key runs as on a miss.
