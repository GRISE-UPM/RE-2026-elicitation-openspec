# Design

## Context

`loan-requests` records the dates of each loan, and `loan-decisions` lets the head of the registrar's office approve it. `work-location` already refuses to ship a work that is out on another loan. This change moves the check forward to approval. See `proposal.md` and `specs/loan-decisions/spec.md`.

## Goals / Non-Goals

**Goals:**
- Refuse an approval that would lend a work twice for the same days, naming the work and the loan in the way.

**Non-Goals:**
- Warning staff when they register a request that overlaps with an approved loan.
- Checking overlaps caused by an approved extension (`loan-extensions`).

## Decisions

### D1. The period of a loan runs from its start date to its return date, both included
The same dates used for the six-month limit (`refine-loan-extensions-and-limits`, D1).

### D2. Sharing a single day counts as overlapping
A loan that starts on the day another one returns is refused, because the work cannot be back at the museum and leave again the same day.
*Alternative:* allow it. To confirm with the head of the registrar's office; transport and condition checks may even need several days between loans.

### D3. Only approved loans block an approval
Pending and rejected requests do not; the first approved of two overlapping requests wins.

## Risks / Trade-offs

- [An approved extension can still create an overlap] → Out of scope; a later change can apply the same check to extensions.
- [D2 may be too strict or not strict enough] → Confirm in the next interview.
