# Tasks

- [ ] Fold the opening, the `Output` row, the `Reachability` section, and the
      `E1007` note into `builtins/sandbox.md`.
- [ ] Fold the output addition into the `E1007` note in `builtins/errors.md`.
- [ ] Fold output into the forbidden-resource list in `builtins/execution.md`.
- [ ] Fold "writing output" into the `E1007` row's examples in
      `type-system/errors.md`.
- [ ] Check `builtins/errors.md`'s `E1007` table row: it names "the forbidden
      operation" generically and needs no resource list change beyond the
      example note.
- [ ] When the change lands, move this directory to `changes/archive/` with
      status `accepted` and update the change index in `changes/README.md`.
- [ ] Confirm `execution.md`'s determinism rule is referenced, not changed:
      this change concerns access, not the determinism inputs.
- [ ] Confirm the standard library remains outside this specification; this
      change names no std module as normative, only the resource model.
