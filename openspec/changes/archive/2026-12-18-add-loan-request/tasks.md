# Tasks

## 1. Institution and Artwork Eligibility

- [ ] 1.1 Add institution classification to loan request registration and verify museum, foundation, and public institution requests are accepted while all other institutions are rejected.
- [ ] 1.2 Add artwork type validation and verify painting, sculpture, drawing, and installation requests pass while any other type rejects the request.
- [ ] 1.3 Prevent an ineligible institution or artwork from entering the review workflow and verify no registered record is available for review after rejection.

## 2. Advance-Notice Validation

- [ ] 2.1 Capture the registrar receipt date and exhibition opening date for a loan request and verify both values are available at registration.
- [ ] 2.2 Implement calendar-day comparison for the 30-day boundary and verify exactly 30 days is accepted while fewer than 30 days is rejected.
- [ ] 2.3 Add boundary and missing-date test cases and verify missing dates or openings already reached cannot satisfy the advance-notice requirement.

## 3. Integration Verification

- [ ] 3.1 Cover successful and rejected registration scenarios together and verify eligible requests proceed to review while all failed eligibility checks stop registration.
- [ ] 3.2 Run the project test or validation command and verify all loan-request behavior checks and OpenSpec specifications pass.
