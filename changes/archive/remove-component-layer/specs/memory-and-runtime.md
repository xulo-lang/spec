# Memory and Runtime — Delta: Remove Component Identity and Environment Failure

> **Delta** — removes `View` from the three identity lists, deletes the
> `@Environment` runtime-failure row, and removes the `View` presentation
> target from the normal-exit rule in `memory-and-runtime.md`; every other
> rule is unchanged.

## Value and reference semantics

The identity paragraph becomes:

Three further values carry **identity** rather than content — function values
(closures), `Task<T>`, and `Error` — and behave as references to a single,
distinct thing: two such values are the same only when they are the same value
([Equality and identity](#equality-and-identity)).

The equality paragraph becomes:

… identity-carrying values — function values, `Task<T>`, and `Error` — are
compared by identity rather than by content.

The copy paragraph becomes:

- Identity-carrying values — function values, `Task<T>`, `Error` — are not
  duplicated: the copy is the same value.

## Runtime failures

Delete this row:

| Unprovided environment key | reading an `@Environment` key no provision supplies | [`components/environment.md`](components/environment.md) |

## Exit status

The normal-termination bullet becomes:

- A program that terminates normally — `main` returns `unit`, or the task
  returned by an `async` `main` settles — exits with status **0**.
