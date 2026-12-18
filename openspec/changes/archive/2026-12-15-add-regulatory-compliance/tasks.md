# Tasks

## 1. Regional Heritage Law Gate

- [ ] 1.1 Implement borrowing-museum region comparison and out-of-region heritage authorisation recording with expiry validation; verify unit tests cover in-region bypass, out-of-region dispatch block, expired authorisation block, and valid authorisation pass.

## 2. Borrower Personal Data Protection

- [ ] 2.1 Implement segregated storage/encryption and access control for borrower personal data fields; verify security tests confirm unauthorized/unauthenticated access is denied.
- [ ] 2.2 Implement personal data redaction on collections catalogue sync and summary exports, plus anonymization support for data-protection requests; verify integration tests confirm zero PII leakage and preserved institutional loan history.

## Workflow follow-up

- Validate the change strictly with `openspec validate add-regulatory-compliance --strict`.
- Archive the change once proposal and specification review is complete.
