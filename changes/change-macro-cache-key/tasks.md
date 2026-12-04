# Tasks

- [ ] Fold the "Key", "Cacheability", and "Invalidation" deltas into
      `builtins/cache.md`.
- [ ] When the change lands, move this directory to `changes/archive/` with
      status `accepted` and update the change index in `changes/README.md`.
- [ ] If the standard-library layering draft lands first, confirm that its
      version model for `std` matches the "Standard-library implementations
      reached" component; if not, adjust this delta in review before accepting.
- [x] Checked `builtins/sandbox.md` and `builtins/execution.md` for wording that
      assumes "inside the module". The phrase appears only in
      `builtins/cache.md`, so those chapters need no change and the proposal's
      **Affects** field is complete.
