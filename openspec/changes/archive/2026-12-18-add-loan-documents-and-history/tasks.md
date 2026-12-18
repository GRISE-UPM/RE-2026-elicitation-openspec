# Tasks

## 1. Loan documents (`loan-documents` spec)

- [ ] 1.1 Let staff attach a document to an approved loan with its kind (agreement, condition report or insurance certificate), and verify with tests the scenarios of "Staff attach documents to a loan"
- [ ] 1.2 Allow one agreement, one insurance certificate and any number of condition reports per loan (design D4), and verify with tests the scenarios of "A loan has one agreement and one insurance certificate, and any number of condition reports"
- [ ] 1.3 Show all the documents of a loan together and which ones are missing, and verify with tests the scenarios of "Each loan keeps its documents in one place"

## 2. Loan history (`loan-history` spec)

- [ ] 2.1 Record the request and approval dates when a request is registered and approved, and verify with a test the scenario of "Request and approval dates are recorded by the system"
- [ ] 2.2 Let staff record the insurance, agreement, condition report, shipment and return dates of approved loans only (design D5, D6), and verify with tests the scenarios of "Staff record the dates of the other steps"
- [ ] 2.3 Refuse a return without shipment or dated before it, and verify with tests the scenarios of "Return cannot come before shipment"
- [ ] 2.4 Show the history of a loan in date order with the steps that have no date yet, and verify with tests the scenarios of "Each loan keeps a dated history of its steps"

## 3. Work location (`work-location` spec)

- [ ] 3.1 Derive where each work is from the shipment and return dates of its loans (design D1, D2, D3), and verify with tests the scenarios of "The museum can see where each work is" and "The location follows the loan history"
- [ ] 3.2 Refuse to ship a loan with a work already out on another loan, and verify with a test the scenario of "A work cannot be out on two loans at once"

## 4. Integration

- [ ] 4.1 Run one loan from request to return, attaching its three kinds of documents and recording every date, and verify that the history lists all seven steps in order and that the works are shown out on loan after shipment and in the museum after return

## Workflow follow-up

- Implement and archive `add-loan-requests` before this change.
- Confirm decisions D1 to D6 in `design.md` with the head of the registrar's office before implementation.
- Archive the change with `/opsx:archive` once it is reviewed, and commit the result.
