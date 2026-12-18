# Design

## Context

`loan-return-inspection` registers the return of each work with the date it came back. The loan's return date comes from the request (`loan-requests`) and can be moved by an approved extension (`loan-extensions`). See `proposal.md` and `specs/loan-return-inspection/spec.md`.

## Goals / Non-Goals

**Goals:**
- A fee calculated by the system on registering a late return, kept with the loan.

**Non-Goals:**
- Invoicing, collecting or waiving the fee.
- Fees for works not yet returned (a running total while the work is still out).

## Decisions

### D1. The fee is per work
"A work returned after its return date is charged" is read per work: a loan of two late works is charged twice.
*Alternative:* one fee per loan, whatever the number of works. To confirm.

### D2. Days of delay are calendar days after the return date
A work back on the return date is on time; one back the next day is one day late.

### D3. The return date is the one in force, after any approved extension
A pending extension request does not change it: if the committee has not approved it, the original return date counts.

### D4. The amount is fixed at one hundred euros per day
The amount is part of the requirement, not a setting staff can change.
*Alternative:* a configurable amount. To confirm if the museum expects to change it.

## Risks / Trade-offs

- [A late return caused by the museum or the carrier is still charged] → Out of scope; waiving fees is not specified.
- [D1 may not match how the museum charges] → Confirm in the next interview.
