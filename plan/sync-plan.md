# Access ⇄ Web Data Sync — Plan

**Goal:** Keep the CRM team's MS Access backend (`CRM_Backend_v6.0.accdb`,
password-protected) and the sales team's web-app database (Django, on the Linux
server) in agreement — syncing changes both ways efficiently and without data loss.

---

## 1. Guiding principle: ownership split, not free-for-all merge

True real-time two-way merge of every field is fragile (constant conflicts). Instead
each entity is **owned by one side**, so "bidirectional" = a set of clearly-directed
one-way flows. Conflicts collapse to a single shared concern (inventory status),
handled explicitly.

| Domain | Authoritative side | Flow |
|---|---|---|
| Projects, Blocks, Floors, Units | CRM / Access | Access → Web |
| Pricing: base rate, car/club/infra, floor-rise, other charges | CRM / Access | Access → Web |
| Payment-milestone templates / CPP matrix | CRM / Access | Access → Web |
| Bookings, Applications, Applicant details | Sales / Web | Web → Access |
| Payments, eSign status, signed PDFs | Sales / Web | Web → Access |
| **Unit status (available/hold/booked/sold)** | **Shared** | Two-way w/ rules (§4) |

CRM maintains the masters; Sales generates the transactions.

---

## 2. Identity & change tracking (the backbone)

**Stable keys** — every synced row needs a key that survives on both sides:
- A stable business key per entity (project name, block+floor+flat, reference number
  for bookings). The web side already has `UnitMaster.code` for exactly this.
- A `SyncMap` table on the web side: `(entity, access_pk, web_pk, business_key,
  last_synced_at, last_hash)` — the translation layer between Access autonumber PKs
  and Django PKs, and the dedupe guard.

**Change detection:**
- Web side already has `created_at` / `updated_at` → watermark sync ("everything
  changed since last run").
- Access side: ideally add a `LastModified` (Date/Time, default `Now()`) + `RowGuid`
  column to each synced table (a 2-minute Access change). If the CRM team **cannot**
  alter the schema, fall back to a **full-table hash diff** by business key each run.
- Deletions sync as **soft deletes** (`is_active=False` / `Deleted` flag), never hard
  deletes — a row never silently disappears on the other side.

---

## 3. Transport — Access pushes/pulls only an agreed subset

Constraints rule out the obvious options:
- ❌ Can't upload the whole `.accdb` — it holds confidential data.
- ❌ Server can't read the Access file directly.
- ❌ Can't move the backend to shared SQL — Access stays the front-end.

So the only shape that fits: **Access itself talks to the web over HTTPS, exchanging
only the agreed, non-confidential subset as deltas.** Nothing confidential leaves
Access; the server never touches the `.accdb`; Access stays as-is for the CRM team.

### Local Sync Agent (recommended)

A small **sync agent runs on a machine inside the CRM office** (the Windows PC that
runs Access, or any box on that LAN). The confidential file stays local; the agent
sends only the agreed subset to the cloud.

- Reads the Access file **locally** — on Windows via the Access ODBC driver
  (`pyodbc`), which reads *and writes* `.accdb` natively, or via jackcess for
  read-only.
- **Push:** selects only the *shared master columns* of *changed* rows
  (`WHERE LastModified > lastPush`) and `POST`s them to the cloud. The SELECT list is
  the firewall — confidential columns are simply never included.
- **Pull:** `GET`s the sales-owned deltas since its last watermark, writes into Access.
- Runs on a **timer / Windows Task Scheduler**, plus a small local UI with a
  **"Sync now"** button and a status/log/conflict view.

**Cloud web-app** exposes two token-secured endpoints (built on existing
Database-Import upsert + master-export tooling):
- `POST /api/sync/inbound` — receives master deltas, upserts by business key, returns
  accepted/updated/conflicts.
- `GET  /api/sync/outbound?since=<watermark>` — returns booking/application/payment
  deltas, only the fields the CRM side needs.

**Auth:** shared secret in an `X-Sync-Token` header (agent config + web `.env`),
HTTPS only, optional IP-allowlist of the CRM office.

**Why a local agent beats a VBA macro:** version-controlled, testable, reuses the
existing jackcess reader, handles retries/scheduling/conflict-logging, keeps Access
untouched. A VBA `WinHTTP` macro inside Access is a lighter fallback.

**Fallback if office IT blocks outbound HTTP from Access:** same contract via CSV over
an SFTP/shared folder the server *can* reach. Slower, more moving parts, identical
data contract.

---

## 4. The one genuine conflict: unit status

Both sides can change a unit's status. Rules:
- A **web booking** (hold/booked/sold) is authoritative the instant it happens →
  locks the unit; Access cannot re-open a unit with a live web booking.
- CRM can **release/cancel** a unit; that flows Web-ward and clears the hold *unless*
  a signed booking exists.
- Every status change carries `(source, timestamp, actor)`; on collision,
  **booked/sold beats available**, ties break by latest timestamp. All collisions go
  to a review queue.

---

## 5. Sync engine design

1. **Idempotent upserts**, keyed on business key via `SyncMap` (insert-or-update,
   never blind insert → no duplicates).
2. **Dry-run + diff report** before every write — shows adds/updates/conflicts,
   nothing silent.
3. **Per-run audit log**: rows changed each direction, conflicts, skips.
4. **Field-level mapping spec** (Phase 0 output): Access table.field ⇄ Django
   model.field, with type coercion (dates, money, booleans, `is_sft` flags).
5. **Transactional + atomic** per entity batch; a failure rolls back that batch, not
   the whole run.

---

## 6. Phased rollout

- **Phase 0 — Discovery (needs the `.accdb`).** Enumerate every table + field, row
  counts, keys, relationships. Finalize the ownership table and field-level mapping
  spec. Decide on adding `LastModified`/`RowGuid` to Access.
- **Phase 1 — Access → Web masters.** Scheduled upsert of
  projects/units/pricing/milestones by business key, with `SyncMap`, dry-run report,
  audit log.
- **Phase 2 — Web → Access transactions.** Export pipeline for
  bookings/applications/payments in an Access-consumable form.
- **Phase 3 — Unit-status reconciliation** with §4 rules + conflict review queue.
- **Phase 4 — Automate & monitor.** Cron-driven, conflict dashboard, failure alerts.

---

## 7. Decisions needed from the team (blockers for Phase 0/1)

1. **The sync contract** — which tables/columns flow Access → Web (masters) and which
   Web → Access (bookings), listing the *non-confidential* columns to share. The
   single most important deliverable.
2. **Schema of the shared tables** — names + field types (definitions only, no
   confidential data needed).
3. **Can the Access machine make outbound HTTPS calls** to the server? → VBA push/pull
   vs SFTP/shared-folder fallback.
4. **Can we add a `LastModified` (and `RowGuid`) column** to the shared tables? →
   efficient delta sync vs full-table diff.
5. **Required freshness** — real-time-ish (every few min), hourly, or daily?
6. **Confirm the ownership table** (§1) and unit-status rules (§4).
7. **Who can edit the Access app** (add the VBA macro + timer trigger)?
