# Variable Bindings and Assignment — Delta: Remove Component Bindings

> **Delta** — removes the component-destructuring note, the component clauses
> from the unused-binding rule, and the entire `## Component bindings` section
> in `statements/let-and-assignment.md`; ordinary bindings are unchanged.

## Destructuring

Delete this bullet:

- Component state declarations use the same struct form with an `@` prefix —
  `@Store let { user, theme } = use_app_store()` — and add the component rules
  of [`../components/state.md`](../components/state.md).

## Unused bindings

The rule becomes:

- The rule covers every binding introduced by `let` or `let mut`, wherever it
  is declared: a block, a function body, or file scope.
- The binding is **read** when its name is evaluated — as an operand, a
  callee, a condition, a member or index base, an argument, an initializer, a
  `for` source, an interpolation, a `move` or `copy` operand, or a capture
  closed over by a function expression.

## Component bindings

Delete the entire `## Component bindings` section.
