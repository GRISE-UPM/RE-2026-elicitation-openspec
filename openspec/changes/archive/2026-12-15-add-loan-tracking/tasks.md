# Tasks

Prerequisite: the loan-requests domain core (archived change `add-loan-requests`), approved extensions (`add-loan-extensions`) and the movement record with its "record departure" and "record return" operations (`add-condition-reports`) are implemented. If they are not, implement them first.

## 1. Movement record and current return date

- [ ] 1.1 Add `arrived at` to the movement record of a work on a loan, with a "record arrival" operation that requires the work to have left and not to be back, or reuse it if `loan-insurance` already added it; verify with unit tests that arrival is recorded for a work that has left, and is rejected for a work that has not left or is already back
- [ ] 1.2 Add the "current return date" function (approved extension's new date, otherwise the request's return date); verify with unit tests for a loan without an extension, with a pending extension, with a refused extension and with an approved extension

## 2. Whereabouts and availability

- [ ] 2.1 Implement the whereabouts lookup by inventory number from the movement record and the current return date; verify the acceptance tests "Work that has never left", "Work travelling to the borrower", "Work at the borrower", "Work back in the museum" and "Return date follows an approved extension" pass
- [ ] 2.2 Implement the availability lookup on the same query; verify the acceptance tests "Work not out of the museum is available", "Work out of the museum is on loan" and "Work that has come back is available again" pass

## 3. Borrower's view

- [ ] 3.1 Implement the "my loans" query for a borrowing institution, returning its loan requests with their status and current return date; verify the acceptance tests "Borrower sees its loans and their status", "Borrower sees a refused request", "Borrower sees the extended return date" and "Borrower does not see other borrowers' loans" pass

## 4. Return reminders

- [ ] 4.1 Add the thirty-day reminder offset as a named constant and the "reminders due" function for a given date, covering approved loans whose current return date is exactly thirty days later; verify the acceptance tests "Reminder thirty days before the return date", "No reminder earlier than thirty days before" and "No reminder for a pending loan request" pass, plus a unit test that a refused request gives no reminder
- [ ] 4.2 Add the reminder log keyed by loan and return date, and the daily job that calls "reminders due" and hands new reminders to a delivery adapter (an in-memory adapter for tests); verify the acceptance test "Reminder follows an approved extension" passes, plus a unit test that running the job twice on the same day gives the reminder once

## 5. Integration

- [ ] 5.1 Run the full test suite and verify that every scenario in `specs/loan-tracking/spec.md` and in the main specs `loan-requests`, `loan-extensions`, `loan-insurance`, `condition-reports` and `loan-transport` has a passing acceptance test
- [ ] 5.2 Run `openspec validate add-loan-tracking --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially what "available" means, whether the journey back is tracked, what borrowers should see, and how and to whom reminders are sent. Update the change before archiving if the answers differ from the assumptions.
- Archive the change after review.
