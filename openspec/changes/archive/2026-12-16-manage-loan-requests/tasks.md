# Tasks

## 1. Domain Model and Validation

- [ ] 1.1 Add the outgoing loan request data model with institution identity/type, artwork, exhibition opening date, submission time, review timestamps, final decision, and audit history; verify model tests cover required fields and persisted timestamps
- [ ] 1.2 Implement eligibility validation for museums, foundations, and public institutions; verify unit tests cover each accepted type and one rejected type
- [ ] 1.3 Implement the 90-calendar-day submission lead-time check using museum timezone rules; verify unit tests cover exactly 90 days, fewer than 90 days, and invalid opening dates
- [ ] 1.4 Implement immutable submission and state-change audit records; verify tests confirm that staff and final decisions remain attributable and timestamped

## 2. Review Workflow

- [ ] 2.1 Implement the `submitted` to `under_review` staff registration transition and review queue; verify integration tests cover authorized and unauthorized staff access
- [ ] 2.2 Store `reviewStartedAt` once and calculate `reviewDeadlineAt` as 60 calendar days after review start; verify boundary tests cover day 0 and day 60
- [ ] 2.3 Implement staff review-outcome recording and completed-review state; verify tests require a complete submission and record the reviewing staff member
- [ ] 2.4 Expose overdue review status without changing final decision state; verify behavior tests show overdue requests remain unapproved and unmodified

## 3. Final Approval and User Interfaces

- [ ] 3.1 Implement registrar-head-only approval and rejection operations; verify positive role tests and rejection tests for unauthorized users
- [ ] 3.2 Build the institution and artwork request submission interface with eligibility and 90-day deadline feedback; verify browser or API tests cover accepted and rejected submissions
- [ ] 3.3 Build the staff review queue and request history view, including review deadline and final decision; verify authorized staff can inspect records and incomplete records cannot enter review
- [ ] 3.4 Build the registrar-head final-decision interface with approve and reject actions; verify the UI calls the protected operation and displays the persisted decision

## 4. Integration and Verification

- [ ] 4.1 Add end-to-end workflow tests for eligible submission, staff review, 60-day deadline creation, and final approval or rejection; verify all lifecycle scenarios pass
- [ ] 4.2 Add integration checks for unauthorized submission, unauthorized final decision, and missing completed staff review; verify each operation is rejected without changing state
- [ ] 4.3 Document the workflow states and role boundaries for museum staff; verify the documentation matches the implemented interface and protected operations
