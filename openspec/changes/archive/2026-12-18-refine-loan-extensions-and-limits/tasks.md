# Tasks

## 1. Extension notice (`loan-extensions`)

- [ ] 1.1 Accept extension requests at any time, including after the return date, and verify with tests the scenarios of "Request an extension"
- [ ] 1.2 Mark requests received fewer than thirty days before the return date, or after it, as late notice instead of rejecting them, and show the mark when the committee's decision is recorded (design D3), and verify with tests the scenarios of "Notice period for an extension"

## 2. Six-month limit

- [ ] 2.1 Compute the length of a loan from its start date to its return date in calendar months (design D1), and verify with tests that exactly six months is allowed and more is not
- [ ] 2.2 Reject loan requests longer than six months with the reason "loan longer than six months" (design D4), and verify with tests the scenarios of "Maximum length of a loan"
- [ ] 2.3 Reject extensions that would make the loan longer than six months, keeping the three-month limit on the extension (design D2), and verify with tests the scenarios of "Maximum total length of a loan with its extension"

## 3. Integration

- [ ] 3.1 Request a four-month loan, then ask for a two-month extension ten days before the return date, and verify that the extension reaches the committee marked as late notice; then verify that a three-month extension of the same loan is rejected

## Workflow follow-up

- Confirm decision D2 in `design.md` with the head of the registrar's office.
- After archiving, rewrite the Purpose of `openspec/specs/loan-extensions/spec.md`, which still mentions the thirty-day rule, and commit.
