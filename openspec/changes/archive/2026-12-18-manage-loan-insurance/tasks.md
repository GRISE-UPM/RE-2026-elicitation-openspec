# Tasks

## 1. Insurance Data Model

- [ ] 1.1 Add loan-associated storage for the borrower-provided insured value and verify it can be created, retrieved, and updated for a loan.
- [ ] 1.2 Add storage for insurance coverage start and end timestamps and verify each timestamp is associated with the same loan.
- [ ] 1.3 Add a loan-associated lost-artwork insurance outcome and verify it records that the insurer pays the insured value.

## 2. Coverage Workflow

- [ ] 2.1 Connect coverage start recording to the existing artwork-departure lifecycle event and verify it captures the departure time.
- [ ] 2.2 Connect coverage end recording to the existing artwork-return lifecycle event and verify it captures the return time.
- [ ] 2.3 Prevent insurance setup from completing when the required insured value is missing and verify the loan is not marked complete.

## 3. Loss Outcome and Verification

- [ ] 3.1 Add a loss outcome to the existing loan workflow and verify it remains linked to the loan and insured value.
- [ ] 3.2 Display or expose recorded insured value, coverage period, and loss outcome in the relevant loan information view and verify the values are retrievable.
- [ ] 3.3 Add focused tests for provided and missing insured values, coverage boundaries, and the lost-artwork insured-value outcome.

## 4. Documentation and Integration

- [ ] 4.1 Document the loan insurance fields and lifecycle boundaries in the project documentation used for loan operations and verify the documented behavior matches the implementation.
- [ ] 4.2 Run the relevant unit and integration test suite and verify the manage-loan-insurance scenarios pass without changing unrelated loan behavior.
