# Proposal

## Why

The registrar organises loans of the museum's artworks to other museums and foundations for exhibitions, and several loans run at the same time. Each loan goes through the same sequence of steps, and today there is no single place that shows in which step each loan is.

## What Changes

- The registrar can register a loan request from a borrowing museum or foundation for one or more artworks.
- Every loan follows a fixed sequence of steps: request from the borrower, approval, insurance, loan agreement, condition report, shipment and return.
- The system shows the current step of each loan and the list of loans in progress.

## Capabilities

### New Capabilities
- `loan-lifecycle`: registering loans and following each loan through its steps from the borrower's request to the return of the artworks.

### Modified Capabilities
<!-- None. -->

## Open points (to clarify in interview 2)

- Elena did not say whether one loan can include several artworks; "one or more" is an assumption to confirm.
- Who approves a loan (step "approval") is not known yet. Elena only mentioned "the committee" for extensions.
- Elena listed the steps in order but did not say whether a step can ever be skipped (e.g. insurance arranged by the borrower).
- What happens when a request is rejected or a loan is cancelled was not discussed.

## Impact

New capability. It uses `artwork-tracking` to check whether a requested artwork is already committed to another loan.
