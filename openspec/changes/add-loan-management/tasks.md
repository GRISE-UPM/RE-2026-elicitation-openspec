# Tasks

## 1. Request Persistence and Eligibility

- [ ] 1.1 Create loan-request and institution data structures with status and requested-loan fields; verify focused tests enforce eligible institution types and required request fields.
- [ ] 1.2 Implement loan-request submission and ineligible-request rejection; verify eligible requests enter pending review and invalid submissions return clear field or eligibility errors.

## 2. Registrar Review

- [ ] 2.1 Implement registrar review persistence for policy, expertise, feasibility, exhibition conflicts, and artwork condition; verify incomplete reviews cannot complete.
- [ ] 2.2 Implement the pending-review-to-final-approval transition; verify only registrar staff can complete review and the request advances with an immutable review record.

## 3. Final Approval and Preparation

- [ ] 3.1 Implement director consultation and curator/conservator input records for final approval; verify approval is rejected until all required consultation and input are present.
- [ ] 3.2 Implement head-of-registrar approval and decline decisions; verify role restrictions and retained approver/outcome records.
- [ ] 3.3 Implement approved-only transition to loan-document preparation; verify pending and declined requests cannot enter preparation.

## 4. Integration and Verification

- [ ] 4.1 Add end-to-end tests for eligible submission, registrar review, final approval, and preparation; verify the complete successful lifecycle and invalid transition attempts.
- [ ] 4.2 Document the loan-request workflow and role responsibilities; verify the documentation matches the implemented statuses and approval gates.
