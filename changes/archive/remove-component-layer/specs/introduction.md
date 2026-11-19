# Introduction — Delta: Systems-Language Framing

> **Delta** — replaces the whole of `introduction.md`: the opening
> paragraphs, the three design-goal layers, the non-goals list, the language
> tour, the comparison table and its commentary, and the reading order. The
> body below is the complete post-acceptance chapter.

# Introduction

Xulo is a statically typed systems programming language. A `.xulo` source file
carries program logic, data definitions, and the boundaries between them: types
are checked before a program runs, local type inference covers the interior of
function bodies, module interfaces are explicit, and memory, concurrency, and
error handling follow one set of rules across every target. Xulo embeds no
user-interface framework; UI construction is a library concern, not a language
construct.

## Design Goals

**Trust does not scale with reading.** A Xulo program's *structural*
properties — its types, its mutability defaults, its exhaustive matches — are
enforced by the language, so a reader who skips code still inherits them.
*Intent* is never fully enforceable, and this specification does not pretend
otherwise: intent is examined at boundaries and in signatures. The goals below
are the commitments that make the structural half of that claim hold; the later
chapters elaborate them one at a time.

Three depths of attention read the same `.xulo` file: the readers who verify
semantics — implementers, framework authors, reviewers of this specification;
the readers who judge interfaces — application developers and code reviewers
with a limited attention budget per line; and the readers who consume
results — operators, downstream services, and automated agents for whom a
program's observable behavior is the only contact with it. One file must serve
all three without a translation layer. Automated readers multiply how often the
first two depths are consumed without multiplying how often intent is judged —
which is why the guarantees below live in the checker rather than in prose.
Correspondingly, Xulo is not aimed at fields whose primary readers must verify
every line — formal verification, kernel code, high-frequency trading cores.
Those fields need a language that *requires* full reading; Xulo is the language
that makes full reading optional for structural trust.

### Layer 1 — Properties are enforced

The trust substrate: what is checked here is checked for everyone, whether or
not anyone reads the code.

**Safe defaults.** `let` bindings are immutable unless declared `let mut`;
`const` names a compile-time constant; a `match` must account for every case of
the value it destructures; and `+` never mixes strings and numbers — conversion
is written `str(x)`. Programmers opt *into* mutation, conversion, and openness,
not out of them.

**A predictable evaluation model.** Subexpressions evaluate left to right,
blocks and patterns delimit scope, no value is coerced silently between
unrelated types, and the grammar is newline-insensitive with `;` an optional
statement terminator — so formatting never changes the meaning of a file.

### Layer 2 — Contracts are legible

The attention interface: this layer is what a reviewer needs to read; beyond
it, reading the code is optional.

**Local inference, explicit signatures at module boundaries.** Types are
inferred inside function bodies and at `let` bindings, so annotations appear
where they carry information. Declarations that cross a module boundary — `pub`
items and module-level `fn` signatures — carry explicit types, so the interface
of a file can be read without reading its body.

**Syntax written to be read.** Keywords are words rather than symbol chains
(`and`, `or`, `!`), mutability is spelled out (`let mut`), and the spelling of a
construct rarely changes with context. The result is legible to a human reader
and to a language model from the same text, with no dialect in which the two
differ. For an automated reader the same surface is *addressable*, not merely
legible: a rejected program names its diagnostic code, an interface is
extractable from its signatures alone, and the AST is a fixed set of node names
([`ast.md`](ast.md)) — nothing a reviewer needs waits in prose.

### Layer 3 — Behavior is pinned

The execution surface: what a program does at run time is specified, not
assumed, so consuming a result instead of reading code is an admitted way of
working. The specification fixes evaluation order, ownership and borrowing, the
task and cancellation model, the exit status of ordinary termination, and the
errors a runtime failure raises. Which platform a program runs on is a property
of where it is deployed, not a choice of dialect, and the result is trustworthy
exactly to the degree that the platform conforms to the semantics the later
chapters specify.

**One language for logic and data.** Computation, data modeling, and the
boundaries to foreign code share a single syntax. There is no template
language, no markup island, and no second expression language embedded in a
program; the `if` and `for` that shape an algorithm are the same `if` and `for`
that shape everything else.

**Explicit resource and concurrency models.** Ownership, borrowing, and task
cancellation are part of the language design rather than wiring the programmer
assembles by hand: `move` and `copy` name transfers, `p: mut T` names a mutable
borrow, and `spawn` starts a task whose lifetime the runtime tracks.

### The parity principle

