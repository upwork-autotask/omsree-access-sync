# Phase 0 — Discovery checklist

Run once the `.accdb` is in `data/`. Output goes here (schema dump committed; any
raw sample data stays in `analysis/raw/`, which is git-ignored).

- [ ] Open the DB (need the file password, shared out-of-band — not via git).
- [ ] List every table + view, with row counts.
- [ ] For each table: columns, types, nullability, primary key, indexes.
- [ ] Map relationships / foreign keys between tables.
- [ ] Identify the master tables (projects, blocks, floors, units, pricing,
      milestones/CPP) vs transaction tables (bookings, applications, payments).
- [ ] Flag confidential columns that must NOT sync.
- [ ] Propose the stable business key per table.
- [ ] Produce `analysis/mapping-spec.md`: Access table.field ⇄ Django model.field
      with type coercion notes.

## Tooling

On Linux (read-only): `mdbtools` — `mdb-tables`, `mdb-schema`, `mdb-export`.
For password-protected `.accdb`, mdbtools may not open it; in that case do discovery
on Windows via the Access ODBC driver (`pyodbc`) or `jackcess`. A helper script will
land in `analysis/` once the DB and access method are confirmed.
