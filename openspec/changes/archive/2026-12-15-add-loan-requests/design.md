# Design

## Context

Greenfield: there is no code, no technology stack and no other capability yet (see proposal.md - Why). The behaviour to build is in `specs/loan-requests/spec.md`. Several business points are still open with the client (proposal.md - Open Questions), so the design keeps the lending rules isolated and easy to change.

## Goals / Non-Goals

**Goals:**
- A small domain core for loan requests: submission, lending-rule checks, and the approve/refuse decision.
- Each lending rule checked independently, so a borrower is told every rule its request breaks, and a rule can be changed after the client confirms it without touching the others.
- Acceptance tests that mirror the spec scenarios one to one.

**Non-Goals:**
- User interface, notifications to borrowers, authentication and user accounts. The spec only needs to know whether the person deciding is the head of the registrar's office; how people sign in is a later capability.
- Loan execution after approval (transport, insurance, condition reports, return of works).
- Catalogue management: works are referenced by an identifier; the collection itself is not modelled here.
- Choice of persistence technology; an in-memory store is enough for this change.

## Decisions

### Loan request model
A loan request holds: the borrowing institution (name and kind), the requested works, the exhibition opening date, the loan start and end dates, the submission date, and a status (`pending`, `approved`, `refused`). Institution kind is a closed list: museum, foundation, public institution, other.
- *Alternative*: free-text institution kind. Rejected: the eligibility rule needs a reliable value to check.

### Rules are checked at submission; a failing request is not recorded
Submission runs all lending rules. If any fails, the request is not stored and the borrower receives the list of broken rules. Only a request that passes every rule becomes `pending`. This follows the proposal's assumption that a rule-breaking request is not accepted for review.
- *Alternative*: store every request and let the head of the registrar's office refuse rule-breaking ones. Kept as the fallback if the client says the thirty-day notice is only a recommendation (Open Question 1); isolating rules makes that switch local.

### Lending rules as separate, named checks
Three checks — eligible institution, minimum notice, maximum duration — each with a fixed threshold (thirty days, six months) defined in one place.

### Date arithmetic
- Notice = calendar days from the submission date to the exhibition opening date; accepted when it is 30 or more (matches the "exactly thirty days" scenario).
- Duration = from loan start date to loan end date; accepted when the end date is on or before the start date plus six calendar months (1 March → 1 September is accepted). Calendar months rather than a fixed 180 days, because the client spoke in months.
- Dates only, no times of day, in the museum's local calendar.

### Decision is a one-way transition
`pending → approved` and `pending → refused` are the only transitions. Deciding on a request that is not pending is an error. Only an actor with the role "head of the registrar's office" may perform a decision; the role is passed in by the caller.

## Risks / Trade-offs

- [The thirty-day rule may be a recommendation, not a strict rule] → Rule isolated; switching to "store and flag" affects only the submission step.
- [The start/end of the six-month period may be defined differently by the client] → Duration check reads the loan dates in one place; changing which dates it uses is local.
- [Role check without real authentication can be bypassed] → Acceptable for a domain core; authentication is a later capability and must be in place before any real use.
- [A request may cover several works with different answers] → Out of scope now (Open Question 5); the decision applies to the whole request.