A feature that requires more reading must, in exchange, add a new automatic
guarantee — and *guarantee* here is checkable, not aspirational, with the
kind of check following the layer. In Layers 1 and 2 it is compile-time: a
new or extended diagnostic (a code in
[`type-system/errors.md`](type-system/errors.md)) or a new statically
enforced property, which the checker enforces. In Layer 3 it is normative
runtime semantics: behavior this specification pins down, which the
implementation must reproduce. A proposal that adds syntax with neither does
not land. The principle runs both ways. Removing syntax
while keeping its checks is always admissible at the parity gate — it
reduces reading and preserves guarantees — though before 1.0 it remains a
minor-version change and afterward a major one ([README §2](README.md));
removing a check is not admissible without naming what replaces it, and is
likewise major. Guarantees accumulate downward toward Layer 1; the surface
vocabulary stays stable, so a reader who engages only lightly never has to
relearn the language as it grows.

## Non-Goals

- **Not JavaScript or TypeScript source-compatible.** A `.xulo` file is not a
  JavaScript or TypeScript program, and neither of those languages accepts
  Xulo source. The syntax and semantics of Xulo are exactly those defined by
  this specification.
- **No class-based inheritance.** Reuse is composed from `struct`, `enum`,
  `trait`, and `impl`. There is no `class` declaration, no prototype chain, and
  no subtyping by inheritance.
- **No implicit coercions.** Conversions follow exactly the rules in
  [`type-system/coercion.md`](type-system/coercion.md). There is no
  string/number juggling, no truthiness, and no automatic conversion between
  unrelated types.
- **No UI framework in the language.** Xulo defines no components, view trees,
  reactive state, or presentation targets. User-interface construction is an
  ordinary library concern: a future standard-library `std/ui` module — outside
  this specification — is where such vocabulary belongs. A program may build
  and render whatever structures it likes with `struct`, `enum`, and `fn`, but
  the language assigns them no special meaning.
- **No declarative macro language.** Xulo has no `macro_rules!`-style
  pattern/template language and no token-substitution syntax. It has
  **procedural macros** instead: a macro implementation function is ordinary
  checked Xulo code that runs at compile time in a sandbox and returns a
  structured AST fragment ([`builtins/execution.md`](builtins/execution.md)).
  A macro is defined by `#[macro]`, `#[macro_attr]`, or
  `#[macro_derive(Target)]` on a module-level `fn`. The invocation surface is
  `#[derive(Target)]`, `#[name(…)]`, and `name!(…)`; the declaration-attribute
  registry is the built-in set plus the attribute macros in scope, never an
  untyped extension point
  ([`types/traits.md`](types/traits.md)).
- **No test framework.** The language contributes exactly two things to
  testing — the `#[test]` form and the `assert` intrinsic
  ([`testing.md`](testing.md)) — so that tests are checked and discoverable
  from the source itself; how tests are organized, selected, isolated, and
  reported remains a tooling concern, and no framework construct enters the
  language.
- **No operator overloading.** Every operator has fixed operand rules, a fixed
  result type, and a fixed precedence
  ([`expressions/operators.md`](expressions/operators.md)); no `trait` or
  `impl` may redefine `+`, `==`, or any other operator for a user type.
  Structural equality is therefore the only equality a user type has.
- **No C++ or foreign-runtime ABIs.** The language declares foreign functions
  against exactly two ABI tags, `"C"` and `"system"`, and nothing else
  ([`ffi.md`](ffi.md)): C++ interop — which has no single ABI, Itanium and
  MSVC name mangling being incompatible — and calling into managed runtimes
  remain library and host concerns. The boundary carries value copies and
  opaque handles only: no string, buffer, or callback crosses it, and no
  foreign ABI annotation exists beyond the registry.
- **No language-level documentation comments.** A comment carries no meaning
  to the language: [`lexical-structure.md`](lexical-structure.md) defines only
  `//` and `/* … */` and states that there is no documentation-comment syntax.
  Documentation tooling may read them by convention
  ([`documentation-comments.md`](documentation-comments.md), informative), but
  the language does not.
- **The standard library is out of scope.** As stated in
  [README §1.1](README.md), the standard library (`std/*`) and library-level
  APIs (JSON, regular expressions, I/O, and UI) are documented outside this
  specification; anything this specification does not define is, by
  definition, outside the language as specified.

## Language Tour

The following program uses several major constructs in a few lines: an `enum`
with a `match`, a function that accumulates into a `let mut` binding, a closure
value, and a template literal that builds a `string`.

