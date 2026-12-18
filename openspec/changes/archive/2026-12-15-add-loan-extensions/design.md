# Design

## Context

Greenfield: the repository holds no code yet. The `loan-requests` capability is specified (`openspec/specs/loan-requests/spec.md`) and its design (archived change `2026-12-15-add-loan-requests`) sets out a small domain core: a loan request with loan start and end dates and a status (`pending`, `approved`, `refused`), lending rules as separate named checks, and a one-way decision by the head of the registrar's office. This change builds on that core; it assumes the loan-requests core is implemented first. Behaviour to build is in `specs/loan-extensions/spec.md`; motivation and open points are in proposal.md.

## Goals / Non-Goals

**Goals:**
- Extension requests as their own records, linked to an approved loan, with the same check-then-record pattern as loan requests.
- The loan's return date changes in exactly one place: when an extension request is approved.
- Each extension rule a separate named check, so rules still open with the client (proposal.md - Open Questions 1, 3, 4) can be added or changed locally.
- Acceptance tests that mirror the spec scenarios one to one.

**Non-Goals:**
- Notifications to borrowers, user interface, authentication (as for loan requests).
- Updated insurance, agreements or transport for the extended period.
- Partial extensions covering only some works of a loan.

## Decisions

### Extension request is a separate record linked to the loan
An extension request holds: the loan request it extends, the requested new return date, the loan's return date at the time of asking, the submission date, and a status (`pending`, `approved`, `refused`). The loan request itself keeps a single current end date.
- *Alternative*: store the extension as fields on the loan request. Rejected: it mixes two decisions with their own statuses in one record, and makes "has this loan already been extended?" depend on field combinations rather than on the existence of a record.

### Rules checked at submission; a failing request is not recorded
As for loan requests, asking for an extension runs every extension check and returns the full list of broken rules; only a request that passes all of them is stored as `pending`. Checks:
- **Approved loan**: the linked loan request has status `approved`.
- **Once per loan**: no other extension request exists for that loan. Any earlier request counts, including a refused one (proposal.md - Assumptions). This is stricter than the spec, which only names pending and approved requests; if Elena answers Open Question 3 the other way, the check filters out refused requests.
- **Three months at most**: the new return date is after the current return date and on or before the current return date plus three calendar months (1 June → 1 September accepted). Calendar months, consistent with the six-month rule.
- The three-month threshold is a named constant next to the six-month one.

### Approval is the only place the return date changes
Approving an extension request moves it `pending → approved` and, in the same operation, sets the loan's end date to the requested new return date. Refusing moves it `pending → refused` and touches nothing else. Deciding on a non-pending extension request is an error. Recording the loan's return date at the time of asking keeps the history readable after approval.

### Who decides
The decision operation takes the deciding actor's role, like the loan-request decision, and accepts only "head of the registrar's office" (proposal.md - Assumptions). The role check is a single guard so it can be widened if Elena names other people (Open Question 2). The spec does not state who decides, so no acceptance test is written for refusals by other roles.

## Risks / Trade-offs

- [An extension may push a loan beyond the six-month maximum, which may conflict with the client's six-month rule (Open Question 1)] → No total-duration check in this change; adding one is a fourth named check at submission and does not change the model.
- [A refused extension may not count as the borrower's one request (Open Question 3)] → "Once per loan" check isolated; switching to "pending or approved only" is a one-line filter.
- [No minimum notice before the current return date (Open Question 4); a borrower could ask after the works should already be back] → Accepted for now; a notice check can be added alongside the others.
- [Role check without real authentication] → Same as for loan requests: acceptable for the domain core, authentication is a later capability.
