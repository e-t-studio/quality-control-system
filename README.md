# Quality Control System

Live demo: https://qc.silan.studio

A browser-based register for quality control at a manufacturing plant. It logs non-conformance reports (NCRs) and customer complaints, and links the two.

## What it does

**NCR register (QC)**
- Log an NCR against a Production ID: production details, detection and originating stage, defect types, defective quantity, QC decision (Rework, Remake, Sorting, Scrap) and action instructions.
- NCR numbers follow `NCR-YYMM-XXX`.
- Full change history on every NCR.
- Links between related NCRs and to a replacement Production ID.

**Customer complaints (Sales and QC)**
- Sales log complaints from the Production ID, with customer-reported quantity (pcs), complaint type, photos and the customer's requested action.
- Complaint numbers follow `CC-YYMM-XXX`.
- Sales save a draft or submit to a shared QC inbox. Edits made after submission are flagged to QC.
- QC records an assessment, then creates a linked NCR (pre-filled from the complaint) or links existing NCRs.
- Customer-reported and QC-confirmed quantities stay separate.

**Dashboards**
- NCR Dashboard: defects, quantities and QC decisions by stage, product and period.
- Customer Complaint Dashboard: complaints awaiting QC, complaints without an NCR, average QC response time, breakdowns by type, customer and product, and customer-reported vs QC-confirmed quantities.

**Roles**

| Role | Access |
|---|---|
| QC | Create and edit NCRs, assess complaints, link NCRs, manage production records |
| Sales | Create and edit own complaints, manage production records, see linked NCR numbers |
| Management | Read-only on NCRs, complaints and dashboards |
| Admin | Accounts and dropdown lists; read-only on records |

## Running it

It is a single `index.html` file with no build step. React 18 and htm load from public CDNs.

- Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).
- Outside Claude, data is stored in the browser's `localStorage`, so each browser has its own copy. Demo accounts (QC, Sales, Management, Admin) are created on first load.
- Inside a Claude artifact, the same file uses the artifact's shared database instead.

## Status and limits

This is a prototype.

- Login is simulated: accounts are picked from a list, with no passwords. Role permissions are enforced in the interface only.
- In standalone mode, data is not shared between users or devices.
- A production rollout needs real authentication, a server-side database with access rules, and integration with the ERP as the source of production data.
