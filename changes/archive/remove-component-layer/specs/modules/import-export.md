# Import and Export — Delta: Networking Examples

> **Delta** — replaces the package, grouped-use, type-only, and re-export
> examples in `modules/import-export.md` with networking names. No rule
> changes; only the illustrative names do.

## Package heads

The manifest example and the table row become:

```toml
[dependencies]
lsp-server = "0.8"
clap       = { version = "4.6.6", alias = "clap_lib" }
"@acme/http" = { version = "1.2",  alias = "http" }
```

| anything else (`"@acme/http"`) | the `alias` | **required** |

## Grouped use

```xulo
use net::{Client, Request};
use form::{validate, fields::Field};
```

## Type-only use

```xulo
use type net::User;
```

## Well-formedness table

The `E0606` example becomes:

| Type-only binding used in a value position | `E0606` | `let u = User` after `use type net::User` |

## Re-export

```xulo
pub use net::http::Client;       // binds Client here AND exports it
pub use net::http::Request as Req;
pub use net::{Response, Body};
pub use lsp-server::*;           // binds and exports the whole export set
pub use { add, PI };             // re-exports names already in this file
```
