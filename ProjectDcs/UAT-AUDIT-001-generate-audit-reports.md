# UAT-AUDIT-001 — Generate Audit Reports

@BABOK Related: UC-AUDIT-001; BR-AUDIT-001; FR-AUDIT-001-001, FR-AUDIT-001-002, FR-AUDIT-001-003, FR-AUDIT-001-004
Status: Draft — not executed
Module: ksf_FA_Rep_Audit

## Use Case

`ksf_FA_Rep_Audit/ProjectDcs/UC-AUDIT-001-audit-and-data-integrity-reporting.md`

## Objective

Verify that each audit report can be generated for a valid date range and
rendered/exported as PDF and Excel.

## Preconditions

- GL and bank test data exist for the selected period.
- The tester can access the Audit & Data Integrity reports.

## Test Cases

### TC1 — Bad GL Transaction Balances report
- **Given** GL data for the period
- **When** the user selects "Bad GL Transaction Balances" and generates
- **Then** a PDF/Excel report is produced listing each unbalanced transaction

### TC2 — Amount Mismatches report
- **Given** GL and bank data for the period
- **When** the user selects "Amount Mismatches" and generates
- **Then** a PDF/Excel report is produced showing GL vs bank differences

### TC3 — Contaminated Transactions report
- **Given** GL data containing a transaction whose lines carry different dates
- **When** the user selects "Contaminated Transactions" and generates
- **Then** a PDF/Excel report is produced listing those transactions

### TC4 — Orphaned Transactions report
- **Given** GL data with transactions that have no bank counterpart
- **When** the user selects "Orphaned Transactions" and generates
- **Then** a PDF/Excel report is produced listing the orphaned transactions

### TC5 — Export formats
- **Given** any generated report
- **When** the user chooses PDF then Excel
- **Then** both exports open and contain the same rows as the on-screen report

## Traceability

- **Use Case:** `UC-AUDIT-001`
- **Business Requirement:** `BR-AUDIT-001`
- **Functional Requirements:** `FR-AUDIT-001-001`, `FR-AUDIT-001-002`, `FR-AUDIT-001-003`, `FR-AUDIT-001-004`

## Relationships

**Parent:** `ksf_FA_Rep_Audit/ProjectDcs/UC-AUDIT-001-audit-and-data-integrity-reporting.md`

**Children:** _none_

**Related:** _none_

**Requirements tested:** `BR-AUDIT-001`; `FR-AUDIT-001-001`, `FR-AUDIT-001-002`, `FR-AUDIT-001-003`, `FR-AUDIT-001-004`

## Source & traceability

- **Derived from:** BR-AUDIT-001 / FR-AUDIT-001-001..004
- **Doc:** `UAT-AUDIT-001-generate-audit-reports.md`
