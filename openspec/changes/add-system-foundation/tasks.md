# Tasks

## 1. Internal Role Access

- [ ] 1.1 Create registrar staff, curator, conservator, and director role assignments for the specified internal staff population; verify role assignment tests cover the 3, 4, 1, and 1 expected staff counts.
- [ ] 1.2 Enforce existing responsibility boundaries for registrar operations, curator input, conservator condition review, and director consultation; verify no extra permissions or external accounts are granted.

## 2. Spreadsheet Migration

- [ ] 2.1 Implement artwork spreadsheet import with required-field validation and reconciliation output; verify valid rows import and invalid rows remain reviewable.
- [ ] 2.2 Implement loan spreadsheet import with artwork linkage and duplicate prevention; verify accepted, rejected, and unresolved loans are reported.
- [ ] 2.3 Provide migration rerun and reconciliation results; verify reruns do not silently duplicate records and source rows remain available.

## 3. Usability, Performance, and Reliability

- [ ] 3.1 Add quality-target placeholders and test hooks for usability, response time, throughput, availability, and recovery; verify no numeric target is invented before client confirmation.
- [ ] 3.2 Add migration and role-access documentation; verify documentation distinguishes specified responsibilities from open quality targets.

## 4. Integration and Verification

- [ ] 4.1 Add end-to-end tests for internal role access and spreadsheet migration; verify existing loan responsibilities remain unchanged and migration results reconcile.
- [ ] 4.2 Document deployment, rollback, and unresolved quality targets; verify the documented migration process preserves source records and can restore the prior state.
