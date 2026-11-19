# Calls — Delta: Remove Component and Binding Calls

> **Delta** — removes components from the opening definition, simplifies the
> `Argument` production, replaces the named-argument example, deletes the
> `## Binding arguments` and `## Component calls` sections, and drops the
> `$`-binding clause from the macro-call list in `expressions/calls.md`.

## Opening

A call applies a function, method, or closure to arguments. The

The `Argument` production becomes:

```text
Call         = Callee '(' [ ArgumentList ] ')' ;
ArgumentList = Argument ( ',' Argument )* ','? ;
Argument     = [ Identifier ':' ] Expression ;
```

## Named arguments

The example becomes:

```xulo
create_user(name: "Ada", role: "admin")
```

## Binding arguments

Delete the entire `## Binding arguments` section.

## Default parameters

The `format_label` example becomes:

```xulo
fn format_label(text: string, size: int, bold: bool): string {
  if bold { `*${text}*` } else { text }
}

format_label("Hi", bold: true, size: 14)   // OK: positional, then named
format_label(text: "Hi", 14, bold: true)   // error: positional after named
```

## Component calls

Delete the entire `## Component calls` section.

## Macro calls

The second bullet becomes:

- There are no named arguments and no explicit type-argument list: the macro
  receives its input record, not a parameter list.
