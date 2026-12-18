# Tasks

Prerequisite: the condition-report model of the archived change `add-condition-reports` (departure report, movement record, return comparison, damage reports) and the borrower and staff roles used by `loan-insurance` are implemented. If they are not, implement them directly with the rules of this change instead of the old ones.

## 1. Photographs on the departure report

- [ ] 1.1 Add a list of photographs to the departure condition report (stored file, file name, time added), frozen with the report when the work leaves; verify with a unit test that the photographs of a report on file can no longer be changed after departure and are shown with the report in the return comparison
- [ ] 1.2 Add the "Photographs included" check (at least one photograph) with the message "a condition report must include photographs of the work"; verify the acceptance tests "Departure report is recorded for a work of an approved loan" and "Departure report without photographs" pass, and update the fixtures of "Work leaves with its departure report on file" and the return-comparison tests so their reports include a photograph

## 2. Restoration of a damaged lent work

- [ ] 2.1 Implement the derived "damaged on the loan" query (at least one damage report, late or not, or a return comparison "changes found" for that work on that loan); verify with unit tests covering a damage report only, "changes found" only, both, and neither
- [ ] 2.2 Add the restoration record (loan, work, conservator's name, date, description, cost in euros) and the "record restoration" operation, guarded by the `conservator` role and the "damaged on the loan" check; verify the acceptance tests "Conservator restores a work after a damage report", "Conservator restores a work after changes found on return", "Borrower tries to record a restoration" and "Restoration of a work that is not damaged" pass, plus a unit test that two restorations of the same work on one loan are both kept

## 3. Restoration cost payable by the borrower's insurer

- [ ] 3.1 Show each restoration with its cost and "payable by the insurer of <borrowing institution>" read from the loan, and list the restorations when the registrar's office looks up a loan; verify the acceptance tests "Restoration cost is payable by the borrower's insurer" and "Registrar's office looks up the restorations of a loan" pass, plus a unit test that a cost that is not a positive amount in euros is rejected

## 4. Integration

- [ ] 4.1 Run the full test suite and verify that every scenario in this change's `specs/condition-reports/spec.md` and in the main spec `condition-reports` has a passing acceptance test
- [ ] 4.2 Run `openspec validate update-condition-reports --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially how many photographs a report needs and who pays for restoring a work below ten thousand euros. Update the change before archiving if the answers differ from the assumptions.
- After archiving, update the Purpose of `openspec/specs/condition-reports/spec.md` to mention photographs and the restoration of damaged works.
- Archive the change after review.
