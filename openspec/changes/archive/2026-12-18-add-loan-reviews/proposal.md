## Why

Besides the head of the registrar's office, other people take part in the review of a loan: the curators must agree with the loan period and return date, and the conservator checks that the work can travel. The first specification did not include these steps.

## What Changes

- Curators can see the loan agreement and condition report and record whether they agree with the loan period and return date.
- The conservator records whether a work is fit to travel.
- Both results are shown to the head of the registrar's office before she decides.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `loan-decisions`: two new requirements for the curators' agreement and the conservator's check.

## Impact

Adds steps before approval. Recording an agreement or a check is not a change to loan documents, so it does not conflict with `access-control`.

## Assumptions

- The curators' agreement and the conservator's result are opinions recorded next to the loan, not edits of loan documents.
- When a curator disagrees, the decision stays with the head of the registrar's office, since the client answered "the head approves every loan, so that's me".

## Open Questions

- Is a curator's agreement needed before approval, or is it advisory?
- What happens when the conservator says a work is not fit to travel? (Not answered.)
- When is the loan agreement available to curators relative to approval?
- Can the conservator record the result in the system? The client did not answer, but the check is hers.
