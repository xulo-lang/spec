# Tasks: remove-component-layer

## Preflight

- [x] No unaccepted dependency — every delta is written against the chapters
      as they read after this change.

## Deletions

- [x] Delete `components/README.md`, `view-syntax.md`, `state.md`,
      `effect.md`, `environment.md`, `binding.md`, and `layout.md`.
- [x] Remove the `components/` row from the README document map and the
      `component`, `View`, and “view function” rows from the terminology
      table.
- [x] Remove the `components` mention from the reading order in
      `introduction.md`.

## Fold

- [x] Reframe `README.md`: version `0.2.0`, systems-language opening,
      purpose list, UI out-of-scope row, and the pre-1.0 version rule.
- [x] Rewrite `introduction.md`: systems-language goals, UI non-goal, data
      tour, and the UI comparison row.
- [x] Remove the `## Contextual Keywords` section, the `@` token, and the
      UI/state token row in `lexical-structure.md`.
- [x] Remove the component productions, `@` operator, `ComponentCall`
      alternative, and `$` argument form in `grammar.md`; simplify `Argument`.
- [x] Remove the component declarations, `ComponentExpr`, children nodes, and
      binding node in `ast.md`.
- [x] Remove `View` from `types/`, `builtins/`, `ffi.md`,
      `memory-and-runtime.md`, and `error-handling.md`.
- [x] Remove component checking, coercion, and diagnostics in `type-system/`.
- [x] Remove component calls and binding arguments in `expressions/`.
- [x] Remove component bindings in `statements/`.
- [x] Restrict `main` to `unit` and remove the component-body paragraph in
      `modules/source-files.md`.
- [x] Replace UI-themed import and visibility examples with networking
      examples in `modules/`.
- [x] Replace UI-themed function examples in `functions.md` and
      `types/function-types.md`.
- [x] Remove component naming rules from `names.md` and rename its reserved
      section.

## Neighbouring edits

- [x] `expressions/literals.md` — interpolation remains; `$` is reclassified,
      not removed; no edit.
- [x] `builtins/execution.md` and `ast.md` quote prose — `${…}` holes remain;
      no edit beyond the AST node removal.
- [x] `concurrency.md`, `ffi.md`, and `testing.md` — no component reference
      survives; no edit beyond the `View` removals above.
- [x] Archived changes under `changes/archive/` retain their historical
      component references; not edited.

## Sweep

- [x] `grep -rn '\bView\b|@State|@Store|@Effect|@Environment'` (outside
      `changes/`) — only the UI non-goal, the UI out-of-scope row, the
      retirement note, and ordinary English “view” remain.
- [x] `grep -rn 'components/'` (outside `changes/`) — no active chapter links
      to the deleted directory.
- [x] `grep -rn '@'` (outside `changes/`) — only documentation-comment tags,
      string literals, and package names contain `@`.
- [x] `grep -rn 'E07'` (outside `changes/`) — only the retirement note names
      the range; no active table row does.
- [x] `grep -rn '\$'` (outside `changes/`) — every remaining use is `${…}`
      interpolation or the `\$` escape.

## Consistency

- [x] `grammar.md`: `Statement`, `Expression`, `Argument`, and
      `SymbolOperator` agree with `ast.md` and `expressions/calls.md`.
- [x] The production index has no row for a deleted production.
- [x] `README.md` §2 allows a pre-1.0 minor version to remove constructs, and
      the change declares `0.2.0`.
- [x] The terminology table defines every term the chapters still use.
- [x] `main` is `unit`-only in README, `grammar.md`,
      `modules/source-files.md`, `type-system/errors.md`, and
      `memory-and-runtime.md`.
- [x] Link check across the folded files.

## Acceptance

- [x] All boxes above checked; archive the directory as `accepted`; add the
      archived row in [`../changes/README.md`](../../README.md).
