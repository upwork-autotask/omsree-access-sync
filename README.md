# OmSree Access ⇄ Web Sync

Workspace for designing and building two-way sync between the CRM team's
**MS Access backend** (`CRM_Backend_v6.0.accdb`, password-protected) and the sales
team's **Django web app** on the Linux server.

## How to use this repo

1. **Pull this repo.**
2. **Drop the Access database** into `data/` (e.g. `data/CRM_Backend_v6.0.accdb`).
   It is git-ignored on purpose — see [Confidentiality](#confidentiality).
3. Tell me it's there (and share the file password separately, **not** in git) and
   I'll run the discovery in [`analysis/`](analysis/) — enumerate every table + field,
   row counts, keys, and relationships — then finalize the field-level sync mapping.

## What's here

| Folder | Purpose |
|---|---|
| `plan/` | The sync design — direction, transport, conflict rules, phased rollout |
| `data/` | Where you drop the `.accdb` (git-ignored, never committed) |
| `analysis/` | Schema dump + mapping spec produced once the DB is available |
| `agent/` | Local Windows sync-agent code (built in Phase 1+) |
| `api/` | Notes/stubs for the web-app sync endpoints |

## Confidentiality

The full `.accdb` **never gets committed or uploaded to the cloud.** `.gitignore`
blocks all Access file types in `data/`. The design (see `plan/`) reads the file
*locally* and only ever transmits an agreed, non-confidential subset of columns.

## Status

Phase 0 — Discovery. Waiting on the Access database to enumerate the schema and
finalize the sync contract.
