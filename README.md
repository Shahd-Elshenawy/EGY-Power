[README.md](https://github.com/user-attachments/files/36176347/README.md)
# EGY POWER — Odoo ERP Implementation

Project documents for the EGY POWER Odoo ERP implementation. DEPI (Digital Egypt Pioneers Initiative), Round 5. Project code **EGY-R5-ODOO**.

EGY POWER is a simulated electrical manufacturer and distributor — wires and cables, miniature circuit breakers and the accessories around them — built as the case company for the DEPI Odoo Application Consultant track. The system behind these documents is a working Odoo database configured end to end: master data, taxes, price lists, warehouses, manufacturing, accounting and HR, each proved with real transactions.

## Scope

| Area | Configuration |
|---|---|
| Applications | 31 installed applications |
| Companies | 3 company records under one database; the transactions sit in the main company |
| Users | 34 named users, 123 access groups over 25 privilege categories |
| Accounting | 221 accounts, 12 active journals, Egyptian numbering, 14% VAT |
| Catalogue | 31 product templates, 57 variants, 3 price lists |
| Partners | 13 customers, 4 vendors |

## Business cycles covered

- **Quote to cash** — CRM opportunity to quotation to confirmed order, pick and ship, invoice, payment and reconciliation.
- **Procure to pay** — request for quotation to purchase order to three-step receipt (Input, Quality Control, Stock) to vendor bill.
- **Warehouse** — two warehouses, storage sections, reorder rules, two-step delivery.
- **Manufacturing** — three bills of materials and one manufacturing order: WH/MO/00004, 100 units of the MCB 16A 1P from ten component lines.
- **HR pilot** — departments, job positions, contracts, leave, attendance, recruitment and a draft payslip.
- **Website** — online store with published products and a web order carried through to invoice.
- **Barcode** — receipt scanned and validated in the Barcode app.

## The documents

| # | Document | What it is for | Pages |
|---|---|---|---|
| 01 | Project Preparation | Company profile, project identity, team and the Odoo database configuration | 6 |
| 02 | Business Requirements Document (BRD) | What EGY POWER needs the system to do | 6 |
| 03 | Requirements Traceability Matrix (RTM) | Every requirement traced to its design section, Odoo object, test and evidence | 10 |
| 04 | Solution Design Document (SSD) | How the solution is built in Odoo, process by process | 6 |
| 05 | Gap Analysis of Business Workflow (GAWF) | Where standard Odoo meets the workflow, where it does not, and what was decided | 6 |
| 06 | Entity Data | Charts and lists of the master and transaction data, read from the live database | 38 |
| 07 | Technical Proposal Document (TPD) | Objective, requirements, modules, plan, teams and schedule | 5 |
| 08 | Financial Proposal Document (FPD) | Milestones, cost model, payment and terms | 4 |
| 09 | Users Privileges Document (UPD) | Who may do what: users, groups, departments and the access matrix | 11 |
| 10 | Training Document (TD) | Who is trained, on what, how and when | 6 |
| 11 | User's Guide per Department (UDP) | Step-by-step instructions for each department | 4 |
| 12 | User Acceptance Test Document (UATD) | Scenarios, expected results, actual results and the defect log | 9 |

## Key figures — live database, 10 December 2026

| Measure | Value |
|---|---|
| Trial balance | 11,280,746.43 EGP debit and credit, over 12 accounts carrying balances |
| Posted journal entries | 188, none in draft |
| Sales | 103 orders, 88 confirmed for 5,272,750.63 EGP |
| Invoicing | 88 posted customer invoices for 5,272,750.63 EGP gross |
| Receivables | 599,394.12 EGP across 19 open invoices |
| Payables | 264,502.80 EGP across 9 posted vendor bills |
| Stock | 6,513 units valued 3,139,749.17 EGP, all in the main warehouse |
| Purchasing | 14 purchase orders, 11 of them confirmed for 338,664.04 EGP; 14 receipts completed |
| Workforce | 34 employees on 858,000 EGP a month, from 10,000 to 110,000 per contract |

## Testing

| Measure | Result |
|---|---|
| Acceptance tests | 30 scenarios: 26 passed, 4 passed with observation, 0 failed |
| Requirements | 40 traced: 36 implemented, 3 partial, 0 not tested, 1 observed |
| Defect log | 13 logged: 9 closed, 4 open (1 medium, 3 low) |

## Known limitation

Receipts move stock and post no accounting entry in this build, so the inventory account is reconciled to the stock valuation by hand — on 10 December 2026 and again at each close. Bank reconciliation is out of scope: no bank statements are imported. The open defect D-13 records this.

## Repository layout

```
docs/       the twelve documents as PDF, numbered 01 to 12
source/     the editable .docx and .xlsx behind each document
README.md   this file
```

## Note on the figures

Every figure in these documents was read from the live database on 10 December 2026. It is a snapshot of that date: counts and balances change as the database is used.
