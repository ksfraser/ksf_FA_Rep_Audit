# UC-AUDIT-001 — Audit and Data Integrity Reporting

@BABOK Related: BR-AUDIT-001; FR-AUDIT-001-001, FR-AUDIT-001-002, FR-AUDIT-001-003, FR-AUDIT-001-004
Status: Draft (derived from pre-existing BR/FR)
Module: ksf_FA_Rep_Audit

## Primary Actor

Financial Controller / Auditor

## Goal

Generate audit and data-integrity reports that expose GL balancing errors,
GL/bank amount mismatches, contaminated transactions, and orphaned GL
transactions.

## Preconditions

- The user can access the Audit & Data Integrity reporting area.
- GL and bank transaction data exist for the selected period.

## Main Flow

1. The user opens the Audit & Data Integrity reporting screen.
2. The user selects a report: Bad GL Balances, Amount Mismatches,
   Contaminated Transactions, or Orphaned Transactions.
3. The user sets the date range and optional comments.
4. The system runs the selected query against GL/bank data.
5. The system renders the result as PDF or Excel.
6. The user reviews, exports, or prints the report.

## Alternate / Exception Flows

- **A1 — No exceptions:** no rows match the period; the system reports
  "no exceptions found".
- **A2 — Invalid date range:** From > To; the system rejects the request with
  a validation message.
- **A3 — Generation failure:** the query/render fails; the system surfaces an
  error and logs it.

## Requirements Covered

- BR-AUDIT-001 — Audit and Data Integrity Reporting
- FR-AUDIT-001-001 — Bad GL Transaction Balances Report
- FR-AUDIT-001-002 — Amount Mismatches Report
- FR-AUDIT-001-003 — Contaminated Transactions Report
- FR-AUDIT-001-004 — Orphaned Transactions Report

## Relationships

**Parent:** `ksf_FA_Rep_Audit/ProjectDcs/BR-AUDIT-001.md`

**Children:** `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-001-generate-audit-reports.md`, `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-002-detect-balance-and-mismatch-exceptions.md`, `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-003-detect-contaminated-and-orphaned-transactions.md`

**Related:** _none_

**Tests:** `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-001-generate-audit-reports.md`, `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-002-detect-balance-and-mismatch-exceptions.md`, `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-003-detect-contaminated-and-orphaned-transactions.md`

## Source & traceability

- **Derived from:** `BR-AUDIT-001`; `FR-AUDIT-001-001`..`FR-AUDIT-001-004` (pre-existing ProjectDcs)
- **Doc:** `UC-AUDIT-001-audit-and-data-integrity-reporting.md`
