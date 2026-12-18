# Design

## Context

The project is greenfield and this change builds on `add-loan-requests`, which defines how a loan request is registered and decided. See `proposal.md` for the motivation and the three specs under `specs/` for the required behaviour.

The statement is short, so several of its points can be read in more than one way. The decisions below record how this change reads them. Each one must be confirmed with the head of the registrar's office; if the answer differs, the specs change too.

## Goals / Non-Goals

**Goals:**
- A loan is the request registered in `add-loan-requests`, once approved, together with its documents and its dated history.
- Where a work is comes from the loan history, not from a separate record that staff must keep in step.

**Non-Goals:**
- Producing the documents. The system keeps the documents it is given; it does not draft agreements, condition reports or insurance certificates.
- Locations inside the museum (rooms, storage). "Where each work is" here means in the museum or out on loan.
- Notifications or reminders about missing documents or overdue returns.
- Choosing the technology, which is still pending from `add-loan-requests`.

## Decisions

### D1. "Where each work is" means in the museum or out on loan, and with whom
The statement is read in the context of loans: the museum wants to know whether a work is at home or at a borrowing institution, and which one.
*Alternative:* track the room or storage place inside the museum too. Not chosen because the statement does not mention it.

### D2. A work is out from shipment to return
A work counts as out on loan from the loan's shipment date until its return date. The system does not distinguish "in transit" from "at the borrower", because the statement gives no date for arrival.
*Alternative:* add arrival dates at the borrower and back at the museum. Not chosen because they are not in the statement's list of dates.

### D3. One date per step, applying to all the works of the loan
A loan is shipped and returned as a whole. All its works share the shipment and return dates.
*Alternative:* dates per work, for loans whose works travel separately. Not chosen because the statement speaks of the loan's dates.

### D4. Several condition reports per loan, one agreement and one insurance certificate
The statement says "condition reports" in plural and "agreement" and "certificate" in singular. A loan typically needs a condition report when the works leave and another when they come back.
*Alternative:* one condition report per work. Possible, and compatible with this design, but not stated.

### D5. "Insurance" and "agreement" dates are recorded by staff, not taken from the documents
Staff enter each date; the system does not read it from the attached document.
*Alternative:* use the date the document was attached. Not chosen because a document may be attached later than it was signed.

### D6. Dates can only be recorded for approved loans
A rejected or pending request has no insurance, agreement, shipment or return.

## Risks / Trade-offs

- [The readings in D1 to D6 may not match how the museum works] → Confirm each one with the head of the registrar's office in the next interview and update the specs through a new change if needed.
- [The location is only as good as the dates staff record: a shipment not recorded leaves the work shown as in the museum] → Accepted for now; reminders are out of scope.
- [This change depends on `add-loan-requests`, which is not archived] → Archive `add-loan-requests` first.
