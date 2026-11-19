# Source Files — Delta: Unit-Only Entry Point and No Component Body

> **Delta** — changes the `Function` row of the declaration table, the header
> rule, the `main` signatures and rules, and the `E0609` wording; deletes the
> component-body placement paragraph; and replaces the UI import examples in
> `modules/source-files.md`.

## Declarations

The `Function` row becomes:

| Function | `fn f(x: int): int` | Declares a function or a method |

## Header rule

The header paragraph becomes:

… the header of an inline `mod` block is that module's, not the enclosing
function's.

## Entry point

The signature block becomes:

```xulo
fn main() { … }            // ordinary program: returns unit
fn main(): unit { … }      // the same, with the return type written out
async fn main() { … }       // asynchronous program: returns Task<unit>
```

The rules become:

- `main` MUST take no parameters and MUST be declared at the root module's
  file scope.
- Its declared return type MUST be omitted (which means `unit`) or MUST be
  `unit`.
- `main` MAY be declared `async`, in which case its declared return type
  denotes `Task<unit>` as usual
  ([`../expressions/async-expressions.md`](../expressions/async-expressions.md)).

The diagnostic sentence becomes:

- A program whose root module declares no `main` is `E0608`, and a `main`
  with parameters or with any return type other than `unit` is `E0609`;
  both are modules-family diagnostics

## Block scope

Delete this paragraph:

A component body is an ordinary block with one extra placement rule: `@State`,
`@Store`, `@Effect`, and `@Environment` are valid only at the top level of a
component body (a `fn` whose declared return type is `View`). See
[`../components/README.md`](../components/README.md).

## Imports

The example becomes:

```xulo
use lsp-server::router::Router;
use net::{Client, Request};
use type net::User;
pub use net::http::Client;
```

The re-export row becomes:

| Re-export | `pub use net::Client;` | Binds a path and adds it to the module's interface |
