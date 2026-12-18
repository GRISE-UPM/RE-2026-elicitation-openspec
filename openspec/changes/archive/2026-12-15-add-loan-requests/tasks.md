# Tasks

## 1. Project setup

- [ ] 1.1 Choose the language and test runner for the domain core, create the project skeleton with an empty test suite, and verify the test command runs and reports zero failures

## 2. Loan request model

- [ ] 2.1 Define institution kinds (museum, foundation, public institution, other), request statuses (pending, approved, refused) and the loan request record (institution, works, exhibition opening date, loan start and end dates, submission date, status) as in design.md, and verify with unit tests that a new request record can be built with all fields
- [ ] 2.2 Add an in-memory store that saves requests and lists those awaiting a decision, and verify with unit tests that only pending requests are listed

## 3. Lending rules

- [ ] 3.1 Implement the eligible-institution check and verify with tests for the spec scenarios "Museum / Foundation / Public institution submits a request" (accepted) and "Private company submits a request" (rejected with the eligibility message)
- [ ] 3.2 Implement the minimum-notice check (30 calendar days or more) and verify with tests for "Request arrives exactly thirty days before the opening" (accepted) and "Request arrives less than thirty days before the opening" (rejected with the notice message)
- [ ] 3.3 Implement the maximum-duration check (end date on or before start plus six calendar months) and verify with tests for "Loan period of exactly six months" (accepted) and "Loan period longer than six months" (rejected with the duration message), plus an end-of-month case such as 31 August → 28/29 February
- [ ] 3.4 Keep the thresholds (thirty days, six months) and the eligible kinds in one place and verify by test that a request breaking several rules receives every broken-rule message

## 4. Submission

- [ ] 4.1 Implement loan request submission: run all lending rules, store the request as pending only when all pass, otherwise return the broken-rule messages without storing it; verify with the test for "Valid loan request is submitted" (pending and listed as awaiting a decision) and a test that a rejected request is not stored

## 5. Decision by the head of the registrar's office

- [ ] 5.1 Implement approval of a pending request by the head of the registrar's office and verify with the test for "Pending request is approved" (status approved, no longer awaiting a decision)
- [ ] 5.2 Implement refusal of a pending request by the head of the registrar's office and verify with the test for "Pending request is refused" (status refused, no longer awaiting a decision)
- [ ] 5.3 Reject a decision on a request that is not pending and verify by test that an approved or refused request keeps its status

## 6. Integration check

- [ ] 6.1 Run the full test suite and verify every scenario in `specs/loan-requests/spec.md` has a passing test with a matching name
- [ ] 6.2 Run `openspec validate add-loan-requests --strict` and verify it reports no errors

## Workflow follow-up

- Confirm the open questions in proposal.md with Elena in interview 2 and update the spec with `MODIFIED` requirements where answers differ from the assumptions.
- Archive the change with `/opsx:archive` and commit, as described in README.md.
