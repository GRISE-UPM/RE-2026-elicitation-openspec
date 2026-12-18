# Proposal

## Why

Once a loan is approved, a borrowing institution sometimes needs the works longer than planned, for example when its exhibition is extended. Today such a request arrives by email, and the new return date is tracked in paper files and spreadsheets. The museum needs extensions handled in the same place as loan requests: the borrower asks for one, and the loan's return date changes only once the extension is approved.

## What Changes

- A borrower can ask to extend an approved loan by stating a new return date.
- An extension adds up to three months to the loan's current return date.
- A borrower can ask to extend a loan only once.
- A borrower can ask for the extension even after the loan's return date has passed (Elena stated this several times).
- An extension request is pending until a decision is made. While it is pending, and if it is refused, the loan keeps its current return date. Only once the extension is approved does the loan take the new return date.
- Loans that have not been approved (pending or refused loan requests) cannot be extended.

## Capabilities

### New Capabilities
- `loan-extensions`: Requests by a borrower to extend an approved loan, the limits on those requests (one per loan, three months at most), and the effect of an approved extension on the loan's return date.

### Modified Capabilities
<!-- None: the rules for loan requests in `loan-requests` do not change. An extension is asked for and decided after the loan request has been approved. -->

## Impact

- Builds on the `loan-requests` capability: an extension applies to a loan whose request has the status "approved", and changes that loan's return date.
- People involved: borrowing institutions (ask for extensions) and the museum staff who decide on them.
- Replaces the email and spreadsheet tracking of extended return dates.

## Assumptions

These points were not stated by the client and are assumed for this proposal. They are kept out of the specs until confirmed.

- The head of the registrar's office decides on extension requests, as on loan requests. The specs say only that an extension is approved or refused, without naming who decides.
- An extension request can be approved or refused, like a loan request, and the decision is final. Elena only said an extension takes effect once approved; the spec includes refusal as its counterpart, so that a pending request can be closed without changing the return date.
- "Up to three months" is counted in calendar months from the loan's current return date (1 June → 1 September at most), as for the six-month maximum of a loan.
- "Once" is taken literally: after a borrower has asked to extend a loan, it cannot ask again for that loan, whatever the decision on the first request.
- The museum's rule that a loan lasts six months at most applies to the loan request; this change does not check it again when an extension is asked for (see Open Question 1).

## Open Questions

To confirm with Elena:

1. Elena said a loan lasts six months at most, and that a loan can be extended by up to three months. Can an extension take a loan beyond six months in total (for example a six-month loan extended to nine months)? Or must the extended loan still last six months at most?
2. Who decides on an extension request? Elena said an extension needs "the committee" to approve it, but also that there is no committee for loans and that she alone approves them.
3. If an extension request is refused, can the borrower ask again for the same loan, or was that its one chance?
4. Elena said an extension can be asked for even after the return date. Is there nevertheless a notice period before the return date (the interview assistant flagged this as possibly inconsistent)? What happens to the work while such a late request is pending?
5. Can an extension cover only some of the works of a loan?
6. Must a refusal state a reason? Is the borrower informed of the decision, and how?
7. Does an extension require updated documents from the borrower (insurance cover for the new period, new loan agreement)?
