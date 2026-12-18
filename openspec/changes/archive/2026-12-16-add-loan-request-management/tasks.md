# Tasks

## 1. Loan Request Recording

- [ ] 1.1 Add loan request fields for request source, exhibition details, requested artworks, requested borrowing dates, and arrival date and verify a record retains them.
- [ ] 1.2 Add request recording tests for email and online-form sources and verify both sources preserve the required request details.

## 2. Submission and Review Timing

- [ ] 2.1 Implement the 30-day minimum arrival lead time and verify requests are accepted at 30 or more days and rejected below 30 days.
- [ ] 2.2 Add review-period support for approximately 60 days and verify the review period is recorded for a loan request.

## 3. Approval and Overlap Handling

- [ ] 3.1 Implement approval by the head of the registrar's office with the regional authorisation check and verify approval requires that check.
- [ ] 3.2 Add overlap priority behavior based on closeness to the artwork's return date and verify resolved overlaps while preserving unresolved cases.

## 4. Integration Verification

- [ ] 4.1 Exercise request recording, timing, approval, and overlap handling together and verify the stated scenarios without adding new decision rules.
