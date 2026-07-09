# mobilitydb-clustering-sqlite-bridge-dynlink

Phase A dynlink-mode sqlite bridge for `mobilitydb_clustering` (target `mobilitydb_clustering`).

Exports the declarative `sqlite:extension@1.0.0` metadata + scalar-
function contract. `metadata.describe()` advertises every scalar the
catalog names; `scalar-function.call(func-id, args)` routes per-row
invocations through `compose:dynlink/linker` against the resident
provider `mobilitydb_clustering-composed`. Aggregate / vtab / hook exports are
deferred to a follow-up.
