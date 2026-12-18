# Tasks

## 1. Borrower Eligibility & Approval Authority

- [ ] 1.1 Enforce borrower institution classification (`museum`, `foundation`, `public_institution`) on loan creation; verify unit tests cover accepted institution types and rejection of private/commercial borrowers.
- [ ] 1.2 Restrict standard loan approval/rejection actions to the head of the registrar's office; verify unit tests cover authorized approval/rejection and non-authorized user denial.

## 2. Late-Return Fees & Overview List

- [ ] 2.1 Implement €100/calendar-day late-return fee computation using the effective return date and sync accrued fees to the accounting system; verify unit tests cover on-time (€0), multi-day overdue, and extended-return boundary cases.
- [ ] 2.2 Implement the loan overview list showing borrower name, artwork title, and return date with sorting/filtering; verify integration tests cover populated list and empty-state display.

## Workflow follow-up

- Validate the change strictly with `openspec validate refine-loan-governance-and-overview --strict`.
- Archive the change once proposal and specification review is complete.
