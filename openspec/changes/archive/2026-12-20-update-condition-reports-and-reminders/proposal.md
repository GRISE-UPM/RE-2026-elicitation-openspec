# Proposal

## Why

Museum staff need condition evidence captured by the borrower when an artwork arrives, clear responsibility for damage restoration, and reliable automatic reminders for returns. Current condition-report rules rely on museum-created reports and generic pending-item reminders, so they do not cover borrower arrival reports or catalogue-backed return reminders.

## What Changes

- Allow an authorized borrower to create a condition report with photographs when the artwork arrives.
- Require the borrower to record the insurer that pays for damage restoration while preserving the existing 24-hour damage-notification rule.
- Add automatic return reminders that identify the loan with the artwork barcode number, title, and date of creation from the collections catalogue.
- Preserve reminder history and stop generating reminders when a return is complete or cancelled.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-condition-reports`: Extend condition-report creation, damage restoration responsibility, and automatic return reminders.
- `collections-catalogue-integration`: Retrieve barcode number, title, and date of creation for catalogue-backed return reminders.

## Impact

- Borrower condition-report creation and photograph attachment
- Damage restoration responsibility records and insurer evidence
- Reminder scheduling, completion, cancellation, and history
- Collections-catalogue lookup for barcode number, title, and date of creation
- Loan and catalogue data used by return reminder messages

### Assumptions

- The borrower can create an arrival condition report only when the loan is authorized and the artwork has arrived.
- The insurer named by the borrower is the payer for damage restoration; the museum still records the damage notification within 24 hours.
- The collections catalogue is the authoritative source for barcode number, title, and date of creation.
- A return reminder is generated for an outstanding return and stops after the return is completed or cancelled.
- The artist field is excluded from return reminders until confirmed.
