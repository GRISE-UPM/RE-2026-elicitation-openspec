# Proposal

## Why

Loan records need to show the artwork's journey from request through return, with a reliable history of user actions. Staff also need a controlled way to grant a committee-approved extension without losing the original loan history.

## What Changes

- Add a loan lifecycle capability that tracks each loan from request through return and preserves the history of actions performed by users, including approval or rejection, shipment, receipt, and condition-report updates.
- Allow one extension per loan for up to three months when approved by the committee, including requests made after the scheduled return date while the artwork remains out.

## Capabilities

### New Capabilities
- `loan-lifecycle`: Track a loan's progress and user action history, and manage its single committee-approved extension.

### Modified Capabilities

## Impact

- Adds a new requirements capability related to the existing `loan-requests` and `loan-documents` specs.
- No application code, APIs, storage technology, or dependencies exist in this repository; implementation choices remain open.
