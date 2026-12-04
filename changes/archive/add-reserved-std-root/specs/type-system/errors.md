# Type Errors and Diagnostics — Delta: `E0114`

> **Delta** — adds the `E0114` row to “Name and declaration errors” in
> `type-system/errors.md`.

## Name and declaration errors

| Code | Trigger | Example | Message shape | Specified in |
|------|---------|---------|---------------|--------------|
| `E0101` | an identifier or type name resolves to nothing; a type name where a value is required; an unknown type in a signature | `print(total)` | ``cannot find value `total` in this scope`` | [names.md](../names.md) |
| `E0102` | a field, method, or enum variant does not exist | `u.namee`, `Color::Redd` | ``no member `namee` on `User` `` | [path-and-access.md](../expressions/path-and-access.md) |
| `E0103` | two declarations of one name in one scope | two `fn area` declarations | ``the name `area` is defined multiple times`` | [names.md](../names.md) |
| `E0104` | a collision between bindings header forms create: two `use` entries, a `use` or `mod` name against a declaration, a glob overlap, a manifest path name against a local `mod` or alias | `use math::add;` then `use util::add` | `` `add` is bound twice `` | [import-export.md](../modules/import-export.md) |
| `E0105` | a type alias that expands to itself | `type A = A` | ``type alias `A` has a cyclic definition`` | [composite-types.md](../types/composite-types.md) |
| `E0106` | a module-scope declaration bears a reserved name | `fn print(…)` at file scope | ``the name `print` is reserved by the prelude`` | [prelude.md](../builtins/prelude.md) |
| `E0107` | a reference to the name of a `#[test]` function — a call, a value use, a path, or any other mention | `helper_check()` where `#[test] fn helper_check` exists | `` `helper_check` is a test function and cannot be referenced `` | [testing.md](../testing.md) |
| `E0108` | an attribute name that is in no registry | `#[inline]` | `` attribute `inline` is not defined `` | [traits.md](../types/traits.md) |
| `E0109` | a registered attribute on a declaration the registry does not allow it on | `#[derive(Debug)] fn main()` | `` attribute `derive` is not valid on a function `` | [traits.md](../types/traits.md) |
| `E0110` | a registered attribute whose arguments do not fit the registered shape | `#[derive]` | `` attribute `derive` takes a parenthesized list of trait names `` | [traits.md](../types/traits.md) |
| `E0111` | a well-shaped argument that names a reserved, unregistered derive target | `#[derive(Display)]` | `` `Display` is not a registered derive target `` | [traits.md](../types/traits.md) |
| `E0112` | `#[derive]` on a type that declares generic parameters | `#[derive(Debug)] struct Box<const N: int> { v: int }` | `` cannot derive `Debug` for a generic type `` | [traits.md](../types/traits.md) |
| `E0113` | a struct whose field types reach the declaring struct through fields, tuple elements, array element positions, and alias expansion with no intervening indirection | `struct Node { node: Node }` | ``type `Node` has a cyclic field definition`` | [composite-types.md](../types/composite-types.md) |
| `E0114` | a root-level `mod` named `std`, or a `use`/`pub use` binding whose local name is `std`, in any module | `mod std;`, `use math as std`, `use routing::std` | ``the name `std` is reserved for the standard library`` | [import-export.md](../modules/import-export.md) |

`E0111` carries the note `` = note: registered targets: `Debug` ``.

`E0114` carries the note `` = note: name the module or binding something else ``.
