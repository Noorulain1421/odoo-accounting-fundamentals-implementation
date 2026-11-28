# Odoo Accounting Fundamentals Implementation Project

> End-to-end Odoo Accounting setup, transaction processing, bank reconciliation and financial reporting for a fictional B2B IT & software services company, built in an Odoo 19 sandbox database.

![Platform](https://img.shields.io/badge/Platform-Odoo%2019-714B67)
![Module](https://img.shields.io/badge/Modules-Accounting%20%7C%20Invoicing%20%7C%20Sales%20%7C%20Purchase-017E84)
![Type](https://img.shields.io/badge/Type-Portfolio%20Project-blue)
![Duration](https://img.shields.io/badge/Duration-2%20weeks-lightgrey)

**📄 [Read the full project report (PDF)](docs/Odoo_Accounting_Fundamentals_Implementation_Project.pdf)** · [Editable Word version](docs/Odoo_Accounting_Fundamentals_Implementation_Project.docx)

---

## Overview

This project demonstrates the complete functional-consultant workflow for implementing **Odoo Accounting** at **AL-NOOR Pvt. Ltd.**, the same fictional IT services company used in my [Odoo CRM Implementation project](https://github.com/). The goal was to replace spreadsheets and manual bank checks with one accounting system where invoices, bills, payments and bank transactions flow into live financial reports.

| Item | Details |
|---|---|
| **Project type** | Portfolio / practice project (demo data, sandbox database) |
| **Client (fictional)** | AL-NOOR Pvt. Ltd. – B2B IT & Software Services |
| **Platform** | Odoo 19 (online trial database) |
| **Modules used** | Accounting, Invoicing, Contacts, Sales, Purchase, CRM |
| **Localization** | Pakistan fiscal package, PKR, 18% sales tax (illustrative) |
| **Implemented by** | Noor Ul Ain – Odoo Functional Consultant |
| **Duration** | 2 weeks, November to December 2026 |

> **Disclaimer:** AL-NOOR Pvt. Ltd. is a fictional client. All data was entered in a sandbox (trial) Odoo database for demonstration purposes only and does not represent real transactions, tax filings, bank balances or production data.

---

## Project at a Glance

| 7 | 5 | 6 | Rs. 132,260 |
|:---:|:---:|:---:|:---:|
| Customer invoices | Vendor bills | Bank lines reconciled | Net profit (Jul 2026 – Jun 2027) |

## The Problem

- Invoices prepared manually in Word and Excel, with inconsistent numbering
- Vendor bills tracked in a spreadsheet, so payment due dates were missed
- Bank statements matched against invoices by hand at month-end
- Sales tax collected and paid calculated manually, causing errors
- No live view of profit, receivables or payables
- Month-end closing took days because data sat in several files

## What Was Implemented

- **Configuration:** fiscal localization, chart of accounts, 5 journals, taxes, payment terms
- **Users & access rights:** one user per role (Finance Manager, Accountant, Billing Clerk, Management)
- **Master data:** 6 customers, 5 vendors, 6 products and services, opening balance entry
- **Order to Cash:** sales order → customer invoice → full and partial payments → credit note
- **Procure to Pay:** purchase order → vendor bill → vendor payment
- **Bank & cash:** CSV bank statement import and reconciliation
- **Period-end:** manual journal entries (salary accrual, depreciation) and lock date
- **Reporting:** Profit and Loss, Balance Sheet, Trial Balance, General Ledger, Aged Receivable, Tax Report
- **Quality:** 8 UAT test cases, training plan and go-live checklist

### Journals

| Journal | Type | Purpose |
|---|---|---|
| Customer Invoices | Sales | Invoices and credit notes issued to customers |
| Vendor Bills | Purchase | Bills and refunds received from vendors |
| Bank | Bank | Bank statement lines and payments |
| Cash | Cash | Small cash payments such as stationery |
| Miscellaneous Operations | General | Opening balance, accruals and depreciation entries |

### Payment terms

| Payment term | Rule | Used for |
|---|---|---|
| Immediate Payment | Due on invoice date | Small clients and cash purchases |
| Net 15 | Due 15 days after invoice date | Education and medical clients |
| Net 30 | Due 30 days after invoice date | Corporate clients and most vendors |
| 50% advance, balance in 30 days | Two instalments | Large web development projects |

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/03-chart-of-accounts.png" alt="Chart of accounts"><br><sub><b>Chart of accounts</b></sub></td>
    <td align="center"><img src="screenshots/11-customer-invoice-from-sales-order.png" alt="Customer invoice from sales order"><br><sub><b>Customer invoice from sales order</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/19-bank-reconciliation.png" alt="Bank reconciliation"><br><sub><b>Bank reconciliation</b></sub></td>
    <td align="center"><img src="screenshots/22-profit-and-loss.png" alt="Profit and Loss report"><br><sub><b>Profit and Loss</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/23-balance-sheet.png" alt="Balance Sheet"><br><sub><b>Balance Sheet</b></sub></td>
    <td align="center"><img src="screenshots/27-tax-report.png" alt="Tax report"><br><sub><b>Tax report</b></sub></td>
  </tr>
</table>

All 27 screenshots are in the [`screenshots/`](screenshots) folder and are explained in the [full report](docs/Odoo_Accounting_Fundamentals_Implementation_Project.pdf).

---

## Methodology

| Phase | Activities | Deliverable |
|---|---|---|
| 1. Discovery | Stakeholder interviews, process mapping, pain-point analysis | Requirements document |
| 2. Analysis | Fit-gap analysis, scope finalization, module selection | Fit-gap matrix |
| 3. Configuration | Localization, chart of accounts, journals, taxes, users, payment terms | Configured accounting database |
| 4. Data load | Contacts, products, opening balances, transactions, bank statement CSV | Import templates (CSV) |
| 5. Testing | Unit tests and user acceptance testing (UAT) | Test case report |
| 6. Training & go-live | User guide, training sessions, go-live checklist | User manual, go-live plan |

## Demo Data

| Data type | Quantity | Method |
|---|---|---|
| Customers / vendors | 6 / 5 | Created from CRM contacts / manually |
| Products and services | 6 | Created manually |
| Customer invoices | 7 | One from a sales order, others direct |
| Vendor bills | 5 | One from a purchase order, others direct |
| Credit notes | 1 | Created from an invoice |
| Bank statement lines | 6 | CSV import |
| Manual journal entries | 3 | Opening, accrual, depreciation |

Amounts are in Pakistani rupees (Rs.).

## Key Results from the Demo Database

| Metric | Value |
|---|---|
| Revenue (Jul 2026 – Jun 2027, posted entries) | Rs. 394,000 |
| Operating expenses | Rs. 261,740 |
| **Net profit** | **Rs. 132,260** |
| Total assets = liabilities + equity | Rs. 2,138,560 |
| Sales tax collected (Nov 2026) | Rs. 6,300 |
| Input tax paid (Nov 2026) | Rs. 33,559.32 |

### Expected business impact (illustrative)

| Area | Before | After |
|---|---|---|
| Invoicing | Manual Word and Excel invoices | Invoices generated from sales orders |
| Vendor bills | Tracked in a spreadsheet | Bills with due dates and ageing |
| Bank reconciliation | Manual matching at month-end | Imported lines matched with rules |
| Sales tax | Calculated by hand | Tax report generated automatically |
| Financial reports | Available days after month-end | Live Profit and Loss and Balance Sheet |
| Month-end closing | Several days | A few hours with lock dates |

## Testing (UAT)

Eight test scenarios were executed, covering invoice posting with 18% tax, partial payments, credit notes, vendor bills from a purchase order, vendor payments, bank statement import, reconciliation and the Trial Balance check. All passed.

## Challenges & Solutions

| Challenge | Solution |
|---|---|
| Taxes did not appear on the invoice lines | Set the default sales and purchase tax on each product and checked the tax scope |
| Statement line would not match the payment | Compared amounts including tax and corrected the CSV so the totals agreed |
| Reports looked empty | Posted all drafts and widened the date range and filters |
| CSV import failed on the date format | Used the format shown in the import preview and tested with 2 lines first |

## Skills Demonstrated

| Category | Skills |
|---|---|
| **Odoo** | Accounting configuration, chart of accounts, taxes, customer invoicing, vendor bills, bank reconciliation, journal entries, lock dates, financial reporting |
| **Accounting** | Double-entry bookkeeping, receivables and payables, accruals, depreciation, sales tax basics, trial balance review |
| **Consulting** | Requirement gathering, fit-gap analysis, process mapping, UAT, training, documentation |
| **Data** | CSV preparation for bank statements, import validation, opening balances |
| **Soft skills** | Stakeholder communication, problem solving, structured documentation |

## Roadmap / Possible Enhancements

- [ ] Analytic plans to report profit by service line
- [ ] Fixed Assets and Budgets for depreciation and budget control
- [ ] Live bank feed for automatic statement import
- [ ] Customer follow-ups for overdue invoices
- [ ] Expenses app for employee reimbursements
- [ ] Inventory with automated stock valuation for product-based businesses

---

## Repository Structure

```
odoo-accounting-fundamentals-implementation/
├── README.md
├── docs/
│   ├── Odoo_Accounting_Fundamentals_Implementation_Project.pdf    # Full project report
│   └── Odoo_Accounting_Fundamentals_Implementation_Project.docx   # Editable version
└── screenshots/                                                   # 27 screenshots from the Odoo database
```

## Related Projects

Part of my Odoo 19 functional-consultant portfolio, all built on Odoo 19 for fictional clients named AL-NOOR Pvt. Ltd.:

- **[Odoo CRM Implementation](https://github.com/YOUR-GITHUB-USERNAME/odoo-crm-implementation)** – leads, sales pipeline, forecasting and quotations
- **[Odoo Sales & Inventory Implementation](https://github.com/YOUR-GITHUB-USERNAME/odoo-sales-inventory-implementation)** – multi-warehouse stock, routes, reordering rules and invoicing
- **[Odoo HR Implementation](https://github.com/YOUR-GITHUB-USERNAME/odoo-hr-implementation)** – employees, time off, attendance, recruitment and expenses
- **[Portfolio overview](https://github.com/YOUR-GITHUB-USERNAME/odoo-functional-consultant-portfolio)** – certifications, CV and all projects in one place

## Author

**Noor Ul Ain** – Odoo Functional Consultant

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/noorulainlhr1)

If you found this project useful, consider giving it a ⭐ on GitHub.
