# Async Expressions — Delta: Remove Component `await` Exclusions

> **Delta** — removes the component-body and `@Effect` bullets from the list
> of places where `await` is ill-formed in `expressions/async-expressions.md`;
> the remaining contexts are unchanged.

## Where `await` is ill-formed

The list becomes:

- in the body of a function or closure that is not declared `async`;
- in a `#[test]` function that is not marked `async`;
