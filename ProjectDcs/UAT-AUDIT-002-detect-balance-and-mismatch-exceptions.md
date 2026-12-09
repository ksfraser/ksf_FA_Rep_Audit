# UAT-AUDIT-002 — Detect Balance and Mismatch Exceptions

@BABOK Related: UC-AUDIT-001; BR-AUDIT-001; FR-AUDIT-001-001, FR-AUDIT-001-002
Status: Draft — not executed
Module: ksf_FA_Rep_Audit

## Use Case

`ksf_FA_Rep_Audit/ProjectDcs/UC-AUDIT-001-audit-and-data-integrity-reporting.md`

## Objective

Verify failure/decision paths: the reports must actually catch seeded
unbalanced GL transactions and GL/bank amount mismatches, and must report a
clean period when no exceptions exist.

## Preconditions

- A test company with GL and bank data.
- Ability to seed a deliberately unbalanced GL transaction and a GL/bank
  amount mismatch.

## Test Cases

### TC1 — Unbalanced GL transaction is reported
- **Given** a GL transaction whose lines do not sum to zero
- **When** "Bad GL Transaction Balances" is generated
- **Then** the transaction appears in the report with its imbalance

### TC2 — Balanced data produces no false positives
- **Given** only balanced GL transactions
- **When** "Bad GL Transaction Balances" is generated
- **Then** the report states no exceptions were found

### TC3 — GL/bank amount mismatch is reported
- **Given** a GL transaction whose total differs from the bank amount
- **When** "Amount Mismatches" is generated
- **Then** the mismatch is listed with both amounts and the delta

### TC4 — Matching GL/bank data produces no false positives
- **Given** GL totals equal bank amounts
- **When** "Amount Mismatches" is generated
- **Then** the report states no exceptions were found

### TC5 — Invalid date range is rejected
- **Given** From date later than To date
- **When** the user generates any report
- **Then** the request is rejected with a validation message and no report

## Traceability

- **Use Case:** `UC-AUDIT-001`
- **Business Requirement:** `BR-AUDIT-001`
- **Functional Requirements:** `FR-AUDIT-001-001`, `FR-AUDIT-001-002`

## Relationships

**Parent:** `ksf_FA_Rep_Audit/ProjectDcs/UC-AUDIT-001-audit-and-data-integrity-reporting.md`

**Children:** _none_

**Related:** `ksf_FA_Rep_Audit/ProjectDcs/UAT-AUDIT-001-generate-audit-reports.md`

**Requirements tested:** `BR-AUDIT-001`; `FR-AUDIT-001-001`, `FR-AUDIT-001-002`

## Source & traceability

- **Derived from:** BR-AUDIT-001 / FR-AUDIT-001-001, FR-AUDIT-001-002
- **Doc:** `UAT-AUDIT-002-detect-balance-and-mismatch-exceptions.md`
