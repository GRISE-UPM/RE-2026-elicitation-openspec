# Tasks

## 1. Arrival condition reports

- [ ] 1.1 Add a distinct borrower arrival-report record with loan, borrower, arrival date, report data, and photograph attachments; verify the model preserves all fields
- [ ] 1.2 Add borrower authorization and recorded-arrival checks; verify unauthorized users and reports submitted before arrival are rejected
- [ ] 1.3 Add arrival-report creation and photograph upload behavior; verify an authorized borrower can create a complete report after arrival
- [ ] 1.4 Add arrival-report tests and documentation; verify successful and rejected submission scenarios pass

## 2. Damage restoration responsibility

- [ ] 2.1 Add insurer responsibility records to a loan; verify the borrower-named insurer and restoration responsibility are retained
- [ ] 2.2 Preserve existing 24-hour damage notification timestamps and outcomes; verify notifications within 24 hours pass and later notifications are recorded as late
- [ ] 2.3 Add insurer and damage-notification tests and documentation; verify restoration responsibility remains separate from notification timing

## 3. Return reminders

- [ ] 3.1 Add scheduled return-reminder records with return state, reminder date, responsible party, status, and history; verify records are created only for outstanding returns
- [ ] 3.2 Add completion and cancellation handling; verify no new reminders are created after completion or cancellation and history remains
- [ ] 3.3 Add return-reminder scheduler tests and documentation; verify outstanding, complete, and cancelled scenarios pass

## 4. Catalogue reminder fields

- [ ] 4.1 Extend read-only catalogue lookup for barcode number, title, and date of creation; verify all three fields are retrieved and retained
- [ ] 4.2 Add catalogue snapshot and missing-field handling; verify missing fields block catalogue-backed reminders and later catalogue changes do not alter saved snapshots
- [ ] 4.3 Add catalogue lookup tests and documentation; verify successful, unavailable, and stale snapshot scenarios pass

## 5. Integration verification

- [ ] 5.1 Connect return reminders to the catalogue snapshot and verify generated reminders contain barcode number, title, and date of creation
- [ ] 5.2 Run focused condition-report, damage notification, reminder, and catalogue integration test suites; verify all changed behaviors pass
- [ ] 5.3 Run the project validation command for the change; verify the proposal, delta specs, design, and tasks are accepted
