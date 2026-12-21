# Proposal

## Why

The registrar's office needs to look back at past loans and see at a glance how many works are away, late or back. Today the system shows only each loan's current state.

## What Changes

- The system keeps the history of every loan: each work, the borrower, the date the work was lent and the date it came back. History is never deleted.
- One page lists all loans, one line per work, with the work's name, the borrower's name and the dates.
- Reports count the works out on loan, the works overdue and the works returned.
- A work is overdue when it is still out after its loan's current return date.

## Capabilities

### New Capabilities

- `loan-reports`: counts of works out on loan, overdue and returned.

### Modified Capabilities

- `loan-tracking`: adds the loan history and the page that lists all loans. Existing requirements do not change.

## Impact

- Uses the departure date recorded in `loan-condition`, the return date and time recorded in `loan-returns`, and the return date of each loan (`loan-requests`, moved by `loan-extensions`).
- Work names come from the collections catalogue (`catalogue-integration`).
- "Lent" is the day the work actually left, not the planned shipment date in `add-loan-shipping`.
- Open questions, such as which loans the page lists and the period the reports cover, are in `openspec/questions-interview-2.md`.
- Users: every signed-in user can see the page and the reports.

## Rollback Plan

Hide the loans page and the reports. The history is built from records that already exist, so nothing is lost. No other behaviour changes.
