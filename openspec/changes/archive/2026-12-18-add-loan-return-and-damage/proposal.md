## Why

When a work comes back, the conservator checks it against the earlier condition report, and damage has to be reported quickly and paid for by the borrower's insurer. These steps are tracked by email today, and mistakes with dates and insurance could lead to damaged or lost works and harm the museum's reputation.

## What Changes

- Register the return of a work and the conservator's comparison with the condition report made before it left.
- Register damage reports from the borrower and their timing.
- Record who restores a damaged work and which insurer pays.

## Capabilities

### New Capabilities

- `loan-return`: return of a work, check by the conservator, and damage handling.

### Modified Capabilities

None.

## Impact

Builds on `add-loan-documents-and-history`, which provides the condition report and the history.

## Assumptions

- The twenty-four hours for reporting damage start when the borrower first notices it. The client did not say from when they are counted.
- The conservator's result is stored as a return inspection, separate from the loan documents that only registrars can change.

## Open Questions

- From which moment are the twenty-four hours counted, and what happens when the borrower reports damage later?
- Does the museum have to approve the restorer the borrower chooses?
- What does the museum do when the returned work does not match the report, besides asking for damage reports?
- Can the conservator record the result in the system, given that non-registrars cannot change loan documents?
