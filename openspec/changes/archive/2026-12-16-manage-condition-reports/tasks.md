# Tasks

## 1. Condition Report Data Model

- [ ] 1.1 Add condition report records for pre-loan and post-return stages with loan ID, timestamp, author, attachments, and completion status; verify model tests cover required fields and report types
- [ ] 1.2 Store condition report snapshots for conservator review so later edits do not erase the compared evidence; verify tests preserve original and revised report data
- [ ] 1.3 Add append-only conservation comparison records with outcome, change description, conservator identity, and review date; verify tests require both report snapshots

## 2. Report Workflow Gates

- [ ] 2.1 Prevent artwork dispatch until a complete pre-loan report exists; verify integration tests block dispatch and accept dispatch after completion
- [ ] 2.2 Prevent loan closure until a complete post-return report exists; verify integration tests block closure and accept closure after completion
- [ ] 2.3 Implement conservator compare and sign-off operations for changed and unchanged condition; verify role tests and comparison outcome tests pass

## 3. Borrower Damage Notifications

- [ ] 3.1 Add borrower damage notification fields for discovery time, reported time, loan, artwork, reporter, and late/on-time result; verify model tests cover all required values
- [ ] 3.2 Implement the 24-hour deadline using museum timezone and elapsed hours; verify boundary tests cover exactly 24 hours, before 24 hours, and after 24 hours
- [ ] 3.3 Restrict damage notification submission to an authorized representative of the borrowing institution; verify unauthorized requests are rejected and no damage record is created

## 4. Automatic Reminders

- [ ] 4.1 Add pending paperwork/report records and scheduled reminder jobs; verify tests create jobs only for incomplete, uncancelled items
- [ ] 4.2 Implement reminder deduplication and stop scheduling after completion or cancellation; verify retry tests do not duplicate reminders and completion stops future reminders
- [ ] 4.3 Preserve reminder delivery history and timestamps separately from pending-item status; verify historical views show reminders sent for completed items

## 5. User Interfaces and Documentation

- [ ] 5.1 Build pre-loan and post-return report forms with attachment handling and completion status; verify end-to-end tests submit complete reports and reject incomplete reports
- [ ] 5.2 Build conservator comparison and borrower damage-notification views; verify role-scoped tests and 24-hour status display pass
- [ ] 5.3 Build pending paperwork/report views and document reminder behavior; verify staff views show responsible parties and overdue items

## 6. Integration Verification

- [ ] 6.1 Add end-to-end tests from dispatch through return, comparison, and loan closure; verify all report gates and conserved history pass
- [ ] 6.2 Add end-to-end tests for on-time damage notices, late notices, and unauthorized notices; verify deadline and role outcomes pass
- [ ] 6.3 Run project spec validation and focused integration tests; verify the change has no format errors and the complete condition-report workflow passes
