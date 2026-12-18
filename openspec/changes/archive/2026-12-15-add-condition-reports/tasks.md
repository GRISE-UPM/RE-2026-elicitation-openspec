# Tasks

Prerequisite: the loan-requests domain core (loan request with its works and the approve/refuse decision) from the archived change `add-loan-requests` is implemented. If it is not, implement it first.

## 1. Departure condition reports and departure

- [ ] 1.1 Add the departure condition report per work of a loan (date and time, conservator's name, description) and the "record a departure report" operation for a work of an approved loan, where recording again before departure replaces the earlier report; verify the acceptance tests "Departure report is recorded for a work of an approved loan" and "Departure report for a work of a pending loan request" pass, plus a unit test that a work not on the loan is rejected
- [ ] 1.2 Add the movement record per work of a loan (`left at`, `back at`) and the "record departure" operation, guarded by the departure-report check; verify the acceptance tests "Work leaves with its departure report on file" and "Work without a departure report cannot leave" pass, plus a unit test that the departure report can no longer be replaced once the work has left

## 2. Return and comparison

- [ ] 2.1 Implement the "record return" operation for a work that has left; verify with unit tests that a return is refused for a work that has not left, and that `back at` is stored with its time of day
- [ ] 2.2 Implement the return comparison ("no change", or "changes found" with a description), showing the departure report to the conservator and refusing works that are not back; verify the acceptance tests "Returned work shows no change", "Returned work shows a change", "Departure report is shown when comparing" and "Comparison of a work that has not come back" pass, plus a unit test that "changes found" without a description is rejected

## 3. Damage reports

- [ ] 3.1 Add the damage report (loan, work, discovered at, reported at, description), the twenty-four-hour limit as a named constant, and the "report damage" operation for a work that has left and is not back; verify with a unit test that damage cannot be reported for a work still in the museum or already back
- [ ] 3.2 Implement the computed "late" flag (more than twenty-four hours between discovery and report) and the reminder message to the borrower; verify the acceptance tests "Damage reported within twenty-four hours", "Damage reported exactly twenty-four hours after discovery" and "Damage reported after twenty-four hours" pass

## 4. Rest period

- [ ] 4.1 Add the forty-eight-hour rest as a named constant and the computed "resting until" of a returned work; verify the acceptance test "Resting work is looked up" passes
- [ ] 4.2 Implement the "put back on display" operation, refused while the work is resting with the time the rest ends; verify the acceptance tests "Work is still resting" and "Rest period is over" pass

## 5. Integration

- [ ] 5.1 Run the full test suite and verify that every scenario in `specs/condition-reports/spec.md` and in the main specs `loan-requests`, `loan-extensions` and `loan-insurance` has a passing acceptance test
- [ ] 5.2 Run `openspec validate add-condition-reports --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially when the twenty-four hours start, when the rest starts, and what happens after damage is found. Update the change before archiving if the answers differ from the assumptions.
- Archive the change after review.
