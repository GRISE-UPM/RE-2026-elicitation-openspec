# Design

## Context

The project is greenfield: there is no code, no chosen technology and no existing specification. See `proposal.md` for the motivation and `specs/loan-requests/spec.md` and `specs/loan-decisions/spec.md` for the required behaviour.

The statement of the problem is short, so several of its points can be read in more than one way. The decisions below record how this change reads them. Each one must be confirmed with the head of the registrar's office; if the answer differs, the specs change too.

## Goals / Non-Goals

**Goals:**
- One record per loan request that carries the requester, the requested works, both dates and the request's state.
- A request is in one of three states: pending, approved or rejected. A rejected request always has a reason.

**Non-Goals:**
- What happens after a loan is approved (contracts, insurance, transport, condition reports, return of the works).
- Managing the catalogue of the collection itself. This change only needs to know which works exist and what type each one is.
- Choosing the technology. It must be chosen before implementation, and this document and `tasks.md` updated with it.

## Decisions

### D1. The thirty-day rule is applied by the system, not by the head
"Otherwise it is rejected" is read as: the system rejects a late request as soon as it is registered, with "arrived less than thirty days before the opening" as its reason, and the head does not decide on it.
*Alternative:* the system only warns, and the head rejects it by hand. Rejected because the statement gives the head no choice for late requests.

### D2. Days are calendar days, and exactly thirty days is on time
"At least thirty days before" is read as: the number of calendar days from the date the request reached the museum to the opening date is 30 or more. Weekends and holidays count.
*Alternative:* working days. Not chosen because the statement does not mention them.

### D3. The date that counts is when the request reached the museum, as entered by staff
Staff enter that date when they register the request; it is not taken from the moment of registration. This lets staff register a request some days after it arrived without making it late.
*Alternative:* use the registration date. Not chosen because the statement says "reach the museum".

### D4. Only paintings, sculptures, drawings and installations can be requested
The list in the statement is read as closed: other types of work in the collection (if any) cannot be requested.
*Alternative:* the list is only examples. Not chosen because it would leave the types in the statement without a purpose.

### D5. One request can ask for several works, and is decided as a whole
The head approves or rejects the whole request, not each work in it.
*Alternative:* a decision per work. Not chosen because the statement says the head decides on "each loan".

### D6. A decision is final
Once a request is approved or rejected, it cannot be decided again. Changing a decision is out of scope for this change.

## Risks / Trade-offs

- [The readings in D1 to D6 may not match how the museum works] → Confirm each one with the head of the registrar's office in the next interview and update the specs through a new change if needed.
- [Staff may enter a wrong arrival date and make a late request look on time] → Out of scope for now; the date is recorded so that it can be checked later.
- [Late requests cannot be accepted even in exceptional cases] → Follows the statement; revisit if the head says there are exceptions.
