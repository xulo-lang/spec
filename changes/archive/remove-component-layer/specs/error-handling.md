# Error Handling — Delta: Remove the Environment Failure Row

> **Delta** — deletes the unprovided-environment-key row from the runtime
> failure table in `error-handling.md`; the remaining failures and their
> codes are unchanged.

## Runtime failures

Delete this row:

| Unprovided environment key | reading an `@Environment` key no provision supplies | [`components/environment.md`](components/environment.md) |
