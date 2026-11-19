# Xulo Language Specification — Delta: Systems-Language Framing

> **Delta** — replaces the front matter and opening paragraph, the second item
> of the §1 purpose list, the “one claim” paragraph, two rows of the §1.1
> table, the §2 versioning bullets, one row of the §4 document map, and three
> rows of the §5 terminology table in `README.md`; every other passage is
> unchanged.

## Front matter and opening

**Status:** Draft
**Version:** 0.2.0
**Date:** 2026-11-19
**Language:** English

This repository contains the normative specification of the Xulo programming
language: a statically typed systems language in which `.xulo` source files
describe program logic, data, and the boundaries between them.

## 1. Purpose and Scope

The second item of the purpose list becomes:

- the function and module layers,

The “one claim” paragraph becomes:

The design rests on one claim: *structural* trust in a program does not
require reading the code. Types, mutability defaults, and exhaustive matches
are enforced by the language, and interfaces are written to be read without
their bodies. The layered goals that make this possible are stated in
[`introduction.md`](introduction.md).

### 1.1 Out of scope

Add this row to the table, after the standard-library row:

| User-interface construction, view trees, and presentation targets — the language itself defines no UI layer; a future standard-library `std/ui` module is the home for them | [xulo-website reference](https://xulo.org), documented with the standard library |

Replace the implementation row with:

| The compiler/interpreter implementation, CLI, and LSP | implementation repository (`xulo`) |

## 2. Status and Versioning

Replace the two versioning bullets with:

- Before version 1.0 the specification is not frozen, so a **minor version**
  increment MAY remove or rework constructs as well as add or clarify them.
- From version 1.0 onward, **minor version** increments add or clarify content
  without removing features, and **major version** increments may remove or
  rework constructs.

## 4. Document Map

Delete this row:

| [`components/`](components/README.md) | Components: `View`, state, effects, environment, binding, layout |

## 5. Terminology

Delete these rows:

| **component** | A function whose declared return type is `View`; constructs a fragment of the UI tree. See [`components/`](components/README.md). |
| **View** | The type produced by a component; a value of the render tree. |
| **view function** | Synonym for *component*. |
