# Tasks

## 1. Loan Preparation Records

- [ ] 1.1 Create loan-agreement and condition-report persistence linked to approved loans; verify required relations and approved-loan enforcement through focused tests.
- [ ] 1.2 Implement conservator condition-review completion; verify preparation cannot finish before a condition report exists.

## 2. Insurance Preparation

- [ ] 2.1 Implement insurance-provider coordination and coverage records; verify that dispatch authorization is prevented when required insurance coverage is missing.
- [ ] 2.2 Implement the below-EUR-10,000 no-insurance case and unresolved threshold-boundary marker; verify known below-threshold behavior and that boundary decisions remain open.
- [ ] 2.3 Implement the post-arrival one-week insurance-certificate deadline and missing-certificate follow-up record; verify deadline calculation and overdue follow-up without inventing consequences.

## 3. Transport and Authorization

- [ ] 3.1 Implement shipping-company and transportation arrangement records; verify that arrangements are associated with approved loans.
- [ ] 3.2 Implement regional heritage authorization records; verify that unsatisfied applicable authorization requirements prevent dispatch authorization.

## 4. Integration and Verification

- [ ] 4.1 Add end-to-end preparation tests for agreement, condition report, insurance, transport, certificate deadline, and authorization; verify only approved loans can complete the workflow.
- [ ] 4.2 Document the preparation workflow and unresolved open questions; verify documentation does not resolve insurance responsibility, threshold boundaries, or missing-certificate consequences.
