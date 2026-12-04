# Tasks

- [ ] Fold the "Key", "Cacheability", and "Invalidation" deltas into
      `builtins/cache.md`.
- [ ] When the change lands, move this directory to `changes/archive/` with
      status `accepted` and update the change index in `changes/README.md`.
- [x] Confirmed `type-system/checking-rules.md`'s "every function body the
      implementation can reach" is the transitive static call graph, the same
      relation this delta defines. The two chapters agree as written, so this
      change does not modify `checking-rules.md`. An explicit "transitively"
      in that chapter, if wanted, is a separate change.
- [x] Checked `builtins/sandbox.md` and `builtins/execution.md` for wording that
      assumes "inside the module". The phrase appears only in
      `builtins/cache.md`, so those chapters need no change and the proposal's
      **Affects** field is complete.
- [x] Confirmed the standard library is out of scope (`README.md` §1.1). The
      delta therefore states the rule over modules generally and adds no
      standard-library-specific component or term.
