# Tasks

Prerequisite: the loan request model of the archived change `add-loan-requests` (three statuses, late flag, decision operations), the roles and insured value of `update-insurance-values`, and the courier limit of `add-loan-transport` are implemented. If they are not, implement them directly with the rules of this change instead of the old ones.

## 1. Late limit

- [ ] 1.1 Change the late-request constant from thirty to ninety days and the borrower's message to "at least ninety days before the opening"; verify the acceptance tests "Request arrives exactly ninety days before the opening", "Request arrives less than ninety days before the opening", "Request arrives exactly thirty days before the opening" and "Request arrives less than thirty days before the opening" pass (the last two are now flagged as late)
- [ ] 1.2 Update the example of "Valid loan request is submitted" to an opening in 120 days and the committee's list; verify that acceptance test passes and the request is not flagged as late

## 2. Loans committee decides

- [ ] 2.1 Add the roles `committee` and `director` to the roles given with each operation; verify with a unit test that both are passed through and existing role checks (curator, registrar, borrower) still pass
- [ ] 2.2 Add the committee's decision (none, approved, refused) to a request and restrict approve and refuse to the `committee` role, with the message "the loans committee decides on loan requests"; verify the acceptance tests "Loans committee approves a pending request", "Loans committee refuses a pending request", "Head of the registrar's office tries to approve a request alone", "Head of the registrar's office tries to refuse a request alone" and "Curator tries to approve a request" pass, and remove the tests of the removed requirements "Head of the registrar's office approves a request" and "Head of the registrar's office refuses a request"
- [ ] 2.3 Make "requests awaiting a decision by the loans committee" list pending requests with no committee decision, with late requests flagged; verify with a unit test that a request approved by the committee and waiting for the director is not in that list

## 3. Director's approval

- [ ] 3.1 Add the "needs the director" check (any work with an insured value strictly above the courier rule's 100,000-euro constant; a work without a value does not count); verify with unit tests for 150,000, exactly 100,000, and a work with no value set
- [ ] 3.2 Add the director's approval to a request, allowed only for the `director` role, and set the status as in design.md (committee and director in either order, status stored at the time of the decision); verify the acceptance tests "Committee approves a request with a work above one hundred thousand euros", "Committee and director both approve the request", "Work insured for exactly one hundred thousand euros", "Committee refuses a request with a work above one hundred thousand euros" and "Someone other than the director tries to give the director's approval" pass, plus a unit test that a director's approval given first is kept until the committee approves
- [ ] 3.3 Add the director's list of pending requests approved by the committee that still need the director; verify with a unit test that a request appears there after the committee approves and leaves it after the director approves

## 4. Borrower's view

- [ ] 4.1 Update the acceptance test "Borrower sees a refused request" so the loans committee refuses the request; verify it passes, and add a unit test that a request waiting for the director is shown to the borrower as "pending"

## 5. Integration

- [ ] 5.1 Run the full test suite and verify that every scenario in this change's `specs/loan-requests/spec.md` and `specs/loan-tracking/spec.md`, and in the main specs `loan-insurance`, `loan-transport`, `loan-extensions` and `condition-reports`, has a passing acceptance test
- [ ] 5.2 Run `openspec validate update-loan-approval --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially who sits on the loans committee and records its decisions, whether the director can refuse, and whether insured values must be set before the decision. Update the change before archiving if the answers differ from the assumptions.
- After archiving, update the Purpose of `openspec/specs/loan-requests/spec.md`: it still says the head of the registrar's office approves or refuses each request.
- Archive the change after review.
