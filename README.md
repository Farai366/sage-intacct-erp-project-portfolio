# Sage Intacct ERP Portfolio Simulation Project

A complete, internally-consistent simulation of a Sage Intacct ERP implementation for a fictional
mid-size manufacturer, **Meridian Fabrication Group**. Built as a reference example / training
resource covering the full lifecycle of a real-world ERP engagement — from project delivery
documentation through to the technical configuration and data-import work an implementor would
actually carry out.

> **Note:** All company names, people, figures, and dates in this project are fictional and
> illustrative. They are built to be internally consistent with each other (same dates, same
> issues, same people) so the material reads as one coherent case study rather than a set of
> disconnected templates.

---

## Quick Navigation

| Jump to | |
|---|---|
| [Scenario](#scenario) | The fictional company and project |
| [Package 1: ERP Implementation Portfolio](#package-1-erp-implementation-portfolio) | Delivery documentation (11 phases) |
| [Package 2: Sage Intacct Setup Package](#package-2-sage-intacct-setup-package) | Technical build and import files (10 steps) |
| [How the two packages relate](#how-the-two-packages-relate) | Which package to use when |

**Start here:** [Setup Sequence and Instructions (Excel)](00-Setup-Instructions/Setup-Sequence-and-Instructions.xlsx) — the master build order for the Setup Package.

> **Folder numbering note:** This repo combines two companion packages as sibling folders at the
> root. Each package numbers its own folders independently (both start at 00/01), so on GitHub's
> alphabetical file listing they interleave — e.g. `01-Company-Entity-Setup` (Setup Package) sits
> next to `01-Project-Overview` (Portfolio). Use the two tables below to tell which folder belongs
> to which package.

---

## Scenario

Meridian Fabrication Group (MFG) is an $85M custom metal fabrication and light-assembly
manufacturer operating two legal entities across three sites (Dayton OH, Waco TX, Reno NV),
migrating from QuickBooks Enterprise and disconnected spreadsheets to Sage Intacct ahead of an
anticipated 2027 private equity investment. The project — "Project Ignite" — runs from kickoff
(January 12, 2026) through go-live (August 3, 2026) to post-go-live stabilization (September 2026),
delivered by a fictional implementation partner, Elevate Consulting Partners.

---

## Package 1: ERP Implementation Portfolio

The **project delivery documentation** — 33 documents across the 11 standard phases of an ERP
engagement.

| Folder | Contains |
|---|---|
| [01-Project-Overview](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/01-Project-Overview) | Project charter, RACI matrix, communication plan |
| [02-Requirements-Gathering](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/02-Requirements-Gathering) | BRD, FRS, requirements traceability matrix |
| [03-Current-vs-Future-State](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/03-Current-vs-Future-State) | As-Is/To-Be process descriptions, gap analysis, fit-gap analysis |
| [04-Process-Mapping](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/04-Process-Mapping) | BPMN and swimlane outlines, workflow narratives |
| [05-Configuration-Support](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/05-Configuration-Support) | Configuration workbook, chart of accounts redesign, permissions matrix |
| [06-Data-Migration-Validation](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/06-Data-Migration-Validation) | Migration strategy, data mapping, migration templates, validation report |
| [07-UAT](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/07-UAT) | UAT plan, test cases, defect log |
| [08-Go-Live-Preparation](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/08-Go-Live-Preparation) | Readiness checklist, cutover plan, user access provisioning |
| [09-Cutover](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/09-Cutover) | Cutover execution log, opening balances load report |
| [10-Training-Adoption](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/10-Training-Adoption) | Training plan, quick reference guides, adoption metrics |
| [11-Post-Go-Live-Support](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/11-Post-Go-Live-Support) | Hypercare log, stabilisation report, continuous improvement roadmap |

**Use case:** Reference material for ERP project managers, business analysts, or consultants who
want a realistic, end-to-end example of what a fully documented implementation looks like.

---

## Package 2: Sage Intacct Setup Package

The **technical build companion** — a step-by-step Sage Intacct configuration and data-import
package, written as if handed directly to an implementation consultant.

| Folder | Contains |
|---|---|
| [00-Setup-Instructions](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/00-Setup-Instructions) | Master build sequence — 17 ordered steps, target week, owner, reference file |
| [01-Company-Entity-Setup](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/01-Company-Entity-Setup) | Legal entity creation, elimination entity, fiscal calendar, locations |
| [02-Dimensions](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/02-Dimensions) | Location, Department, Item Class, Customer Type import lists |
| [03-Chart-of-Accounts](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/03-Chart-of-Accounts) | Redesigned COA import file with required dimension tagging |
| [04-Users-Roles-Permissions](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/04-Users-Roles-Permissions) | 35 named users, role definitions, permissions matrix |
| [05-Customers-Vendors-Items](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/05-Customers-Vendors-Items) | Customer, Vendor, and Item master import files (sample rows) |
| [06-Projects-Jobs](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/06-Projects-Jobs) | Active job import, budget-by-cost-type and milestone billing templates |
| [07-Opening-Balances](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/07-Opening-Balances) | Opening trial balance, open AP bills, open AR invoices (load last, post-UAT) |
| [08-Approval-Workflows](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/08-Approval-Workflows) | Tiered AP approval, PO approval thresholds, 3-way match tolerances |
| [09-Integrations-Setup](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/09-Integrations-Setup) | Salesforce and ADP field-mapping tables, integration test checklist |

**Use case:** A ready-to-adapt configuration and data-import reference for anyone standing up
Sage Intacct — useful as an implementor's build checklist or a starting template to swap in real
company data.

Work through the Setup Package in the order listed in
[`00-Setup-Instructions/Setup-Sequence-and-Instructions.xlsx`](00-Setup-Instructions/Setup-Sequence-and-Instructions.xlsx) —
later steps depend on earlier ones (e.g., dimensions must exist before the Chart of Accounts
references them).

---

## How the two packages relate

```
ERP Implementation Portfolio  →  what happened, when, and why (delivery narrative)
Sage Intacct Setup Package    →  exactly what to configure and import (technical build)
```

The Portfolio's Configuration Support, Data Migration, and Cutover documents describe the same
activities the Setup Package operationalizes into concrete import files and instructions — read
the Portfolio for context, use the Setup Package to actually build the system.

**Related folders, side by side:**

| Portfolio (context) | Setup Package (build) |
|---|---|
| [05-Configuration-Support](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/05-Configuration-Support) | [01-Company-Entity-Setup](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/01-Company-Entity-Setup), [02-Dimensions](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/02-Dimensions), [03-Chart-of-Accounts](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/03-Chart-of-Accounts), [04-Users-Roles-Permissions](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/04-Users-Roles-Permissions) |
| [06-Data-Migration-Validation](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/06-Data-Migration-Validation) | [05-Customers-Vendors-Items](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/05-Customers-Vendors-Items), [06-Projects-Jobs](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/06-Projects-Jobs) |
| [09-Cutover](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/09-Cutover) | [07-Opening-Balances](https://github.com/Farai366/sage-intacct-erp-project-portfolio/tree/main/07-Opening-Balances) |

---

## File formats

- Delivery documents: Markdown (`.md`), rendered natively in GitHub
- Import/data files: Excel (`.xlsx`), formatted with header styling and example rows

## Disclaimer

This is a simulated case study for reference, training, and template purposes. It does not
represent any real company, individual, or engagement, and none of the figures should be treated
as real financial or personnel data.
