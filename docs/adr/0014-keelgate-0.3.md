# 0014. Keelgate 0.3

- **Status:** Accepted (replaces decision 1 of
  [0013](0013-keelgate-0.2-and-outcome-metric-adapters.md); the rest of 0013 stands)
- **Date:** 2026-11-28

## Context

Keelgate 0.3.0 is on PyPI. Tycheon's range, `>=0.2,<0.3`, excluded it.

The published 0.2.0 and 0.3.0 wheels were compared file by file. The differences are in
`keelgate.approvals`, in the approval parameter types of `ToolGateway` and `Loop`, in Keelgate's
list of its public API, and in a new `keelgate.cloud` package:

- `ToolGateway` and `Loop` accept an `ApprovalBackend` where they took an `ApprovalQueue`.
- `ApprovalQueue` takes a new `store=` argument. Its SQLite code moved into
  `SqliteApprovalStore`, the default, with the same schema and the same compare-and-swap.
- `ApprovalStore` and `SqliteApprovalStore` are new, and `keelgate.cloud` is provisional.

Every other file in the package is identical, including the policy engine, the policy packs, the
evals and the pytest plugin. The declared dependencies and entry points are identical too.

## Decision

1. **Depend on `keelgate>=0.3,<0.4`.** Keelgate 0.2 is no longer supported.
2. **Change no governance code.** Tycheon keeps the default approval store. It does not adopt
   `keelgate.cloud`, `ApprovalBackend` or a custom `ApprovalStore`.
3. **Keep every Linux defence:** the out-of-process Rego worker, the import order in
   `tycheon.governance`, the metrics worker, and `-p no:keelgate` in pytest. The release does not
   change the policy engine or the `regopy` requirement, and the native-library conflict in 0013
   is still there. With Keelgate 0.3.0 and regopy 1.5.2 on WSL Ubuntu, importing a library after
   `regopy` aborted in 10 of 10 runs for DuckDB and torch on Python 3.12.3 and 3.14.10, and for
   matplotlib and arch on 3.14.10. matplotlib and arch on 3.12.3, and numpy, pandas, pyarrow and
   scipy on both, did not abort.

## Consequences

- A project that also depends on Keelgate 0.2 cannot install a Tycheon release that carries this
  range. It has to upgrade Keelgate or stay on `tycheon` 0.6.1.
- The range stays within one minor series because Keelgate is below 1.0.

## Alternatives considered

`>=0.2,<0.4`, to support both series (rejected: CI resolves one version from the lockfile, so the
other would be claimed but untested).
