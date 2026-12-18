# Tasks

## 1. Agreed return date

- [ ] 1.1 Let staff record the agreed return date of an approved loan, kept apart from the actual return date of `loan-history` (design D1), and verify with a test the scenario of "Each loan has an agreed return date"

## 2. Registering extension requests

- [ ] 2.1 Let staff register an extension request with its new return date and arrival date, only for loans not yet returned (design D6), and verify with tests the scenarios of "Staff register extension requests"
- [ ] 2.2 Refuse extensions longer than three calendar months or not later than the agreed date (design D2), and verify with tests the scenarios of "An extension is at most three months"
- [ ] 2.3 Refuse a second extension once one has been approved (design D3), and verify with a test the scenario of "A loan can be extended only once"
- [ ] 2.4 Reject extension requests that arrive less than thirty days before the agreed return date (design D4), and verify with tests the scenarios of "Late extension requests are rejected"

## 3. Committee decision

- [ ] 3.1 Let staff record the committee's approval or rejection of a pending extension, update the agreed return date on approval, and refuse decisions on requests already decided (design D5), and verify with tests the scenarios of "The committee decides on extension requests"

## 4. Integration

- [ ] 4.1 Extend a loan that is out, then try to extend it again, and verify that the agreed return date moves once and the second request is refused

## Workflow follow-up

- Implement and archive `add-loan-requests` and `add-loan-documents-and-history` before this change.
- Confirm decisions D1 to D6 in `design.md` with the head of the registrar's office before implementation.
- Archive the change with `/opsx:archive` once it is reviewed, and commit the result.