```xulo
enum Level {
  Low
  High
}

// A match must cover every variant of the scrutinee.
fn weight(level: Level): int {
  match level {
    Level::Low => 1
    Level::High => 100
  }
}

// `let mut` makes a binding assignable; `let` bindings are not.
fn sum_to(n: int): int {
  let mut acc = 0
  for i in 1..=n {
    acc = acc + i
  }
  acc
}

// Functions compose; a closure is an ordinary value.
fn describe(level: Level): string {
  let scale = fn(n: int): string { `${n}x` }
  let total = sum_to(weight(level))
  `level = ${scale(total)}`
}
```

- `enum Level { ... }` introduces a type; `Level::High` names a variant. `::`
  separates a variant from its enum; `.` is used only for fields, methods, and
  namespace members.
- `match level { ... }` deconstructs the scrutinee; the arms are expressions,
  and the arms together cover every variant, so no `_` arm is needed here.
- `let mut acc = 0` creates a mutable binding — `acc = acc + i` would be an
  error on a plain `let`. `1..=n` is a closed range, and `for i in 1..=n`
  iterates it.
- `let scale = fn(n: int): string { ... }` binds a closure to a name; the
  closure is a first-class value that may be passed, stored, and returned.
- `` `level = ${scale(total)}` `` is a template literal: backticks interpolate,
  while `"..."` and `'...'` never do. `str(...)` converts explicitly, because
  `+` does not mix numbers and strings.

## Comparison with JavaScript/TypeScript/MoonBit

| Aspect | Xulo | JavaScript / TypeScript | MoonBit |
|--------|------|-------------------------|---------|
| Typing | Static, with local inference and explicit signatures at module boundaries | JavaScript is dynamic; TypeScript is static with types checked and erased | Static, with local inference and compiler-checked types |
| Mutability default | `let` immutable, `let mut` mutable, `const` a compile-time constant | `let` and `var` mutable; `const` blocks reassignment only | `let` immutable, `let mut` mutable, top-level `const` |
| UI | Not part of the language; a library concern (`std/ui`) | A library convention (JSX or framework APIs) | No UI model in the language; UI is a library concern |
| Async model | `async fn` has evaluated type `Task<T>`; `await` unwraps it; `spawn` starts tasks | `async fn` returns a `Promise` run on the host event loop | `async fn` for asynchronous code; effects appear in signatures |
| Pattern matching | `match` over literals, types, `_`, bindings, deconstruction, and ranges, with guards and `\|` alternatives, checked for exhaustiveness | No pattern matching; `switch` plus type-narrowing checks | `match` over algebraic data types, checked for exhaustiveness |
| Module system | A package is a declared tree of modules; `pub` marks exports and member visibility; `use m::x` names a member | ESM `import`/`export` declarations; packages come from a manifest | A file is a module; `pub` controls visibility; packages are toolchain-level |

Against JavaScript and TypeScript, Xulo keeps the surface that aids reading —
`:` type annotations, generics, unions, `use`-based module names — and removes
the dynamic base: nothing converts silently, `let` is immutable by default, and
the logical connectives are the words `and` and `or` rather than chains of `&`
or `|` characters. Visibility is a single keyword, `pub`, used both for
module-level exports and for member visibility; there is no `export`
declaration, and `export` itself is a reserved word.

MoonBit is the closest relative in this table. Both are statically typed, both
derive `let` from an immutable-by-default tradition, both use `pub`, and both
treat `match` as a first-class expression with exhaustiveness checking. Xulo
differs in where it points: explicit ownership through `move` and `copy`, a
single visibility marker rather than a family of them, and a
presentation-agnostic runtime with specified task, cancellation, and error
semantics. Tuples stay deliberately small — at least two elements, positional
access `p.0`, destructured with `let` — so named multi-value results still
reach for `struct` or `enum`, and trait dispatch is written explicitly, as
`Trait.method(receiver)`, rather than being resolved implicitly through a
receiver's type.

What Xulo takes from Swift and Rust is the vocabulary of intent: `let` and
`mut`, `where` clauses for generic constraints, `move` and `copy` for
ownership, optional types written `T?`, and `if` and `match` usable as
expressions. What it leaves behind is the symbol-heavy spelling of those ideas:
borrows and modes are written with words (`p: mut T`), there are no declarative
macros, and there are no classes to subclass.

## Reading Order

This specification proceeds from characters to programs: lexical structure and
names, then types, expressions, statements, functions, and modules, then the
checking, built-in, memory, concurrency, and error models, ending with the
complete grammar. The document map, the normative conventions (RFC 2119
keywords, EBNF notation, code-example policy), and the terminology table used
by every chapter are in [README.md](README.md).
