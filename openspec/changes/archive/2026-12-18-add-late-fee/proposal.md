## Why

The client explained that a late return costs the borrower 100 euros per day. Mistakes with dates are one of the problems she wants to avoid, so the fee should be calculated from the recorded dates.

## What Changes

- The system calculates the late return fee for each loan.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-return-inspection`: new requirement for the late fee.

## Impact

Uses the return date of the loan, which can change through an approved extension (`loan-extensions`).

## Assumptions

- The fee is the same for every work. The client was asked if it depends on the work's value and answered only with the fee.
- The system calculates the amount automatically, as a consequence of the client's wish to reduce mistakes with dates. She did not confirm it.

## Open Questions

- Is the fee the same for a cheap work and a very valuable one?
- Does the loan stay open until the fee is paid? (Not answered.)
- Does the fee count from the original return date or from an extended one? Assumed the current return date of the loan.
