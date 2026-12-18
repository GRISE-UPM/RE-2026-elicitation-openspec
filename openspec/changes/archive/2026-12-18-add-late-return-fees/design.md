# Design

## Context

Greenfield: the repository holds no code yet. `loan-tracking` records, for each work of an approved loan, the date it left the museum and the date it is back, and shows the loan's current return date. `loan-extensions` changes that return date only when the loans committee approves an extension. `condition-reports` already records a cost in euros on a loan (the restoration, payable by the borrower's insurer). The late fee is a second amount on the loan, payable by the borrower itself (see proposal.md - Why). The behaviour to build is in `specs/late-return-fees/spec.md` of this change.

## Goals / Non-Goals

**Goals:**
- The fee of a work is fixed at the moment that work is recorded as back, and does not change afterwards.
- The daily amount is defined once, next to the other limits of the system.

**Non-Goals:**
- Invoicing, payment and payment status (proposal.md - Open Question 5).
- A fee that grows while works are still away (Open Question 4).
- Caps, grace periods and waivers (Open Question 6).
- Showing the fee to the borrower (Open Question 7).

## Decisions

### The fee is charged per work, when that work is recorded as back
Recording a work as back (`loan-tracking`) gets one follow-up step: compute `days = (date the work is back) - (loan's current return date)` in calendar days. If `days > 0`, record a late fee for that work on the loan with the borrowing institution, the days of delay and `days × 100` euros. The loan's late fee is the sum of its works' fees. Recording a work back is never refused because of the fee.
- *Alternative*: compute the fee on the fly every time the loan is looked up. Rejected: an extension or a corrected return date entered later would silently change a fee already charged to the borrower.
- *Alternative*: one fee per loan, counted to the last work back. Rejected: the client said "If a work comes back late, we charge one hundred euros per day" (proposal.md - Assumptions, Open Question 1).

### Dates are calendar dates
The return date and the date back are compared as calendar dates, ignoring the time of day, so works back at any time on the return date are on time. The rest period of `condition-reports` keeps using the date and time back.

### The daily amount is a named constant
`LATE_FEE_PER_DAY = 100 euros`, stored as an integer number of euros like the insured values and restoration costs. The amount charged is stored on the fee, so a later change to the constant does not change fees already charged.

## Risks / Trade-offs

- [A work is recorded as back with a wrong date] → The fee is wrong too. The registrar's office corrects the date; correcting a date back recomputes the fee of that loan. This is the only case where a charged fee changes.
- [A late extension decision] → An extension approved after the works are back does not change the fee, because the loan is closed. Extensions cannot be asked for after the return date anyway (`loan-extensions`).
- [A work that never comes back] → No fee is charged for it. The thirty-day reminder of `loan-tracking` is the only signal until Open Question 4 is answered.

## Migration Plan

Not needed: no system is in production.
