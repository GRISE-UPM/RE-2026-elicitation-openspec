# Proposal

## Why

The museum must know who pays for each loan and must not let a valuable work travel uninsured. Elena explained who pays what and what the insurance must cover.

## What Changes

- The borrower pays only the museum's handling fee. The museum pays the insurance and the transport.
- Staff record each loan's handling fee, insurance cost and transport cost. The borrower is never charged for insurance or transport.
- A work worth €10,000 or more cannot leave without an insurance certificate. A work worth less can travel without one.
- The certificate must name the museum as the beneficiary.
- The cover must run from when the work leaves its gallery until it is back on its wall.

## Capabilities

### New Capabilities

- `loan-insurance`: insurance certificates for loaned works, who must have one, and what they must cover.
- `loan-fees`: the handling fee the borrower pays and the costs the museum pays for each loan.

### Modified Capabilities

None. The insurance check at departure is added next to the condition report check in `loan-condition`, which does not change.

## Impact

- Needs each work's value, as `update-loan-approval` does.
- Open question: Elena said that the borrower's insurer pays for restoring damage, but also that the museum pays the insurance. See `openspec/questions-interview-2.md`.
- Uses the return date (`loan-requests`), the departure and return records (`loan-condition`, `loan-returns`), and extensions (`loan-extensions`).
- The certificate file is attached to the loan as a document (`loan-documents`).
- Nothing is sent to the accounting system yet.
- Open questions, such as the size of the fee and when insurance ends if a work goes to storage, are in `openspec/questions-interview-2.md`.
- Users: registrar's office staff, who record certificates and costs.

## Rollback Plan

Turn off the insurance check at departure and hide the fee and cost screens. Recorded certificates and costs stay in the database. No other behaviour changes.
