# Design

## Context

The project is greenfield. This change builds on `add-loan-requests` (requests and decisions) and `add-loan-documents-and-history` (the dated history of a loan, including the date the works actually came back). Neither of them gives a loan an *agreed* return date, which an extension needs, so this change adds it. See `proposal.md` for the motivation and `specs/loan-extensions/spec.md` for the required behaviour.

The statement is short, so several of its points can be read in more than one way. The decisions below record how this change reads them. Each one must be confirmed with the head of the registrar's office; if the answer differs, the spec changes too.

## Goals / Non-Goals

**Goals:**
- An agreed return date per loan, kept separate from the actual return date of `loan-history`.
- An extension request that is checked against the limits (once, three months, thirty days) before the committee sees it.

**Non-Goals:**
- Who sits on the committee, how it meets and how it reaches its decision.
- Users other than the registrar's office: committee members do not use the system in this change.
- Changes to documents (for example, an amended agreement or insurance) after an extension.
- Choosing the technology, which is still pending from `add-loan-requests`.

## Decisions

### D1. "The return date" is the agreed return date, recorded by staff
The extension is measured from the date the works were due back, not from the actual return. Staff record that date for each approved loan.
*Alternative:* take it from the exhibition's closing date. Not chosen because the system does not know that date.

### D2. "Up to three months" is counted from the agreed return date, in calendar months
A loan due back on 15 March can be extended up to 15 June.
*Alternative:* 90 days. Not chosen because the statement says months.

### D3. "Once" means one approved extension
A rejected extension request does not use up the loan's one extension, so the institution can ask again if it is still on time.
*Alternative:* one extension request per loan, whatever its outcome. Equally possible; to confirm.

### D4. The thirty-day rule works like the one for loan requests
As in `add-loan-requests`, the system rejects a late extension request on registration, counting calendar days, with exactly thirty days on time.

### D5. Staff record the committee's decision
The committee does not use the system; staff of the registrar's office enter its decision. No reason is required for a rejection, because the statement does not ask for one (unlike loan rejections by the head).
*Alternative:* the head of the registrar's office records it, or committee members have their own access.

### D6. Only loans that are out or about to go out can be extended
An extension request needs an approved loan with an agreed return date that has no actual return date yet.

## Risks / Trade-offs

- [The readings in D1 to D6 may not match how the museum works] → Confirm each one with the head of the registrar's office in the next interview and update the spec through a new change if needed.
- [Two return dates (agreed and actual) can confuse users] → Label them clearly wherever both appear.
- [This change depends on two changes that are not archived] → Archive `add-loan-requests` and `add-loan-documents-and-history` first.
