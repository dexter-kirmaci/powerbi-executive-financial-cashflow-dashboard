[github-upload-files.zip](https://github.com/user-attachments/files/35660841/github-upload-files.zip)


# Power BI Executive Financial & Cash-Flow Dashboard Model

A star-schema Power BI financial and cash-flow dashboard architecture, PostgreSQL reconciliation suite, and reusable DAX measures library built for an illustrative Metro Vancouver service contractor (**Pacific Ridge Plumbing & Heating Ltd.**). Built by **Kirmaci Advisory**, Burnaby, BC.

> **Disclaimer:** All company names, general ledger entries, customer records, and invoices are fictional and created strictly for portfolio demonstration and financial modeling illustration.

---

## What This Project Demonstrates

* **Star-Schema Data Modeling:** 5-table relational architecture (`dim_accounts`, `dim_customers`, `Dim_Date`, `fact_gl_transactions`, `fact_ar_invoices`) separating dimensions and fact tables with single-direction filtering.
* **PostgreSQL Reconciliation & Data Integrity:** `GROUP BY`, `CASE WHEN`, and window-function validation queries with an automated `PASS` / `FAIL` scorecard tying raw CSVs to published executive figures (`$0.00` variance) alongside 9 data-integrity tests.
* **Production DAX Measures Library:** Custom measures for revenue, expenses, true net profit, net margin %, Month-over-Month (`MoM`) growth, CRA GST & income-tax vault reserves, and `>30-day` overdue AR aging filters.
* **Executive Dashboard Architecture:** 1-page executive layout specification featuring KPI cards, 6-month revenue/margin trend combo chart, expense-to-revenue breakdown, and an overdue AR action table.

---

## Repository Structure

* `data/` — Star-schema sample CSV datasets (`dim_accounts.csv`, `dim_customers.csv`, `fact_gl_transactions.csv`, `fact_ar_invoices.csv`)
* `sql/` — PostgreSQL schema creation, data load, and 6-part automated reconciliation script (`reconciliation_checks.sql`)
* `dax/` — Complete DAX date table and measures library (`measures.dax`)
* `theme/` — Custom JSON brand theme palette (`kirmaci_theme.json`)
* `docs/` — Step-by-step dashboard build specification and QA validation checklist (`POWERBI_BUILD_GUIDE.md`)

---

## Reconciliation Results (`$0.00` Variance)

| Metric (Oct 2026) | Published Target | Computed from CSVs | Variance | Status |
| :--- | :---: | :---: | :---: | :---: |
| **Total Revenue** | $84,500 (+8.2% MoM) | $84,500.00 | $0.00 | **PASS** |
| **Total Expenses** | $61,200 (+3.1% MoM) | $61,200.00 | $0.00 | **PASS** |
| **True Net Profit** | $23,300 (27.6% Margin) | $23,300.00 | $0.00 | **PASS** |
| **CRA GST & Tax-Vault Reserve** | $6,290 | $6,290.00 | $0.00 | **PASS** |
| **Overdue AR (>30 Days)** | $14,200 (5 Invoices) | $14,200.00 | $0.00 | **PASS** |

*May–September 2026 monthly revenue, expenses, and net profit figures also reconcile with `$0.00` variance (verified in `CHECK 1` of `sql/reconciliation_checks.sql`).*

---

## Key Modeling Notes

* **Sign Convention:** `Amount` is stored as a positive value; `dim_accounts[Category]` (`Revenue`, `COGS`, `Operating Expense`) controls sign logic across all SQL queries and DAX measures.
* **CRA GST & Tax-Vault Reserve (`$6,290`):** Calculated as Net GST Payable (`$4,225` GST collected minus `$2,129` Input Tax Credits on GST-eligible expenses = `$2,096`) plus an 18% corporate income-tax planning set-aside (`$4,194`).
* **Overdue AR Definition (`>30 Days`):** Includes invoices with `Status = "Open"` that are strictly more than 30 days past `DueDate` as of `2026-10-31` (`$14,200` across 5 invoices). A boundary test invoice at exactly 30 days past due is intentionally included in `fact_ar_invoices.csv` to verify exclusion.

---

## Author

**Dexter Kirmaci**  
Founder, [Kirmaci Advisory](https://netlify.app) | QuickBooks Online ProAdvisor (Level 1 & 2) | BCIT BITMAN  
*Burnaby, BC, Canada*
