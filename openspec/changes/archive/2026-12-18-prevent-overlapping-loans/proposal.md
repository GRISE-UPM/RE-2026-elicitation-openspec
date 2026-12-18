## Why

The client confirmed that a work can only be lent once at a time. Without a check, two overlapping loans of the same work could be approved, which is one of the date mistakes the museum wants to avoid.

## What Changes

- The system refuses to approve a loan whose dates overlap with another approved loan of the same work.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-decisions`: new requirement for overlapping loans.

## Impact

Uses the dates of each loan, which can change through an approved extension (`loan-extensions`). It complements the rule in `work-location` that refuses to record the shipment of a work that is already out: this change prevents the overlap earlier, when the loan is approved.

## Assumptions

- The check is done when the head of the registrar's office approves, since the client said she approves every loan. Two requests for the same dates can be registered, but only one can be approved.

## Open Questions

- Should an extension that overlaps another approved loan of the same work be refused? The client did not say.
- Is there a minimum time between two loans of the same work? (Not answered.)
