# Tasks

## 1. Loan Lifecycle Data Model

- [ ] 1.1 Add approved-loan lifecycle fields for start date, agreed return date, active state, actual return date, insurance confirmation, and borrower-arranged transport; verify model tests cover required fields and state timestamps
- [ ] 1.2 Implement calendar-month duration calculation for initial periods and extensions using the museum timezone; verify tests cover exactly 3 months, shorter periods, longer periods, and month-end cases
- [ ] 1.3 Add append-only lifecycle and extension history records; verify tests confirm original dates, committee decisions, and actual returns remain attributable and immutable

## 2. Activation and Insurance Controls

- [ ] 2.1 Implement activation validation for wall-to-wall insurance and borrower-arranged transport; verify unit tests cover missing insurance, missing transport, and both obligations present
- [ ] 2.2 Enforce the maximum initial loan duration before activation or approval; verify tests reject periods longer than 3 calendar months and accept periods up to 3 months
- [ ] 2.3 Document the loan activation states and required evidence; verify the documentation matches protected activation behavior

## 3. Committee Extensions

- [ ] 3.1 Implement a committee-only extension operation with a 3-calendar-month maximum and exactly-one-extension invariant; verify tests cover pre-return approval, overdue approval, second extension, and excessive duration
- [ ] 3.2 Preserve original due date and extension approval history while updating the current agreed return date; verify retroactive-extension tests show the original overdue record and the new agreed date
- [ ] 3.3 Enforce committee role checks at the server-side workflow boundary; verify unauthorized users cannot create or modify an extension

## 4. Late Return Fees and Returns

- [ ] 4.1 Implement EUR 100-per-overdue-calendar-day fee calculation against the museum timezone; verify boundary tests cover return on the due date and one or more days after it
- [ ] 4.2 Update overdue status without changing the agreed return date or finalizing an extension fee snapshot prematurely; verify daily fee and status calculations remain stable until return
- [ ] 4.3 Implement actual-return recording and fee finalization; verify tests preserve the final return date and calculated fee in the historical record

## 5. Lifecycle Interfaces and History

- [ ] 5.1 Add staff views for initial duration, insurance, transport, agreed return date, overdue status, and late fee; verify authorized views expose all current lifecycle fields
- [ ] 5.2 Add committee extension controls with 3-month validation and single-extension feedback; verify UI/API tests cover approval and rejection scenarios
- [ ] 5.3 Add historical loan views showing duration, dates, obligations, extensions, return, and late fees; verify completed and overdue records expose the complete audit trail

## 6. Integration Verification

- [ ] 6.1 Add end-to-end tests for activation, 3-month loan return, overdue fee accrual, and return finalization; verify the complete lifecycle passes
- [ ] 6.2 Add end-to-end tests for a committee-approved retroactive extension and a prevented second extension; verify due-date updates preserve prior history
- [ ] 6.3 Run lifecycle validation and project spec validation; verify all new scenarios pass and no main-spec format errors are introduced
