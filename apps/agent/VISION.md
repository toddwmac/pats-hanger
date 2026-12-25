# Pat's Hangar — the vision

*Envisioned for a private pilot-mechanic working on a Lycoming-powered Van's RV-7 in a private hangar at Bowman Field (KLOU), Louisville, Kentucky.*

## The picture

It's a crisp morning at Bowman. The hangar door is going up, the RV-7 is rolled out into the light, and before the first fastener turns there's a short, honest inventory of reality: *What's due? What's broken? What's missing? What was I in the middle of?*

Pat's Hangar is the hangar's clipboard — the single place that answers those four questions for the airplane, the engine, the tools, the parts shelf and the project list. Not a certified-aircraft maintenance-tracking service dressed up for homebuilts, and not a spreadsheet. A working tool shaped around how a pilot-mechanic actually uses a hangar: one screen readable at a glance, details one tap deeper, checklists that get ticked off with greasy fingers, and records good enough that next year's condition inspection starts calm instead of archaeological.

## Who it serves (and the hat-switching problem)

Pat is two people in one:

- **The pilot** thinks in Hobbs hours, due dates, preflight discipline and "is she legal and safe to fly this weekend?"
- **The mechanic** thinks in findings, fasteners, part numbers, torque values and "what did I find at the last oil change — and did I ever fix that baffle screw?"

Most software serves one of those people. Pat's Hangar is designed for the hand-off between them: a flight that reveals a squawk becomes a written-up discrepancy in one tap; an oil service logged in Maintenance automatically re-arms the 50-hour/4-month due countdown on the Dashboard; a project that needs a part creates a low-stock flag that becomes a shopping list. The loop pilot → mechanic → pilot is the product.

## Jobs to be done

1. **"Tell me what's due before I pull the doors open."** Dashboard KPIs compute the Lycoming oil interval (50 hrs / 4 months, SB 480F) and the 12-calendar-month condition-inspection expiry from the aircraft record — no mental arithmetic, no expired surprises.
2. **"Keep the permanent record straight."** A maintenance log with date, Hobbs, performer and next-due — the entry that makes the difference between a five-minute sign-off visit and a paperwork excavation.
3. **"Turn projects into finished airplanes."** Every job — hose refresh, mag timing day, panel tidy — carries tasks, parts needed, cost/hour estimates and a status. Progress bars make "where did I leave that?" a ten-second question.
4. **"Know what's on the shelf and where it lives."** Parts inventory with quantities, reorder minimums, locations and suppliers. Low stock surfaces on the dashboard and becomes a one-tap shopping list before an oil-change Saturday stalls.
5. **"Know where every tool is — especially the calibrated ones."** A tool crib with locations, loaned-out tracking (who, since when) and calibration due dates for torque wrenches.
6. **"Run the hangar like a shop, not a storage unit."** Zones (bay, bench, tool chest, parts shelves, engine corner, desk, loft, FOD station), a building record, seasonal jobs, and the KLOU facts that matter: frequencies, fuel, runways.
7. **"Never lose the community's hard-won knowledge."** A resource library seeded with the sources that actually keep RVs flying safely — Van's service information, Lycoming publications and ADs, the Vans Air Force archive, EAA condition-inspection guidance, suppliers and tool roundups — each with a one-line "why this matters." Pat can add finds forever.
8. **"Tick the checklist, every time, the same way."** Preflight, oil service, condition-inspection prep, return-to-service, hangar open/close and first-flight-of-the-day lists that persist their ticks and can be printed for the clipboard.

## Design principles

- **Local-first, server-ready.** Today the app is one static HTML file that runs anywhere — open it from disk, host it on any static site. Data lives in the browser; a single small `Store` object is the only persistence code, written so tomorrow's server adapter drops in without changing a screen. Export/import JSON is the backup and the future migration path.
- **Sample data that teaches.** The app ships populated with clearly-labelled sample entries (a condition-inspection prep project, an oil service with filter cut-open, sample squawks). Delete them as Pat's real records replace them — or reset to them any time from Data & Sync.
- **Honest about authority.** The app computes and reminds; it never pretends to certify. Primary sources (the Lycoming manual for the exact engine, Van's bulletins, the operating limitations, FAR 43 Appendix D) are one link away from every playbook.
- **Hangar-proof interface.** Big tap targets, high contrast, works on a phone propped on the workbench, prints cleanly for the clipboard, no account wall between Pat and the records.
- **Growable collections.** Resources, parts, tools, projects and checklists are all user-extensible — the seeded library is a starting shelf, not a finished one.

## What's in v1

Dashboard with due-date maths · editable aircraft record with factory reference data and document expirations · projects with task lists · maintenance log · squawks with severity triage · flight log · parts inventory with low-stock alerts · tool crib with loan/calibration tracking · hangar zones, KLOU reference and seasonal jobs · a 24-source resource library plus six project playbooks · expenses with category chart · six interactive checklists · global search · JSON export/import, reset/clear, and a documented sync seam.

## The road ahead (deliberately not built yet)

- **Server mode:** point the `Store` at a small private backend (records already carry `id` + `updatedAt` for merging); phone in the hangar and laptop at home showing the same hangar.
- **Photos:** attach before/after photos to squawks, projects and log entries ("photograph anything questionable" is already the house rule).
- **Document vault:** PDFs of manuals, invoices and signed log pages filed against entries.
- **Reminders:** email/push nudges 60/30/7 days before expirations; proactive low-stock ordering lists.
- **Multi-aircraft / multi-owner:** a second RV or a hangar partner, with per-aircraft records and shared tools.
- **Devil-is-in-the-details upgrades:** hose-age tracking per run, spark-plug rotation history, oil-analysis trend charting, Hobbs-vs-tach reconciliation.

## Research notes behind the seed data

- RV-7 reference figures (42 gal, 1,800 lb gross, 25 ft span, engine options up to the 215 hp IO-390) from Van's Aircraft and published type data.
- Oil cadence from Lycoming SB 480F guidance (50 hrs / 4 months); bronze-bushing screen inspections from FAA AD 2024-21-02 (affected bushings shipped 30 Jan 2009 – 14 Feb 2017).
- Condition-inspection scope and sign-off from EAA guidance on FAR 43 Appendix D for experimental amateur-built aircraft (builder-repairman or A&P — no IA required).
- Typical findings (baffle screws, brake-hose routing, exhaust hangers, fuel senders) from Van's Air Force condition-inspection threads.
- Firewall-forward hoses from Aircraft Specialty Flightlines' direct-replacement Van's programme; engine-test tooling from Aircraft Tool Supply / KITPLANES tool guidance.
- KLOU facts (runways, frequencies, fuel, elevation) from AirNav's airport record for Bowman Field.
