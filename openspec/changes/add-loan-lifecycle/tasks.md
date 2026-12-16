# Tasks

## 1. Loan Lifecycle Records

- [ ] 1.1 Add loan fields for start date, return date, borrower, artwork barcode, condition report, status, and extension state and verify a record retains all fields.
- [ ] 1.2 Add record tests for lifecycle field retention and status updates and verify the tests pass without assigning invented status values.

## 2. Duration and Extension Rules

- [ ] 2.1 Implement initial loan durations of at most six months and verify durations above six months are rejected.
- [ ] 2.2 Implement one committee-approved extension of up to three months and verify approval and the three-month limit.
- [ ] 2.3 Allow extension requests after the return date and verify requests are accepted for committee consideration.
- [ ] 2.4 Document combined-duration handling and verify no combined maximum is enforced while the ambiguity remains unresolved.

## 3. Late Returns and Extensions

- [ ] 3.1 Implement late-return charges of 100 euros per late day and verify the charge calculation.
- [ ] 3.2 Add retrospective-extension fee handling as unresolved and verify approved late extensions do not apply an invented fee adjustment.

## 4. Integration Verification

- [ ] 4.1 Exercise loan creation, lifecycle updates, extension requests, late returns, and fee calculation together and verify stated scenarios without inventing status codes or resolving documented ambiguities.
