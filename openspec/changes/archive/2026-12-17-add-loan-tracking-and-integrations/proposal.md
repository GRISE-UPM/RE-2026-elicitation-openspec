# Proposal

## Why

The registrar's office must always know where each work is and what state each loan is in. The museum already lists its works in a collections catalogue, and the loan system should use that list rather than keep its own.

## What Changes

- Each loan shows its current state: pending a decision, approved, rejected, out on loan or returned.
- Each work shows where it is: at the museum, or out on loan at a named borrower.
- Loans name works from the collections catalogue. The system does not keep its own list of works.
- The accounting system is named as a system to work with, but what passes between them is not known yet.

## Capabilities

### New Capabilities

- `loan-tracking`: The current state of each loan and the current place of each work.
- `catalogue-integration`: Using the collections catalogue as the list of works that can be lent.

### Modified Capabilities

None. There are no main specs yet.

## Impact

- Uses the states that other changes record: pending a decision and approved or rejected (`add-loan-requests`), out on loan and returned (`add-loan-return-and-condition`).
- Adds a check to loan requests in `add-loan-requests`: every work named must be in the catalogue.
- External systems: the collections catalogue (read only) and the accounting system (open).

## Rollback Plan

Turn off the catalogue check. Requests can then name works without it. Loan states and work places stay, because they only show what other changes record.
