# Tasks

## 1. Loan Lifecycle and Action History

- [ ] 1.1 Add a loan-associated lifecycle status and append-only action history with actor and occurrence time; verify tests cover status/history consistency and retained prior entries.
- [ ] 1.2 Record request, approval or rejection, shipment, receipt, condition-report update, and return actions; verify tests confirm the correct user and action are recorded for each event and the current status advances where applicable.
- [ ] 1.3 Provide access to a loan's complete action history in chronological order; verify tests confirm all prior entries remain available after later actions.

## 2. Committee-Approved Loan Extensions

- [ ] 2.1 Record committee approval for an eligible extension, update the scheduled return date, and mark the loan as extended; verify tests confirm the approval and previous and new dates are retained in the loan history.
- [ ] 2.2 Enforce an extension duration of no more than three months and allow requests after the scheduled return date while the artwork remains out; verify tests cover the three-month boundary and late-request review.
- [ ] 2.3 Prevent extensions when the loan was already extended or the artwork has been returned; verify tests reject both cases.

## 3. Lifecycle Integration

- [ ] 3.1 Verify an end-to-end loan flow from request through return, including an eligible extension, with integration tests confirming current status, action history, and scheduled return date remain consistent.
