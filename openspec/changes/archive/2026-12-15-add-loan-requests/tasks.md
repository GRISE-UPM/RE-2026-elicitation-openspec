# Tasks

## 1. Loan Request Lifecycle & Validation

- [ ] 1.1 Implement loan request creation with advance-notice and 6-month maximum duration validation; verify unit tests cover valid requests, boundary dates, and rule rejections.
- [ ] 1.2 Implement review tracking (60-day window) and approval/rejection state transitions with append-only history logging; verify unit tests cover approval, rejection, and chronological history retrieval.

## 2. Loan Extensions

- [ ] 2.1 Implement single-extension validation (max 1 extension, max 3 months, 30-day advance notice, committee approval); verify unit tests cover valid first extension, second-extension rejection, >3-month rejection, and late-extension rejection.

## 3. Email & Calendar Integration

- [ ] 3.1 Implement calendar synchronization adapter for review, departure, extension, and return deadlines; verify integration tests confirm creation, extension updates, and non-blocking failure handling.
- [ ] 3.2 Implement email thread linking on loan requests; verify integration tests confirm associating and opening linked correspondence.

## Workflow follow-up

- Validate the change strictly with `openspec validate add-loan-requests --strict`.
- Archive the change once proposal and specification review is complete.
