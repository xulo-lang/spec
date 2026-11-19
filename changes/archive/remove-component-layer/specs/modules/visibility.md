# Visibility — Delta: Networking Example

> **Delta** — replaces the `Widget`/`render` façade-leak example in
> `modules/visibility.md` with a `Client`/`send` example. The visibility rule
> is unchanged.

## The façade leak

```xulo
// façade.xulo
use net::Client;
pub fn send(c: Client) { … }               // error[E0604]: `Client` is not exported here
pub use net::Client;                       // the repair: put it in the interface
```
