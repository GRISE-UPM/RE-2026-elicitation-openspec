# Tasks

## 1. Loan model and migration

- [ ] 1.1 Extend the loan data model with incoming/outgoing direction, borrower role, and shared lifecycle fields; verify migration assigns existing outgoing records `direction = outgoing` and preserves their history
- [ ] 1.2 Add explicit eligibility, regional authorization, insurance, transport, courier, and paperwork fields; verify new records can represent pending, valid, missing, and not-required states
- [ ] 1.3 Add migration/backfill tests for existing active and historical loans; verify missing evidence remains explicit and no legacy obligation is inferred

## 2. Duration and eligibility rules

- [ ] 2.1 Change initial-duration validation to a maximum of 6 calendar months for both directions; verify 6-month loans pass and longer loans are rejected
- [ ] 2.2 Add loan-direction registration behavior and borrower-role assignment; verify outgoing loans identify the external institution and incoming loans identify the museum as borrower
- [ ] 2.3 Add most-fragile and most-valuable exclusion checks; verify classified works are rejected with the exclusion identified
- [ ] 2.4 Add regional heritage authorization validation for works leaving the region; verify valid authorization passes and missing or invalid authorization blocks activation

## 3. Insurance and transport rules

- [ ] 3.1 Replace borrower-arranged insurance/transport obligations with museum-covered insurance and transport; verify activation rejects missing museum coverage
- [ ] 3.2 Add approved fine-art carrier selection and validation; verify unapproved carriers are rejected and approved carriers are retained
- [ ] 3.3 Add insured-value, certificate, and museum-beneficiary evidence handling; verify required evidence is accepted and missing or incomplete evidence blocks activation
- [ ] 3.4 Add the EUR 100,000 courier rule and EUR 10,000 insurance threshold; verify values above EUR 100,000 require a museum courier and values below EUR 10,000 can omit insurance
- [ ] 3.5 Add handling-fee-only cost responsibility; verify the borrower record shows no charge beyond the handling fee and museum insurance/transport coverage is retained

## 4. Paperwork and personal data

- [ ] 4.1 Add typed required-paperwork records for agreement, condition report, insurance certificate, and barcode label; verify completeness identifies each missing item and conditionally omits insurance below EUR 10,000
- [ ] 4.2 Add activation gating for incomplete required paperwork; verify activation is blocked until every required item is complete
- [ ] 4.3 Add borrower personal-data minimization, authorization, and retention behavior; verify unauthorized access is denied and expired personal data is deleted or anonymized without removing loan history

## 5. Status reporting and dashboard

- [ ] 5.1 Build the shared loan status view model; verify per-loan reports include direction, dates, borrower, eligibility, authorization, insurance, transport, paperwork, courier, and return information
- [ ] 5.2 Add the current-loans dashboard query and view; verify active and overdue loans include required status fields and returned/cancelled loans are excluded
- [ ] 5.3 Add dashboard/report tests for incomplete paperwork and direction-specific borrower details; verify the displayed values match the persisted loan state

## 6. Integration verification

- [ ] 6.1 Run the focused loan lifecycle, eligibility, insurance, transport, paperwork, privacy, and reporting test suites; verify all changed behaviors pass
- [ ] 6.2 Run the project validation command for the change; verify the proposal, delta spec, design, and tasks are accepted
