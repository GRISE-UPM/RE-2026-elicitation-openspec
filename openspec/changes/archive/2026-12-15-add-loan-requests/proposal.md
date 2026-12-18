# Proposal

## Why

The registrar's office of the Riverside Regional Museum receives requests from other institutions to borrow works from the collection. Today these requests arrive by email with a request form and are tracked with paper files and spreadsheets. Finding the paperwork of a loan takes too long, some requests get lost in email, and mistakes with dates happen. It is hard to see which requests are pending, whether they respect the museum's lending rules, and what was decided. The museum needs one place where borrowers submit requests and the head of the registrar's office decides on them.

## What Changes

- Borrowing institutions submit their loan requests in the system instead of by email, identifying each work requested, the exhibition opening date, the loan period and the return date.
- Only museums, foundations and public institutions can submit loan requests; other kinds of institutions cannot.
- A loan request should arrive at least thirty days before the opening of the exhibition. A late request is not refused automatically: it is flagged so the head of the registrar's office checks whether the exhibition can be prepared in time.
- The requested loan period cannot exceed six months.
- The head of the registrar's office, and nobody else, approves or refuses each pending request (there is no committee for new loans).
- Every request has a visible status (pending, approved, refused) so the borrower and the registrar's office know where it stands.

## Capabilities

### New Capabilities
- `loan-requests`: Submission of loan requests by borrowing institutions, the lending rules a request must satisfy (eligible institution types, minimum notice before the exhibition opening, maximum loan duration), and the approval or refusal of each request by the head of the registrar's office.

### Modified Capabilities
<!-- None: this is the first capability of a greenfield project. -->

## Impact

- New system; there is no existing code or specification to change.
- Replaces part of the current paper, spreadsheet and email handling of incoming loan requests.
- People involved: borrowing institutions (submit requests) and the head of the registrar's office (decides on requests).

## Assumptions

These points were not stated by the client and are assumed for this proposal. They are kept out of the specs until confirmed.

- This change covers works the museum lends. Elena said the system should also handle works other institutions lend to the museum; that will be a separate change once interview 2 gives the details.
- A request from an ineligible institution or for more than six months is not accepted for review, rather than being accepted and left for the head of the registrar's office to refuse.
- The loan period is the period between the date the works leave the museum and the date they return to it.
- A decision is final: an approved or refused request does not change status again within this change.

## Open Questions

To confirm with Elena:

1. Elena said reviewing a request takes about sixty days, but requests only need to arrive thirty days before the opening. How are both figures reconciled? Should the system warn borrowers that less than sixty days may not be enough?
2. From which date is the six-month maximum counted: departure of the works from the museum, exhibition opening, or another date? And until when: return of the works, or exhibition closing?
3. How does the museum know an institution's type (museum, foundation, public institution)? Does the borrower declare it, or does the registrar's office verify it?
4. What information must a loan request contain (contact person, exhibition title and venue, opening and closing dates, list of works, insurance, transport, facility report...)?
5. Can one request cover several works? Can the head of the registrar's office approve some works and refuse others in the same request?
6. Must a refusal state a reason? Is the borrower informed of the decision, and how?
7. Can a borrower withdraw or modify a request after submitting it?
8. Can the head of the registrar's office ask the borrower for more information before deciding? Is there a deadline for the decision?
9. Elena first mentioned a committee, then said only she approves loans. Are curators, the conservator or the director consulted before she decides?
10. Are there works that can never be lent? Can a work be requested for a period in which it is already lent? (Elena did not answer this in interview 1.)
