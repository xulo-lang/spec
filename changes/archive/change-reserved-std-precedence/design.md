# Design: `use std;` Keeps `E0607`

## The decision

`E0114` is a rule about giving the name `std` to something else. `use std;`
gives the name to nothing else: its path is the standard-library root, and the
root has no members, so the import is already `E0607` before a local binding
exists. The chapter states the split explicitly:

- **`E0607`** — the bare `use std;`, whose path is the root itself.
- **`E0114`** — a `use`/`pub use` binding whose local name is `std` but whose
  path names another module or member: `use std::math as std`, `use dep::std`,
  `use dep::{std}`, or a glob that contributes `std`.

The rule is stated as a carve-out in the `E0114` bullet, its well-formedness
row, the `names.md` paragraph, and the error table, so every list tells the same
story.

## Alternatives considered

### Make `use std;` `E0114`

**Cost.** It would make the language rule simpler, but the message would say
the name is reserved for the standard library while the author is naming the
standard library. The current `E0607` message names the actual problem — the
root has no members — and points at the repair (bind a module or member). The
standard-library specification already publishes `E0607` for this spelling, so
changing it would be a needless breaking diagnostic change. Rejected.

### Leave both rules and let the checker choose

**Cost.** The chapter would not say which code a conforming checker reports,
and two implementers could disagree on the same program. A specification must
assign one code. Rejected.

### Remove the `use std;` row from the standard-library specification instead

**Cost.** That would delete the guidance for the bare root import without
replacing it, and it would leave the most common misuse of the root with a less
specific message. Out of scope here in any case. Rejected.

## Consequences

- `use std;` is `E0607`; the message still says the root has no members.
- Every other way of binding `std` is `E0114`.
- No grammar, message, or implementation change beyond the trigger wording.
- The standard-library specification's §2.3 table and §2.4 precedence note
  already state the same split, so the two documents agree.
