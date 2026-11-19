# Grammar — Delta: Remove the Component Layer

> **Delta** — removes the `ComponentDecl`, `StateDecl`, `StoreDecl`,
> `EffectDecl`, `EnvironmentDecl`, `ComponentCall`, `ComponentBlock`, and
> `ChildItem` productions and their prose, the `@` operator, the
> `ComponentDecl` alternative of `Statement`, and the `ComponentCall`
> alternative of `Expression`; simplifies `Argument`; and updates the
> reserved-word note, the type-name note, the `main` reference, the `{`
> consistency rule, and the production index in `grammar.md`.

## Lexical structure

Replace the closing sentence of the reserved-word note with:

A `ReservedWord` is a word whose spelling appears in the reserved list of
[lexical-structure.md](lexical-structure.md); it is neither a keyword nor an
identifier, and using one as a name is ill-formed. The reserved list excludes
every keyword above.

`SymbolOperator` loses `"@"`:

```text
SymbolOperator =
      "." | "?" | "!" | "=" | "==" | "!=" | "<" | ">" | "<=" | ">="
    | "+" | "-" | "*" | "/" | "%" | "**" | "<<" | ">>" | "&" | "|" | "^" | "~"
    | "=>" | "..<" | "..=" | "..." | "?." | "??" | "$" | "::" | ":=" | "#" ;
```

## Declarations

Delete the `### Component declarations` section and its four productions.
`Statement` becomes:

```text
Statement = ( FnDecl | LetDecl | ConstDecl
            | ReturnStmt | BreakStmt | ContinueStmt | DeferStmt
            | Assignment | ExpressionStatement
            | ForStmt | WhileStmt ) StatementEnd ;
```

## Types

Replace the closing sentence of the type-name note:

… every other type name — the built-in composites and every user-declared
name — is an ordinary identifier written through `NamedType`.

## Expressions

`Expression` no longer admits `ComponentCall`; `Argument` becomes:

```text
Argument     = [ Identifier ":" ] Expression ;
```

Delete the paragraph that explains the `$` argument form.

## Components and UI

Delete the entire `### Components and UI` section and its three productions
(`ComponentCall`, `ComponentBlock`, `ChildItem`). A trailing block is a block
of statements and never a child list.

## Entry point

The signature reference becomes (`fn main()`, `fn main(): unit`, or
`async fn main()`, no parameters).

## Disambiguation

Replace the `{` bullet with:

- `{` begins a block or a brace map, told apart by their contents, and an
  expression statement MUST NOT begin with `{`.

## Production index

Delete these rows:

| `ComponentDecl`, `StateDecl`, `StoreDecl`, `EffectDecl`, `EnvironmentDecl` | [Declarations](#declarations) |
| `ComponentCall`, `ComponentBlock`, `ChildItem` | [Components and UI](#components-and-ui) |
