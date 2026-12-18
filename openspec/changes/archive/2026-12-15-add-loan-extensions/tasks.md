# Tasks

Prerequisite: the loan-requests domain core (loan request model, approve/refuse decision) from the archived change `add-loan-requests` is implemented. If it is not, implement it first.

## 1. Extension request model

- [ ] 1.1 Add the extension request record (linked loan request, requested new return date, return date at the time of asking, submission date, status `pending`/`approved`/`refused`) and verify with a unit test that a new record starts as `pending` and keeps the loan's return date at the time of asking
- [ ] 1.2 Add the three-month extension limit as a named constant next to the six-month loan limit and verify the existing loan-request tests still pass

## 2. Asking for an extension

- [ ] 2.1 Implement the "approved loan" check and verify acceptance tests for the scenarios "Extension of an approved loan is asked for", "Extension of a loan request that is still pending" and "Extension of a refused loan request" pass
- [ ] 2.2 Implement the "three months at most" check in calendar months from the current return date and verify acceptance tests "Extension of exactly three months" and "Extension longer than three months" pass, plus a unit test that a new return date on or before the current one is rejected
- [ ] 2.3 Implement the "once per loan" check (any earlier extension request for the loan counts) and verify acceptance tests "Second request after an approved extension" and "Second request while the first is pending" pass, plus a unit test that a request after a refused one is rejected
- [ ] 2.4 Wire the checks into the "ask for an extension" operation so a failing request is not recorded and the borrower receives every broken rule; verify with a test that a request breaking two rules reports both messages
- [ ] 2.5 List pending extension requests awaiting a decision and verify the "Extension of an approved loan is asked for" scenario shows the request in that list

## 3. Deciding on an extension

- [ ] 3.1 Implement approval: `pending → approved` and update the loan's return date in the same operation; verify acceptance tests "Extension request is pending" and "Extension request is approved" pass
- [ ] 3.2 Implement refusal: `pending → refused` with the loan's return date unchanged; verify acceptance test "Extension request is refused" passes
- [ ] 3.3 Guard both decisions: only the head of the registrar's office may decide, and only on a pending extension request; verify with unit tests that another role and a second decision on the same request are rejected

## 4. Integration

- [ ] 4.1 Run the full test suite and verify every scenario in `specs/loan-extensions/spec.md` and `openspec/specs/loan-requests/spec.md` has a passing acceptance test
- [ ] 4.2 Run `openspec validate add-loan-extensions --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena (especially the six-month total and refused extensions) and update the change before archiving if answers differ from the assumptions.
- Archive the change after review.
