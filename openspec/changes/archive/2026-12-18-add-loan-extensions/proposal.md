## Why

Extension requests are handled by email, so dates and approvals get mixed up. The museum has clear limits on extensions (one per loan, up to three months, committee approval, thirty days' notice) that the system should enforce.

## What Changes

- A borrower's request to extend a loan can be registered.
- The system checks the limits: one extension, up to three months, and thirty days before the return date.
- The committee's decision is recorded and the return date changes if it approves.

## Capabilities

### New Capabilities

- `loan-extensions`: requesting, checking and deciding extensions of an approved loan.

### Modified Capabilities

None.

## Impact

Builds on the loans created by `add-loan-requests`.

## Assumptions

- The committee that approves extensions is different from the head of the registrar's office who approves loans. The client said the first thing about extensions and the second about loans, and did not clarify.
- The requirement uses the last thing the client confirmed: an extension request must arrive at least thirty days before the return date.

## Open Questions

- The client first said an extension can be requested even after the return date, later said it must be requested thirty days before. Which is correct, and what does "as long as we can still make it work" mean?
- Who is on the committee and how does it decide?
- Does the extension need new insurance?
