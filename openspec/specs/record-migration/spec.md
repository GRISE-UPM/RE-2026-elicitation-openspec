# record-migration Specification

## Purpose

Migrates existing artwork and loan records from spreadsheet sources into the museum system without losing or silently altering source data.

## Requirements

### Requirement: Spreadsheet artwork migration

The system SHALL import existing artwork records from museum spreadsheets into the artwork repository.

#### Scenario: Valid artwork rows are imported

- **WHEN** migration receives artwork rows that satisfy the artwork record fields
- **THEN** the system creates the corresponding artwork records and reports a successful import

#### Scenario: Invalid artwork row is found

- **WHEN** migration receives an artwork row with a missing or invalid required field
- **THEN** the system rejects or clearly flags that row and retains it for reconciliation

### Requirement: Spreadsheet loan migration

The system SHALL import existing loan records from museum spreadsheets into the loan repository.

#### Scenario: Valid loan rows are imported

- **WHEN** migration receives loan rows that satisfy the existing loan record structure
- **THEN** the system imports the corresponding loan records without silently overwriting existing records and reports the import result

#### Scenario: Loan record lacks a matching artwork

- **WHEN** migration receives a loan row that cannot be linked to an existing or migrated artwork
- **THEN** the system retains the row for reconciliation rather than silently losing the loan

### Requirement: Migration reconciliation

The system SHALL provide reconciled import results that identify accepted, rejected, and unresolved records.

#### Scenario: Migration results are reviewed

- **WHEN** an authorized museum migration reviewer completes an import
- **THEN** the system reports accepted counts and lists rejected or unresolved source rows

#### Scenario: Migration is rerun

- **WHEN** an import is repeated for the same source records
- **THEN** the system prevents duplicate migrated records or clearly identifies duplicates for resolution
