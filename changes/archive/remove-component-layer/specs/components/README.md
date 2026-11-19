# Components — Delta: Delete the Chapter

> **Delta** — deletes `components/README.md` and its six sibling files,
> `view-syntax.md`, `state.md`, `effect.md`, `environment.md`, `binding.md`,
> and `layout.md`. There is no replacement chapter and no post-acceptance
> prose: the whole directory leaves the specification.

## Deleted files

| File | Former contents |
|------|-----------------|
| `components/README.md` | The chapter overview: component functions returning `View`, the tree model, and the chapter map |
| `components/view-syntax.md` | Component invocation, children blocks, child-item typing, and the `View` contract |
| `components/state.md` | `@State` and `@Store` declarations, mutation, and identity across renders |
| `components/effect.md` | `@Effect` declarations and their dependency lists |
| `components/environment.md` | `@Environment` declarations and provision |
| `components/binding.md` | `$` binding arguments and their restrictions |
| `components/layout.md` | The layout and rendering contract |

## Sweep after deletion

- Every cross-reference to `components/…` is removed from the chapters that
  remain; the deltas in this change name each one.
- The document map row, the terminology rows, and the reading-order mention
  are removed in [`specs/README.md`](../README.md) and
  [`specs/introduction.md`](../introduction.md).
- Archived change directories under `changes/archive/` keep their historical
  references to `components/`; they are not edited.
