# Tasks

## 1. Generated loan agreement

- [ ] 1.1 Generate the loan agreement from the request and the standard terms when the head approves a loan (design D1), and verify with tests the scenarios of "Loan agreement"

## 2. Correction notes

- [ ] 2.1 Let only the head add correction notes to loan documents, shown with the original, and refuse any overwrite or deletion of a document (design D2, D3), and verify with tests the scenarios of "Corrections by note, never by deletion"

## 3. Reference condition report

- [ ] 3.1 Require author and date for the condition report before departure and show it as the reference report, and verify with tests the scenarios of "Condition report made before the work leaves"
- [ ] 3.2 Show the reference report with its author and date during the conservator's check, and verify with tests the scenarios of "Conservator's check against the earlier report"

## 4. Integration

- [ ] 4.1 Approve a loan, check that its agreement was generated, add a correction note, record the reference report, return the work and run the check, and verify that the original agreement, the note and the reference report's author and date are all shown

## Workflow follow-up

- Resolve the conflicts of design D3 (`access-control`) and D4 (`add-loan-reviews`) before archiving.
- Confirm decision D1 in `design.md` with the head of the registrar's office.
- Archive the change with `/openspec-archive-change` once it is reviewed, and commit the result.
