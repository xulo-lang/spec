# Functions — Delta: Non-UI Parameter Example

> **Delta** — replaces the `render(...): View` example in `functions.md` with a
> `format_label(...): string` example. The parameter rules are unchanged.

## Parameters

```xulo
fn greet(name: string = "stranger"): string { "Hello, " + name }
fn format_label(text: string, size: int, bold: bool): string { text }

format_label("Hi", bold: true, size: 14)   // OK: positional, then named
format_label(text: "Hi", 14, bold: true)   // error: positional after named
format_label("Hi")                          // error: required parameters missing
```
