# Tasks

Prerequisite: the work departure and return records of `loan-tracking` and the approved extensions of `loan-extensions` are implemented. If they are not, implement them directly with the rules of this change.

## 1. Late fee record

- [ ] 1.1 Add the late fee of a loan (borrowing institution charged, days of delay, amount in whole euros) and the constant `LATE_FEE_PER_DAY = 100`; verify with a unit test that a fee recorded for 3 days shows 300 euros and keeps that amount if the constant is changed afterwards
- [ ] 1.2 Add the "days of delay" calculation as calendar days between the loan's current return date and the date the last work of the loan is back, ignoring the time of day; verify with unit tests for back the day before, on the return date (0), the day after (1) and ten days after (10), and for a work back at 23:00 on the return date (0)

## 2. Charging the fee when the works come back

- [ ] 2.1 After a work is recorded as back, charge the late fee when every work of the loan is back and the days of delay are above zero; never refuse the return because of the fee; verify the acceptance tests "Works come back one day late", "Works come back ten days late", "Loan of several works comes back late" and "Works of a loan come back on different days" pass, plus a unit test that no fee is charged while one work of the loan is still away
- [ ] 2.2 Verify that no fee is charged on time: the acceptance tests "Works come back on the return date" and "Works come back before the return date" pass
- [ ] 2.3 Read the return date after approved extensions only; verify the acceptance tests "Works come back within an approved extension", "Works come back after an approved extension" and "Extension was refused" pass, plus a unit test with a pending extension that the original return date is used
- [ ] 2.4 Recompute the fee of a loan when the registrar's office corrects the date a work is back; verify with a unit test that moving the last date back from 4 to 2 September changes the fee from 300 to 100 euros, and to 1 September removes it

## 3. Registrar's office view

- [ ] 3.1 Show the late fee (borrowing institution, days of delay, amount) when the registrar's office looks up a loan; verify the acceptance test "Registrar's office looks up a late loan" passes and a loan without a fee shows none

## 4. Integration

- [ ] 4.1 Run the full test suite and verify that every scenario in this change's `specs/late-return-fees/spec.md` has a passing acceptance test and that the `loan-tracking`, `loan-extensions` and `condition-reports` tests still pass
- [ ] 4.2 Run `openspec validate add-late-return-fees --strict` and verify it passes

## Workflow follow-up

- Confirm the proposal's open questions with Elena, especially whether the fee is per loan or per work and how days are counted. Update the change before archiving if the answers differ from the assumptions.
- Archive the change after review.
