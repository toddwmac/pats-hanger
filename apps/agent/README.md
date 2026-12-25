# Pat's Hangar

A hangar & project management app for a Lycoming-powered Van's RV-7 based at Bowman Field (KLOU), Louisville, KY — plane, engine, tools, parts, projects, checklists and resources in one local-first web app.

**Just open `index.html`** in any modern browser, or drop the file on any static host. No build step, no server, no account. Everything (HTML, CSS, JavaScript, seed data) is in that single file, so it works offline, prints cleanly, and is trivial to back up.

## First five minutes

1. Open **My Aircraft** and enter the real details: registration, exact Lycoming model/serial, prop, Hobbs, SMOH, last oil service (date + Hobbs) and last condition inspection (date + who signed). The dashboard due-date maths keys off these.
2. Delete or edit the **sample** squawks, flights and expenses (they're labelled "Sample" / "sample entry") — or use **Data & Sync → Clear all data** for a blank hangar and start fresh.
3. Walk the **Hangar** page and fill in your building record; tap the zones and note what's actually stored where.
4. Run through **Tool Crib** and **Parts Inventory**, correcting locations and reorder minimums to match your shelves.
5. Export a backup from **Data & Sync** and keep it somewhere safe. Repeat monthly — the filename is date-stamped (`pats-hangar-backup-YYYY-MM-DD.json`).

## What's inside

| Screen | What it does |
|---|---|
| Dashboard | Hobbs/SMOH, oil due (50 hrs / 4 months), condition-inspection expiry, open squawks, low stock, tools out, project progress, expenses chart, activity feed |
| My Aircraft | Editable airframe/engine record, RV-7 factory reference data, computed due dates, document expirations (registration, insurance, transponder, ELT, extinguisher, lease) |
| Projects | Task-listed jobs with status, priority, parts, cost/hour estimates — seeded with 9 realistic RV-7/Lycoming projects |
| Maintenance Log | Permanent record; logging an oil service or condition inspection re-arms the dashboard countdowns automatically |
| Squawks | Severity-triaged discrepancies (Monitor / Caution / Grounding) with fix plans |
| Flight Log | Route, Hobbs in/out, landings, fuel — totals roll up |
| Parts Inventory | Quantities, reorder minimums, locations, suppliers; −1/+1 quick-use buttons; low-stock shopping list |
| Tool Crib | Locations, loaned-out tracking with borrower/date, calibration due dates |
| The Hangar | KLOU quick reference (frequencies, runways, fuel), building record, tap-a-zone floor-plan index, seasonal jobs |
| Resource Library | 24 researched links (Van's, Lycoming, FAA AD 2024-21-02, EAA, VAF, KLOU, suppliers, tools) + 6 project playbooks; add your own |
| Expenses | Categorised spending with year/month totals and chart |
| Checklists | Preflight, oil service, condition-inspection prep, return-to-service, hangar open/close, first flight — tickable, resettable, printable |
| Data & Sync | Record counts, JSON export/import, reset-to-sample / clear-all, and the future-server seam (server URL field + adapter design) |

## Where the data lives (and the server plan)

Today: **in your browser** (`localStorage`, key `patsHangar.v1`) on whatever device opened the file. That's why export matters — a browser clear wipes the hangar.

The code is already shaped for the next step. All persistence goes through one `Store` object; every record carries an `id` and the file carries `schema` + `updatedAt` stamps. To go server-backed later, implement the sketched API adapter (`GET/PUT /state`, `POST /changes`) behind the same `Store.load()/save()` calls — no screens change — and seed the server from an export file. The **Data & Sync** page shows the seam and lets you park a future server URL now.

## Safety & accuracy notes

- Seed figures (Hobbs, dates, costs) are **samples** until replaced with real ones.
- Due-date rules shown are the common references — Lycoming SB 480F oil cadence and the 12-calendar-month condition inspection under typical EAB operating limitations (FAR 43 Appendix D scope). Always confirm against your engine manual, AFM/operating limitations and current Van's/Lycoming publications.
- AD 2024-21-02 affects only Lycomings with listed connecting-rod bushing part numbers shipped 30 Jan 2009 – 14 Feb 2017. Check your engine serial history before assuming it applies (or doesn't).
- The app reminds and records; it doesn't certify anything. Sign-offs belong to the appropriately certificated person.

## Files

- `index.html` — the entire app (this is the deliverable; copy just this file anywhere).
- `VISION.md` — the product vision: who it's for, the jobs it does, design principles, roadmap.
- `README.md` — this file.
