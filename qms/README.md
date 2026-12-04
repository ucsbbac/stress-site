# Diamond Wipes – Quality Management System (QMS)

A single-file web app (`index.html`) that runs a wet-wipes manufacturing QMS. It needs no server, build step or login: open the file in a browser, or deploy the folder to any static host (e.g. Vercel at `/qms`).

## What it covers
| Module | What it does |
|---|---|
| **Dashboard** | KPIs (open NCRs/CAPAs, lot right-first-time, training compliance, docs due for review, suppliers), overdue and due-soon list, trend charts, and MoCRA serious-adverse-event deadline alerts |
| **Quality Manual** | Policy, scope, regulatory basis (ISO 22716, 21 CFR 210/211, MoCRA, ISO 9001), process map, document hierarchy, responsibilities, objectives |
| **Nonconformances (NCR)** | Defect categories specific to wipes (add-on, seal, count, micro…), containment, disposition. Can't close without a disposition |
| **CAPA** | 5 Whys / 6M root cause, correction / corrective / preventive actions. Can't close until the effectiveness check is recorded as *Effective* |
| **Complaints** | Includes adverse events. A serious AE automatically shows the FDA deadline (15 business days) |
| **Batch Release** | pH, lotion add-on %, count, seal test, TAMC and specified organisms are checked against product specs. Blocks release of OOS or incomplete lots. One click raises an NCR |
| **Change Control** | Risk and impact assessment (validation, stability, labeling, training) |
| **Document Control** | Revisions, periodic review dates, “start new revision” |
| **Training Matrix** | Employee × effective SOP. Flags missing training or training on an older revision. Click a cell to record training |
| **Suppliers / Audits** | Approved supplier list, scorecards, re-evaluation dates. Internal, supplier, customer and certification audits |
| **Audit Trail & e-signatures** | Every create, change and delete is logged with user and timestamp. Approve, release, close and reject actions need an e-signature |

## Data
- Saved in the browser's `localStorage`. **Settings → Export** for backups, **Import** to restore or move data.
- Ships with realistic sample data. Use **Settings → Start empty** to keep personnel and documents and clear everything else.
- Product specifications are in the `PRODUCTS` table at the top of the script. Edit them under change control.

## Before using it for regulated records
This is a working tool, but not a validated computer system. For records relied on under 21 CFR 211 / Part 11:
1. Host it on a server with a shared database and unique user logins (the “Signed in as” picker is not authentication).
2. Validate it (IQ/OQ/PQ), and set up backups and access control.
3. Replace the sample SOP list, personnel and specifications with your approved ones.
