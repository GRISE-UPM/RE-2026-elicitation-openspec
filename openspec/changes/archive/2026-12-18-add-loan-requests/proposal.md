## Why

The registrar's office of the Riverside Regional Museum manages loan requests with email and paper files. Requests get lost and paperwork is misplaced, which delays answers and causes mistakes with dates. The museum wants every request recorded, checked against its lending rules and answered faster before the loan season starts in September.

## What Changes

- Staff of the registrar's office can register a loan request from a borrower.
- The system checks each request against the museum's lending rules: who can borrow, which works can be lent, and the minimum notice before the exhibition opens.
- The head of the registrar's office approves or rejects every loan, and a rejection always has a reason.

## Capabilities

### New Capabilities

- `loan-requests`: registering, validating and keeping track of loan requests.
- `loan-approval`: the decision on each request (approve or reject) and its reason.

### Modified Capabilities

None. This is a greenfield project.

## Impact

No existing specifications or code. Later changes build on these capabilities (documents, history, extensions, return and access control).

## Assumptions

- Staff of the registrar's office register requests on behalf of borrowers, because the client did not say whether borrowers can use the system themselves.
- The "dates" of a request include the exhibition opening date at the borrowing museum, since the notice rule depends on it.

## Open Questions

- Reviewing a request takes about sixty days, yet requests are accepted until thirty days before the opening. How do these two figures fit together?
- Which "required conditions" can a borrower fail to meet, besides missing information and an ineligible work?
- Can borrowers submit requests themselves?
