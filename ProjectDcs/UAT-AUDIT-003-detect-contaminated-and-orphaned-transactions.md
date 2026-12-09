# UAT-AUDIT-003 — Detect Contaminated and Orphaned Transactions

@BABOK Related: UC-AUDIT-001; BR-AUDIT-001; FR-AUDIT-001-003, FR-AUDIT-001-004
Status: Draft — not executed
Module: ksf_FA_Rep_Audit

## Use Case

`ksf_FA_Rep_Audit/ProjectDcs/UC-AUDIT-001-audit-and-data-integrity-reporting.md`

## Objective

Verify that contaminated transactions (mixed line dates) and orphaned GL
transactions (no bank counterpart) are detected, and that clean data produces
no false positives.

## Preconditions

- A test company with GL and bank data.
- Ability to seed a transaction with mixed line dates and a GL transaction
  with no bank counterpart.

## Test Cases

### TC1 — Mixed-date transaction is reported
- **Given** a GL transaction whose lines carry different dates
- **When** "Contaminated Transactions" is generated
- **Then** the transaction is listed with the conflicting dates

### TC2 — Single-date data produces no false positives
- **Given** all GL transactions have consistent line dates
- **When** "Contaminated Transactions" is generated
- **Then** the report states no exceptions were found

### TC3 — Orphaned GL transaction is reported
- **Given** a GL transaction with no corresponding bank transaction
- **When** "Orphaned Transactions" is generated
- **Then** the transaction is listed as orphaned

### TC4 — Fully matched data produces no false positives
- **Given** every GL transaction has a bank counterpart
- **When** "Orphaned Transactions" is generated
- **Then** the report states no exceptions were found

### TC5 — Empty period is handled
- **Given** no GL/bank data in the selected period
- **When** either report is generated
- **Then** the report renders an empty/no-exceptions result without error

## Traceability

- **Use Case:** `UC-AUDIT-001`
- **Business Requirement:** `BR-AUDIT-001`
- **Functional Requirements:** `FR-AUDIT-001-003`, `FR-AUDIT-001-004`

## Relationships

**Parent:** `ksf_FA_Rep_Audit/ProjectDcs/UC-AUDIT-001-audit-and-data-integrity-reporting.md`

**Children:** _none_

**Related:** `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-001-generate-audit-reports.md`

**Requirements tested:** `BR-AUDIT-001`; `FR-AUDIT-001-003`, `FR-AUDIT-001-004`

## Source & traceability

- **Derived from:** BR-AUDIT-001 / FR-AUDIT-001-003, FR-AUDIT-001-004
- **Doc:** `UAT-AUDIT-003-detect-contaminated-and-orphaned-transactions.md`
